# Personal Wiki Agent Guide

## Mission

This vault is a compiled wiki. The human curates inputs, asks questions, and reviews outputs. The LLM helps maintain the wiki.

The vault has three layers:

1. `10_sources/` is the evidence layer and should be append-only.
2. `20_wiki/` is the knowledge layer and holds synthesized pages.
3. `01_system/` is the operating layer with indexes, templates, and logs.

## Directory Contract

- `00_home/`
  Human-friendly entry points and dashboards.
- `01_system/`
  Rules, index, log, templates, and helper materials.
- `10_sources/`
  Raw notes, documents, meetings, captures, and assets.
- `20_wiki/`
  Maintained wiki pages.
- `30_outputs/`
  Exportable deliverables.
- `90_archive/`
  Dormant but searchable material.

## Non-Negotiable Rules

1. Never rewrite or summarize in place inside `10_sources/`.
2. Prefer updating an existing wiki page over creating near-duplicates.
3. Durable conclusions should point back to one or more sources.
4. If evidence conflicts, preserve the conflict explicitly.
5. Separate raw observations from interpretation.
6. Maintain links aggressively.
7. Record meaningful ingest, query, or lint activity in `01_system/log.md`.
8. Keep `01_system/index.md` useful for a new session or a new agent.

## Canonical Page Types

- `area`
- `project`
- `entity`
- `concept`
- `source`
- `synthesis`
- `decision`
- `review`

## Ingest Workflow

1. Read a raw note or document from `10_sources/`.
2. Create or update a matching page in `20_wiki/sources/`.
3. Extract claims, people, projects, concepts, and follow-ups.
4. Update the relevant `area`, `project`, `entity`, and `concept` pages.
5. Add a concise entry to `01_system/log.md`.
6. Update `01_system/index.md` if a new durable page was added.

## Query Workflow

1. Read `01_system/index.md` first.
2. Prefer reading `20_wiki/` before dropping down to `10_sources/`.
3. Use `10_sources/` for verification or unresolved ambiguity.
4. Save reusable answers into `20_wiki/syntheses/` when valuable.

## Lint Workflow

1. Find orphan pages.
2. Find duplicate concepts or entities.
3. Find stale claims.
4. Find missing high-frequency entities and concepts.
5. Suggest concrete next ingests and cleanups.
