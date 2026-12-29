---
title: Yuvomi
type: project
created: 2026-12-07
updated: 2026-12-29
tags: [home-lab, orga, yuvomi, household, tasks, meal-planning, calendar, sqlcipher, traefik]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

> **BEING RETIRED — decided 2026-12-29.** The household modules went unused, so Keven is switching
> it off. Everything below describes the system as it ran and stays accurate for that purpose; it
> is **no longer a description of how this vault gets data.** All five health series (cardio,
> bodyweight, protein, waist, resting HR) were migrated back into vault CSVs on 2026-12-29 and
> verified field-by-field first — 195 rows, 0 mismatches, see `log.md`. The household records were
> discarded on his decision: 50 task completions, 22 pantry items, 18 calendar entries, 4 contacts,
> 2 birthdays, the shopping list; only the 4 genuinely open tasks were kept, as prose in
> `inbox.md`. The 8 recipes' household-facing half went to `wiki/recipes/`.
>
> **No tool reads or writes this instance.** `yuvomi_health.py` is kept solely because it is the
> one thing that can still read the records while the instance exists. Two consequences worth
> naming: the `lab-family` reminder channel stops with it and nothing replaces it (see
> [[Hermes VM]]), and the record classes it owned — birthdays, appointments, contacts — now have
> no store at all, which is an open question rather than a settled policy (schema,
> *Records versus reasoning*).

The household's family planner — tasks, meal and shopping planning, pantry, and a read-only view
of appointments — and the second of the "organisation services" on the **orga VM** (VM 130,
`192.168.10.17` / `::17`). Reachable at `https://yuvomi.iwansky.dev`. Part of the [[Home lab]];
cattle, restored from NAS backups on rebuild.

**Deployed 2026-12-07** (home-lab commit `1faa170`, PR #1), the same day it was assessed. The
assessment — what it does, why it was chosen, and the reservations — is
[[Yuvomi for shared calendar, tasks and meals]]; this page holds the running system. The DNS name
followed in `0bf34f4`.

## Why it is here

Keven asked for three things: a shared calendar, to-do lists for the couple and for each of them,
and meal plus shopping planning. Yuvomi covers the last two well and the calendar badly, because
**Proton Calendar has no CalDAV** and can only exchange one-way read-only ICS feeds. So
appointments keep being created in Proton and the planner only displays them; the full reasoning
is on the query page. [[Fabiola Papke]] is the other user, which is why one account set for the
household mattered more than best-of-breed per module.

## The stack

Joins the existing `proxy` network beside [[Deck Lotus]] and the node's Traefik, reusing that
wildcard certificate — no new ACME order.

- **yuvomi** `ghcr.io/ulsklyc/yuvomi:2.99.0@sha256:8201cd7e…` — pinned to the release **and** the
  digest of its multi-arch index (2.99.0, 2026-12-07, tag `v2.99.0`, commit `5305e44`). Runs as
  `1000:1000`, publishes no port, reached only through Traefik. Bumped from 2.98.0 in commit
  `8c83175` (2026-12-11) and **confirmed live** — the API's own `openapi.json` reports `2.99.0`.
  Forward-only: an older Yuvomi refuses to start on a database a newer one has opened, so the way
  back after a bad update is the pre-update backup, never an older tag.
- State in two bind mounts: `/srv/orga/yuvomi:/data` (the database) and
  `/srv/orga/yuvomi-backups:/backups` (the app's own dumps). Node-local, **never on the NAS** —
  SQLite on a network filesystem corrupts.

**Moves forward only.** An older Yuvomi refuses to start on a database a newer one has opened, so
the way back from a bad update is the backup from before it, never an older tag. That is the same
forward-only migration trap as Deck Lotus, but here it is upstream's explicit behaviour rather
than an inference.

Every environment value is listed in the Compose file rather than read from an `env_file`,
deliberately: the stack's `.env` also holds the other services' secrets, and a key missing from
the service block is really unset in the app rather than silently inherited.

### Configuration worth knowing

| Setting | Why |
|---|---|
| `TRUST_PROXY=1` | trusts exactly one hop, so rate limits and logs see the client, not Traefik |
| `SESSION_SECURE=true` | the session cookie needs the Secure flag behind HTTPS |
| `BASE_URL=https://yuvomi.iwansky.dev` | the calendar export feed builds links from it, and passkeys bind to it |
| `MCP_INTERNAL_BASE_URL=http://127.0.0.1:3000` | the MCP endpoint calls the REST API back; loopback keeps that inside the container instead of out through Traefik |
| `NOTIFICATION_ALLOW_PRIVATE_NETWORK=true` | lets reminders reach a LAN notification host — it lifts the SSRF guard for channel URLs, so any household admin can point a channel at a LAN address. **Used as of 2026-12-11**: a notification channel points at the lab's own [[ntfy]] at `http://ntfy:8080` (same Compose stack, so no DNS and no TLS hop) on topic `lab-family`, which is how reminders now reach his phone |
| `MAX_UPLOAD_MB=10` | admits a phone-scanned PDF; each upload is buffered in memory as base64 (×1.4), which a 4 GiB node can afford |

**Documents are kept in the database** (`DOCUMENT_STORAGE_LOCAL_*` deliberately unset), so the
nightly backup holds them. A documents folder would be files no database backup contains and would
need an archive of its own — the assessment flagged exactly this.

A long list of integrations is **deliberately absent** so their features stay off: `GOOGLE_*`,
`MS_*`, `OIDC_*`, `HOMEASSISTANT_*`, `APPLE_*`, `WEBDAV_*`, `GOOGLE_DRIVE_*`, `IMMICH_*`,
`GRAVATAR_BASE_URL`, `OPENWEATHER_*`, `EMAIL_SMTP_*`. Each would send household data to a third
party. No SMTP means **no password-reset mail** — an admin resets passwords.
`ICS_SUBSCRIPTION_ALLOW_PRIVATE_NETWORK` is absent too, which is right: the feeds to subscribe to
(the Proton Calendar link) are public HTTPS.

## Backup: the app backs itself up, because the host cannot

**This is the consequential finding, and it was predicted before the build.** Deck Lotus's backup
step copies its database with the host's `sqlite3` online-backup API. That **cannot work here**:
Yuvomi's database is **SQLCipher-encrypted** and the `sqlite3` CLI cannot open it, while a plain
file copy of a live database can be torn.

So the app dumps itself daily at **02:00 Europe/Berlin** (`BACKUP_SCHEDULE`, `BACKUP_KEEP=7` local
copies for quick rollbacks) into the `/backups` bind mount, and the node's nightly
`orga-backup.timer` (04:30 UTC) ships the newest of those files. Two guards before it does:

1. **A freshness check** — the newest dump must be younger than **26 hours**
   (`YUVOMI_MAX_AGE_HOURS`, with slack for the Berlin/UTC offset). Without it, a dead app
   scheduler would leave last week's file to be shipped every night while the job kept reporting
   success: a healthy-looking backup of data that stopped moving. A single missed night fails the
   step.
2. **The app's own validation** — `node server/check-backup.js` inside the container opens the
   file with the instance's key (which never leaves the container), reads every page, and refuses
   a file that is not a Yuvomi database.

The shipped file is named as the live database so a restore puts it straight into place, and the
rest of the data directory (`.secrets/` and anything else beside the database) is archived as-is,
excluding `yuvomi.db*`. NAS retention is the node's usual 14 nights. `restore.sh` restores the
planner in the same run as the card collection and takes **both** databases out again if a later
step fails.

## Secrets

Both were originally **generated by `configure`, never typed** — no prompt on a first build. That
still holds for the session secret; the database key now comes from Proton Pass instead and is never
generated or written by the build (see below).

- `YUVOMI_SESSION_SECRET` (64 chars) signs session cookies. Changing it only signs everyone out
  once.
- `YUVOMI_DB_ENCRYPTION_KEY` (64 hex) encrypts the database. **Lost or changed, the database and
  every backup of it stay locked for good.**

Two protections around that key, both worth keeping in mind:

- It lives in the stack's `.env`, **not** in the app's `.secrets/` beside the database, so the key
  never sits next to the data it protects. The nightly `stack` archive therefore carries it.
- **`configure` refuses to generate a new key while a database exists** and fails with the
  instruction to restore the key from the password manager or the newest stack archive. A new key
  there would lock the database permanently, so this guard is the difference between a confusing
  error and total data loss.

Keven keeps a copy outside the lab (README 4.9, step 2:
`grep ^YUVOMI_DB_ENCRYPTION_KEY= /srv/orga-stack/.env`). **That key must never enter this vault** —
it is a git repo that gets pushed.

### The key moved to Proton Pass on 2026-12-18 — the last and most careful rung

`d96cab8` made `YUVOMI_DB_ENCRYPTION_KEY` the ninth and final secret of the Proton Pass migration
([[Home lab secret management]]), deliberately last because **its loss is final**. The item
("Yuvomi Database") was adopted in place, holding the live node's key, so the release changed no
file on the node.

The handling is stricter than for any other secret, and the restraint is the point:

- **Compare only.** `orga/configure.yml` checks the node's key against the store on every run and
  stops when they differ. The build **never writes this key, in any state**, and applies no format
  rule to it.
- **It is state-bound**, so a mismatch says *the node is right* — correct the item, never delete the
  line. The opposite advice would write the store's value under a database another key encrypted and
  lock it permanently.
- **No key is generated for a new planner**, because the store would not hold it; the build stops and
  offers two explicit ways on (paste the item's key, or `-e pass_offline=true` and put the new key
  into the item at once).
- The pre-existing guard refusing to generate a key while a database exists is **untouched, word for
  word**, and there is a lint asserting that — only its message changed, to name the `pass://`
  reference and the stack archive.
- `tests/yuvomi-key-drill.sh` proves the stored key opens the newest backup, using the app's own
  `check-backup.js` with a pinned image and no network. The commit records it as tried against a
  stand-in store, noting *"the run with the real key is the operator's"*
  ([[Home lab open questions]]).

**One consequence worth holding onto.** The `stack` archive that carries this key is now encrypted,
and the age identity that opens it lives only in Proton Pass — which is also where the key's other
copy now lives. So both copies depend on the same account: lose it, and the only remaining copy of
the key is on the orga node itself, inside archives nothing can decrypt. The repo states this
plainly in README 6; it is [[Home lab open questions]] 25.

Also unchanged by all of this: **orga's `yuvomi` archive is the one archive in the lab that stays
plaintext**, because the app encrypts its own database. The backup step additionally refuses a data
directory containing `.secrets/` — the planner's own key files shipped beside the ciphertext would
end that property ([[Home lab backup encryption]]).

## First-run steps that are not automated

From README 4.9, and the first one is time-critical:

1. **The first person to open the page becomes the admin.** Open `https://yuvomi.iwansky.dev`
   immediately after the rollout — anybody on the home network or on NetBird can open it.
2. Copy the database key into the password manager.

On an orga node built *before* the planner, the first rollout is `orga/configure.yml`, **not**
`orga/deploy.yml`: configure creates the folders, the NAS folder and the two secrets. Deploy alone
stops at `docker compose up` with "set YUVOMI_SESSION_SECRET in .env". The dns machine has to be
deployed first so the name exists.

## The MCP endpoint — verified against the live instance 2026-12-07

Yuvomi ships Bearer API tokens, an OpenAPI 3.1 spec and a **built-in MCP endpoint at `/mcp`**.
Investigated with a real token on 2026-12-07; everything below is measured, not read off a docs
page.

| | Finding |
|---|---|
| Auth | **Both** `Authorization: Bearer <token>` and `X-API-Key: <token>` work. Unauthenticated → 401. |
| REST surface | **529 paths, 38 tags** — far more than the assessment assumed. Own modules for `Birthdays`, `Contacts`, `Health`, `Budget`, `Inventory`, `Waste`, `Housekeeping`, `Rewards`, `SplitExpenses`, `Documents`, `Reminders`, `Schedule`. |
| MCP transport | **Streamable HTTP**, protocol `2025-06-18`, `serverInfo: yuvomi 2.98.0`. Exactly what Hermes's native client speaks. `GET /mcp` returns a method hint; requests are `POST`. |
| MCP tools | **9**, but three are a gateway: `list_api_operations`, `get_api_operation`, `call_api_operation` reach **728 operations**. The other six are conveniences for the common cases (`list_tasks`, `create_task`, `list_shopping_items`, `add_shopping_item`, `list_upcoming_events`, `create_event`). |

**So MCP is not a reduced subset — it is the whole API plus shortcuts.** That settles the earlier
open question about whether MCP or REST was the right path: MCP, with `call_api_operation` as the
escape hatch for anything the six direct tools do not cover.

**The calendar gate is passed.** `GET /api/v1/calendar/upcoming` returns events that came from the
Proton ICS subscription, tagged `external_source: "ics"` with a `subscription_id`. The
Proton-as-front-end decision works as designed.

**And the staleness problem has a better answer than the one proposed.**
`GET /api/v1/calendar/subscriptions` exposes **`last_sync`** per subscription. So freshness is
checked by asking Yuvomi when it last synced — no second read of the Proton feed, no comparison
logic, one source. The *independent freshness check* idea on [[Email, calendar and tasks]] is
superseded; keep that page's warning about `agenda.py`'s cache fallback, which still has to go.

**Birthdays** are already in Yuvomi for Keven (1989-12-09) and Fabiola (1993-06-27). [[Sam]] and
[[Marco Karpowitsch]] are not, so their dates stay in the vault until they are — removing them
first would destroy data rather than de-duplicate it.

**Tasks** carry everything the integration needs: `status`, `due_date`, `due_time`, `assigned_to`,
`visibility`, `points`, `tags`, `category`, `recurrence_rule`, `recurrence_from_completion`,
`subtask_done`/`subtask_total`. `GET /api/v1/tasks/completions` returns `task_id`, `title`,
`completed_at` and who did it — which is exactly the shape the completion loop's deduplication
needs.

### Hermes configuration, as applied

```yaml
mcp_servers:
  yuvomi:
    url: https://yuvomi.iwansky.dev/mcp
    headers:
      Authorization: Bearer ${YUVOMI_API_TOKEN}
    timeout: 120
    connect_timeout: 30
    sampling:
      enabled: false
```

- Written with `hermes config set`, never by hand-editing `config.yaml`.
- **The token is a `${...}` placeholder**, resolved from `~/.hermes/.env` at connect time, so it
  never enters `config.yaml` — which is settings, not secrets.
- **`sampling: enabled: false`** is deliberate. Sampling lets an MCP server request LLM
  completions through the agent; Yuvomi has no need for it, and leaving it on would give a
  household app a channel into the model. Off is the smaller surface.
- **The `mcp` extra had to be installed first** (`hermes pm install --extra mcp`, giving
  `mcp==2.3.0`). Without the SDK, Hermes logs "MCP SDK not available" and skips the server
  silently — the config alone would have looked correct and done nothing.
- Tools appear as `mcp_yuvomi_*`. **Adding a server needs an agent restart**; there is no hot
  reload.

### The security consequence of a full-scope token

Keven's decision is **read and write on every module**, with the token acting as himself — "on
behalf of me" (2026-12-07). The consequence has to be stated rather than discovered:
`call_api_operation` runs with the token's permissions and reaches all 728 operations, which
includes `POST /api/v1/auth/2fa/disable`, the `Backup` module and the `System` routes. Nothing
in the API narrows this; the only limit is the agent's own restraint.

So the guardrail is a rule, and it is weaker than a scope would be — which is accepted knowingly:

- **Auth, System and Backup routes are not to be touched** except on an explicit, unmistakable
  request naming the operation. They are never part of "tidying up" or a routine pass.
- Finance (`Budget`, `SplitExpenses`) and `Health` are in scope but not casual — same rule.
- A scheduled job must use **read** operations only, with the single exception of the
  task-completion tick-off.

### The three decisions, settled 2026-12-07

**Scope: read and write on every module.** The sync stays unidirectional — Yuvomi → vault, never
the reverse — but writes are allowed as *actions on request*, not as reconciliation. Finance and
health are in scope but not casual. Rules in `AGENTS.md`, *Writing to Yuvomi*.

**Calendar: Proton stays the front end**, Yuvomi subscribes to its feed read-only, Hermes reads
Yuvomi. Fabiola's workflow is untouched. The cost is a two-hop chain with a staleness window and
a hard gate — whether the API returns subscribed events at all. See [[Email, calendar and tasks]].

**Task completion is a loop, not an import.** Keven's own design, and better than the heading
question it replaced: when he tells a session he did something, it is journalled as usual *and*
the matching Yuvomi task is ticked off there; when he completes something in Yuvomi without
saying so, a scheduled pass folds it into his day entry as a bullet in his voice. No reserved
heading, no machine-looking block — a completed task is a fact about his day. Deduplication is a
state file of item IDs outside the vault; conventions in `AGENTS.md`, *The task-completion loop*.

**Superseded in half, 2026-12-25: the scheduled-pass clause is retired** (see *Open questions*).
The tick-off direction stands exactly as written and is what the loop now is; nothing folds an
unmentioned completion into a day file any more, so the deduplication state file is left without a
consumer. The 2026-12-07 design is kept here in its original wording because it records what was
decided then.

The journal-heading problem therefore dissolved: nothing machine-shaped is appended, so the
day-file contract needs no fourth reserved heading.

**State of the loop as of 2026-12-22, checked against the file and the API rather than inferred.**
The dedup state file **exists** at `~/.hermes/state/yuvomi-journalled.json` and its own comment block
records the keying convention and the UTC trap. **Corrected 2026-12-27**, by comparing the page
against the file rather than against the previous week's reading of it: this paragraph said "last
written 2026-12-13 … nine completion ids (2, 3, 4, 5, 24, 28, 29, 30, 31)", and both halves are now
false. It was **last written 2026-12-23 and holds thirteen ids** — 60, 61, 62 and 63 were appended
that day by the tick-off direction, the half of the loop that survived the retirement below. Three
places in the vault assert the opposite — `journal/2026-12-19.md`, `journal/2026-12-20.md` and the
2026-12-20 review entry in `log.md` all state that no state file exists at all. **That claim is
wrong and was never true**; the file predates all three by six days. Those are append-only records
of what each session believed, so they stay as written and the correction lives here. The likely
cause is sessions reasoning from "no import pass has ever run" to "no file exists", which are
different facts — the second half is still true.

The consequence is the part that matters: completions **32–59 are absent from the file**, 28 of
them, covering 2026-12-13 to today. At least ten of those demonstrably reached the journal by hand
(46, 49, 50, 53, 54, 55, 56, 57, 58, 59, each named in the day file for its date), and completion 52
was deliberately *not* journalled. So the first import pass that ever runs would re-journal roughly
a dozen events and skip the one that genuinely needs placing — exactly the failure the 2026-12-13
backfill fixed for ids 29–31, re-opened by nine days of hand-ticking.

**No such pass will now run** (2026-12-25, *Open questions*), so this paragraph records the final
state of that backlog rather than a defect to be repaired.

## Fragilities

- **Release cadence is every two to four days** from essentially one maintainer, on a repository
  created 2026-03-24. Every update is a forward-only migration whose rollback is a restore. See
  the project-risk section of [[Yuvomi for shared calendar, tasks and meals]].
- **The 26-hour freshness window assumes a daily app schedule.** Loosening `BACKUP_SCHEDULE`
  without raising `YUVOMI_MAX_AGE_HOURS` turns every night's backup into a failure.
- **`NOTIFICATION_ALLOW_PRIVATE_NETWORK=true` is a real loosening**, not a formality: any
  household admin can aim a notification channel at a LAN address.
- Shares the node's 32 GiB root disk and `backup.sh`'s `/var/tmp` staging with Deck Lotus, which
  already had no disk-space precondition and no monitoring — now with a second database in the
  same nightly run.
- **Absence of a documents folder is load-bearing.** Enabling local document storage later would
  silently create files outside every existing archive.

## Open questions

- ~~Does [[Fabiola Papke]] want a household app at all?~~ `[since: 2026-12-07]` **Answered
  2026-12-25: not yet — she needs time to adjust to it** (Keven: *"noch nicht, sie braucht etwas
  Zeit um sich um zu stellen"*). That is a third reading neither branch of the question covered:
  not a refusal, not adoption, a pending change of habit. The eighteen days in which every task,
  completion and shopping item this agent read carried `user_name: Keven` are therefore explained
  rather than damning, and the meal and shopping half of the build is a bet on a transition he
  expects to happen. **Re-check it, do not re-ask it** — the observable test needs nothing put to
  her: a task, completion or shopping item carrying a `user_name` other than Keven.
- Should appointments ever move out of Proton into the planner, or does the read-only mirror
  suffice? `[since: 2026-12-07]` Deliberately deferred; it is the only expensive-to-reverse
  decision here.
- ~~**Does the completion-loop import pass ever run, and starting from which completion?**~~
  `[since: 2026-12-13]` **Decided 2026-12-25: the import half is retired.** Of the three options put
  to him — backfill the state file and run a pass, write a cut-off date into it, or drop the import
  direction — Keven chose the third: *he reports, the agent journals and ticks off in Yuvomi.* So no
  pass will ever read ids 6–27 or 32–59; that backlog stops being a backlog and the paragraph above
  recording it is now its final state rather than a problem awaiting a fix. Two consequences worth
  holding on to:
  - **`~/.hermes/state/yuvomi-journalled.json` has no *reader* any more — but it is still written.**
    **Corrected 2026-12-27:** this bullet said the file was "inert", and the file disproved it four
    days later. The import pass was its only reader; the surviving tick-off direction appended ids
    60–63 on 2026-12-23. What it actually is now is a **write-only ledger of how each completion
    reached the journal** (imported, he-reported-and-ticked, or created as done), which is the one
    argument against deleting it. Deleting it is still his call and not something a tidying pass does.
  - **A completion he never mentions is now invisible to the journal by design.** That is the
    accepted cost of the decision, not a gap for a later review to re-find. The direction that
    produced every import in eighteen days was the one being retired: zero.
- ~~Should Hermes integrate through the MCP endpoint, and which modules may it write to?~~
  **Answered 2026-12-07, on this page:** MCP, because it is the whole REST surface plus six
  shortcuts (*The MCP endpoint*), with read and write on every module and the guardrail moved
  from scope to trigger (*The three decisions*). Closed 2026-12-20 — the page had been answering
  its own question for a fortnight.
- ~~Are the Proton calendars actually subscribed in yet?~~ **Answered 2026-12-07:** subscription 1
  ("Keven") returns ICS-sourced events, and its `last_sync` was 2026-12-20T16:00:30Z when checked
  on 2026-12-20, so the mirror is live and refreshing. **Still open: is the household using the
  planner?** Deployment is not adoption.

## See also

[[Yuvomi for shared calendar, tasks and meals]] · [[Home lab]] · [[Deck Lotus]] · [[ntfy]] ·
[[Household]] · [[Email, calendar and tasks]] · [[Home lab secret management]] ·
[[Home lab backup encryption]] · [[Home lab repository]]
