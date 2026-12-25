---
title: Yuvomi for shared calendar, tasks and meals
type: query
created: 2026-12-07
updated: 2026-12-25
tags: [self-hosted, household, calendar, tasks, meal-planning, proton, yuvomi]
confidence: high
---

Assessment of **Yuvomi** (`yuvomi.cloud`, `ulsklyc/yuvomi`, MIT) against the three things Keven
asked for on 2026-12-07: a calendar for
shared appointments, to-do lists for the couple and for each of them individually, and meal plus
shopping planning. **Verdict: a strong fit for tasks and meal/shopping planning, a poor fit for the
calendar — and the calendar is the one point where his current setup already works.**

**Acted on the same day: it is deployed.** See [[Yuvomi]] for the running service and *Status*
below.

## The answer in one paragraph

Two of the three requirements land squarely in Yuvomi's strengths, and the third collides with
Proton. Because **Proton Calendar implements no CalDAV**, Yuvomi and Proton can only ever exchange
one-way read-only ICS feeds in either direction; no appointment can be the same editable event in
both systems. Adopting Yuvomi for the calendar therefore means choosing which system *owns*
appointments, and the mutual Proton calendar shares Keven and Fabiola use today already solve
shared appointments at zero infrastructure cost. The recommendation is to adopt Yuvomi for meals,
shopping and tasks, mirror the Proton calendars in read-only, and defer the ownership question.

## Requirement 1: shared calendar — the weak point

Yuvomi's calendar syncs **two-way with Google and CalDAV** (iCloud, Nextcloud, Radicale, Baikal),
pushes one-way to Outlook, subscribes read-only to any ICS/webcal URL, and exports a per-user
read-only ICS feed at `/feed/calendar/:token.ics`.

**Proton Calendar supports none of the two-way options.** It has no CalDAV, by architecture rather
than by omission — the same zero-access encryption that keeps Proton Contacts unreadable to this
agent (verified against Proton's own documentation 2026-12-06, and again against independent
sources 2026-12-07). What Proton offers is a published `.ics` link out (read-only, the one
`agenda.py` already consumes) and read-only ICS subscriptions in.

So the only possible couplings are:

| Direction | Mechanism | Editable? |
|---|---|---|
| Proton → Yuvomi | published `.ics` as an ICS subscription | no, read-only in Yuvomi |
| Yuvomi → Proton | Yuvomi's export feed as a Proton subscription | no, read-only in Proton |

Both work, and both are one-way. **There is no configuration in which an appointment is one
editable event in both systems.** That forces a choice of owner: either shared appointments are
created in Yuvomi and Proton merely displays them, or they stay in Proton and Yuvomi merely
displays them. Doing both means two places that accept writes for the same kind of object, which
is the drift problem the vault already took a documented loss on with contact data.

Against that, his current arrangement — each spouse sharing their own Proton calendar with the
other — already delivers shared visibility, needs no server, and keeps one writable copy per
appointment. **For this requirement specifically, Yuvomi is a downgrade.** Worth noting that
Yuvomi also has a one-time ICS *import* (file or feed URL) that lands events as editable local
events, which is the migration path if he ever does decide to move calendar ownership.

## Requirement 2: to-do lists, shared and individual — strong fit

Tasks are a Kanban board with deadlines, subtasks, comments, multi-assignment, and a history of who
ticked off what. Two things make this a direct hit on "for us and for each of us":

- **Per-task visibility of `all` / `assignees` / `private`**, enforced server-side on every read
  *and* write path, with **no admin bypass**. One system covers both the shared list and each
  person's private one, instead of needing a separate private tool.
- **Recurring tasks with two anchors** — from the due date (bin day, rent) or from the completion
  day (clean the filter every N weeks). Most task apps only do the first, and the second is what
  household chores actually need.

This also answers the gap Keven named the same day: no to-do integration exists yet and one is
planned. See [[Email, calendar and tasks]].

## Requirement 3: meal and shopping planning — strongest fit

A weekly drag-and-drop meal planner with a recipe sidebar, shared shopping lists sorted by aisle,
and a pantry with best-before reminders. The value is in the coupling, which separate apps cannot
reproduce: **one import turns the week's meal plan into the shopping list**, every ingredient
sorted by aisle, and after the shop one button books what was ticked off back into the pantry with
amount and unit.

Recipes can also mirror a Mealie or Tandoor instance read-only, so a later move to a specialised
recipe manager does not strand the meal plan.

## The part he did not ask about: it has an MCP endpoint

Yuvomi ships **Bearer API tokens, an OpenAPI 3.1 spec and a built-in MCP endpoint for AI agents**,
and the task/event visibility rules are enforced on the MCP path like any other. That makes the
household's tasks, appointments and shopping list directly readable and writable by this assistant
— which is the cleanest available answer to the to-do integration question, and would let the
morning brief report real tasks instead of recording that no task file exists. Fabiola's `private`
tasks would stay invisible to the agent by the same server-side rule that hides them from him.

## Deployment in his lab

Technically undemanding: one container, one port (3000 by default), ~500 MB image, 256 MB RAM
minimum, amd64/arm64, and all state in a single SQLite file plus four host-mounted volumes.

The natural home is **`orga`, VM 130 (`192.168.10.17`, 2 vCPU / 4 GiB)** — the VM whose stated
purpose is household organisation services and which already runs [[Deck Lotus]]. Per
[[Home lab]]'s pattern that is one `lab_services` registry line plus a dns deploy, with Traefik on
the node routing by Host header. Push notifications need HTTPS, which Traefik already terminates.

Two operational cautions:

- **The SQLCipher database key is unrecoverable.** Lose or change `DB_ENCRYPTION_KEY` and the
  database never opens again, and backups cannot be read either. It must be stored somewhere
  durable — and **not in this vault**, which is a git repo under the never-commit-credentials rule.
- **Documents stored outside the database need their own backup**; database backups hold only
  their metadata and links.

## Project risk — the real reservation

Everything above describes a capable application. The caution is about its age and shape:

- **The repository was created 2026-03-24** — roughly 8.5 months old as of this assessment.
- **Release cadence is every two to four days**: v2.94.0 (11-22), v2.95.0 (11-24), v2.96.0 (11-26),
  v2.97.0 (11-30), v2.98.0 (12-02). That is 98 minor versions and 279+ schema migrations in 8.5
  months.
- **One maintainer carries it**: `ulsklyc` has ~1654 of roughly 2100 commits across 54
  contributors. 210 issues are open.
- It was **renamed from Oikos** over a trademark conflict.
- **20 modules** in that span is a surface area growing faster than one person can plausibly keep
  stable, and a feature release every few days under a household his wife also depends on is
  activity and churn at the same time.

The exit cost is genuinely low, which is the strongest thing that can be said about the lock-in:
MIT licence, one SQLite file, a documented API with an OpenAPI spec, scheduled backups with
pre-restore rollback, no telemetry, and reproducible builds. If the project stalls, the running
container keeps working and the data copies out.

## Recommendation

Adopt it for **meals, shopping and tasks**, which are the real gaps. Subscribe both Proton
calendars into it **read-only** so the planner shows appointments without competing for ownership
of them, and leave appointments being created in Proton as they are today. Revisit calendar
ownership after a few weeks of actual use — it is the only decision here that is expensive to
reverse, and nothing about starting small forecloses it.

If only one requirement mattered, specialised tools would beat it: Mealie or Tandoor for recipes
(which Yuvomi can mirror), Vikunja for tasks. The case for Yuvomi is specifically the coupling
between modules and one account set for the household instead of three logins for Fabiola.

## Status

**Deployed 2026-12-07** — home-lab commit `1faa170` (PR #1) put Yuvomi 2.98.0 into the orga
stack at `https://yuvomi.iwansky.dev`, and `0bf34f4` added the DNS name. The running system,
its configuration and its fragilities are on [[Yuvomi]]; this page stays the assessment that
led to the decision.

Keven decided to proceed on 2026-12-07, **before the open questions below were answered** —
notably whether Fabiola wants a household app at all. Adoption is therefore still unproven;
deployment is not use.

The integration brief — orga VM, Docker Compose, backup, `yuvomi.iwansky.dev` — was at
`/workspace/yuvomi-orga-integration-prompt.md` (outside the vault: a working artefact for a
coding agent, not knowledge). **Its central finding held up in the implementation**, which is
why it was recorded here in advance: the node's existing `sqlite3 ".backup"` pattern cannot back
Yuvomi up, because the database is SQLCipher-encrypted and the `sqlite3` CLI cannot open it. The
shipped solution is exactly the predicted one — Yuvomi's own scheduled backup writing into a bind
mount, archived by the node's nightly job, with a freshness check so that a folder the app stops
filling cannot keep reporting success. Implemented as a 26-hour age limit plus the app's own
`check-backup.js` validation.

Also as predicted and acted on: documents are kept **in** the database rather than in a local
folder, so no file lands outside the archives, and the unrecoverable `DB_ENCRYPTION_KEY` is held
in the stack `.env` with a `configure` guard that refuses to mint a new one while a database
exists.

## Open questions

- ~~Does Fabiola want a household app at all, or is a tool she has to be onboarded onto a cost
  rather than a feature?~~ **Answered 2026-12-25: not yet, she needs time to adjust** (Keven). The
  onboarding cost this question suspected is real, but it is a delay rather than a refusal —
  eighteen days after deployment the planner still carries one user's traffic. Consequence and the
  test that settles it without asking her: [[Household]], [[Yuvomi]].
- Is the household willing to let appointments be created somewhere other than Proton — and if not,
  is a read-only calendar view inside the planner worth having?
- ~~Should the assistant integrate through Yuvomi's MCP endpoint, and which modules would it be
  allowed to write to?~~ **Answered 2026-12-07 and recorded on [[Yuvomi]]:** MCP, because it is the
  whole REST surface plus six shortcuts, with read and write on every module and the guardrail
  moved from scope to trigger. Closed here 2026-12-25 — the answer had been sitting on the sibling
  page for eighteen days while this page still asked the question.

## See also

[[Email, calendar and tasks]] · [[Household]] · [[Home lab]] · [[Deck Lotus]] · [[Hermes VM]]
