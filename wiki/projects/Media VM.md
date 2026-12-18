---
title: Media VM
type: project
created: 2026-12-04
updated: 2026-12-18
tags: [home-lab, media, docker, jellyfin, immich, traefik, smb]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

The media node of the [[Home lab]]: VM 100, `192.168.10.11` / `::11`, 4 cores / 16 GiB / 64 GiB,
Debian 13. Runs the household's media and photo stack as one Docker Compose project behind
Traefik. Cattle — rebuildable, with application data restored from NAS backups.

## Services

Versions as of commit `7464bed` (2026-12-11); the 2026-12-11 bump pinned every tag exactly, so
nothing in this table floats any more.

| Service | Image | Role |
|---|---|---|
| traefik | `traefik:v3.8.2` | sole ingress; 80 → 443, wildcard cert via DNS-01/IONOS |
| jellyfin | LSIO `12.4ubu2604-ls63` | media server |
| sonarr | LSIO `4.0.20.3014-ls8` | TV automation |
| radarr | LSIO `7.0.3.10918-ls330` | film automation |
| prowlarr | LSIO `3.1.0.5799-ls172` | indexer aggregation |
| bazarr | LSIO `v1.6.2-ls376` | subtitles |
| sabnzbd | LSIO `5.1.3-ls285` | usenet — **inside the VPN netns** |
| vpn | `qmcgaw/gluetun:v3.41.3` | OpenVPN kill-switch |
| seerr | `ghcr.io/seerr-team/seerr:v3.5.2` | request portal |
| autopulse | `ghcr.io/dan-online/autopulse:v2.1.0` | library-change → Jellyfin rescan |
| postgres | `postgres:18.7-alpine` | autopulse's DB only; internal network |
| immich-server / -machine-learning | `v3.4.2` | photos + CLIP/face ML |
| immich-postgres | digest-pinned pg14 + VectorChord | Immich's own DB |
| immich-redis | Valkey 9, digest-pinned | Immich job queue, **no volume** |

**The 2026-12-11 bump carried two major upgrades**, both onto .NET 10: prowlarr 2.7 → 3.1 and
radarr 6.4 → 7.0. Given the forward-only migration rule below, these are the two services with no
way back other than a restore — worth remembering if either misbehaves. `autopulse` moved off
`latest` for a reason worth keeping: upstream's `latest` is a build of `main`, not a release.

**Traefik is the only container publishing ports.** Every UI is `https://<service>.iwansky.dev`
on one wildcard certificate declared on the entrypoint's default TLS, so no router needs its own
`tls.domains` labels. `acme.json` lives in a named volume rather than a bind, because Traefik
rejects any mode other than 0600.

Three networks: `proxy` (fixed subnet `172.30.0.0/24` so gluetun's firewall reasoning is
checkable), plus `dbnet` and `immich_net`, both `internal: true` — the databases have no internet
path and are invisible from `proxy`.

## Storage

Two host-side SMB mounts, bind-mounted into consumers; **no Docker NAS volumes**.

- `/mnt/nas/media` ← `//nas.iwansky.dev/media`
- `/mnt/nas/backup` ← `//nas.iwansky.dev/backup/media`

Both pinned `vers=3.1.1` (silent downgrade negotiation is how SMB1 happens), with forced
`uid=1000,gid=1000` and `0777` modes because SMB carries no unix ids without POSIX extensions.
Mountpoints are a **fixed contract**, not variables — they appear verbatim in the compose file,
the scripts and the automounts.

**uid/gid 1000 is load-bearing three ways**: the node's `media` account, `PUID`/`PGID` in the
containers, and the NAS user `kyi`. A 1000:10 variant was tried and reverted the same day.

Two deliberate container paths exist for the same tree: `/MediaCenterBox` for the *arr apps
(matching root folders stored in their databases) and `/volume1/media` for Jellyfin and autopulse
(autopulse rewrites between them, so the rescan target must see that exact path).

`systemd` automounts arm the mounts so a NAS that is down at boot wedges nothing, and
`docker.service` gets `After=` both automounts — otherwise Docker wins the race, creates the bind
source as an empty root-owned directory, and every consumer comes up staring at an empty library.

Node-local state lives under `/srv/media` on purpose: network-filesystem locking corrupts SQLite
and Postgres.

## The VPN arrangement

SABnzbd runs `network_mode: service:vpn` with `depends_on: vpn condition: service_healthy`, so it
**cannot start outside the tunnel** and all its egress is inside it. Three non-obvious invariants:

- The vpn container's `hostname: sabnzbd` — SABnzbd auto-whitelists the detected hostname, so
  without it the whitelist records a container ID that changes on every recreate and Traefik
  fails with "Hostname verification failed".
- `OPENVPN_MSSFIX=1350` — the Proton config disables `mssfix`, so without the clamp TLS
  handshakes inside the tunnel stall and gluetun restarts forever ([[Home lab decisions]]).
- The provider config's first `remote` line must carry an **IP, not a hostname**: the firewall is
  up before the tunnel and blocks the initial DNS lookup.

## Backups

`media-backup.timer` nightly, `RandomizedDelaySec=20min`, `Persistent=true`. Captures `.env`, the
configs with no in-app restore, the Immich database dump, and a trigger for Jellyfin's own backup.
Jellyfin, Sonarr, Radarr and Prowlarr write their own archives to the NAS.

`restore.sh` is **narrow by design** — it covers only the services with no in-app restore. The
rest of recovery is a human checklist: Jellyfin's DB, the *arr backups, `vpn.conf`, and confirming
Immich's in-app Database Dump stays off. Consequence worth knowing: **a rebuild that stops after
`configure.yml` looks successful while Jellyfin and the *arr apps sit on empty databases.**

Two items left that checklist over 2026-12-11 → 12-18: the **Jellyfin API key** now arrives from
Proton Pass into `/etc/media-backup.env` automatically ([[Home lab secret management]]), and **every
Jellyfin plugin's settings are backed up** rather than only the Enhanced plugin's (`df6ee9c`) — the
new `jellyfin-plugins` step archives the whole `plugins/configurations` folder, excluding the plugin
binaries and the Enhanced cdn-cache, and `restore.sh` falls back to the last `jellyfin-enhanced`
archive until a new one exists. That closes [[Home lab open questions]] 23 with the fix this vault
recommended, and it means a rebuilt node comes back with its Jellyfin notifications intact.

### All fourteen archives are encrypted (2026-12-18)

Every archive this node ships is `enc` — `stack`, `vpn`, `seerr`, `jellyfin`, `jellyfin-plugins`,
`postgres`, `immich`, `traefik`, `autopulse`, and the five *arr/SABnzbd zips. The plaintext is built
on the node's own disk and never reaches the share, and the applications' own backups now write
locally rather than straight to the NAS so the script can ship them by mode. Two operational details:
`backup.sh` **fails when an application stopped** (checked by file times on the node, since setting
a file's time on the share has no effect), and `restore.sh` places the newest backup where each
application's own restore page expects it. Restoring any of it needs the age identity from the
control machine — see [[Home lab backup encryption]].

## Monitoring

`share-access-check.timer` probes 25 random files inside the Jellyfin container every 15 minutes —
the surviving canary from the NFS incident, now protocol-agnostic. It logs to
`/var/log/share-access-check.log` and failures surface in `systemctl --failed`.

Blind spot: it **exits 0 whenever Jellyfin is not running**, so a Jellyfin outage also blinds the
canary.

Since 2026-12-11 both this canary and `media-backup-alert.service` report to the lab's own
[[ntfy]] on the orga node instead of a `ntfy.sh` topic, and they take the target from their own
systemd units (rendered from the registry) rather than from `/etc/media-backup.env` — that file now
holds only the Jellyfin API key. The alert `curl` gained `-f`, so a refused or failed post fails
the unit instead of passing silently. The new dependency: **if the orga node is down, this node's
alerts reach nobody.**

**The applications on this node also notify now, on a separate topic.** Keven configured
Sonarr/Radarr/Prowlarr (*Settings → Connect*), Bazarr (Apprise `ntfys://`), Seerr (its native ntfy
agent) and Jellyfin (Webhook plugin) to `lab-media` on 2026-12-11. That is deliberately not
`lab-alerts`: application chatter must not bury an infrastructure failure. **None of it is
Ansible-managed** — it lives in each app's own database or config, so it is unmanaged state with no
test ([[Home lab open questions]] 24). The Jellyfin half **was** in no backup at all; since
2026-12-18 the `jellyfin-plugins` step covers it, so of the senders on this node only the *arr and
Seerr ones still depend on the hand restore of their own databases.

## Fragilities

- ~~**Unpinned images:** `seerr:latest` and `autopulse:latest` can change under a `compose pull`.~~
  **Resolved 2026-12-11** (`8c83175`): both are pinned to releases, as is the Traefik tag that
  carried a `TODO (M4)`. No image on this node floats any more.
- **Jellyfin/*arr databases migrate forward only** — never pin to an older tag than what runs
  (2026-11-08: Jellyfin 12.4 → 10.9.7 could not open its database).
- **Immich's version coupling is manual**: server, machine-learning and the digest-pinned pg14
  image must move together.
- **A recursive `chown -R media:media /srv/media` breaks Postgres** — immich-postgres's PGDATA is
  uid 999, the main cluster's is uid 70. The obvious instinct is destructive.
- **SABnzbd's `backup_dir` must be `/backups`**; unset, it falls back to `complete_dir` and drops
  a zip of every password and API key into the media library. That setting lives in `sabnzbd.ini`,
  invisible to code review.
- **The downloads bind is one mount of the parent on purpose** — splitting it breaks hardlinking,
  and SABnzbd silently falls back to copy+unlink.
- **Jellyfin LAN auto-discovery is permanently gone** (Docker's DNAT only matches `--dst-type
  LOCAL`); clients need the Published server URL set by hand.
- **SMB is a workaround, not a fix** — UGOS can still transiently report mode 0000.
- **Timer schedule vs docs:** the README says "03:30 UTC", but the timer uses a bare
  `OnCalendar=*-*-* 03:30:00`, which systemd evaluates in **local** time (`Europe/Berlin`) —
  so 02:30 UTC in winter. Verified 2026-12-04. Matters when correlating with NAS-side logs.

## Lost documentation worth recovering

`media/README.md` — **772 lines**, the authoritative NFS→SMB diagnosis — was deleted in commit
`fb3c46f` ("retire the media README"). A dozen comments across the compose file, mount units and
scripts still point readers at "git history: media/README.md". Verified recoverable:

```sh
git show fb3c46f^:media/README.md
```

Worth mirroring into this vault before it is forgotten ([[Home lab open questions]]).

## See also

[[Home lab]] · [[Home lab decisions]] · [[Home lab secret management]] ·
[[Home lab backup encryption]] · [[Home lab open questions]] · [[Home lab repository]] ·
[[Self-hosted YouTube frontends for the home lab]] — candidate additions to this node, assessed
2026-12-18, nothing decided.
