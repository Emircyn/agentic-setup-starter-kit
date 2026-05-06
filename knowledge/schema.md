# Knowledge Schema

This folder is a lightweight LLM wiki for durable project knowledge.

## Layers

- `raw/`: immutable source material such as customer notes, research, copied articles, transcripts, and requirements.
- `wiki/`: LLM-maintained summaries, concepts, decisions, comparisons, and synthesis pages.
- `index.md`: navigational catalog of wiki pages.
- `log.md`: append-only history of ingests, queries, and maintenance passes.

## Rules for Agents

- Do not modify files in `raw/`; read them as source material.
- When adding or changing wiki pages, update `index.md`.
- Append every ingest, query, or lint pass to `log.md`.
- Preserve uncertainty and cite source filenames when making claims.
- Do not treat wiki summaries as stronger evidence than raw sources.

## Page Template

```markdown
# Page Title

## Summary

## Source Evidence

## Open Questions

## Links
```
