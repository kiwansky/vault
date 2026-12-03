---
title: LLM Wiki (Karpathy gist)
type: source
created: 2026-12-03
updated: 2026-12-03
tags: [llm-wiki, pkm, knowledge-management, agents]
sources: [raw/clippings/2026-04-04-karpathy-llm-wiki.md]
confidence: high
---

An "idea file" published by [[Andrej Karpathy]] on 2026-04-04 as a GitHub gist, describing
[[LLM Wiki]] — a pattern for personal knowledge bases that an LLM builds and maintains.

## What it is

Deliberately abstract: it communicates a pattern, not an implementation. Karpathy's own framing
is that you paste it into your coding agent and the agent instantiates a version fitting your
domain. It is the design basis for this vault (`AGENTS.md` is our instantiation of its
"schema" layer).

## Core claims

- **RAG accumulates nothing.** Upload-and-retrieve systems (NotebookLM, chat file uploads)
  re-derive knowledge from raw chunks on every query. A question needing synthesis across five
  documents forces the LLM to re-find and re-piece the fragments each time.
- **A wiki is a compounding artifact.** Knowledge is *compiled once and kept current*. Cross-
  references already exist, contradictions are already flagged, the synthesis already reflects
  everything read. It gets richer with every source added and every question asked.
- **Division of labour.** The human curates sources, explores, and asks good questions. The LLM
  does the bookkeeping — summarizing, cross-referencing, filing, consistency maintenance.
- **Why humans abandon wikis:** the hard part isn't reading or thinking, it's maintenance, and
  the maintenance burden grows faster than the value. "LLMs don't get bored, don't forget to
  update a cross-reference, and can touch 15 files in one pass." Maintenance cost → ~0.
- **Three layers:** immutable raw sources → LLM-owned wiki → the schema document.
- **Three operations:** ingest, query, lint.
- **Two navigation files:** `index.md` (content-oriented catalog) and `log.md` (chronological,
  append-only). Claimed to work well without embedding RAG at ~100 sources / hundreds of pages.
- **Queries should be filed back** as new pages — explorations compound rather than vanishing
  into chat history.

## Notable details

- Workflow: LLM agent on one side, Obsidian on the other, browsing results live.
  "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."
- Karpathy prefers ingesting **one source at a time, staying involved**, over batch ingestion.
- A single meaty source commonly touches 10–15 wiki pages.
- Tooling mentioned, all optional: Obsidian Web Clipper, graph view, Dataview (frontmatter
  queries), Marp (markdown slides), and `qmd` for local hybrid BM25/vector search once the index
  file stops scaling.
- Explicit lineage to **Vannevar Bush's Memex (1945)** — private, curated, associative trails,
  where the connections matter as much as the documents. Bush couldn't solve who does the
  maintenance; the LLM does.
- Applicability claimed for: personal/self-tracking, long research efforts, reading a book
  (fan-wiki style, cf. Tolkien Gateway), team/business wikis fed by Slack and transcripts,
  competitive analysis, due diligence, trip planning, course notes.

## Assessment

Reliable as a statement of intent — it is the primary source, by the pattern's originator.
Note what it is *not*: no benchmarks, no evaluation, no failure-mode analysis. The scaling claim
(index-file navigation sufficing to ~100 sources) is an untested assertion from one person's
practice, so treat it as a hypothesis this vault will empirically test. Third-party commentary
flags weak spots the gist doesn't: live collaboration, highly structured/tabular data, and
anything needing a system of record are poor fits for LLM-edited prose.

## Open questions

- At what vault size does `index.md` navigation actually degrade for us?
- Does one-at-a-time supervised ingest stay practical, or does a batch mode become necessary?
- How much does the schema need to evolve before it stabilizes?

## See also

[[LLM Wiki]] · [[Andrej Karpathy]] · [[Memex]]
