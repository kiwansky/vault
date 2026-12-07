---
title: Yuvomi
type: project
created: 2026-12-07
updated: 2026-12-07
tags: [home-lab, orga, yuvomi, household, tasks, meal-planning, calendar, sqlcipher, traefik]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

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

- **yuvomi** `ghcr.io/ulsklyc/yuvomi:2.98.0@sha256:de4b4595…` — pinned to the release **and** the
  digest of its multi-arch index (2.98.0, 2026-12-02, tag `v2.98.0`, commit `1207e54`). Runs as
  `1000:1000`, publishes no port, reached only through Traefik.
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
| `NOTIFICATION_ALLOW_PRIVATE_NETWORK=true` | lets reminders reach a LAN notification host (ntfy, Gotify, Home Assistant) — it lifts the SSRF guard for channel URLs, so any household admin can point a channel at a LAN address |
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

Both are **generated by `configure`, never typed** — no prompt on a first build.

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

## First-run steps that are not automated

From README 4.9, and the first one is time-critical:

1. **The first person to open the page becomes the admin.** Open `https://yuvomi.iwansky.dev`
   immediately after the rollout — anybody on the home network or on NetBird can open it.
2. Copy the database key into the password manager.

On an orga node built *before* the planner, the first rollout is `orga/configure.yml`, **not**
`orga/deploy.yml`: configure creates the folders, the NAS folder and the two secrets. Deploy alone
stops at `docker compose up` with "set YUVOMI_SESSION_SECRET in .env". The dns machine has to be
deployed first so the name exists.

## The MCP endpoint — the planned integration

Yuvomi ships Bearer API tokens, an OpenAPI 3.1 spec and a **built-in MCP endpoint at `/mcp`**,
with the per-task `all` / `assignees` / `private` visibility rules enforced on that path like any
other. Keven asked on 2026-12-07 to make this the next piece of work: tasks, birthdays and the
embedded calendars would live in Yuvomi, and Hermes would query it as a general household data
source and fold completed tasks into the journal automatically.

**Verified on 2026-12-07, so it does not need rediscovering:**

- The [[Hermes VM]] reaches it: `https://yuvomi.iwansky.dev/` answers 200 with a valid
  certificate, and `/mcp` and `/openapi.json` both answer **401** — the endpoints exist and are
  gated, nothing is exposed unauthenticated.
- **Tokens carry module-level read *and* write scopes separately**, and a token **acts as a chosen
  household member**. So a read-only token is possible, and a token acting as Keven cannot see
  [[Fabiola Papke]]'s `private` items — the server-side rule does that, not a convention.
- Hermes's native MCP client supports exactly the needed shape: HTTP/StreamableHTTP transport
  with per-server headers, and `${VAR}` placeholders that resolve from `~/.hermes/.env` when the
  server connects, so the token never sits in `config.yaml`.
- **Adding an MCP server needs an agent restart** — there is no hot reload. And a Hermes turn
  normally runs *inside* the gateway process, so the agent must not restart it blind; that step
  is Keven's or a reboot's.

Still unverified: whether `/mcp` speaks Streamable HTTP specifically rather than SSE. The 401
proves it exists but not its transport; testable in one call once a token exists.

**Caveat on the documentation:** the guide at `kyrodan.github.io/yuvomi-docs` is explicitly
*unofficial and community-maintained*, and its API-token page was last updated 2026-09-21 — three
months and roughly 30 releases behind the 2.98.0 running here. Treat it as orientation and the
instance's own `/openapi.json` as truth.

### Two decisions that have to be made before building, not during

**The journal day-file format is a contract, and auto-import collides with it.** `AGENTS.md`
reserves exactly three level-2 headings for the assistant — `## Morning brief`, `## Evening`,
`## Assistant notes` — and states that *every other* level-2 section is Keven's entry, in his
voice. A job that appends completed Yuvomi tasks therefore cannot invent a heading and must not
write under his. Either it goes under `## Assistant notes`, or the schema gains a fourth reserved
heading deliberately. A machine-generated task list is also not his voice, which is the real
reason this is a schema question rather than an implementation detail.

**Birthdays in Yuvomi would be a third copy.** The vault already took a documented loss on
contact-data duplication: Proton Contacts is authoritative and unreadable by this agent, the
vault records the fields anyway with attribution, and **Proton wins any conflict** (`AGENTS.md`).
Moving birthdays into Yuvomi adds a third place that accepts writes for the same field. That may
well be the right call — Yuvomi is readable by the agent, which Proton is not — but the ownership
rule has to be rewritten rather than left to drift.

Deduplication also needs state: "integrate it unless I already told you" requires remembering
which Yuvomi items have already reached the journal, which is a small state file, not something
inferable from the vault.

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

- Does [[Fabiola Papke]] want a household app at all? Nothing is known about her preference, and
  the planner is now running before that was asked.
- Should appointments ever move out of Proton into the planner, or does the read-only mirror
  suffice? Deliberately deferred; it is the only expensive-to-reverse decision here.
- Should Hermes integrate through the MCP endpoint, and which modules may it write to?
- Are the Proton calendars actually subscribed in yet, and is the household using the planner?
  Deployment is not adoption.

## See also

[[Yuvomi for shared calendar, tasks and meals]] · [[Home lab]] · [[Deck Lotus]] ·
[[Household]] · [[Email, calendar and tasks]] · [[Home lab repository]]
