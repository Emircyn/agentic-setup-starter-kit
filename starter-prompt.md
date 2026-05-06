# Cross-client starter prompts (Agentic Starter Kit)

Copy **one** block into your agent. Canonical policy is always [`AGENTS.md`](AGENTS.md). After filling docs, run your client’s verification (lint/test) once commands exist in `docs/runbook.md`.

---

## 1) Universal bootstrap (any client)

**First do:** Read `AGENTS.md`, `README.md`, `CLAUDE.md`, `GEMINI.md`, `CONVENTIONS.md`, `.github/copilot-instructions.md`, `.windsurfrules`, `.cursor/rules/`, `docs/product-brief.md`, `docs/architecture.md`, `docs/runbook.md`, `docs/verification.md`, `docs/guardrails.md`, `docs/agent-workflow.md`, `knowledge/schema.md`, `knowledge/index.md`, `knowledge/log.md`.

**Never do:** Write application/product code before MVP and stack are documented. Read, print, or commit secrets. Production deploy, destructive migration, auth redesign, billing changes, or bulk data delete without explicit human approval.

**Goal:** Prepare production-bound agentic engineering: define context, tools, feedback loop, guardrails; preserve human understanding (Karpathy / Software 3.0).

**Process:**

1. Ask me **at most 5** critical questions (product, users, MVP slice, stack constraints, compliance).
2. After I answer, update: `docs/product-brief.md`, `docs/architecture.md`, `docs/runbook.md`, `docs/verification.md`, `docs/guardrails.md`, `docs/agent-workflow.md`, new files under `docs/decisions/` if needed, `AGENTS.md` (Commands + Tech Stack when known), `knowledge/wiki/` summary pages, `knowledge/index.md`, `knowledge/log.md`, and keep thin pointers (`CLAUDE.md`, `GEMINI.md`, `CONVENTIONS.md`, `.github/copilot-instructions.md`, `.windsurfrules`, `.junie/guidelines.md`, `.cursor/rules/`) consistent with `AGENTS.md`.
3. Label any guess **`Assumption:`** in the doc text.

Start with your questions only. Do not edit files until I answer.

```text
[BOOTSTRAP] I am starting Agentic Starter Kit. Read AGENTS.md and the docs/ and knowledge/ files listed in starter-prompt.md §1 Universal bootstrap. Do not write application code. Ask at most 5 critical questions. After I answer, update the context pack and AGENTS.md (Commands, Tech Stack). Never touch secrets or production deploy/migrations/auth/billing/data-delete without my explicit approval. Label guesses as Assumption:.
```

---

## 2) Claude Code

After optional `/init`, paste:

```text
[CLAUDE CODE] Read CLAUDE.md then AGENTS.md. Follow the Karpathy loop in AGENTS.md. Bootstrap Agentic Starter Kit per starter-prompt.md §1. Use /clear between unrelated tasks. Ask at most 5 questions first; then update docs and knowledge/wiki per AGENTS.md. No application code until product brief and stack are documented. No secrets; no deploy/migration/auth/billing/delete without explicit human approval.
```

---

## 3) OpenAI Codex (CLI)

From repo root (inherits `~/.codex/AGENTS.md` if present, then root `AGENTS.md`; use nested `AGENTS.override.md` only for local overrides — gitignored).

```text
[CODEX] Discover and follow AGENTS.md (and any parent-path AGENTS files per Codex rules). Bootstrap Agentic Starter Kit per starter-prompt.md §1 Universal bootstrap. Ask at most 5 questions first. Then update docs/, docs/decisions/, knowledge/, and AGENTS.md Commands/Tech Stack. No application code until MVP and stack are documented. project_doc_max_bytes applies — keep AGENTS.md concise; split deep detail into docs/. No secrets; no production deploy, destructive migration, auth, billing, or data deletion without explicit human approval.
```

---

## 4) Cursor (Plan Mode)

In Agent chat, enable **Plan Mode** (`Shift+Tab` per Cursor docs), then:

```text
[CURSOR PLAN MODE] @AGENTS.md @docs/product-brief.md @docs/guardrails.md Bootstrap Agentic Starter Kit per starter-prompt.md §1. Produce a plan only: list files to edit and questions for me. Ask at most 5 questions. After I answer, execute the doc updates in small steps; still no application code until MVP/stack are documented. Respect docs/guardrails.md.
```

---

## 5) GitHub Copilot (Chat / coding agent)

```text
[COPILOT] Follow .github/copilot-instructions.md and AGENTS.md. Bootstrap per starter-prompt.md §1. Ask at most 5 questions first, then update docs and knowledge files. Keep .github/copilot-instructions.md under ~4000 characters for Copilot code review limits by pointing to AGENTS.md rather than duplicating. No application code until docs define MVP and stack. No secrets; no high-risk actions without explicit approval.
```

---

## 6) Gemini CLI

After editing markdown instructions, run `/memory refresh`.

```text
[GEMINI] Read GEMINI.md and AGENTS.md. Run /memory refresh after instruction updates. Bootstrap per starter-prompt.md §1. Ask at most 5 questions, then update docs and knowledge/. No application code until MVP and stack are documented. No secrets; no destructive or production actions without explicit human approval.
```

---

## 7) Windsurf

```text
[WINDSURF] Read .windsurfrules and AGENTS.md. Bootstrap per starter-prompt.md §1. Ask at most 5 questions, then update docs and knowledge/. No application code until product and stack are documented. Follow docs/guardrails.md.
```

---

## 8) Aider

```bash
aider --read AGENTS.md CONVENTIONS.md
```

Then paste:

```text
[AIDER] AGENTS.md + CONVENTIONS.md are canonical. Bootstrap per starter-prompt.md §1. Ask at most 5 questions in chat, then edit docs/, knowledge/, and AGENTS.md only until MVP/stack exist. No application code before that. No secrets in repo.
```

---

## 9) JetBrains Junie

```text
[JUNIE] Read .junie/guidelines.md and AGENTS.md. Bootstrap per starter-prompt.md §1. Ask at most 5 questions, then update docs and knowledge/. No full application until architecture and MVP are documented. Respect docs/guardrails.md.
```

---

## 10) Short one-liners

**English**

```text
Read AGENTS.md + docs/guardrails.md; bootstrap per starter-prompt §1; max 5 questions; then update docs/knowledge/AGENTS.md only—no app code, no secrets, no prod/migration/auth/billing/delete without approval.
```

**English alt (short)**

```text
Read AGENTS.md and docs/guardrails.md, bootstrap via starter-prompt §1, ask up to 5 questions, then update only docs/knowledge/AGENTS.md; no application code, no secrets, and no prod/migration/auth/billing/delete actions without explicit approval.
```
