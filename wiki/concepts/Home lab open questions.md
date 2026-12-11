---
title: Home lab open questions
type: concept
created: 2026-12-04
updated: 2026-12-11
tags: [home-lab, risks, open-questions, backlog]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

Risk register and backlog for the [[Home lab]], from a full read of the repository at commit
`9557d89` (2026-12-04), **re-verified at `7464bed` (2026-12-11)**. Ordered by consequence, not
effort.

Two items were already discussed with Keven and are **accepted**, recorded here so they are not
re-raised as news: `keep-daily=3` on the [[Hermes VM]] image, and the NAS being the single backup
target (offsite is future work). A third now joins them: the alert path depending on the orga node
(finding 20) is **documented in the repo's own README**, so it is a stated trade-off rather than a
discovery.

## Highest consequence

**1. The NAS is a single point of failure for every restore path.**
media's app data, orga's backups and the Proxmox VM images all land on the one UGREEN DXP4800.
One NAS failure removes every recovery option simultaneously. *Status: accepted, offsite planned.*

**2. `app-settings.json` absence silently reopens public registration.**
[[Deck Lotus]]'s sign-up state lives in one unversioned JSON file that the lab definition never
writes, and **its absence means open**. A partial restore or a manual cleanup of the data
directory that keeps the database but loses that file reopens registration on a reachable
hostname, and only a manual `--lab` test run would reveal it. Worth considering: a check that
asserts the expected state, or a monitor on `/api/auth/config`.

**3. A rebuild of the media VM can look successful while leaving empty databases.**
`restore.sh` is narrow by design; Jellyfin, Sonarr, Radarr and Prowlarr must be restored by hand
through their own UIs, plus the Jellyfin API key, `vpn.conf` and the Immich dump setting. An
operator who stops after `configure.yml` gets a green run and a hollow library.

*Widened 2026-12-11:* since the [[ntfy]] rollout the same gap also takes the **application
alerting** with it. The *arr apps' ntfy connections live in the databases that need the hand
restore, so a skipped restore now loses the health-issue notifications too — and the thing that
would have told you something is wrong is itself the thing that is missing.

**4. The 772-line NFS→SMB diagnosis is only in git history.**
`media/README.md` was deleted in commit `fb3c46f`, yet a dozen comments across the compose file,
mount units and scripts still point readers at it. Verified recoverable with
`git show fb3c46f^:media/README.md`. **Recommendation: mirror it into this vault** — it is the
primary troubleshooting reference for a fault that is worked around, not fixed.

## Structural

**5. The deploy guard only guards `deploy.yml`.**
`preflight.yml` makes "what is deployed" answerable by a commit hash — the lab's best idea
([[Home lab decisions]]). But `provision.yml` and `configure.yml`, the plays that actually reshape
the hypervisor, run unguarded from whatever is in the working tree.

**6. `--untracked-files=no` in the preflight is a foot-gun.**
A new file the deploy needs passes preflight while untracked, and the deploy then templates a
missing source or pushes stale content. Intentional and tested — but it means "the node runs the
release" is only true for files someone remembered to `git add`.

**7. The Proxmox API token is unencrypted, full-privilege, and minted on absence.**
`--privsep 0` gives it the user's whole privilege set, it lives in plaintext in
`proxmox-token.yml`, and deleting the file silently mints a new one.

**8. The NetBird peer's load-bearing state is outside git and outside every test.**
Routes, policies, session expiry and the `iwansky.dev` nameserver all live in a SaaS dashboard.
A mistake there is invisible to every playbook. See [[NetBird VM]].

**9. Collection pinning is open-ended while the code anticipates a breaking change.**
`community.proxmox >= 1.0.0`, with comments explicitly handling a `validate_certs` default flip
in 2.0. Any *other* 2.x break lands unannounced on the next `ansible-galaxy collection install`.
`proxmoxer` and `requests` are not pinned anywhere.

## Operational papercuts

**10. ~~Unpinned images:~~ CLOSED 2026-12-11** (`8c83175`). `seerr` → `v3.5.2`,
`autopulse` → `v2.1.0`, `postgres` → `18.7-alpine`, both Traefiks → `v3.8.2`. Every image in the
lab is now pinned to an exact release or digest, and the compose file's `TODO (M4)` is gone.

**11. Timer schedule vs documentation.** The README says backups run at "03:30 UTC"; both timers
use a bare `OnCalendar`, which systemd evaluates in **local** time (`Europe/Berlin`) — 02:30 UTC
in winter. Verified 2026-12-04. Only matters when correlating with NAS-side logs, but it is wrong
as written.

**12. The `share-access-check` canary is blind when Jellyfin is down** — it exits 0 if the
container is not running, so an outage also disables the monitor for the NAS fault it exists to
catch.

**13. Deck Lotus's weekly card-data refresh is unobservable.** If upstream's scheduler breaks,
values go stale with no signal.

**14. `decklotus_ready_timeout` equals the healthcheck `start_period` exactly** (1800 s / 30 m) —
zero margin on a first build.

**15. Three copies of the operator SSH keys**, hard-coded inline in `dns`, `netbird` and `hermes`
provision plays. Rotating a key means editing three files consistently; a miss leaves a stale key
injected into whichever VM is rebuilt next.

**16. `nas-normalize-perms.sh` is referenced but not in the repo** — it lives on the NAS,
unversioned. The mount options depend on the target state it establishes.

**17. Unbound config is validated in isolation**, so a fragment that conflicts with the merged
config passes, overwrites the live file, and fails only at restart — with no backup or rollback.

**18. `home-assistant` is emitted twice in the DNS zone** (in both `lab_hosts` and `lab_services`
as a self-mapping). Harmless now, a divergence risk later.

**19. Stale comments:** `mnt-nas-media.automount` still talks about "NFS mount" and "NFS caches"
although the unit it arms is cifs.

## Added 2026-12-11, from the [[ntfy]] rollout

**20. Every alert in the lab now depends on the orga node.** The notification server runs there, so
an orga outage silences media's alerts, pve's `vzdump` alerts and orga's own. The specific hole the
README names: a Proxmox backup of orga failing *while orga is down* is reported to nobody.
*Status: documented in the repo and therefore accepted; worth a second opinion on whether a
dead-man's check from another node is wanted.*

**21. ~~Alert delivery is unverified end to end~~ — CLOSED 2026-12-11.** Keven ran the README test
(`systemctl start orga-backup-alert.service`) and the alert arrived on his phone, so the account,
the subscription and the delivery path are confirmed. Residual, and narrower than the original
finding: the test exercised the sender that runs *on* the orga node. The [[Media VM]]'s two senders
cross the network using the `/etc/hosts` pin, and pve's is a base64-templated webhook — the topic
and the phone are proven for all of them, each sender's own path only for orga.

**22. Any device on the LAN or NetBird can forge an alert.** `everyone:lab-*:wo` is what frees the
senders from needing credentials, so this is the deliberate price, not a slip. It means an alert's
*existence* is trustworthy and its *contents* are not.

**23. The Jellyfin Webhook plugin's config is in no backup, and its loss is silent.** Keven wired
Jellyfin to `lab-media` on 2026-12-11 through the Webhook plugin. `backup.sh` records as verified
that *"Jellyfin's own backup does NOT include plugin data (verified: 0 plugin files in the archive,
no plugin toggle in its manifest)"* — and the script compensates for exactly **one** plugin, by
name (`Jellyfin.Plugin.JellyfinEnhanced.xml` plus that plugin's data dir). So a media rebuild
restores everything else and comes back with Jellyfin notifications simply absent, including the
failed-sign-in alert. *Cheapest fix: widen `svc_jellyfin_enhanced()` to the whole
`plugins/configurations` directory, which is small XML/JSON either way.* The plugin's exact
filename is inferred from standard Jellyfin layout, not read off the node; the backup exclusion is
the verified half.

**24. Every per-app notification is unmanaged state with no test.** The `lab-media` and
`lab-family` senders live in each application's own UI, so no playbook creates them, no scenario
script covers them, and a fresh app comes up silent. Same category as the [[NetBird VM]] dashboard
(finding 8) — acceptable, but it should be a known category rather than a surprise. See [[ntfy]]
for the per-sender survival table.

## Questions for Keven

- ~~Is the ntfy app on the phone actually subscribed to `lab-alerts`?~~ **Answered 2026-12-11:**
  yes, tested by Keven, the alert arrived (finding 21). Follow-up worth one check some day: the
  media node's and pve's senders use different mechanisms and have not each been fired once.
- ~~Should [[Yuvomi]] reminders and the [[Media VM]]'s *arr apps be pointed at `lab-family` /
  `lab-media`?~~ **Done 2026-12-11**, all of it, in each app's own UI. Two follow-ups it raises:
  whether the chatty *arr events are off (finding 24's useful half), and the Jellyfin plugin
  backup gap (finding 23).
- Should Hermes be given a `lab-*` topic to push to? See [[Hermes VM]] — it would be the agent's
  first push channel, and it is currently neither configured nor tested.
- Mirror the deleted `media/README.md` NFS diagnosis into the vault?
- Is the media rebuild checklist worth turning into a script or a playbook step, given finding 3?
- Should `terminal.backend` go back to `docker` on the [[Hermes VM]], now that the container
  boundary is gone?
- What's the intended offsite backup target — another NAS, cloud object storage, rotating disks?

## See also

[[Home lab]] · [[Home lab decisions]] · [[Media VM]] · [[Deck Lotus]] · [[Yuvomi]] · [[ntfy]] ·
[[DNS VM]] · [[NetBird VM]] · [[Hermes VM]] · [[Home lab repository]]
