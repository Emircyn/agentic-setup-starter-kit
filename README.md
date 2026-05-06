# Agentic Starter Kit

This repository starts with a **Karpathy-style agentic engineering** context pack before any application code is written.

## Canonical source

The source of truth for all agents is **[`AGENTS.md`](AGENTS.md)**.  
Other files are thin pointers; details and compatibility policy live in `AGENTS.md`.

## AI client to config mapping

| Client | Files read / used |
|--------|-------------------------------|
| **OpenAI Codex** | `AGENTS.md` (merged from project root to cwd; optional `AGENTS.override.md`) |
| **Cursor** | `AGENTS.md` + [`.cursor/rules/index.mdc`](.cursor/rules/index.mdc) (`@AGENTS.md`) + [`.cursor/rules/agentic-engineering.mdc`](.cursor/rules/agentic-engineering.mdc) |
| **GitHub Copilot** | `AGENTS.md` + [`.github/copilot-instructions.md`](.github/copilot-instructions.md) |
| **Gemini CLI** | `AGENTS.md` + [`GEMINI.md`](GEMINI.md) — run `/memory refresh` after instruction changes |
| **Windsurf** | `AGENTS.md` + [`.windsurfrules`](.windsurfrules) |
| **Aider** | `AGENTS.md` + [`CONVENTIONS.md`](CONVENTIONS.md) — example: `aider --read AGENTS.md CONVENTIONS.md` |
| **JetBrains Junie** | `AGENTS.md` + [`.junie/guidelines.md`](.junie/guidelines.md) |
| **Claude Code** | [`CLAUDE.md`](CLAUDE.md) → `AGENTS.md` (optional `CLAUDE.local.md`, gitignored) |

## Setup (1 minute)

1. Read [`AGENTS.md`](AGENTS.md).
2. For new project bootstrap, copy the block for your client from [`starter-prompt.md`](starter-prompt.md) and paste it into the agent.
3. Once product and stack are defined, add real commands to `docs/runbook.md` and `docs/verification.md`, then update **Commands** / **Tech Stack** in `AGENTS.md`.

## Principle summary

1. Define context.  
2. Define tools.  
3. Define the feedback loop.  
4. Define guardrails.  
5. Work in small, verifiable steps.  
6. Preserve human understanding and merge ownership.

## Documents

- [`docs/product-brief.md`](docs/product-brief.md) — MVP scope and non-goals  
- [`docs/architecture.md`](docs/architecture.md) — architecture and data flow  
- [`docs/runbook.md`](docs/runbook.md) — setup and commands  
- [`docs/verification.md`](docs/verification.md) — test/lint/CI/eval  
- [`docs/guardrails.md`](docs/guardrails.md) — safety and approval boundaries  
- [`docs/agent-workflow.md`](docs/agent-workflow.md) — agent workflow loop  
- [`knowledge/schema.md`](knowledge/schema.md) — LLM wiki rules  

Local overrides are listed in `.gitignore`; do not commit them.
