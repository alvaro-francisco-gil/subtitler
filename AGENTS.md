# AGENTS.md

talk-studio: agents propose edits to a recorded talk using several tools; a human
picks what feels right from rendered samples. Design:
[docs/plans/ideas/talk-studio-design.md](docs/plans/ideas/talk-studio-design.md).

- Run tests with `uv run pytest -m "not gpu and not slow"`.
- To use the tool on a recording, follow [.agents/skills/talk-studio/SKILL.md](.agents/skills/talk-studio/SKILL.md).
- Plans follow `docs/plans/{ideas,ready,ongoing}/`, no date prefixes.
- A tool is an adapter in `src/talk_studio/tools/`: declare `params`, `requires()` and
  `process()`; heavy models run in pinned `uvx` environments.
- No project material in this repo: recordings, transcripts and project folders live
  beside the material they describe.

## Approval

A plan in `docs/plans/ready/` or `docs/plans/ongoing/` is approved for what it states. An
agent builds it in a branch, opens a pull request with `Plan: <slug>` in its body, and
**merges it itself** (`gh pr merge <n> --merge --delete-branch`) once CI is green, or, while
the repo has no CI, once `uv run pytest -m "not gpu and not slow"` passes; no waiting for
Álvaro (Álvaro, 2026-12-09). Ideas in `docs/plans/ideas/` are not pre-approved; any spend,
login or anything sent to another person stays his. Markdown-only changes go straight to
`master`.

## Shared agent setup

<!-- base:setup -->
`AGENTS.md` is the shared instruction entry point. Project skills live in
`.agents/skills/`; `.claude/skills` points to that directory. See
[`.agents/README.md`](.agents/README.md) for discovery requirements and dependencies.

Text between `<!-- base:… -->` markers in this file is a copy of a section of
[agent-skills `base/`](https://github.com/ghostaff-ai/agent-skills/tree/main/base).
Change it there, never here: the next sync overwrites a local edit.
<!-- /base:setup -->
