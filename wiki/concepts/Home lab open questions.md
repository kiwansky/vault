---
title: Home lab open questions
type: concept
created: 2026-12-04
updated: 2026-12-22
tags: [home-lab, risks, open-questions, backlog]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

Risk register and backlog for the [[Home lab]], from a full read of the repository at commit
`9557d89` (2026-12-04), **re-verified at `7464bed` (2026-12-11) and at `00203f6` (2026-12-18)**.
Ordered by consequence, not effort.

Two items were already discussed with Keven and are **accepted**, recorded here so they are not
re-raised as news: `keep-daily=3` on the [[Hermes VM]] image, and the NAS being the single backup
target (offsite is future work). A third now joins them: the alert path depending on the orga node
(finding 20) is **documented in the repo's own README**, so it is a stated trade-off rather than a
discovery.

## Highest consequence

**1. The NAS is a single point of failure for every restore path.**
media's app data, orga's backups and the Proxmox VM images all land on the one UGREEN DXP4800.
One NAS failure removes every recovery option simultaneously. *Status: accepted, offsite planned.*
**Now has a sibling of equal consequence — see finding 25:** since 2026-12-18 the archives on that
NAS are encrypted to a single age identity held only in Proton Pass, so losing the *account* also
removes every recovery option, without anything failing visibly.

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

**23. ~~The Jellyfin Webhook plugin's config is in no backup, and its loss is silent.~~ CLOSED
2026-12-18** (`df6ee9c`, PR #6) — **with exactly the fix recorded here.** The finding said
`backup.sh` compensated for one plugin by name and named the cheapest fix as widening it to the
whole `plugins/configurations` directory. That is what the commit does: the step is now
`jellyfin-plugins` and archives that entire folder (every plugin's XML, still excluding the plugin
binaries and the Enhanced cdn-cache), while `restore.sh` replaces the folder and falls back to the
last `jellyfin-enhanced` archive until the first new one exists. Raised 2026-12-11, closed within a
week. *The inferred half of the original finding — the exact `Jellyfin.Plugin.Webhook.xml`
filename — is now confirmed by the repo's own test fixture, which creates and restores that
file by name.*

**24. Every per-app notification is unmanaged state with no test.** The `lab-media` and
`lab-family` senders live in each application's own UI, so no playbook creates them, no scenario
script covers them, and a fresh app comes up silent. Same category as the [[NetBird VM]] dashboard
(finding 8) — acceptable, but it should be a known category rather than a surprise. See [[ntfy]]
for the per-sender survival table.

## Added 2026-12-18, from the secrets and encryption rollout

See [[Home lab secret management]] and [[Home lab backup encryption]] for the schemes themselves.

**25. Proton Pass is now the keystone of every recovery path, and the stated mitigation does not
exist yet.** This is the highest-consequence item on the page alongside finding 1. The single age
identity that opens every encrypted archive is *"in Proton Pass, and nowhere else"* (the repo's own
words, `backup-recipients.txt` and README 6), and the nine secrets a rebuild must not lose come from
the same account. Three compounding details:

- orga's `stack` archive holds the second copy of [[Yuvomi]]'s database key, so losing Proton Pass
  leaves that key's only copy on the orga node itself, inside archives nothing can decrypt.
- The [[Hermes VM]] is then restorable only from the **two plaintext days on pve's own disk**.
- The viewer token expires after at most a year; `pass-check.yml` warns 30 days ahead, but an
  expired token stops every build rather than degrading.

The README names the fix — a second identity generated with `age-keygen`, kept offline on paper or
disconnected media, its public key added as a second line to `backup-recipients.txt` (post-quantum,
since age refuses to mix kinds), after which every later archive opens with either. **As of
`00203f6` no second identity is in the recipients file.** *Status: stated plainly in the repo, so
the trade-off is known rather than overlooked — but unlike findings 1 and 20 it has a cheap,
specific, documented remedy that simply has not been done. Worth raising with Keven directly.*

**26. The archives written before the switch stay plaintext on the NAS until retention clears
them.** Each folder's old plaintext is pruned only as encrypted nights accumulate (14 days for
media's `stack`, "within three backup days" for the hermes image, and `jellyfin-enhanced` keeps its
newest two indefinitely because nothing writes there any more — the repo says to delete that folder
by hand once `jellyfin-plugins` has a few nights). So for a window after each release the share
still holds readable copies of exactly what was just protected. Self-resolving, but it means
"everything on the NAS is encrypted" is true of new nights, not yet of the share.

**27. A broken recipients file stops the night's backup for every `enc` folder.** The `recipients`
step runs on every run and fails the whole run if the file is missing, malformed, holds a secret
key, or age rejects it — and for an `enc` folder nothing is written at all, where a `plain` folder
would still have produced an archive. This is the correct trade (a silent plaintext fallback would
defeat the purpose) and it does alert, but it converts one tracked file into a single point of
failure for all backups. The lab mitigates it partly by lint: the scenario tests run the
repository's own recipients file against the nodes' age version, so a key the nodes cannot use
fails in CI rather than at 03:30.

**28. The release tag step is documented but not performed.** README step 3 says *"Put the tag
`vX.Y.Z` on `main`"*, and the remote carries **zero tags** across 103 commits and 30 merged PRs
(`git ls-remote --tags origin`, 2026-12-18). Nothing breaks, because `preflight.yml` compares the
**commit** against `origin/main` rather than a tag — so this costs the ability to say "the lab runs
v1.4.0" and nothing else. Same class as finding 11: the docs describe an intent the practice has
dropped. *Cheapest resolution is to stop claiming it in the README, not to start tagging.*

**29. Restore drills now have real side effects on the household, and one is handled.**
`tests/orga-rebuild-drill.sh` builds a second live copy of the family planner, which would push
reminders to `lab-family` and sync calendars; the drill drops the VM's container egress with an
nftables rule installed before Docker and surviving a reboot. Recorded as a *good* finding rather
than a risk — but it generalises: a restored [[Yuvomi]] or media stack is indistinguishable from the
real one to every external service it talks to, so any future drill needs the same treatment.
`tests/hermes-image-drill.sh` does the equivalent by restoring without a network card. **The
residual is the drills nobody has run yet** — see the questions below.

## Questions for Keven

- ~~Is the ntfy app on the phone actually subscribed to `lab-alerts`?~~ **Answered 2026-12-11:**
  yes, tested by Keven, the alert arrived (finding 21). Follow-up worth one check some day: the
  media node's and pve's senders use different mechanisms and have not each been fired once.
- ~~Should [[Yuvomi]] reminders and the [[Media VM]]'s *arr apps be pointed at `lab-family` /
  `lab-media`?~~ **Done 2026-12-11**, all of it, in each app's own UI. One follow-up still live:
  whether the chatty *arr events are off (finding 24's useful half). The Jellyfin plugin backup gap
  it also raised was **fixed on 2026-12-18** (finding 23).
- **Is a second, offline age identity worth making?** `[since: 2026-12-04]` Finding 25, and the only
  item on this page
  with a documented fix that has not been applied. It is one `age-keygen` run, one line in
  `backup-recipients.txt` and a release; without it the Proton Pass item is a single point of
  failure for every restore in the lab.
- **Has the full `orga-rebuild-drill` been run against the real store yet?** `[since: 2026-12-04]` The commit bodies say
  the per-archive identity drills passed and that `yuvomi-key-drill.sh` was tried with a stand-in
  store, noting *"the run with the real key is the operator's"*. So the mechanism is proven and the
  end-to-end rehearsal with the live identity may still be outstanding — worth one answer, because
  it is the difference between encrypted backups and *restorable* encrypted backups.
- Should Hermes be given a `lab-*` topic to push to? `[since: 2026-12-04]` See [[Hermes VM]] — it
  would be the agent's first push channel, and it is currently neither configured nor tested. The
  2026-12-11 ntfy rollout **narrowed** rather than advanced this: [[Yuvomi]] now pushes its own
  reminders to `lab-family`, so the only share left for the agent is failure states of its own VM
  (a cron run that errored, a vault push that broke), never briefs or logged numbers.
- Mirror the deleted `media/README.md` NFS diagnosis into the vault? `[since: 2026-12-04]` Surfaced
  by the 2026-12-06 review and untouched since. The diagnosis exists **only in git history** of a
  clone this agent reads but cannot write, so the day that history is rewritten or the clone is
  re-made, the reasoning is gone. The narrative half already lives on [[Home lab decisions]] as the
  NFS→SMB war story — the open part is whether the deleted file's own text is worth copying in.
- Is the media rebuild checklist worth turning into a script or a playbook step, given finding 3?
  `[since: 2026-12-04]`
- Should `terminal.backend` go back to `docker` on the [[Hermes VM]], now that the container
  boundary is gone? `[since: 2026-12-04]`
- What's the intended offsite backup target — another NAS, cloud object storage, rotating disks?
  `[since: 2026-12-04]`

## See also

[[Home lab]] · [[Home lab decisions]] · [[Home lab secret management]] ·
[[Home lab backup encryption]] · [[Media VM]] · [[Deck Lotus]] · [[Yuvomi]] · [[ntfy]] ·
[[DNS VM]] · [[NetBird VM]] · [[Hermes VM]] · [[Home lab repository]]
