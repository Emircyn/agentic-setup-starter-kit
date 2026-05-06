# Agent Workflow

## Standard Feature Loop

1. Define one concrete outcome.
2. Load the smallest relevant context.
3. Ask for approach and tradeoffs before code for non-trivial work.
4. Implement one coherent change.
5. Run the narrowest verification command.
6. Review the diff as a human.
7. Update docs or knowledge files if the change creates durable knowledge.

## Prompt Shape

Use prompts like:

```text
Read AGENTS.md plus the relevant docs. Implement only the first vertical slice for <feature>. First propose the approach and tests. Do not touch deploy, billing, auth, or migrations without approval.
```

## When to Start Fresh

Start a new agent conversation when:

- The task changes to a different feature.
- The agent repeats the same mistake.
- A logical unit of work is complete.
- The context is noisy or stale.

Use docs and `knowledge/wiki/` as durable memory instead of relying on long chat history.
