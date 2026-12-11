---
title: ntfy
type: project
created: 2026-12-11
updated: 2026-12-11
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

| Topic | Sender | Configured where |
|---|---|---|
| `lab-alerts` | media backup, orga backup, NAS share check, Proxmox `vzdump` | the repository (`ntfy_alert_url`) |
| `lab-prices` | [[Deck Lotus]] price watches, over the stack network at `http://ntfy:8080` | the repository, but quiet until a price source is configured |
| `lab-family` (suggested) | [[Yuvomi]] reminders | the app's own notification-channel settings |
| `lab-media` (suggested) | Sonarr, Radarr, Prowlarr, Bazarr, Seerr, Jellyfin | each app's own UI |

Only the first two come from the lab definition. The rest are the operator's to set up per app, and
SABnzbd deliberately cannot: it resolves names through the gluetun container, which knows no lab
names.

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
- Should [[Yuvomi]] reminders go to `lab-family`? Its `NOTIFICATION_ALLOW_PRIVATE_NETWORK=true` was
  set in anticipation of exactly this and now has a concrete target in its own Compose network.
- Should Hermes send to a `lab-*` topic? See [[Hermes VM]] — this is the first push channel the
  agent could technically reach, and it is unconfigured and untested.
- Does `lab-prices` ever fire? It stays silent until a Mana Pool price source is configured in
  [[Deck Lotus]], so a quiet topic currently proves nothing.

## See also

[[Home lab]] · [[Yuvomi]] · [[Deck Lotus]] · [[Media VM]] · [[DNS VM]] · [[Hermes VM]] ·
[[Home lab decisions]] · [[Home lab open questions]] · [[Home lab repository]]
