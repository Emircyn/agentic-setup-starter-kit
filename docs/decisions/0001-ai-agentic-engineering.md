# 0001: Use Agentic Engineering as the Default AI Mode

## Status

Accepted

## Context

The repository is being prepared before application implementation starts. The desired setup follows Karpathy's 2026 framing: define context, tools, feedback loops, and guardrails before letting agents work.

## Decision

The project defaults to production-bound agentic engineering, not blind vibe coding.

Agents can assist with planning, implementation, refactoring, tests, and documentation, but changes must stay small, reviewable, and tied to verification signals.

## Consequences

- Product and architecture context must be documented early.
- Verification commands must be kept current.
- Guardrails must be explicit for secrets, deploys, migrations, auth, billing, and data deletion.
- Durable project knowledge should be written to docs or `knowledge/wiki/`, not left only in chat.
