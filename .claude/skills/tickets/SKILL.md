---
name: tickets
description: Global ticket conventions for projects tracked by taskpile hub. Triggers when user asks about tickets, tasks, status, what's next, or wants to create/move/list work items in any tracked project. Auto-applies in the central hub and in any project listed in projects.yml.
---

# Tickets — global conventions

This skill defines the shared rules for managing tickets in any project tracked by the taskpile hub. Each tracked project may add a project-specific layer at `<project>/.claude/skills/tickets/SKILL.md` (epic taxonomy, priority rules, language). When both exist, the project layer overrides the global on conflict.

## Triggers

- "create ticket", "novo ticket", "add task", "criar tarefa"
- "list tickets", "what's next", "qual o próximo", "what do we have to do"
- "status report", "status across projects"
- "/ticket"
- "move ticket", "mark done", "finalizar ticket"

## Where tickets live

Tickets are markdown files inside each tracked project's `backlog/` dir, managed by [Backlog.md](https://github.com/MrLesk/Backlog.md). They do **not** live in the hub. The hub only aggregates.

- In a tracked project: use `backlog task ...` CLI or the project's MCP server (`backlog` MCP, exposed by `backlog mcp start`).
- In the hub: read-only via `node bin/taskpile-sync`.

## State machine

```
todo → in_progress → review → done
            ↓
         blocked → in_progress
            
todo → cancelled
```

Rules:
- `todo` is the default for new tickets.
- Move to `in_progress` **before** starting work. Never edit code on a ticket still in `todo`.
- `review` = work done, awaiting verification (tests pass, AC met).
- `done` only after acceptance criteria are checked.
- `blocked` requires a `blocked_by` field referencing the blocker ticket id.
- `cancelled` is final; explain why in the ticket body.

## Priority

- **P0** — production-breaking, blocks other work. Drop everything.
- **P1** — important, this sprint.
- **P2** — normal feature work.
- **P3** — nice to have, no deadline.

Default = P2. Project skills may redefine specifics.

## Frontmatter (Backlog.md compatible)

Required:
- `id` (auto by Backlog.md, e.g., `task-12`)
- `title`
- `status` (one of the state-machine values)
- `priority` (P0–P3)

Recommended:
- `epic` — group tickets by feature/area (project skill defines taxonomy)
- `assignee` — `human`, `claude-code`, `cursor`, or specific name
- `created`, `updated` — ISO dates (Backlog.md handles)
- `blocked_by`, `blocks` — ticket ids
- `labels` — tags

Non-trivial: track `assignee` as `claude-code` / `cursor` / `human` so the hub can later compute AI-vs-human authored throughput.

## Body structure

Every ticket has these sections (add as needed):

```markdown
## Description
What needs to happen, in plain language.

## Acceptance criteria
- [ ] Concrete, testable bullets
- [ ] Each one falsifiable

## Context
Links to code, prior tickets, decisions, why now.

## Sub-tasks
- [ ] Optional checklist

## Decisions / Work log
Append-only. Each entry: date + what changed + why.
```

## How Claude updates tickets while working

When in a tracked project:

1. **Before starting**: read the ticket. Move to `in_progress`. (`backlog task edit <id> --status in_progress`)
2. **During work**: append decisions to the **Decisions / Work log** section. Don't rewrite history.
3. **On finishing**: verify each AC bullet, check off `[x]`, move to `review` (or `done` if no review needed). Append a completion note (files touched, follow-ups discovered).
4. **If new work emerges**: create a new ticket via `backlog task create` instead of inline TODO comments. Link with `blocks`/`blocked_by` if relevant.
5. **Never** edit ticket frontmatter `id` or `created`. They are immutable.

## Common operations

```bash
# Inside a tracked project
backlog task list                          # all tickets
backlog task list --status in_progress     # filter
backlog task create "Title"                # new
backlog task edit <id> --status in_progress
backlog task edit <id> --priority P1
backlog board                              # ASCII kanban
backlog browser                            # web kanban (drag-drop)

# From the hub
node bin/taskpile-sync                          # all projects
node bin/taskpile-sync --status=in_progress
node bin/taskpile-sync --project=<slug>
node bin/taskpile-sync --json                   # machine-readable
```

## When to create a new ticket vs inline TODO

- Work that takes > 30 min, or touches > 1 file, or could be deferred → ticket.
- Quick comment cleanup discovered mid-task → fix inline, no ticket.
- Anything the user might want to see in a status report → ticket.

## Hub vs project boundary

- In hub (`/Users/victor/Dev/taskpile`): never write ticket .md files. Edit registry, sync script, conventions.
- In tracked project: never edit the hub's `projects.yml` or sync script. Edit tickets via `backlog`.

## Milestones (versions / releases)

Group tickets into v1 / v2 / v3 etc. Each milestone has a goal, target date, and exit criteria.

- **Milestone files**: `<project>/backlog/milestones/<id> - <name>.md`. Frontmatter: `id, title, status (active|planned|completed|cancelled|archived), target_date, created_date`. Body must include a `## Goal` (or `## Objective` / `## Objetivo`) section — the first paragraph after that heading is surfaced in INDEX as the milestone summary.
- **Assign a ticket**: `backlog task create "..." --milestone <id>` or `backlog task edit <id> --milestone <id>`. Backlog.md has first-class milestone support.
- **List**: `backlog milestone list` (per project) or `node bin/taskpile-sync --milestone=<id>` (cross-repo).
- **Progress** appears in `backlog/INDEX.md` "Open milestones" section + hub `INDEX.md` "Open milestones across projects". Each entry shows ASCII progress bar + counts + goal summary + attached docs/decisions.

### Open by default

INDEX shows only **open** milestones (status not `completed`/`cancelled`/`archived`/`closed`). Closed ones are counted in a footnote. Pass `--all-milestones` to `taskpile sync --write-index` to include closed in INDEX output.

### Showing milestone tag on kanban rows

By default, ticket rows in INDEX kanban sections (In Progress / Review / Blocked / To Do / Done) hide the milestone — labels and priority are noisy enough.

Enable per-run:
```bash
taskpile sync --write-index --show-milestones
```

Or per-project sticky in `projects.yml`:
```yaml
- slug: jogos
  show_milestone_in_kanban: true
```

When enabled, each row gets ` _(milestone-id)_` appended.

### Attaching docs / decisions to a milestone

Add `milestone: <id>` frontmatter to any doc in `backlog/docs/` or decision in `backlog/decisions/`. They surface under that milestone's INDEX section as `Docs:` / `Decisions:` lines. Use this for:
- A milestone objective / scope expansion doc (`doc-N - <ms-id> Objective.md`)
- Playtest / retrospective ADR at milestone close
- Long-form scope decisions that don't fit the milestone file body

## Recipes vs routines

Both = recurring work. Different trigger model.

| | Recipe | Routine |
|---|---|---|
| Trigger | Manual (`taskpile-recur run`) | Cron (Claude Code `/schedule`) |
| Supervision | Always supervised | Autonomous |
| Output | New ticket only | New ticket + chained automation (validation, generation, etc.) |
| Risk | Low | Higher (unsupervised AI work) |
| When | Most cases. Default. | Only when output is verifiable + cheap to discard |

### Recipes

Templates at `<project>/backlog/recipes/<name>.md` (project-specific) or `/Users/victor/Dev/taskpile/recipes/<name>.md` (hub-level fallback). Frontmatter: `recipe, title (supports {{date}}, {{week}}, {{iso_week}}), priority, labels, milestone`. Body: Description, Acceptance criteria, Claude instructions.

```bash
taskpile-recur list --project=<slug>
taskpile-recur run <name> --project=<slug>
```

`taskpile-recur` clones recipe → new ticket via `backlog task create`, sets milestone/priority/labels, adds `recipe-<name>` label for provenance.

### Routines

Use Claude Code's `/schedule` skill. Pattern:

> /schedule every Monday 9:00 — Run `node /Users/victor/Dev/taskpile/bin/taskpile-recur run weekly-scenario --project=jogos`. Then run `python3 validate.py` and `python3 generate.py` for the new scenario. Append outcome to the created ticket's Work log. **Leave status as "To Do" for human review.**

**Hard rule**: routines never auto-promote tickets to `Done`. Final state of any routine run = `To Do` or `In Progress` for human review. Prevents junk content shipping unsupervised.

## Doc structure (Confluence layer)

When creating a new doc in `backlog/docs/`, **read the template first**:

- Hub template: `/Users/victor/Dev/taskpile/recipes/doc-template.md` — generic convention (filename, frontmatter, categories, body structure)
- Project override (if exists): `<project>/backlog/docs/doc-N - Documentation conventions.md` — wins on conflict

Filename: `doc-{N} - Title-In-Hyphens.md` — `{N}` = next int after last existing doc. ASCII-only filename slug; full Unicode title in frontmatter `title` and `# H1`.

Required frontmatter:
```yaml
---
id: doc-N
title: Human-readable title
type: other
category: architecture | milestone | engineering | operations | product | meta | guide | reference | post-mortem
milestone: milestone-v1     # optional — attaches to a milestone in INDEX
created_date: 'YYYY-MM-DD HH:MM'
---
```

Body: single `## Goal` / `## Description` start, `##` sections, no level skipping, link with URL-encoded spaces.

Decision (ADR) vs doc:
- Has trade-offs / "why we picked X over Y" → ADR in `backlog/decisions/`.
- Reference / how-to / objective / runbook → doc in `backlog/docs/`.

## Docs (Confluence-like) + Decisions (ADRs)

Each tracked project has two doc surfaces (Backlog.md created the dirs at init):

- `<project>/backlog/docs/` — architecture notes, how-tos, runbooks, anything reference. Use `category` frontmatter to group.
- `<project>/backlog/decisions/` — Architecture Decision Records. ADR format: Context, Decision, Consequences, Follow-ups. Frontmatter `status: proposed|accepted|superseded`.

```bash
backlog doc create "Title" --type other          # creates skeleton, edit body in file
backlog doc list
backlog doc view doc-1

backlog decision create "Title" --status accepted
```

Both surface in `backlog/INDEX.md` (DOCS / DECISIONS sections) and roll up to hub `INDEX.md` per-project counts.

**When to write a doc**: knowledge that outlives a single ticket — architecture, conventions, runbooks, post-mortems.
**When to write an ADR**: a non-obvious choice was made (tech, pattern, scope) that future-you will want to know the *why* of.

## Discoverability — what can Claude do here?

Each tracked project has `<project>/.claude/CAPABILITIES.md` (auto-generated by `taskpile-capabilities`, refreshed on session start). Lists:
- Skills available + trigger phrases
- Slash commands
- MCP servers
- Tooling on PATH
- Common workflows (concrete commands per task)

If unsure what tools/skills exist, read `CAPABILITIES.md` first. Don't guess.

## Adding a new project to the hub

1. In the project: `backlog init "<Name>"` (choose MCP integration).
2. In hub: append to `projects.yml`:
   ```yaml
   - slug: <slug>
     name: <Display Name>
     path: <absolute path>
     backlog_dir: backlog
     tags: [...]
     status: active
   ```
3. Run `node bin/taskpile-sync` to verify it picks up tickets.
