# Philosophy

## The problem

Solo devs and small teams running AI-driven projects (Claude Code, Cursor, Windsurf, etc.) hit the same wall:

- **Tickets in Trello / Jira / Notion** = LLM-hostile. The AI working on the code can't see the tickets without API auth, has fragmented context, and edits go through a separate UI it can't drive.
- **No tickets at all** = velocity short term, chaos long term. The AI keeps rediscovering the same TODOs, decisions evaporate, "what was that bug from last month" becomes lossy.
- **Trying to use Jira anyway** = the LLM spends turns calling APIs to find the ticket, summarizing it, then doing the work. Pure tax.

Plus: across many side projects, you want one place to see everything — like Jira's project switcher — without losing the LLM-native workflow inside each project.

## The bet

**Tickets are markdown files in the same git repo as the code.**

This single decision unlocks:
- Claude Code / Cursor / any LLM tool reads and edits tickets via the filesystem they already use for code. No API. No auth. No "let me look that up."
- Tickets ship in commits. `git blame` tells you which ticket a line came from. Ticket history is git history.
- No SaaS lock-in. No monthly cost. No vendor outage breaks your workflow.
- Cross-project view = a tiny script over markdown files, not an integration.

## Why not invent a new format?

[Backlog.md](https://github.com/MrLesk/Backlog.md) already nailed the per-project layer: markdown tickets, CLI, kanban web UI, MCP server for AI tools, auto-config for Claude/Cursor/Codex/Gemini. MIT, active, ~5.5k★.

So this project does **not** invent a new ticket format. It builds the layer Backlog.md doesn't:

1. **Cross-project aggregation** — one hub watching N project repos.
2. **AI-context conventions** — `INDEX.md`, `CURRENT`, `CAPABILITIES.md` auto-loaded into every Claude Code session, kept fresh by SessionStart hooks.
3. **Recipes** — recurring task templates beyond a single ticket.
4. **Routines** — pattern (not code) for using cron-driven AI agents to *invoke* recipes plus chained automation.
5. **Capability discovery** — every tracked project tells the LLM what skills, commands, MCP servers, and workflows are actually available there.

## The principles

### 1. Files are the source of truth. Everything else is derived.

`taskpile sync` reads markdown, writes `INDEX.md`. The hub never owns ticket data. Wipe the hub, lose nothing.

### 2. The LLM should arrive with full context.

When Claude Code opens in a tracked project, it sees:
- The current active ticket (`@backlog/CURRENT`).
- The project backlog state in 1 line per ticket (`@backlog/INDEX.md`).
- What it's allowed to do here (`@.claude/CAPABILITIES.md`).

No "let me figure out what we're working on" wasted turns.

### 3. Conventions over code.

Routines are a pattern documented in a skill, not a scheduler we built. Capability discovery is markdown a script generates, not a runtime. Each layer is replaceable; the convention survives.

### 4. Reuse over rebuild.

Backlog.md does tickets. Claude Code's `/schedule` skill does cron. `gray-matter` does frontmatter. `git` does history. Each used as-is.

### 5. Solo-first, scalable later.

Designed for one human + many AI agents working across many side projects. Real-time multi-user sync, RBAC, audit logs are out of scope at v0.x. They'd be additive, not invasive.

## What this improves vs. status quo

| | Trello/Jira/Notion + AI | Plain markdown TODOs | This |
|---|---|---|---|
| LLM read latency | API call per ticket | Instant | Instant |
| LLM edit ergonomics | OAuth dance | Native | Native |
| Cross-project view | Yes (in tool) | No | Yes (one CLI) |
| Kanban / web UI | Yes | No | Yes (per-project, via Backlog.md) |
| Versioning history | App-internal | git | git |
| Decisions / ADRs | Often a separate doc tool | Ad-hoc | First-class (`backlog/decisions/`) |
| Recurring task templates | Manual | Manual | Recipes |
| AI auto-discovers capabilities | Sometimes | No | Yes (`CAPABILITIES.md`) |
| Vendor lock-in | High | None | None |
| Cost | Subscription | Free | Free |

## Open questions / known limitations

- No real-time collab (markdown + git is the synchronization). Acceptable for solo work; would need different design for teams.
- Cross-project ticket dependencies need manual `<project-slug>:TASK-N` notation — no enforcement yet.
- No full-text search across all projects' ticket bodies (deferred to v0.2 SQLite/FTS5).
- No metrics dashboard (deferred to v0.2 web UI).

## Roadmap

See [`mvp-roadmap.md`](./mvp-roadmap.md) for phased build plan.
