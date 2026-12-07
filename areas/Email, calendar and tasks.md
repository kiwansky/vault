---
title: Email, calendar and tasks
type: area
created: 2026-12-07
updated: 2026-12-07
tags: [email, calendar, tasks, yuvomi, tooling]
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

## Calendar: moving to Yuvomi as the only inbound path — decided 2026-12-07

**The decision:** appointments reach this system **only through [[Yuvomi]]** from now on. Keven's
call, 2026-12-07, alongside making Yuvomi the single source for household records (`AGENTS.md`).

**Not yet built.** As of 2026-12-07 `agenda.py` still reads a **published `.ics` feed** from
Proton Calendar (Europe/Berlin) — it resolves timed, all-day and recurring events including
`FREQ=YEARLY`, and falls back to a local cache when the network is down. The feed URL is a
read-secret held outside the vault and never committed. That is the path being replaced, and
until the cutover it is still the path in use.

**What the cutover needs, and why it is not a one-line change:**

- **Where appointments originate is still open** (see Open questions). If Proton stays Keven's
  front end and Yuvomi subscribes to its ICS feed, the chain becomes Proton → Yuvomi → Hermes:
  **two hops, and the middle one can go stale silently.** That is the same failure mode the
  Yuvomi backup age-check exists to prevent — a subscription that stops refreshing yields a
  plausible, wrong calendar rather than an error. If instead appointments are created *in* Yuvomi,
  there is one hop and no staleness question at all.
- **Whether subscribed ICS events are even exposed through the API is unverified.** Yuvomi may
  treat them as a separate read-only layer rather than returning them from an events query. This
  is the first thing to test once a token exists, because the whole design depends on it.
- **A staleness assertion replaces the current cache fallback.** `agenda.py`'s "fall back to the
  last good copy" is correct against a direct feed and *wrong* against a mirror: it would mask
  exactly the failure above. Reading Yuvomi needs a freshness check instead, and must say the
  source is stale rather than answer from it.

Two consequences that already hold and survive the cutover:

- **Absence of an event is not evidence.** Report what the source shows, never that he "has
  nothing on" — the difference matters most for exactly the empty-looking days. The Proton feed
  was thin because the Gmail migration is unfinished (20 events as of 2026-12-07, nothing between
  2026-12-06 and Paartherapie on 2027-01-11); a thin Yuvomi calendar would likewise not mean a
  free month.
- **Sanity-check the parse, but quietly.** Worth doing, not worth narrating unless something
  disagrees.

Birthdays are **no longer a calendar problem**: they live in Yuvomi as records and are read
directly, so they need neither a vault page nor a recurring yearly event to be visible.

## Tasks: Yuvomi, integration in progress

[[Yuvomi]] is the task system as of 2026-12-07 and Keven has already created and completed items
there. **The integration is not built yet** — no token exists and nothing in Hermes talks to it —
so there is still no machine-readable task list in a session, and scheduled jobs should not report
the absence as a finding.

The `inbox.md` + `wiki/projects/` convention described below was the stopgap for having no task
app. Once the integration reads Yuvomi, **a task belongs in Yuvomi and not in an inbox line**;
`inbox.md` goes back to being what the schema says it is — unprocessed capture, triaged into the
vault — rather than a commitment tracker.

In the meantime commitments are tracked the way the schema already prescribes: a dated item as a
timestamped `inbox.md` line, and anything with scope promoted to a `wiki/projects/` page with the
inbox line deleted in the same pass — one owner per pending item, never both.

## Open questions

- **Where do appointments originate?** Either Proton stays the front end and Yuvomi subscribes to
  its feed read-only (two hops, staleness risk, Fabiola keeps her current workflow), or they are
  created in Yuvomi and Proton becomes a mirror or is dropped (one hop, no staleness, but the
  household has to move). This is the decision the calendar cutover waits on, and it is the only
  expensive-to-reverse part.
- **Read-only or read-write?** The sync is unidirectional by decision, but acting on request
  ("add milk to the list") is a separate capability needing write scopes on specific modules.
- **Where do auto-imported completed tasks go in a day file?** The three assistant headings are a
  contract and the rest of the file is Keven's voice; a machine-written task list fits neither
  without a deliberate choice.
- What is still left on the Google side, and is there a date by which the migration should be
  finished?

## See also

[[About Keven]] · [[Yuvomi]] · [[Vault dashboard]] · [[Hermes VM]]
