---
recipe: doc-template
title: Doc template — fill placeholders
priority: low
labels: [docs]
---

# Documentation conventions for `backlog/docs/`

This file is a **reference template** showing how to structure docs in any tracked project's `backlog/docs/` folder. LLMs creating docs should read this first to match the convention.

## File naming

```
backlog/docs/doc-{N} - Short-Title-In-Hyphens.md
```

- `{N}` = next sequential integer after the last existing `doc-*` in the folder.
- ASCII-only filename (no accents, no spaces in the slug). Use hyphens.
- The human-readable title (with accents/Unicode) lives in frontmatter `title` and the `# H1` heading.

## Required frontmatter

```yaml
---
id: doc-N                              # MUST match filename prefix
title: Human-readable title
type: other                            # Backlog.md classifier; "other" is fine for most
category: architecture                 # see categories below
milestone: milestone-v1                # OPTIONAL — ties doc to a milestone (surfaces in INDEX)
created_date: '2026-05-06 12:00'       # quoted string, YYYY-MM-DD HH:MM
---
```

## Categories (use one)

| category | When to use |
|---|---|
| `architecture` | System overview, component diagrams, data flow |
| `milestone` | Milestone objective / scope expansion (combine with `milestone:` field) |
| `engineering` | Pipelines, build, code organization, dev tooling |
| `operations` | Deploy, runbooks, day-to-day commands |
| `product` | Product vision, user-facing concepts, game design |
| `meta` | Indexes, conventions, this template, doc-of-docs |
| `guide` | How-tos, tutorials, walk-throughs |
| `reference` | API surface, schema, config keys |
| `post-mortem` | Incident reports, retrospectives |

Keep the list short. If none fit, propose a new one in skill update.

## Body structure

1. Single `# H1` at top (can expand the title from frontmatter).
2. Use `##` for sections. Don't skip levels.
3. Match the project's primary language (e.g. PT-BR for Jogos). Mark explicitly EN docs at the top.
4. Cross-link other docs in the same folder with relative paths and URL-encoded spaces:
   ```markdown
   [Architecture](doc-1%20-%20Architecture.md)
   ```
5. Update the project's doc index (e.g. `doc-2 - Index.md` or whatever the project uses) when adding a new doc.

## When to create a doc

- Knowledge that outlives a single ticket (architecture, conventions, runbooks)
- Milestone objective / scope expansion
- Onboarding / how-to that's referenced repeatedly
- Anything you'd put on Confluence in a SaaS world

## When NOT to create a doc

- Decisions with trade-offs and "why" → use `backlog/decisions/<name>.md` (ADR format) instead
- Per-ticket implementation notes → keep in the ticket body's Work log section
- Ephemeral scratch / debugging notes → don't commit

## Quick start

```bash
# In the project dir:
backlog doc create "Title here" --type other
# Then edit the created file to add: category, milestone (optional), body content
```

The created file lives at `backlog/docs/doc-N - Title-here.md`. Open it, paste the frontmatter block above, fill it in, write the body.

## Project-specific overrides

Each project may add a project-specific doc-conventions file at `backlog/docs/doc-N - Documentation conventions.md` (category: meta) that overrides or extends this template. Project layer wins on conflict.

For example, `Jogos de Investigação` has its own at `backlog/docs/doc-5 - Diretrizes-documentacao-backlog-docs.md` covering project-specific link/index/language rules.
