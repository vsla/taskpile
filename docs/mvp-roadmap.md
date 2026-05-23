# MVP Roadmap — Markdown-Native AI Ticket System

## 1. Week 1 — Smallest Viable Slice

**Deliverables:**
- `taskpile` CLI (Node/TS, single binary via `bun build --compile` or `pkg`).
- `taskpile new "title"` → creates `.taskpile/TASKPILE-001-slug.md` with frontmatter (id, status, priority, epic, deps, created, updated, tags).
- `taskpile list [--status] [--epic]` → table output, reads markdown frontmatter via `gray-matter`.
- `taskpile mv TASKPILE-001 doing` → status transition, updates frontmatter + `updated` timestamp.
- `.taskpile/schema.json` JSON Schema for frontmatter; `taskpile lint` validates.
- `AGENTS.md` template explaining ticket layout to LLMs.
- ID generator: monotonic int, project prefix from `.taskpile/config.yaml`.

**Skip:** dashboard, web UI, search, dependencies graph, watchers, sync, themes, plugins, comments, attachments.

## 2. Week 2 — Dashboard

- `taskpile serve` → local SPA on `localhost:7777`.
- Vite + React + TS. Single page. Three views:
  - Kanban (columns = statuses) using `dnd-kit`.
  - Table view (TanStack Table).
  - Single-ticket markdown render (`react-markdown`).
- Reads via `chokidar` watcher → SSE stream → in-memory store. No DB yet.
- Edits write back to markdown (drag-drop = status frontmatter change).
- Metrics tab: count by status, age histogram, throughput (closed/week from git log).

## 3. Month 2 — Multi-Repo Aggregation

- `taskpile-hub` daemon. Watches list of repo paths from `~/.taskpile/hub.yaml`.
- SQLite + FTS5 cache. One-way: files → DB. Files = source of truth.
- Cross-project dashboard: same SPA, repo selector + global view.
- Dependency graph (`react-flow`) across repos via `deps:` frontmatter (`PROJ-A:TASKPILE-12`).
- MCP server: `taskpile_search`, `taskpile_get`, `taskpile_update` — direct LLM access without filesystem traversal.

## 4. Build vs Buy

| Need | Pick | Reason |
|------|------|--------|
| Frontmatter parse | `gray-matter` | standard |
| File watch | `chokidar` | battle-tested |
| Cache DB | `better-sqlite3` + FTS5 | sync API, zero ops |
| Schema validate | `ajv` | fast |
| CLI | `commander` + `chalk` | minimal |
| Kanban | `dnd-kit` | accessible, modern |
| Table | `tanstack/react-table` | headless |
| Graph | `reactflow` | canvas-grade |
| Markdown render | `react-markdown` + `remark-gfm` | safe |
| Server | `hono` | fast, edge-portable |
| MCP | `@modelcontextprotocol/sdk` | official |

**Fork nothing.** All deps are stable.

## 5. Stack: Node + TypeScript

Beats Rust (slower iteration, JSON ergonomics worse for solo dev). Beats Python (worse SPA story, slower CLI startup). Node = single language end-to-end, MCP SDK first-class, npm distribution trivial. Use `bun` for runtime + bundler if comfortable; else Node 22.

## 6. Anti-Scope (do NOT build)

- Auth, multi-user, RBAC, ACLs.
- Real-time collab / CRDT.
- Jira/Linear/Trello sync (one-way export only, later).
- Mobile app.
- Hosted SaaS, billing, accounts.
- Comments thread, mentions, notifications.
- WYSIWYG editor — markdown raw only.
- AI features inside the app (LLM lives outside; app is data substrate).
- Time tracking, sprints, burndown ceremonies.

## 7. Risks

1. **Schema drift across repos** → enforce via `taskpile lint` in pre-commit hook + shipped JSON Schema. Versioned `schemaVersion` field, migration script.
2. **Merge conflicts on hot tickets** → atomic field updates via CLI, never hand-edit status while LLM works. `updated` timestamp resolves last-write-wins.
3. **LLM hallucinates ticket IDs / paths** → MCP server returns canonical IDs only; CLI rejects unknown IDs with suggestions (Levenshtein).

## 8. Success Metric (1 month)

- 3 active projects use `.taskpile/`.
- 50+ tickets created, 80% touched by Claude/Cursor without manual paste.
- Dashboard opened ≥3×/week.
- Zero migrations to Jira/Notion considered.
- Time from "idea" → "ticket file in repo" < 30s via CLI.

If 3/5 hit: keep building. If <3: revisit whether markdown-as-source actually beats existing tools for your flow.
