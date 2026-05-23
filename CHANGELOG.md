# Changelog

## [0.1.0] — 2026-05-06

Initial release.

### Added
- Hub structure: `projects.yml` registry, `bin/taskpile` dispatcher.
- `taskpile sync` — cross-project ticket aggregation, `--write-index` writes per-project `INDEX.md` + `CURRENT` + hub `INDEX.md`.
- `taskpile recur` — recipe templates → new tickets via `backlog task create`. Supports `{{date}}`, `{{week}}`, `{{iso_week}}` placeholders.
- `taskpile capabilities` — auto-generates `<project>/.claude/CAPABILITIES.md` listing skills, slash commands, MCP servers, tooling, common workflows.
- `taskpile init` — onboard a new tracked project: runs `backlog init`, registers in `projects.yml`, registers MCP server, writes `.claude/settings.json` SessionStart hook, augments `CLAUDE.md`.
- Global ticket skill at `.claude/skills/tickets/SKILL.md` — conventions, state machine, milestone/recipe/routine/doc/ADR patterns.
- Hub recipe dir at `recipes/` — fallback when project has no project-local recipe.
- Sample integration: `Jogos de investigação` (Python mystery-game generator) tracked as first project.

### Architecture
- Source of truth: markdown files in each tracked project's `backlog/` (Backlog.md format).
- Hub = derived view + glue. SQLite/web dashboard deferred to v0.2.
- LLM context strategy: `INDEX.md` + `CURRENT` + `CAPABILITIES.md` auto-loaded via `@`-references in each project's `CLAUDE.md`. SessionStart hook keeps them fresh.
