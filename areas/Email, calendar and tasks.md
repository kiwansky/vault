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

**Where they originate, decided the same day: Proton stays Keven's front end**, and Yuvomi
subscribes to its published feed read-only. [[Fabiola Papke]]'s workflow and the phone calendars
are untouched; the household moves nothing. The chain is therefore
**Proton → Yuvomi → Hermes**, and the two consequences below are the price of that choice.

**Not yet built.** As of 2026-12-07 `agenda.py` still reads the **published `.ics` feed** from
Proton Calendar (Europe/Berlin) directly — it resolves timed, all-day and recurring events
including `FREQ=YEARLY`, and falls back to a local cache when the network is down. The feed URL is
a read-secret held outside the vault and never committed. That is the path being replaced.

### The gate: does the API expose subscribed events at all?

**Unverified, and the whole plan depends on it.** Yuvomi may treat an ICS subscription as a
display-only layer rather than returning its events from an events query. If it does, appointments
*cannot* reach this system through Yuvomi with Proton as the front end, and the decision has to be
revisited — either Yuvomi owns appointments after all, or the calendar keeps its direct Proton
path as a documented exception. **Test this first, before any code changes.**

### The staleness window is a real regression, and it is accepted knowingly

Today's path is direct, so the agenda is always current. A mirror refreshes on Yuvomi's own
schedule, so after the cutover **an appointment added in Proton this morning may not be visible
to the morning brief** until the subscription next refreshes. For a same-day calendar that matters
more than it sounds.

Two things follow:

- **`agenda.py`'s cache fallback must go.** "Fall back to the last good copy" is correct against a
  direct feed and **wrong** against a mirror: it would mask exactly the failure this hop
  introduces — a subscription that quietly stops refreshing yields a plausible, wrong calendar
  rather than an error. Same failure class as the Yuvomi backup age-check.
- **Proposed mitigation, not yet agreed:** take the *data* from Yuvomi, as the rule requires, but
  keep reading the Proton feed as an **independent freshness check only** — compare the two and
  warn when the mirror has drifted. That honours "only through Yuvomi" for what reaches the vault,
  while catching the one failure the extra hop creates. The alternative is to find and record
  Yuvomi's refresh interval and simply live inside it.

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

- **Does Yuvomi's API return events from an ICS subscription?** The gate above. If not, the
  Proton-as-front-end decision cannot deliver the calendar and has to be reopened.
- **How is the mirror's staleness handled** — an independent freshness check against the Proton
  feed, or living inside a measured refresh interval? Proposal above, undecided.
- What is still left on the Google side, and is there a date by which the migration should be
  finished?

## See also

[[About Keven]] · [[Yuvomi]] · [[Vault dashboard]] · [[Hermes VM]]
