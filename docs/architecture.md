# Architecture

## Current State

No application stack has been selected yet. Do not add framework-specific conventions until the stack decision is documented in `docs/decisions/`.

## Architecture Principles

- Build the smallest vertical slice that proves the product loop.
- Keep domain logic separate from delivery mechanisms such as UI, HTTP routes, jobs, and CLIs.
- Prefer typed schemas at boundaries: request validation, environment variables, persisted data, and external APIs.
- Make important state transitions auditable.
- Use stable IDs for users, accounts, billing, permissions, and ownership.

## Agent-Native Surfaces

The project should expose surfaces that are easy for humans and agents to inspect:

- Markdown docs for product, architecture, runbooks, and decisions.
- CLI/script entry points for repeatable checks.
- `.env.example` for configuration shape.
- Structured logs once runtime code exists.
- Schema files or generated API docs once an API exists.

## Future Data Flow Template

```mermaid
flowchart TD
  user[User] --> interface[Interface]
  interface --> appBoundary[Validated App Boundary]
  appBoundary --> domain[Domain Logic]
  domain --> persistence[Persistence]
  domain --> externalServices[External Services]
  domain --> logs[Structured Logs]
  tests[Verification Loop] --> appBoundary
```
