# Aider — CONVENTIONS.md

This file is a **thin companion** to [`AGENTS.md`](AGENTS.md). All authoritative rules live in `AGENTS.md`.

## How to run Aider here

```bash
aider --read AGENTS.md CONVENTIONS.md
```

Optional: add to `.aider.conf.yml` (gitignore if it contains API keys):

```yaml
read:
  - AGENTS.md
  - CONVENTIONS.md
```

## Conventions

- Follow `AGENTS.md` sections: Operating Mode, Karpathy Loop, Required Workflow, Security.
- Never commit secrets; use `.env.example` for variable names only.
