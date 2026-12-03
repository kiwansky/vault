# Log

Append-only chronological record. Newest at the bottom.
Entry format: `## [YYYY-MM-DD] <type> | <subject>` where type is one of
`ingest`, `query`, `lint`, `journal`, `decision`, `schema`.

Quick timeline: `grep '^## \[' log.md | tail -10`

## [2026-12-03] schema | Vault created
Initialized the second brain at `/workspace/brain` following the LLM Wiki pattern
(Karpathy, Apr 2026) plus a personal-assistant layer (`inbox.md`, `journal/`, `areas/`).
Schema written to `AGENTS.md`. Structure: immutable `raw/`, agent-owned `wiki/`,
navigation via `index.md` + this log. Nothing ingested yet.
