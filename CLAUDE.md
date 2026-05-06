# Claude Code

**Source of truth:** [`AGENTS.md`](AGENTS.md) — read it at session start.

## Before broad work

Read: `AGENTS.md`, `docs/product-brief.md`, `docs/architecture.md`, `docs/guardrails.md`, `docs/verification.md`, `docs/agent-workflow.md`.

## Claude-specific tips

- Run `/init` once to bootstrap project memory from the repo, then align output with `AGENTS.md`.
- Use `/clear` between unrelated tasks to reduce stale context.
- Prefer `.claude/rules/` for path-scoped rules if this repo grows; keep root policy in `AGENTS.md`.
- Optional local-only overrides: `CLAUDE.local.md` (gitignored).
