# Hub-level recipes (cross-project templates)

Recipes here are templates **any** tracked project can clone via `taskpile-recur`. Project-specific recipes live in each project's own `backlog/recipes/` and take precedence.

## Lookup order

`taskpile-recur run <name> --project=<slug>` searches in this order:

1. `<project>/backlog/recipes/<name>.md`
2. `/Users/victor/Dev/taskpile/recipes/<name>.md`

First match wins.

## How a recipe file looks

```markdown
---
recipe: <name>
title: <Display title — supports {{week}}, {{date}}, {{iso_week}} placeholders>
priority: high|medium|low
labels: [label1, label2]
milestone: milestone-v1     # optional
---

## Description
What needs to happen.

## Acceptance criteria
- [ ] Concrete, testable bullets

## Claude instructions
Step-by-step guidance for the LLM that will pick up the cloned ticket.
```

## Adding a recipe

1. Decide scope: project-only vs cross-project. Use `<project>/backlog/recipes/` for project-only.
2. Copy the structure above. Fill all sections.
3. Test: `taskpile-recur run <name> --project=<slug>` → verify ticket created with correct frontmatter and body.

## Title placeholders

- `{{date}}` — `YYYY-MM-DD` of run
- `{{week}}` — `YYYY-WNN` ISO week (e.g., `2026-W19`)
- `{{iso_week}}` — alias for `{{week}}`

## Recipes vs routines

- **Recipe** = manual trigger via `taskpile-recur run`. You stay in the loop.
- **Routine** = autonomous cron-driven Claude Code remote agent (`/schedule` skill). Routines often *invoke* recipes plus extra automation steps.

See `.claude/skills/tickets/SKILL.md` for the full decision tree.
