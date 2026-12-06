---
title: Vault dashboard
type: project
created: 2026-12-06
updated: 2026-12-06
tags: [vault, dashboard, tooling, hermes]
confidence: high
---

A read-only web view of this vault at `https://hermes.iwansky.dev/vault/`, served from the
[[Hermes VM]]. It began on 2026-12-04 as a single training page at `/gym` and was widened on
2026-12-06, at Keven's request, into a general dashboard with one section per part of the vault
worth looking at. More sections are expected.

## Sections

| Address | Section | Reads |
|---|---|---|
| `/vault/` | Overview: one card per section, today's journal entry, page counts, inbox, recent activity | everything below, `inbox.md`, `log.md` |
| `/vault/health` | The training dashboard described on [[Training plan]], unchanged in content | `data/training/`, `data/nutrition/` |
| `/vault/journal` | Daily notes by month, newest first; `/vault/journal/YYYY-MM-DD` for one day | `journal/`, plus `data/` for the per-day chips |

`/gym` still works and redirects to `/vault/health`.

## How it behaves

Every page is built from the vault at the moment it is requested. Nothing is cached to disk and
nothing is generated ahead of time, so a logged set or a new journal line is visible on the next
load. The dashboard never writes: the logging tools stay the only writers of `data/`, and the
journal is still written through conversation.

The journal view exists to put Keven's own entries in front. A day file is shared with the
scheduled jobs, which write a morning brief and an evening scaffold into it; those are shown
folded, and his sections are shown open. Each day also carries small chips for what was logged in
`data/` that day (workout, cardio, protein, bodyweight), which come from the data files and not
from the journal text. Search, the person filter and the two toggles need JavaScript; everything
else, including the folding and the calendar links, works without it.

## Decisions (2026-12-06)

- **JavaScript is allowed**, reversing the no-JS rule the training page was built under. Keven's
  reasoning: the application is getting more complex. It is used as enhancement only, with no
  dependencies and no build step, and the Content-Security-Policy admits scripts from the
  service itself and nowhere else.
- **Authentication is HTTP Basic** with a single user. Keven chose it over passkeys and over a
  login form. It is enforced inside the application rather than as proxy middleware, so a
  routing mistake cannot expose the vault, and the service serves nothing at all until a
  password has been set. The password is set in a shell on the host and lives outside the vault.
- **Data is always read from the vault.** No second store, no export step.
- **Vault formats are not changed for the dashboard without discussing it first.** Where the
  dashboard would benefit from a firmer format, that is raised with Keven; formats stay
  human-readable.
- **The journal day file got a fixed format**, the first change made under that rule. Keven
  agreed to all three parts the same day; see the next section.

Operational detail (unit, port, Traefik route, setting the password, reload behaviour) is in
`/workspace/native-deployment.md`. Code: `/workspace/tools/vault_server.py` and
`/workspace/tools/vaultdash/`.

## What the journal view relies on

The journal format was never designed to be parsed, and the first version of the journal view
had to infer three things from habit. On 2026-12-06 Keven agreed to make all three explicit. The
rules are written down in `AGENTS.md` under *Day file format*; the files stay plain Markdown.

- **Who wrote a section.** Three level-2 headings are reserved for the assistant — `Morning
  brief`, `Evening` and `Assistant notes` — and every other section is Keven's entry. Nothing
  sits above the first heading. The one existing violation was fixed: the opening line of
  `journal/2026-12-03.md`, written by the assistant, moved under `Assistant notes`, so that day
  is no longer counted as having an entry.
- **What the evening scaffold contains.** It has the fixed sub-headings `On record`, `Prompts`
  and `Still open`, and each prompt is a task-list checkbox that is ticked when a later entry
  answers it. The dashboard shows "2 of 3 prompts open" on the folded scaffold. The 21:00 job's
  prompt was changed to write this shape.
- **Whether an entry was written up later.** Marked by a first line reading "Recounted on" and
  the date it was written, in italics and parentheses.

Days written before the agreement were left as they are. The evening scaffolds of 2026-12-04 and
2026-12-05 have no checkbox prompts, so the dashboard shows no prompt count for them rather than
a guessed one, and the recounted note on 2026-12-05 uses a longer wording that is still
recognised.

As of 2026-12-06 the new scaffold shape has been checked against a synthetic day only. The first
scaffold written by the job itself is the one from the evening of 2026-12-06.

## Open questions

- Should the two older evening scaffolds (2026-12-04, 2026-12-05) be converted to the new shape?
  It would mean deciding after the fact which of their lines were prompts and which were
  answered.
- Which section comes next?

## See also

- [[Training plan]] — the content of the Health section
- [[Fitness and health]]
- [[Hermes VM]] — the host
- [[LLM Wiki]] — the pattern the vault follows
