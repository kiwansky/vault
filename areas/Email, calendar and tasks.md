---
title: Email, calendar and tasks
type: area
created: 2026-12-07
updated: 2026-12-07
tags: [email, calendar, tasks, proton, tooling]
confidence: high
---

Where Keven's messages, appointments and commitments actually live — and therefore how much the
assistant can see of them.

This page exists mainly to record a **data-quality caveat**: the calendar the assistant reads is
incomplete by known cause, so an empty day in the feed is not evidence of a free day.

## Mail: Proton Mail, migrated from Gmail

Keven moved from Gmail to **Proton Mail** some time before December 2026 and **has not finished
migrating everything** (his account, 2026-12-07). What is still on the Google side is unenumerated.

The assistant cannot read his mail at all: Proton offers no public API, no IMAP without the
bridge, and the bridge is desktop-only. Mail is therefore a surface Keven reads and relays, not
one any session can consult.

## Calendar: a published Proton Calendar feed, deliberately read-only

`agenda.py` reads a **published `.ics` feed** from Proton Calendar (Europe/Berlin). It resolves
timed, all-day and recurring events, including `FREQ=YEARLY`, and falls back to a local cache when
the network is down. The feed URL is a read-secret held outside the vault and is never committed.

**The feed is thin because the migration is unfinished, not because Keven's months are empty.**
As of 2026-12-07 it carries 20 events, the last December entry being 2026-12-06, with nothing
again until Paartherapie on 2027-01-11. Between 2026-12-04 and 2026-12-06 the morning brief
treated that sparseness as an open question and re-verified the parse every day; the question is
answered by this page and should not be raised again.

Two consequences that any session or scheduled job should apply:

- **Absence of an event is not evidence.** Report what the feed shows, never that he "has nothing
  on" — the difference matters most for exactly the empty-looking days.
- **Sanity-check the parse, but quietly.** Comparing resolved events against the raw
  `BEGIN:VEVENT` count distinguishes a sparse-but-correct feed from a parser that dropped
  everything, which is worth doing and not worth narrating unless the two disagree.

Birthdays recorded in Proton Contacts do **not** reach the feed (checked 2026-12-06), so a date
held on a person page produces no reminder; that needs a recurring yearly calendar event.

## Tasks: no integration yet

There is **no to-do application wired into the assistant**, and no kanban board or task file in
the vault. Keven intends to add one ("this will come soon", 2026-12-07); until then there is no
machine-readable list of his tasks, and scheduled jobs should not report the absence as a finding.

In the meantime commitments are tracked the way the schema already prescribes: a dated item as a
timestamped `inbox.md` line, and anything with scope promoted to a `wiki/projects/` page with the
inbox line deleted in the same pass — one owner per pending item, never both.

## Open questions

- **The to-do app is settled: [[Yuvomi]], deployed 2026-12-07** at `yuvomi.iwansky.dev`
  (assessment: [[Yuvomi for shared calendar, tasks and meals]]). What is *not* settled is the
  integration — it ships an MCP endpoint with per-task `all`/`assignees`/`private` visibility
  enforced on that path, but no token exists and nothing in Hermes talks to it yet. Until then
  the morning brief still has no machine-readable task list, and the paragraph above still
  describes how commitments are tracked.
- Which modules should the assistant be allowed to *write* to, if it integrates?
- What is still left on the Google side, and is there a date by which the migration should be
  finished?
- Should the older Gmail-era calendar entries be imported into Proton Calendar at all, or is the
  thin history acceptable?

## See also

[[About Keven]] · [[Yuvomi]] · [[Vault dashboard]] · [[Hermes VM]]
