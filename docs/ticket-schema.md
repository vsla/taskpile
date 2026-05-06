# LLM-Native Ticket Schema

## 1. Directory Layout

**Single repo:**
```
<repo>/
  .tickets/
    config.yml              # project slug, defaults, label registry
    epics/
      EPIC-auth.md
      EPIC-billing.md
    tickets/
      2026-05-06-AUTH-001-oauth-google.md
      2026-05-06-AUTH-002-token-refresh.md
    archive/                # done > 30d, moved by indexer
    _index.sqlite           # derived cache, gitignored
```

**Multi-repo (cross-project view):**
```
~/projects/
  proj-a/.tickets/
  proj-b/.tickets/
~/.config/llm-pm/
  registry.yml              # list of tracked repos
  index.sqlite              # aggregated FTS5 cache
```

Daemon watches each `.tickets/` via fsnotify → updates central SQLite.

## 2. Filename Convention

Format: `YYYY-MM-DD-<PROJECT>-<NNN>-<kebab-slug>.md`

- Date prefix → chronological sort by `ls`
- `<PROJECT>` = uppercase slug from `config.yml` (e.g. `AUTH`, `BILL`)
- `<NNN>` = zero-padded counter, scoped to project
- Slug = first 4-6 words of title, kebab-case

Example: `2026-05-06-AUTH-001-oauth-google.md`

ID = `AUTH-001` (project + counter). Globally unique across all repos.

## 3. Frontmatter Schema

```yaml
---
id: AUTH-001                    # immutable, used in deps/links
title: Add Google OAuth login
type: feature                   # feature|bug|chore|spike|epic
status: in-progress             # see state machine
priority: P1                    # P0|P1|P2|P3
epic: EPIC-auth                 # optional, by id
deps:
  blocks: [AUTH-005]            # tickets that wait on this
  blocked_by: [INFRA-012]       # this waits on those
assignee: claude                # human|claude|cursor|unassigned
created: 2026-05-06
updated: 2026-05-06T14:22:00Z
started: 2026-05-06
due: 2026-05-15
closed: null
estimate: 4h                    # duration string (h/d)
actual: 2.5h                    # accumulates from work logs
labels: [auth, oauth, backend]
links:
  pr: https://github.com/x/y/pull/42
  spec: docs/specs/oauth.md     # repo-relative
  issue: https://...            # external mirror
---
```

**Field justification:**
- `id` immutable → deps survive renames
- `updated` ISO timestamp → metrics, conflict detection
- `started`/`closed` → cycle time, throughput
- `estimate`/`actual` → forecast accuracy
- `labels` registry-validated → no drift
- `epic` by id, not path → moveable
- `deps` bidirectional → indexer validates symmetry

## 4. Body Conventions

Fixed H2 sections, parsed by indexer:

```markdown
## Description
Why this exists. User-facing outcome.

## Acceptance Criteria
- [ ] Google OAuth flow returns valid JWT
- [ ] Refresh token persisted encrypted
- [ ] Logout revokes session

## Context
Links to specs, prior art, constraints. LLM reads this first.

## Sub-tasks
- [ ] Configure OAuth client (AUTH-001a)
- [ ] Wire callback handler
- [ ] Tests

## Decisions
- 2026-05-06: chose Authlib over passport (rationale)

## Work Log
- 2026-05-06 14:00 claude: scaffolded callback (+1.5h)
- 2026-05-06 15:30 victor: fixed redirect bug (+1h)
```

LLM appends to Work Log + ticks AC. Sums → `actual`.

## 5. Status State Machine

```
backlog → ready → in-progress → review → done
                       ↓           ↓
                    blocked    changes-requested → in-progress
                       ↓
                  in-progress
cancelled (terminal, from any)
```

Indexer rejects illegal transitions. `blocked` requires non-empty `deps.blocked_by`.

## 6. Dep / Epic Linking

Use `id`, never path. `id` is immutable; filename can change.

Inline refs in body: `[[AUTH-002]]` → indexer resolves to current path. Broken refs flagged in lint.

Epic = ticket with `type: epic`. Children point via `epic: EPIC-auth`. Indexer derives reverse list (epic → children) at build time.

## 7. LLM Update Safety

- **Atomicity**: write to `<file>.tmp` then `rename(2)` (POSIX atomic). Never partial write.
- **Conflict avoidance**: check `updated` timestamp before write; if newer than last-read, re-read + merge. (Optimistic concurrency.)
- **Append-only zones**: Work Log + Decisions = append only. Other sections = full rewrite OK.
- **Frontmatter touch**: always bump `updated`. Indexer detects skew.
- **Lint hook** (pre-commit): JSON schema validate, dep symmetry, label registry, state machine. Block bad commits.
- **Single writer per ticket**: file lock (`flock`) for ~5s window. Cursor + Claude don't clobber.

## 8. JSON Schema (sketch)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["id", "title", "type", "status", "priority", "created", "updated"],
  "properties": {
    "id": {"type": "string", "pattern": "^[A-Z]{2,8}-[0-9]{3,5}$"},
    "title": {"type": "string", "minLength": 3, "maxLength": 120},
    "type": {"enum": ["feature", "bug", "chore", "spike", "epic"]},
    "status": {"enum": ["backlog", "ready", "in-progress", "blocked", "review", "changes-requested", "done", "cancelled"]},
    "priority": {"enum": ["P0", "P1", "P2", "P3"]},
    "epic": {"type": ["string", "null"], "pattern": "^EPIC-[a-z0-9-]+$"},
    "deps": {
      "type": "object",
      "properties": {
        "blocks": {"type": "array", "items": {"type": "string"}},
        "blocked_by": {"type": "array", "items": {"type": "string"}}
      }
    },
    "assignee": {"type": "string"},
    "created": {"type": "string", "format": "date"},
    "updated": {"type": "string", "format": "date-time"},
    "started": {"type": ["string", "null"], "format": "date"},
    "due": {"type": ["string", "null"], "format": "date"},
    "closed": {"type": ["string", "null"], "format": "date"},
    "estimate": {"type": ["string", "null"], "pattern": "^[0-9]+(\\.[0-9]+)?[hd]$"},
    "actual": {"type": ["string", "null"], "pattern": "^[0-9]+(\\.[0-9]+)?[hd]$"},
    "labels": {"type": "array", "items": {"type": "string"}},
    "links": {"type": "object", "additionalProperties": {"type": "string"}}
  },
  "allOf": [
    {"if": {"properties": {"status": {"const": "blocked"}}},
     "then": {"properties": {"deps": {"required": ["blocked_by"]}}}},
    {"if": {"properties": {"status": {"const": "done"}}},
     "then": {"required": ["closed"]}}
  ]
}
```

## Key Findings

- ID immutable + filename mutable = renames safe.
- Markdown structure parseable AND human/LLM editable.
- Indexer (SQLite FTS5) = source for dashboard, files = source of truth.
- Atomic rename + optimistic concurrency = multi-agent safe.
- JSON schema + state machine + dep symmetry = drift-proof.
