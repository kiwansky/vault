---
title: Home lab open questions
type: concept
created: 2026-12-04
updated: 2026-12-04
tags: [home-lab, risks, open-questions, backlog]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

Risk register and backlog for the [[Home lab]], from a full read of the repository at commit
`9557d89` (2026-12-04). Ordered by consequence, not effort.

Two items were already discussed with Keven and are **accepted**, recorded here so they are not
re-raised as news: `keep-daily=3` on the [[Hermes VM]] image, and the NAS being the single backup
target (offsite is future work).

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

**10. Unpinned images:** `seerr:latest` and `autopulse:latest` on the [[Media VM]].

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

## Questions for Keven

- Mirror the deleted `media/README.md` NFS diagnosis into the vault?
- Is the media rebuild checklist worth turning into a script or a playbook step, given finding 3?
- Should `terminal.backend` go back to `docker` on the [[Hermes VM]], now that the container
  boundary is gone?
- What's the intended offsite backup target — another NAS, cloud object storage, rotating disks?

## See also

[[Home lab]] · [[Home lab decisions]] · [[Media VM]] · [[Deck Lotus]] · [[DNS VM]] ·
[[NetBird VM]] · [[Hermes VM]] · [[Home lab repository]]
