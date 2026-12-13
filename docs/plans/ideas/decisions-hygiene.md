# Decisions: cut the captions design down to the decisions it still holds

**Priority:** low — the one decision is the pre-rename design doc; its rules still hold, its names and workflow don't
**Gate:** none
**Next:** rewrite `docs/decisions/captions-pipeline.md` as a short decision (forced written text, drift reported, ASS over per-frame, SDR tone-map before burn-in, rejected alternatives) and drop what the code and README now say

**From** the first decisions audit (2026-12-13). Keep the decision's `**Summary:**` and
`**Binds:**` in step and run `node ~/githubs/agent-skills/scripts/decisions-index.js` after.

## Contradicts the code

- `captions-pipeline` — "Drift is reported, never silently repaired": since `src/talk_studio/captions/repair.py` the pipeline re-aligns collapsed spans automatically (`captions/cli.py`, `pipeline()`), keeping the original timings when a repair would be worse. The text is still never changed; say that timing repair is the one exception and why.
- `captions-pipeline` — the CLI is `talk-studio captions sample|render|align`, not `subtitler …` (renamed in `4e5fa64`), and the title still reads "subtitler — design".

## Stale facts

- `captions-pipeline` — "Five stages": a repair step now sits between align and drift. The "First target" recording, the ffmpeg version and the `static-ffmpeg` install note are one-time facts, not rules.
- `captions-pipeline` — restates the implementation at length (stage-by-stage I/O, the filter chain, the test list); the code (`captions/render.py`, `tests/test_render.py`) is the source for those.

## Rules with no check

- `captions-pipeline` — "No visual constant lives in code": nothing checks it, and `captions/ass.py` holds a fixed shadow colour (`&H00000000`) in its style lines. (The tone-map-before-subtitles order is checked: `tests/test_render.py`.)
