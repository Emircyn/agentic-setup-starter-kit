# Verification Strategy

## Current Verification

The application stack has not been selected yet, so there is no automated lint, typecheck, test, or build command.

For now, verification means reviewing the affected setup documents and keeping `AGENTS.md`, `docs/runbook.md`, `docs/guardrails.md`, and this file consistent.

## Required Signals Before Product Code

Before meaningful application code is merged, define:

- CI workflow.
- Lint command.
- Typecheck command, if the stack supports it.
- Unit or component test command.
- Smoke or e2e test command for the first vertical slice.
- Build command.

## LLM Feature Eval Template

If the application includes LLM behavior, add an eval suite before broad iteration:

- `evals/cases/`: representative inputs and expected properties.
- `evals/criteria.md`: acceptance criteria and failure modes.
- `evals/run.*`: repeatable command to score regressions.

Use deterministic checks where possible. Use model judging only when the criteria cannot be expressed with ordinary code.

## Review Checklist

- Does the change have a clear success signal?
- Did the agent run the relevant verification command?
- Are edge cases and failure modes documented?
- Did the diff avoid unrelated rewrites?
- Is any residual risk called out in the final summary?
