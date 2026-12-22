---
title: ntfy
type: project
created: 2026-12-11
updated: 2026-12-22
tags: [home-lab, orga, notifications, ntfy, self-hosting, monitoring]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

The [[Home lab]]'s own push-notification server, a service of the orga stack at
`https://ntfy.iwansky.dev`. Every alert the repository owns — a failed media or orga backup, a NAS
access problem on the media node, a failed Proxmox `vzdump` — posts to its topic `lab-alerts`.
Added in commit `7464bed` (#4, 2026-12-11) and **verified live the same day**: the health endpoint
answers `{"healthy":true,"role":"active"}` and the name resolves to `fd9c:bcf1:429a::17`, the orga
VM's ULA.

Read from [[Home lab repository]] at commit `7464bed`; the repo stays the source of truth.

## What it replaced, and why that is the interesting part

Before this, the lab's alerts went to **a topic on the public `ntfy.sh`**, whose URL was a secret
prompted once per node and stored in `/etc/media-backup.env` and `/etc/orga-backup.env`. That
design had the URL *as* the access control: anyone holding it could both read and write, so it had
to be kept out of git and out of the containers' `.env`.

Running the server in the lab inverts that. The topic names are no longer secret, which is what
makes the senders simple:

| | Before (`ntfy.sh`) | Now (lab server) |
|---|---|---|
| Alert target | a secret URL per node | `ntfy_alert_url`, rendered from the registry |
| Sender credential | the URL itself | none — `lab-*` is write-open |
| Where it lived | node-local env files, gitignored | the systemd units, templated from `group_vars/all.yml` |
| Who could read | anyone with the URL | only the operator's account |
| Third party sees | every alert | nothing |

The env-file plumbing disappeared with it: `orga-backup.env` lost its `NTFY_URL` key entirely,
`media-backup.env.example` lost its commented-out one, and `share-access-check.service.j2` now
carries `Environment=NTFY_URL={{ ntfy_alert_url }}` instead of reading an env file. Both alert
units became `.j2` templates for the same reason — the target is lab data now, not node data.

## The access model

Three settings carry it, and they are worth reading together:

```yaml
NTFY_AUTH_DEFAULT_ACCESS=deny-all
NTFY_AUTH_USERS=${NTFY_ADMIN_USER}:${NTFY_ADMIN_HASH}:admin
NTFY_AUTH_ACCESS=everyone:lab-*:wo
```

- **Deny-all by default**, so an unknown topic is closed to everyone.
- **`everyone:lab-*:wo` — write-only, no account.** Any device that can reach the server may
  publish to a topic whose name starts with `lab-`. This is the deliberate trade: the senders
  (systemd units, shell scripts, `pvesh`'s webhook) need no credential at all, at the price of
  anyone on the home network or NetBird being able to post a fake alert. Nobody can *read*.
- **One admin account reads**, declared from the stack's `.env` and re-applied on every container
  start. `auth.db` therefore holds nothing `.env` does not — which is why `/srv/orga/ntfy` is
  **excluded from the orga backup** and treated as disposable. A password change is: delete the
  `NTFY_ADMIN_HASH=` line, re-run `orga/configure.yml`.

`orga/tasks/secrets.yml` prompts for the account name and password (twice, minimum 12 characters,
`no_log`), hashes it with ntfy's own `user hash`, and stores only the bcrypt hash.

## Topics in use

Rows 3–4 were configured by Keven on 2026-12-11, the day after the server went up; he reported the
set-up and it is recorded on his word (see *Why none of this is verifiable from here*).

| Topic | Sender | Configured where |
|---|---|---|
| `lab-alerts` | media backup, orga backup, NAS share check, Proxmox `vzdump` | the repository (`ntfy_alert_url`) |
| `lab-prices` | [[Deck Lotus]] price watches, over the stack network at `http://ntfy:8080` | the repository, but quiet until a price source is configured |
| `lab-family` | [[Yuvomi]] reminders, via `http://ntfy:8080` (same Compose stack, no DNS or TLS hop) | the app's notification-channel settings |
| `lab-media` | Sonarr, Radarr, Prowlarr (Settings → Connect), Bazarr (Apprise `ntfys://`), Seerr, Jellyfin (Webhook plugin) | each app's own UI |

Only the first two come from the lab definition. The rest are the operator's to set up per app, and
SABnzbd deliberately cannot: it resolves names through the gluetun container, which knows no lab
names.

**A fifth topic arrived on 2026-12-18 and pve's whole notification config was reworked**
(`40be74f`, PR #5). Play 5 of `proxmox/setup.yml` now **converges** that config instead of only
creating it — the webhooks are compared field by field and re-set when they drift:

| Topic | Sender | Priority |
|---|---|---|
| `lab-alerts` | webhook `ntfy`, matcher `ntfy-alerts` — severities warning, error and **unknown** | high |
| `lab-updates` | webhook `ntfy-updates`, matcher `ntfy-quiet` — severities info and notice: backup successes and package updates | low |

Three details worth keeping. **Root's mail arrives as severity `unknown`** — smartd and cron among
it — so routing `unknown` to `lab-alerts` is what stops a dying disk reporting to a mailbox nobody
opens. `default-matcher` was put **back** to root's mailbox, and the retired `backup-failures` and
hand-made `package-updates` matchers removed, so the config is now fully described by the
repository rather than part-converged and part-archaeology. And a **daily storage fill check**
(`storage-fill-check.timer`) posts to `lab-alerts` at 85 % or when a storage goes inactive — the
first proactive check in the lab rather than a failure report, and directly relevant to the
[[Hermes VM]]'s growing nightly images on a single NAS.

**Keeping `lab-alerts` separate from `lab-media` is what makes the scheme work.** The
infrastructure channel stays rare enough that a message there means something, while the
application channel can be as chatty as the apps are. The two would be worth nothing merged — the
grab-and-import traffic would bury a backup failure, and the point of a quiet channel is that
silence is informative.

### `lab-media` will only stay useful if the chatty events stay off

The *arr apps let each event type be toggled per connection, and the asymmetry is large: **Health
Issue** and **Health Restored** fire rarely and mean something (an indexer down, a root folder
missing, a download client unreachable), while **Grab** and **Import** fire per episode and can
run to dozens a day. The useful signal is the one that arrives twice a month. Same shape for
Jellyfin: failed sign-ins and failed scheduled tasks are worth a buzz, "new item added" is not.

Worth checking once what actually arrives rather than assuming the defaults are sane.

## Where this configuration lives — and what a rebuild does to it

This is the part that is easy to miss: **every row 3–4 sender is per-app state, not repository
state.** The lab definition knows nothing about them, so no playbook recreates them and no test
covers them. The same category as the [[NetBird VM]]'s routes and policies
([[Home lab open questions]] 8), and it survives a rebuild only as far as each app's own backup
reaches:

| Sender | Config lives in | Survives a media/orga rebuild? |
|---|---|---|
| Sonarr, Radarr, Prowlarr, Bazarr | each app's own database | **In the backup, but only via a hand restore** through each app's UI — [[Home lab open questions]] 3 |
| Seerr | `settings.json`, copied by `backup.sh` beside the database | yes, `restore.sh` brings it back |
| [[Yuvomi]] | its SQLCipher database | yes, via the app's own dump |
| **Jellyfin (Webhook plugin)** | a plugin config XML under `data/plugins/configurations` | **yes, since 2026-12-18** — see below |

**~~The Jellyfin webhook is the gap~~ — CLOSED 2026-12-18 (`df6ee9c`).** `backup.sh`'s step is now
`jellyfin-plugins` and archives the **whole** `plugins/configurations` folder, so the Webhook
plugin's config is in the nightly archive and `restore.sh` puts it back. The finding and its
recommended fix are recorded at [[Home lab open questions]] 23; the paragraph below is kept as the
original analysis, because it is what identified the gap.

*The inference flagged in the caveat below turned out right: the repo's own test fixture creates and
restores `Jellyfin.Plugin.Webhook.xml` by name in that directory.*

**The analysis, as recorded on 2026-12-11.** The repository proved the gap rather than my guessing
it: `backup.sh`'s `svc_jellyfin_enhanced()` carried this verified note: *"Jellyfin's own backup does
NOT include plugin data (verified: 0 plugin files in the archive, no plugin toggle in its
manifest)"*. The script works around that for exactly **one** plugin, by name — it packs
`Jellyfin.Plugin.JellyfinEnhanced.xml` and that plugin's data directory and nothing else. So a
Webhook plugin configuration sitting in the same directory is in no archive at all.

Consequence: a media VM rebuild restores the library, the *arr apps (by hand) and Jellyfin itself,
and **silently comes back with no Jellyfin notifications** — including the failed-sign-in alert,
which is the one with a security reading. Nothing fails, nothing is logged, the topic simply goes
quiet for that sender.

*Caveat on this finding:* that plugin configs live as XML in `data/plugins/configurations` is
standard Jellyfin behaviour and is what the Enhanced plugin does there, but the Webhook plugin's
exact filename has not been read off the live node — it is inferred, not verified. The claim that
Jellyfin's backup excludes plugin data is the verified half, and it is the half that matters.

## Why none of this is verifiable from here

`everyone:lab-*:wo` is **write-only**: this agent could publish to a topic but cannot read one, and
only Keven's account can. So every row above rests on his report, and whether a given app's
messages actually arrive and read legibly can only be checked on his phone. That is the intended
design, not a shortcoming — but it means "configured" here means "he configured it", and no probe
from this VM can confirm or contradict it.

## Decisions worth keeping

- **No `NTFY_UPSTREAM_BASE_URL`.** That setting exists only so iOS can wake on a push, and it
  reports every message's topic and timestamp to `ntfy.sh`. The household's phones are Android, so
  it stays off and nothing at all leaves the lab. The cost is explicit: an iPhone would receive
  nothing without it.
- **Seven-day message cache** (`NTFY_CACHE_DURATION=168h`), so a phone that was away from both the
  home network and NetBird collects what it missed on reconnect.
- **`ntfy.iwansky.dev` is pinned in `/etc/hosts` on pve, media and orga.** Alerts must not depend
  on the [[DNS VM]] — and pve knows no lab names at all. On orga the name rides on the *same line*
  as the node's own FQDN, because the pinning task's regexp matches any line starting with that
  address and a separate line would fight it.
- **Pinned to release and digest** (`v2.38.4`, 2026-12-08), forward-only: a newer ntfy migrates
  `auth.db` and `cache.db` on start.
- Runs as uid 1000 with `no-new-privileges`, listening on `:8080` because an unprivileged user
  cannot bind 80, with `NTFY_BEHIND_PROXY=true` so rate limits and logs see the real client
  through Traefik.

## Fragilities

**1. The alert path now depends on the node it monitors.** The README states this plainly and it
is the right thing to have written down: if the orga node is down, **no alert reaches anyone** —
not orga's, not the media node's, not pve's. A Proxmox backup of orga failing while orga is down
is a failure nobody is told about. Under the old `ntfy.sh` arrangement an orga outage took only
orga's own alerts with it. This is a deliberate trade of third-party dependence for a
single-node dependence, not an oversight.

**2. Anyone on the LAN or NetBird can forge an alert.** The flip side of credential-free senders.
Acceptable at household scale, and it buys the simplicity above; worth remembering before trusting
an alert's contents rather than its existence.

**3. Alert delivery is verified once, per sender not per topic.** Posting to a write-only topic
succeeds whether or not anyone is subscribed, so `-f` on the units' `curl` catches a broken server
but never an unsubscribed app. **Keven ran the README test on 2026-12-11 and the alert arrived on
the phone**, which settles the half that could not be checked from here: the account, the
subscription and the delivery path work.

What that test does *not* cover is worth keeping straight, because the senders are built
differently: it exercised `orga-backup-alert.service`, which posts from the same node the server
runs on. The [[Media VM]]'s two senders reach it across the network with `ntfy.iwansky.dev` pinned
in `/etc/hosts`, and pve's is a webhook with base64-encoded templates — a different mechanism
again. The topic and the phone are proven for all three; each sender's own path is proven only for
orga.

## Open questions

- ~~Is the Android app actually set up and subscribed to `lab-alerts`?~~ **Answered 2026-12-11:**
  Keven ran the README test and the alert reached the phone, so the app, the account and the
  subscription are in place. Deployment *and* adoption confirmed for `lab-alerts`.
- ~~Should [[Yuvomi]] reminders go to `lab-family`?~~ and ~~should the media apps use
  `lab-media`?~~ **Both done 2026-12-11**, configured by Keven in each app's own UI. Seerr needed
  no webhook workaround after all: it has had a **native ntfy agent** since upstream PR #1599
  (merged 2025-05, released), so the pinned v3.5.2 offers it under *Settings → Notifications →
  ntfy.sh* — server, topic, optional tags and priority, no account needed against this ACL.
- Does the Jellyfin Webhook plugin's config survive a rebuild? `[since: 2026-12-11]` Near-certainly
  not, and nothing reports its absence — see *Where this configuration lives* above. **This is a
  silent alerting hole, not a tidiness item**: the failure mode is a rebuild that leaves Jellyfin
  quiet, which is indistinguishable from Jellyfin being healthy.
- Are the chatty *arr events (Grab, Import) switched off, so a health issue is still visible?
  `[since: 2026-12-11]`
- Should Hermes send to a `lab-*` topic? `[since: 2026-12-04]` See [[Hermes VM]] — this is the first
  push channel the agent could technically reach, and it is unconfigured and untested. Carried in
  the same words on [[Home lab open questions]], where the 2026-12-11 narrowing is recorded: with
  [[Yuvomi]] pushing reminders itself, the agent's only remaining share is failure states of its own
  VM.
- Does `lab-prices` ever fire? It stays silent until a Mana Pool price source is configured in
  [[Deck Lotus]], so a quiet topic currently proves nothing.

## See also

[[Home lab]] · [[Yuvomi]] · [[Deck Lotus]] · [[Media VM]] · [[DNS VM]] · [[Hermes VM]] ·
[[Home lab decisions]] · [[Home lab backup encryption]] · [[Home lab open questions]] ·
[[Home lab repository]]
