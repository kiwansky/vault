---
title: Email, calendar and tasks
type: area
created: 2026-12-07
updated: 2026-12-29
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

## Calendar: moving to Yuvomi as the only inbound path — decided 2026-12-07, broken 2026-12-29

> **SUPERSEDED — the chain below no longer exists, but reading the calendar does.** Yuvomi was
> retired on 2026-12-29 (the household modules went unused), so **Proton → Yuvomi → Hermes is cut at
> the middle link.** What that removed is the *mirror* and the household-facing view, not access:
> `agenda.py` never stopped reading Proton's published `.ics` feed directly and still does —
> verified 2026-12-29 against the live feed, 35 events, all 35 rendered. The 18 entries Yuvomi held
> were a subset of that same feed plus its own auto-generated birthdays, and were discarded on
> Keven's decision. Everything below is kept as the reasoning that was true from 2026-12-07,
> including the staleness analysis, because it will be the starting point if a mirror is rebuilt.
> Do not act on it as current design.
>
> **What is actually gone:** the staleness problem (there is no mirror to lag any more), and task
> and appointment *reminders* to his phone, which went through Yuvomi's `lab-family` channel — see
> [[Hermes VM]]. **What reading cannot do is write**: an ICS feed is read-only, so appointments can
> be shown but never created from here. The record classes Yuvomi owned are covered by the
> `## Contact` convention for people (`AGENTS.md`); appointments themselves remain unowned.

**The decision:** appointments reach this system **only through [[Yuvomi]]** from now on. Keven's
call, 2026-12-07, alongside making Yuvomi the single source for household records (`AGENTS.md`).

**Where they originate, decided the same day: Proton stays Keven's front end**, and Yuvomi
subscribes to its published feed read-only. [[Fabiola Papke]]'s workflow and the phone calendars
are untouched; the household moves nothing. The chain is therefore
**Proton → Yuvomi → Hermes**, and the two consequences below are the price of that choice.

**Not yet built.** As of 2026-12-07 `agenda.py` still reads the **published `.ics` feed** from
Proton Calendar (Europe/Berlin) directly — it resolves timed, all-day and recurring events
including `FREQ=YEARLY`, and falls back to a local cache when the network is down. The feed URL is
a read-secret held outside the vault and never committed. That is the path being replaced.

### The gate: does the API expose subscribed events at all? — **passed 2026-12-07**

**Verified with a live token:** `GET /api/v1/calendar/upcoming` returns the Proton subscription's
events, each tagged `external_source: "ics"` with the `subscription_id` that produced it. So the
Proton-as-front-end decision delivers the calendar, and the design can proceed.

### The staleness window, and how it is actually checked

A mirror refreshes on Yuvomi's own schedule, so **an appointment added in Proton this morning may
not be visible yet** when the calendar is read. For a same-day calendar that is a real
regression, accepted knowingly.

Since 2026-12-08 the calendar is only ever read **on request** (the brief stopped being a 06:00
job), which softens this considerably: a read happens when he asks, not hours earlier, so the
mirror has usually had its chance to catch up. The residual risk is an appointment created in the
minutes before he asks.

**The check is simpler than first proposed.** `GET /api/v1/calendar/subscriptions` reports
**`last_sync`** per subscription (verified 2026-12-07). Freshness is therefore read from Yuvomi
itself — no second read of the Proton feed, no comparison logic, one source as the rule requires.
The earlier idea of keeping the Proton feed as an independent freshness check is **superseded**;
it would have meant two sources to honour one rule.

What still has to change in the tooling: **`agenda.py`'s cache fallback must go.** "Fall back to
the last good copy" is correct against a direct feed and actively harmful against a mirror — it
would mask exactly the failure this hop introduces. The replacement is an assertion on
`last_sync`: if the subscription has not refreshed within a sensible window, say so rather than
answering from stale data. Same failure class, and the same fix, as the Yuvomi backup age-check.

Two consequences that already hold and survive the cutover:

- **Absence of an event is not evidence.** Report what the source shows, never that he "has
  nothing on" — the difference matters most for exactly the empty-looking days. The Proton feed
  was thin because the Gmail migration is unfinished (20 events as of 2026-12-07, nothing between
  2026-12-06 and Paartherapie on 2027-01-11); a thin Yuvomi calendar would likewise not mean a
  free month.
- **Sanity-check the parse, but quietly.** Worth doing, not worth narrating unless something
  disagrees.

Birthdays live **on the people's own pages** since 2026-12-29 ([[Fabiola Papke]], [[About Keven]]),
and are not a calendar problem either way — they need no recurring yearly event to be visible. They
were Yuvomi records from 2026-12-07 until it was retired, though never only there: `index.md` has
carried both full dates since 2026-12-06.

## Tasks: Yuvomi, integrated — until 2026-12-29

> **Retired with the store.** There is no task system any more; the four genuinely open items went
> to `inbox.md` as prose. The API token in `$HERMES_HOME/.env` is dead — the host stopped resolving
> on 2026-12-29. What follows describes the integration as it ran.

[[Yuvomi]] is the task system as of 2026-12-07 and Keven has already created and completed items
there. **The integration is live as of 2026-12-07/08** (superseding this page's earlier "not built
yet — no token exists"): an API token is in `$HERMES_HOME/.env` and the `mcp__yuvomi__*` tools read
tasks, events and birthdays directly. A session therefore *does* have a machine-readable task
list, and an absent task is not a vault gap.

Read it through the `daily-brief-and-recap` skill, whose `references/yuvomi-reads.md` holds the
verified API quirks — several server-side filters are silently ignored, so filtering must happen
in our own code.

The `inbox.md` + `wiki/projects/` convention described below was the stopgap for having no task
app. Once the integration reads Yuvomi, **a task belongs in Yuvomi and not in an inbox line**;
`inbox.md` goes back to being what the schema says it is — unprocessed capture, triaged into the
vault — rather than a commitment tracker.

In the meantime commitments are tracked the way the schema already prescribes: a dated item as a
timestamped `inbox.md` line, and anything with scope promoted to a `wiki/projects/` page with the
inbox line deleted in the same pass — one owner per pending item, never both.

## Open questions

- **How wide is the staleness window in practice?** `last_sync` is readable, but Yuvomi's refresh
  interval has not been measured. Needed to pick the threshold at which the agenda calls itself
  stale.
- What is still left on the Google side, and is there a date by which the migration should be
  finished?

## See also

[[About Keven]] · [[Yuvomi]] · [[Vault dashboard]] · [[Hermes VM]]
