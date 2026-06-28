# Persistent Wiki — Schema & Workflows

## Overview

This repository is a **persistent wiki** — a structured, LLM-maintained knowledge base that sits between you and your raw sources. The LLM incrementally builds and updates the wiki as you add new sources, so knowledge compounds instead of being re-derived on every query.

### Three layers

| Layer | Path | Owner | Purpose |
|-------|------|-------|---------|
| Raw sources | `raw/` | You | Immutable source documents. Never modified by the LLM. |
| Wiki | `wiki/` | LLM | Structured markdown pages: summaries, entities, concepts, queries. |
| Schema | `CLAUDE.md` | Shared | This file. Conventions, workflows, directory layout. |

---

## Directory layout

```
raw/                    # Source documents (immutable)
  assets/               # Downloaded images / attachments
  *.md                  # Articles, papers, notes (markdown preferred)

wiki/                   # LLM-generated knowledge base
  index.md              # Catalog of all wiki pages (content-oriented)
  log.md                # Append-only chronological activity log
  overview.md           # High-level synthesis of the entire domain
  sources/              # One summary page per ingested source
  entities/             # Pages for people, organisations, products, places, etc.
  concepts/             # Pages for ideas, methods, frameworks, phenomena
  queries/              # Saved answers to significant questions / analyses

tools/                  # Optional helper scripts (search, lint, etc.)
```

---

## Page conventions

### Frontmatter (YAML, required on all wiki pages)

```yaml
---
title: "Page title"
type: source | entity | concept | query | overview
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [filename.md]          # raw sources this page draws on
related: [wiki/page.md]         # cross-links to other wiki pages
---
```

### Markdown style

- Use `[[wiki/path/to/page.md]]` for internal cross-links (Obsidian-compatible).
- Use `> [!NOTE]`, `> [!WARNING]`, `> [!CONTRADICTION]` callouts for notable annotations.
- End every page with a `## Sources` section listing the raw files it draws on.
- Contradictions between sources: use a `> [!CONTRADICTION]` callout and cite both sides.

---

## Workflows

### 1. Ingest a new source

Triggered by: "ingest `raw/filename.md`" or "process this source".

Steps:
1. Read the source file fully.
2. Briefly discuss key takeaways (3–5 bullet points) with the user.
3. Create `wiki/sources/<slug>.md` — a structured summary (see template below).
4. Update `wiki/index.md` — add the new source page under **Sources**.
5. For each key entity mentioned: update or create `wiki/entities/<name>.md`.
6. For each key concept mentioned: update or create `wiki/concepts/<name>.md`.
7. Update `wiki/overview.md` to reflect any significant new synthesis.
8. Append an entry to `wiki/log.md`.
9. Report a brief summary of all pages touched.

#### Source summary template (`wiki/sources/<slug>.md`)

```markdown
---
title: "<Article/Paper Title>"
type: source
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [raw/filename.md]
related: []
---

# <Title>

**Source:** `raw/filename.md`
**Date read:** YYYY-MM-DD

## Summary

2–4 paragraph synthesis of the source.

## Key claims

- Claim 1
- Claim 2

## Notable quotes

> "Quote here." — Author, p.X

## Connections

- Links to related wiki pages and how this source relates to them.

## Sources

- `raw/filename.md`
```

---

### 2. Answer a query

Triggered by: any question, "compare X and Y", "what does the wiki say about…".

Steps:
1. Read `wiki/index.md` to find relevant pages.
2. Read the relevant pages.
3. Synthesise an answer with inline citations like `[[wiki/sources/foo.md]]`.
4. Ask the user: "Should I save this as a query page?"
5. If yes: create `wiki/queries/<slug>.md` and update `wiki/index.md`.
6. Append an entry to `wiki/log.md`.

---

### 3. Lint the wiki

Triggered by: "lint the wiki", "health check".

Check for and report:
- Pages with no inbound links (orphans).
- Concepts or entities mentioned across ≥3 pages but lacking their own page.
- Contradictions between pages (conflicting claims about the same fact).
- Stale claims superseded by a newer source.
- Missing cross-references (page A mentions page B's topic without linking).
- `index.md` entries missing or out of date.

Produce a prioritised list of issues and proposed fixes. Ask the user before making bulk changes.

---

### 4. Update the schema

Triggered by: "update the schema", changes to workflow conventions.

Edit this file (`CLAUDE.md`) to reflect the change. Note what changed and why in `wiki/log.md`.

---

## index.md conventions

`wiki/index.md` is a catalog, not a table of contents. Structure:

```markdown
# Wiki Index

## Overview
- [[wiki/overview.md]] — High-level domain synthesis

## Sources
| Page | Summary | Date | Raw file |
|------|---------|------|----------|
| [[wiki/sources/foo.md]] | One-line description | YYYY-MM-DD | raw/foo.md |

## Entities
| Page | Type | Summary |
|------|------|---------|

## Concepts
| Page | Summary |
|------|---------|

## Queries
| Page | Question | Date |
|------|----------|------|
```

---

## log.md conventions

Append-only. Each entry starts with `## [YYYY-MM-DD] <type> | <title>` so it can be grepped.

Types: `ingest`, `query`, `lint`, `schema-update`, `manual`.

Example:
```markdown
## [2026-06-28] ingest | My Article Title

- Created `wiki/sources/my-article.md`
- Updated entities: [[wiki/entities/person-name.md]]
- Updated concepts: [[wiki/concepts/some-concept.md]]
- Pages touched: 4
```

---

## Tips

- Ingest sources one at a time for best results; review each summary before moving on.
- Save significant query answers back to `wiki/queries/` — explorations should compound.
- Run a lint pass every ~10 sources to keep the wiki healthy.
- If a source contains images in `raw/assets/`, read the text first, then view referenced images separately for additional context.
- Use Obsidian's graph view to visualise the wiki's link structure.
- Use Marp frontmatter (`marp: true`) on query pages intended as slide decks.
