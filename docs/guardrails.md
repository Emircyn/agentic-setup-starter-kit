# Guardrails

## Secrets

- Real secrets must not be committed, printed, pasted into chat, or placed in docs.
- Document required configuration only in `.env.example`.
- Use least-privilege credentials for local development and CI.

## Human Approval Required

An agent must ask for explicit approval before:

- Production deploys.
- Destructive database migrations.
- Data deletion or bulk mutation.
- Payment, billing, subscription, or refund changes.
- Auth, permissions, or identity model changes.
- Rotating or exposing credentials.

## Identity and Billing

- Do not identify users by email for authorization, billing, or ownership.
- Use stable internal user/account IDs.
- Treat external provider IDs as provider-scoped identifiers, not universal identity.

## Data Safety

- Prefer reversible migrations.
- Back up or snapshot important data before destructive operations.
- Log high-impact actions with actor, target, timestamp, and reason once runtime code exists.

## AI Output Review

AI-generated code must be reviewed for:

- Plausible but wrong assumptions.
- Security boundary bypasses.
- Missing authorization checks.
- Inconsistent data invariants.
- Hidden coupling to external service behavior.
