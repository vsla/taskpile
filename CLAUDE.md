# Claude instructions — taskpile (central tracker hub)

## Live cross-project state

@INDEX.md

## Capabilities (this hub)

@.claude/CAPABILITIES.md

(Both regenerated automatically on session start. Don't edit by hand.)

## What this repo is

Central hub that tracks tickets across multiple AI-driven projects. **Tickets do not live here** — they live inside each tracked project's repo as markdown files (Backlog.md format). This hub only aggregates them and holds shared conventions.

## When you are working in this repo

You are not editing tickets. You are working on the **tracker itself**: the registry (`projects.yml`), the aggregation script (`bin/taskpile-sync`), shared conventions (`.claude/skills/tickets/SKILL.md`), or docs.

## Common requests + how to answer

### "What's the status across all projects?" / "Status report"

Run `node bin/taskpile-sync` and summarize. Use flags:
- `--status=in_progress` — currently active work
- `--status=todo` — backlog
- `--project=<slug>` — single project filter

### "List tickets in <project>"

Either: `node bin/taskpile-sync --project=<slug>`, or `cd` into the project's path (from `projects.yml`) and use `backlog task list`.

### "Create a ticket in <project>"

Tickets must be created **inside the target project**, not here. Either:
1. `cd` into the project's path and run `backlog task create "<title>"`.
2. Or tell user to open Claude Code inside the project — the project-local MCP creates it.

Don't write ticket .md files into this repo.

### "Add a new project to track"

1. Confirm the project has Backlog.md initialized (`backlog/` dir exists, `backlog.config.yml` present).
2. Add an entry to `projects.yml` with slug, name, absolute path, backlog_dir, tags, status.
3. Run `node bin/taskpile-sync` to validate.

### "What do we have to do next?"

Run `taskpile-sync --status=todo` and `--status=in_progress` together. Group by project. Surface highest-priority unblocked items. If user is in a specific project, narrow with `--project`.

## Project registry

Source of truth: `projects.yml`. Path field must be absolute. Path may contain spaces / non-ASCII chars (e.g., `Jogos de investigação`) — quote everywhere.

## Files in this repo

- `projects.yml` — registry of tracked projects
- `bin/taskpile-sync` — Node aggregation CLI
- `.claude/skills/tickets/SKILL.md` — global ticket conventions (state machine, priorities, frontmatter, how Claude updates tickets in tracked projects)
- `docs/ticket-schema.md` — long-term schema reference (not yet enforced)
- `docs/mvp-roadmap.md` — phased build plan for hub (current = phase 1, CLI only)

## Out of scope (don't build here without asking)

- SQLite cache / DB
- Web dashboard
- Metrics views
- MCP server for cross-repo
- Auth, multi-user

These are phase 2+ — see `docs/mvp-roadmap.md`. Don't pre-build.

## Style

Skill file in `.claude/skills/tickets/SKILL.md` is the authoritative spec for ticket conventions. When in doubt about a ticket convention, re-read it first.
