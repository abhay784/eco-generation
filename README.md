# eco-generation

Keep assembly instruction manuals in sync with CAD changes.

Give it two versions of a SolidWorks assembly (before / after) and the existing
instruction manual, and it produces a revised PDF plus a review queue of the
steps a human should check. It works out what geometrically changed, finds the
instruction steps those changes touch, rewrites only that prose with an LLM, and
re-renders only the CAD views that moved.

## The problem

When an engineering change order lands, the assembly manual goes stale. Finding
every affected step by hand is slow and easy to get wrong — a changed fastener
might be referenced in step 4, step 17, and a callout in an exploded view. Miss
one and the manual ships wrong.

This pipeline does the mapping deterministically and reserves the LLM for the
part it is actually good at: rewriting prose. A human still approves everything
before publish.

## How it works

`pipeline.py` runs nine sequential stages. Each is checkpointed to
`.pipeline_state/<run_id>/<NN>_<stage>.json`, so rerunning with the same
`--run-id` skips whatever already completed.

| # | Stage | What it does |
|---|-------|--------------|
| 0 | ECO Ingest | Normalizes changes into `list[ECO]` from any of three sources: a pre-computed SolidWorks diff, a before/after model pair, or a hand-authored ECO file |
| 1 | Instruction Parser | Two passes — one LLM call to index sections, then one call per section, carrying a running manifest of prior-section context |
| 2 | Change Mapper | **Deterministic, no LLM.** Inverted-index match of ECO part numbers against parsed step parts |
| 3 | Agent Planner | Classifies each affected step as `rewrite_text`, `rewrite_text_and_rerender`, `add_step_flagged`, or `no_change`. Batched in groups of 30 |
| 3.5 | Angle Optimizer | Best-effort auto-authoring of Composer camera angles. On failure marks the step `needs_manual_view` and continues — never blocks |
| 4 | Text Revision | Per-step tool-use loop with `lookup_part_history` and `query_mate_constraints`. Re-prompts on malformed JSON; falls back to the original text after 10 iterations |
| 5 | Image Renderer | One PNG per step needing an update. Tries the Composer bridge, then direct SolidWorks COM |
| 6 | Eval Gate | **Annotates, never blocks.** Spec allowlist (deterministic), assembly-logic LLM judge, and vision-model image check. Failures attach as `EvalFlag` warnings |
| 7 | Doc Stitcher | Merges unchanged and revised steps through `templates/assembly.html.j2` |
| 8 | PDF Generator | Playwright HTML→PDF, plus `review_required.json` listing every flagged step |

Stages 1 and 4 also checkpoint *within* the stage — one file per section and per
plan respectively — because they are the slow, many-call stages where a transient
network drop would otherwise cost the whole run.

## Design rules

Three constraints shape most of the code:

- **Deterministic where possible.** Change mapping is an inverted index, not a
  model call. The LLM is used for prose and judgement, never for the part that
  can be computed exactly.
- **Nothing blocks on an LLM failure it can annotate around.** The eval gate
  attaches warnings instead of raising; text revision falls back to the original
  wording. Only deterministic shape violations crash the run.
- **A human approves before publish.** The pipeline's output is a draft plus a
  review queue, not a finished manual.

Every stage that calls the LLM sets an explicit `max_tokens` and checks
`response.truncated` — the default 8096 cap silently truncates long output, so
the check turns a quiet corruption into a loud error.

## Setup

```bash
pip install -r requirements.txt
playwright install chromium
cp .env.example .env        # then fill in the values below
```

Minimum configuration in `.env`:

```
LLM_BACKEND=claude               # or vllm
ANTHROPIC_API_KEY=sk-ant-...     # if LLM_BACKEND=claude
CLAUDE_MODEL=claude-sonnet-4-6
```

The LLM backend is pluggable: `llm/get_client()` returns either the Anthropic
client or an OpenAI-compatible vLLM client, both normalized to the same
`LLMClient` protocol (`complete()`, `stream()`, and an `LLMResponse` carrying
`.content`, `.tool_calls`, `.stop_reason`, `.truncated`). The Claude client
retries transient transport errors with backoff and does not retry auth or
bad-request failures.

## Running it

```bash
# Full run from two assemblies
python pipeline.py \
  --before-model path/to/before.SLDASM \
  --after-model  path/to/after.SLDASM \
  --instructions path/to/manual.pdf \
  --document-id  my-doc

# Resume a run — completed stages load from checkpoint
python pipeline.py --run-id <existing_run_id> [same args]

# Skip CAD entirely: supply a pre-computed diff or a hand-authored ECO
python pipeline.py --diff diff.json --instructions manual.pdf
python pipeline.py --eco  eco.json  --instructions manual.pdf

# Publish once an engineer has edited review_required.json
python pipeline.py --publish <run_id>
```

### Platform notes

Full CAD rendering needs **Windows with SolidWorks and/or Composer installed**.
Everything else — parsing, change mapping, text revision, PDF generation — runs
anywhere, provided you feed it a pre-computed diff or a hand-authored ECO file
instead of raw `.SLDASM` models.

The Composer bridge is a separate FastAPI process:

```bash
python -m uvicorn composer.server:app --host 127.0.0.1 --port 8000
python -m composer.discover_com     # find this machine's Composer ProgID
```

Set `BRIDGE_MODE=folder` to skip COM entirely and serve pre-rendered PNGs from
`RENDER_DIR`.

## Repository layout

```
pipeline.py          Orchestrator — stage sequencing and checkpointing
stages/              The nine pipeline stages
schemas/             Pydantic contracts for every cross-stage hand-off
llm/                 Backend-agnostic LLM client (Claude / vLLM)
composer/            FastAPI bridge to SolidWorks + Composer over COM
eco/                 ECO synthesis and diff mapping (COM-free fallback path)
finetune/            Feedback collection, evaluation, and fine-tuning loop
tools/               Tool-use implementations for the text revision stage
templates/           Jinja2 template for the stitched document
```

All stages reference steps by `step_id` and build `{s.step_id: s for s in steps}`
to look them up, so cross-references inside `body_text` use inline pointer
markers (`[[see: <step_id>]]`) rather than duplicating text.

## Feedback loop

`finetune/collector.py` pulls approved `ReviewItem`s out of `review_required.json`
into a deduplicated `training_data.jsonl`. At 100 examples, `python -m
finetune.trainer` starts an Anthropic fine-tuning job; set `FINETUNED_MODEL` to
route subsequent runs through the result. Per-run statistics — model used, review
count, approval rate, average confidence, flag histogram — append to
`run_metrics.jsonl`.

## Status

Working end to end, with the caveats you would expect from a pipeline that
automates a safety-relevant document:

- The CAD-diff path requires Windows plus SolidWorks; other platforms use the
  ECO or diff input path.
- Embedded Composer viewer ActiveX controls (`DSComposerPlayerActiveXCtrl` and
  similar) dispatch over COM but lack the automation methods, so rendering and
  view authoring fail against them. Use the full Composer application.
- Camera-angle auto-authoring is best-effort; steps it cannot solve are flagged
  `needs_manual_view` for a human.
- `test_angle_optimizer.py` is a standalone assert-based script, not a pytest
  module.

Longer design notes live in `CLAUDE.md`, `ANGLE_HEURISTICS.md`,
`COMPOSER_BRIDGE.md`, and the `PHASE_*` implementation write-ups.
