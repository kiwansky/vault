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

Operational detail (unit, port, Traefik route, setting the password, reload behaviour) is in
`/workspace/native-deployment.md`. Code: `/workspace/tools/vault_server.py` and
`/workspace/tools/vaultdash/`.

## What the journal view has to guess

The journal format was never designed to be parsed, so three things rest on convention rather
than on anything stored in the files. They work on the files as they stand on 2026-12-06.

- **Who wrote a section.** A section headed `Morning brief` or `Evening` counts as the
  assistant's; every other section, and any text above the first heading, counts as Keven's
  entry. The opening line of `journal/2026-12-03.md` was written by the assistant and sits above
  the first heading, so that day is counted as having an entry when it arguably has none.
- **What the evening scaffold contains.** Its inner structure differs between runs (sub-headings
  on 2026-12-04, bold lead-ins on 2026-12-05), so the dashboard shows it as one folded block and
  does not try to extract the prompts or count open ones.
- **Whether an entry was written up later.** Recognised from an italic note under the heading
  containing "Recounted … on" followed by a date.

## Open questions

- Should section authorship be made explicit — for example by reserving a fixed set of heading
  names for the assistant in the schema, and moving the 2026-12-03 opening line under one?
- Should the evening scaffold get fixed sub-headings, with its prompts written as task-list
  checkboxes that are ticked when a later entry answers them? That would let the dashboard show
  open prompts, and would store which prompts a recounting closed.
- Should the "recounted" note get one canonical wording?
- Which section comes next?

## See also

- [[Training plan]] — the content of the Health section
- [[Fitness and health]]
- [[Hermes VM]] — the host
- [[LLM Wiki]] — the pattern the vault follows
