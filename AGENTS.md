# AGENTS.md — Agentic Starter Kit

Canonical project instructions for AI coding agents (Codex, Cursor, Copilot, Gemini CLI, Windsurf, Aider, Junie, Claude Code via `CLAUDE.md` pointer). Humans edit this file; agents follow it.

## Cross-Tool Compatibility

| Client | Primary config | Notes |
|--------|----------------|--------|
| OpenAI Codex | `AGENTS.md` | Nested `AGENTS.md` / `AGENTS.override.md` per [Codex discovery](https://developers.openai.com/codex/guides/agents-md). Default combined cap ~32 KiB. |
| Cursor | `AGENTS.md` + `.cursor/rules/index.mdc` | `index.mdc` pulls `@AGENTS.md`; optional scoped rules under `.cursor/rules/`. |
| GitHub Copilot | `AGENTS.md` + `.github/copilot-instructions.md` | Repo instructions; code review reads first ~4k chars of custom instructions. |
| Gemini CLI | `AGENTS.md` + `GEMINI.md` | `GEMINI.md` can layer; use `/memory refresh` after edits. |
| Windsurf | `AGENTS.md` + `.windsurfrules` | Plain-text pointer to this file. |
| Aider | `AGENTS.md` + `CONVENTIONS.md` | Run `aider --read AGENTS.md CONVENTIONS.md` (or set `read:` in `.aider.conf.yml`). |
| JetBrains Junie | `AGENTS.md` + `.junie/guidelines.md` | Guidelines point here. |
| Claude Code | `CLAUDE.md` → `AGENTS.md` | Native file is `CLAUDE.md`; keep it as a thin pointer. Optional `CLAUDE.local.md` (gitignored). |

**Local overrides (never commit):** `AGENTS.override.md` (Codex), `CLAUDE.local.md` (Claude Code), machine-specific `.aider.conf.yml` if it contains secrets.

## Project Overview

Agentic Starter Kit is in **setup mode**: product domain and application stack are not fixed yet. Do not add production application code until `docs/product-brief.md` defines MVP scope and stack choices are recorded under `docs/decisions/`.

## Tech Stack

- **Status:** TBD. Do not assume Next.js, Rails, etc., without an ADR.
- Document chosen stack in `docs/architecture.md` and `docs/runbook.md` once decided.

## Commands

- **Until stack exists:** No `npm test` / `pytest` / etc. Verify by updating docs consistently and running any commands the user adds to `docs/runbook.md`.
- **After stack exists:** Maintain exact install, dev, lint, typecheck, test, build, migrate, and seed commands in `docs/runbook.md` and mirror the essentials here.

## Code Style

- Prefer explicit, typed boundaries once code exists (validation at HTTP/persistence edges).
- One coherent change per PR or agent turn; avoid drive-by refactors.
- Label unavoidable guesses as `Assumption:` in PR descriptions or docs.

## Testing

- After stack exists: define unit/component/smoke commands in `docs/verification.md` and `docs/runbook.md`.
- For LLM-backed features: add `evals/` with deterministic checks where possible (see `docs/verification.md`).

## Architecture

- Smallest vertical slice first; separate domain logic from UI/transport.
- Stable internal IDs for users, billing, and authorization — not email as primary identity.
- Agent-native surfaces: Markdown docs, CLI, `.env.example`, schemas, structured logs (when runtime exists).

## Security

- Never commit, print, or paste real secrets. Use `.env.example` only for names/shapes.
- Require explicit human approval for: production deploy, destructive migration, bulk/delete data, auth model changes, payment/billing changes, credential rotation.
- Full policy: `docs/guardrails.md`.

## Operating Mode

- **Default:** Production-bound **agentic engineering** (not throwaway vibe coding).
- Vibe coding only when the user explicitly labels work as disposable prototype.
- Do not pick framework, DB, cloud, or test stack without an ADR in `docs/decisions/`.

## Karpathy Loop (Software 3.0)

For non-trivial work:

1. **Define context** — Read `docs/product-brief.md`, `docs/architecture.md`, `docs/guardrails.md`, `docs/verification.md`.
2. **Define tools** — Use repo scripts/CLIs documented in `docs/runbook.md` once they exist.
3. **Define feedback loop** — Tests, typecheck, lint, or explicit acceptance checks.
4. **Define guardrails** — `docs/guardrails.md`; escalate when impact is high.
5. **Preserve human understanding** — Summarize behavior, risks, and open questions after changes.

## Required Workflow

1. Broad changes: read the docs above first.
2. Propose a short plan before large edits.
3. One coherent change at a time; review diffs.
4. Run the narrowest verification available.
5. Durable knowledge → `knowledge/wiki/` (sources in `knowledge/raw/`), per `knowledge/schema.md`.

## Context Memory

- Wiki is maintained by agents; `knowledge/raw/` is immutable human/agent drops.
- Update `knowledge/index.md` and append `knowledge/log.md` when wiki changes materially.

## What Not To Do

- Do not modify `dist/`, `build/`, or generated trees unless the task requires it.
- Do not bypass `docs/guardrails.md` for convenience.
- Do not leave the repo with undocumented stack choices.
