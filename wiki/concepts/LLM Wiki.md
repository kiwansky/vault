---
title: LLM Wiki
type: concept
created: 2026-12-03
updated: 2026-12-03
tags: [llm-wiki, pkm, knowledge-management, agents, rag]
sources: [raw/clippings/2026-04-04-karpathy-llm-wiki.md]
confidence: high
---

A pattern for personal knowledge bases in which an **LLM incrementally builds and maintains a
persistent, interlinked markdown wiki** that sits between the human and their raw sources —
instead of retrieving from raw documents at query time. Originated by [[Andrej Karpathy]],
April 2026 ([[LLM Wiki (Karpathy gist)]]). **This vault is an instance of it.**

## The central distinction

| | RAG / upload-and-retrieve | LLM Wiki |
|---|---|---|
| When knowledge is compiled | at query time, every time | once at ingest, then kept current |
| Accumulation | none — rediscovered per question | compounding artifact |
| Cross-references | derived ad hoc | already present in the wiki |
| Contradictions | surface repeatedly, unresolved | flagged once, recorded, tracked |
| Cost of a synthesis question | re-find and re-piece fragments | read already-synthesized pages |

## Architecture

1. **Raw sources** — immutable. The source of truth; the LLM reads but never modifies.
2. **The wiki** — markdown pages wholly owned by the LLM: entity pages, concept pages, source
   summaries, comparisons, overviews.
3. **The schema** — the config document (here: `AGENTS.md`) defining structure, conventions and
   workflows. This is what makes the LLM a disciplined maintainer rather than a generic chatbot.
   Co-evolved by human and LLM over time.

## Operations

- **Ingest** — read source → discuss takeaways → write summary page → **propagate** to every
  entity/concept page touched → update index → append to log.
- **Query** — read the index, drill into pages, answer with citations, and **file good answers
  back into the wiki** so explorations compound.
- **Lint** — periodic health check: contradictions, stale claims, orphan pages, missing pages,
  absent cross-references, data gaps worth a web search.

## Why it works

The tedious part of a knowledge base is bookkeeping, not reading or thinking. Humans abandon
wikis because maintenance grows faster than value. An LLM doesn't get bored, doesn't forget a
cross-reference, and can touch a dozen files in one pass — so maintenance cost approaches zero
and the wiki stays alive.

## Known limits

Poor fit for live multi-user collaboration, highly structured data (invoices, transactions,
tables — use a database), anything regulatory needing a true system of record, and very
low-latency retrieval. Also: the wiki is only as good as the schema and the curation feeding it.

## Lineage

Descends in spirit from [[Memex]] (Vannevar Bush, 1945): a private, actively curated knowledge
store with associative trails, where links matter as much as documents. Bush's unsolved problem
was who maintains the trails.

## Open questions

- Scaling: when does index-file navigation need to give way to real search (e.g. `qmd`)?
- Supervised one-at-a-time ingest vs. batch ingest — which wins in practice?

## See also

[[LLM Wiki (Karpathy gist)]] · [[Andrej Karpathy]] · [[Memex]]
