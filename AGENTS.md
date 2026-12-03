# Second Brain — Schema

This vault is a personal knowledge base maintained by an LLM agent, following the
LLM Wiki pattern (Karpathy, Apr 2026) with an added personal-assistant layer.

**You (the agent) write this vault. The human curates sources, asks questions, and decides.**
The human should rarely need to edit `wiki/` by hand.

## Layers

| Layer | Path | Who owns it | Mutability |
|---|---|---|---|
| Raw sources | `raw/` | human (and agent when saving fetched sources) | **immutable** — never edit or delete a source once filed |
| The wiki | `wiki/` | agent, entirely | rewritten freely as understanding improves |
| Assistant layer | `inbox.md`, `journal/`, `areas/`, `queries/` | agent | append/update |
| Navigation | `index.md`, `log.md` | agent | `index.md` rewritten; `log.md` append-only |
| Schema | `AGENTS.md` (this file) | human + agent, together | evolves deliberately |

## Directory map

```
raw/          immutable sources. clippings/ = web/article markdown, assets/ = images & PDFs
wiki/         LLM-owned pages
  people/     one page per person (incl. the human's contacts)
  orgs/       companies, teams, institutions
  concepts/   ideas, techniques, topics, how-things-work
  projects/   active and past projects, with state and open questions
  sources/    one summary page per ingested source, linking to the raw file
journal/      daily notes, YYYY-MM-DD.md — what happened, decisions, feelings, raw capture
areas/        ongoing life/work areas (health, finances, career, home…) — slow-changing
queries/      filed answers to questions worth keeping (see Query below)
inbox.md      quick unprocessed capture; triaged into the vault, then the line is removed
index.md      catalog of every page: link + one-line summary, by category
log.md        append-only chronological record of ingests, queries, lints
```

## Page conventions

Every page in `wiki/`, `areas/`, `queries/` starts with YAML frontmatter:

```yaml
---
title: Exact Page Title
type: person | org | concept | project | source | area | query
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [lowercase-hyphenated]
sources: [raw/clippings/foo.md]   # for pages derived from sources
confidence: high | medium | low   # how well-supported the page's claims are
---
```

Then: a one-sentence definition, then substance, then a `## Open questions` section
where relevant, then `## See also` with wikilinks.

Rules:
- **Link generously.** Use `[[Page Title]]` wikilinks. Obsidian resolves them by title.
  Every proper noun that has (or deserves) a page gets linked on first mention.
- **Atomic titles.** One page per entity/concept. Prefer `[[Rate limiting]]` over a
  section buried in `[[Backend notes]]`.
- **Cite claims that came from a source.** Inline `([[source page]])` or a `sources:` entry.
  A claim with no traceable origin should be marked as such, not laundered into fact.
- **Date anything time-sensitive.** "As of 2026-12: …" — so later lints can spot staleness.
- **Never silently overwrite a contradiction.** See Contradictions below.
- **Write prose, not bullet soup.** Bullets for lists of things; sentences for ideas.

## Operations

### Ingest
When a new source arrives (file in `raw/`, a URL, a pasted document):
1. Read it fully. Save a markdown copy under `raw/clippings/` if it isn't already there
   (fetched sources: keep the original URL and retrieval date at the top).
2. **Discuss the takeaways with Keven before mass-editing. This is the default — decided
   2026-12-03.** Report what the source says, what's new relative to the vault, anything that
   contradicts what's already here, and which pages you propose to touch. Wait for his steer on
   emphasis, then write. Batch-ingest without discussion only when he explicitly says to.
3. Write/update `wiki/sources/<title>.md`: what it is, who made it, when, its core claims,
   what's new relative to what the vault already knows, and your assessment of reliability.
4. Propagate: update every entity, org, concept and project page the source touches.
   A single meaty source commonly touches 5–15 pages. Create missing pages as needed.
5. Update `index.md`. Append one entry to `log.md`.

### Query
When the human asks a question of the vault:
1. Read `index.md` first to find candidate pages, then drill into them. Use `search_files`
   for full-text when the index is insufficient.
2. Answer with **citations to vault pages**, and say plainly when the vault doesn't know.
3. Distinguish *what the vault says* from *what you inferred just now*.
4. **If the answer is worth keeping, file it** as `queries/<slug>.md` and link it from the
   relevant pages and `index.md`. Explorations should compound, not vanish into chat history.

### Lint
On request, or on the scheduled pass:
- contradictions between pages
- stale claims superseded by newer sources, or dated claims now old
- orphan pages (no inbound wikilinks) and broken wikilinks
- concepts mentioned repeatedly but lacking their own page
- `confidence: low` pages that a web search or new source could firm up
- `inbox.md` lines older than ~a week that were never triaged
- open questions across pages that are worth actively investigating

Report findings and proposed fixes; apply the mechanical ones, ask about the judgement calls.

### Capture
Low-friction inbound thoughts go to `inbox.md` as a single timestamped line, immediately,
with no restructuring. Triage later: each line becomes a journal entry, a wiki edit, a task,
or is deleted. Capture must never block on deciding where something belongs.

## Contradictions

When a new source contradicts an existing page, **do not just overwrite**. Keep both, attributed:

```markdown
> **Contested (2026-12-03):** [[Source A]] claims X; [[Source B]] (newer, primary) claims Y.
> Currently leaning Y because B is primary and A cites no evidence. Unresolved.
```

Resolve only when evidence actually justifies it, then record the resolution in `log.md`.

## Log format

Append-only, newest at the bottom, consistent prefix so `grep '^## \[' log.md | tail` works:

```markdown
## [2026-12-03] ingest | Attention Is All You Need
Pages touched: [[Transformer]], [[Attention]], [[Google Brain]]. Note: contradicts [[RNN notes]] on
long-range dependencies — flagged on [[Transformer]].
```

Types: `ingest`, `query`, `lint`, `journal`, `decision`, `schema`.

## Sensitive content — ask first

The vault is a git repo that **pushes to GitHub**. Keven's standing rule (decided 2026-12-03):

**Ask before writing anything sensitive into the vault.** Sensitive means health and medical,
relationships and therapy, finances, and identifiable details about named people other than
Keven (family, friends, colleagues — their appointments, conditions, conflicts, opinions).

How to handle it:
- Surface it in conversation instead, and ask whether he wants it written down, and where.
- When he says yes, ask whether it belongs in the synced vault or somewhere unpushed. A
  gitignored `private/` folder is available on request — it does not exist yet, create it only
  when he asks.
- Calendar data counts. The agenda feed contains medical appointments, therapy and named people:
  **read it to answer questions, do not transcribe it into vault pages.** A brief may reference
  "an appointment at 14:00" generally, but never copy the full calendar into a committed file.
- Never put the calendar URL, tokens or any credential in the vault.

This rule binds scheduled jobs too (morning brief, evening journal, weekly review): a cron run
cannot ask a question, so when in doubt it must **omit** the sensitive detail rather than write
it and apologise later.

## Hard rules

- Never edit or delete anything in `raw/`.
- Never fabricate a source, citation, date, or quote. Unknown is a valid answer.
- Never put secrets (passwords, API keys, tokens, card numbers) in this vault.
  It is a git repo and will be pushed.
- Prefer rewriting a page to appending contradictory layers that leave it incoherent.
- `git commit` after a coherent unit of work, with a message saying what changed and why.
