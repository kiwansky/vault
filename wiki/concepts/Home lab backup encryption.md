---
title: Home lab backup encryption
type: concept
created: 2026-12-18
updated: 2026-12-18
tags: [home-lab, backups, encryption, age, disaster-recovery, architecture]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

Every backup archive the [[Home lab]] sends to the NAS is now encrypted with
[age](https://github.com/FiloSottile/age), to **public keys only**. Built across fourteen releases
between 2026-12-11 and 2026-12-18 (commits `8fb7b85`–`00203f6`, read at `00203f6`), and the single
largest change to the lab since the vault started tracking it.

The problem it solves: the NAS holds `.env` files, database dumps and whole VM images in the clear,
on an appliance whose OS has already produced one wire-proven fault ([[Home lab decisions]]) and
which is the lab's single recovery target. Anyone who can read the share could read the lab's
secrets.

## The rollout discipline is the notable part

Each archive moved through three states, one release at a time, and **a drill had to pass at the
middle state before the switch**:

| MODE | What a night writes |
|---|---|
| `plain` | the archive, as before |
| `dual` | the archive **and** `<name>.age` beside it — the same bytes, twice |
| `enc` | only `<name>.age`; the plaintext is built on the node's own disk and never reaches the share |

`dual` exists so the encrypted copy accumulates real nights of comparison while the plaintext is
still there to fall back on, and so the identity drill can prove byte-for-byte equality against a
plaintext that genuinely came from the same run. Only then does the folder go `enc`. The commit
bodies record the drill result per folder, which is why this reads as engineering rather than
enthusiasm: *"The identity drill passed for each of them in `dual`."*

`MODE` is one word per folder, declared in the script and therefore **in git** — so which archives
are encrypted is answerable from the repo, consistent with the lab's release-exact philosophy.

## Current state, read at `00203f6`

- **media** — all fourteen archives `enc`: `stack`, `vpn`, `seerr`, `jellyfin`, `jellyfin-plugins`,
  `postgres`, `immich`, `traefik`, `autopulse`, `sonarr`, `radarr`, `prowlarr`, `bazarr`, `sabnzbd`.
- **orga** — `decklotus`, `stack` and `traefik` are `enc`.
- **orga's `yuvomi` archive stays `plain` on purpose**: [[Yuvomi]]'s database is SQLCipher and the
  app already encrypts it itself. The backup step additionally **refuses a data directory that
  contains `.secrets/`** — the planner's own key files beside the ciphertext would end that
  property.
- **pve** — the [[Hermes VM]]'s nightly image (VM 120) is `enc`.

So the only unencrypted thing on the NAS is a database that is encrypted by its own application.

## The pve image path, which had to be built rather than configured

`vzdump` cannot encrypt to a file storage. The nightly job therefore now writes the image to
**pve's own disk** and calls a hook, `proxmox/files/vzdump-ship.sh`, which brings it to the NAS —
and a failed copy or encryption makes the backup *fail*, with PVE's own alert. pve keeps two
plaintext days locally; the NAS gets only the `.age`.

`proxmox/image-fetch.sh` brings an encrypted image back onto pve's disk, and
`tests/hermes-image-drill.sh` restores it as a VM **without a network card** — the right instinct
for drilling a restore of a machine that would otherwise come up and act like the live one.

## Keys

`backup-recipients.txt` is **tracked in the repository on purpose** and holds public keys only. The
backup scripts run a `recipients` step on *every* run: the file must exist, hold `age1…` keys and
comments only, contain **no secret key — not even inside a comment** — and age must accept it. A
failure fails the run and alerts.

The keys are **post-quantum** (`age1pq1…`), which is what `age-keygen` 1.4 produces by default, and
that forced a dependency decision: Debian 13 ships age 1.2.1, which cannot use that kind of key and
would have failed the recipients step every night. So the nodes get **upstream's age 1.4.0**, not
the Debian package — installed as `/usr/local/bin/age` only, gated on the release archive matching
the SHA-256 pinned in `group_vars/all.yml`, with the version asserted afterwards. **No `age-keygen`
on a node**: a node must be able to encrypt and never to mint an identity.

Note that age refuses to mix post-quantum and classic keys in one recipients file, so any key added
later must be of the same kind.

## Restore

The identity **never goes to a node**. `restore.sh --locked` on the node names the archives it
cannot read; `tasks/archive-decrypt.sh` on the **control machine** reads the identity from Proton
Pass and streams each archive node → age → node into `/var/lib/lab-restore`, removed after the
restore and aged out after a day if a run was interrupted. One archive that does not open stops the
play **before anything is restored** — the correct order, since a half-restored node is worse than
an untouched one.

Pruning was reworked to count **nights, not files**: in `dual` one night is two files, so the old
`MIN_KEEP 2` would have retained a single night. Old plaintext of a folder that went `enc` is
removed only while encrypted nights keep arriving.

## The drills, which are the real deliverable

The encryption is worth little without proof that the archives open. Five new scripts:

| Drill | What it proves |
|---|---|
| `tests/backup-identity-drill.sh` | the identity in Proton Pass is a recipient, opens a sample, and opens the newest encrypted archive of **each** folder — byte for byte where a plaintext still lies beside it |
| `tests/restore-drill.yml` + `restore-scenarios.sh` | the newest encrypted `stack` archive restores on a throwaway VM through the same tasks a real restore uses |
| `tests/orga-rebuild-drill.sh` | the whole orga node rebuilt from encrypted archives onto throwaway VM 199, compared against the live node (which is only read) |
| `tests/hermes-image-drill.sh` | the encrypted VM image restores as a VM with no network card |
| `tests/yuvomi-key-drill.sh` | the key in Proton Pass opens last night's planner backup, via the app's own check with a pinned image and no network |

**The orga rebuild drill contains the session's best detail.** A restored copy of the family
planner is a *second live instance* of the household's: it would push reminders and sync calendars.
So an nftables rule drops what the drill VM's containers send outbound — installed **before Docker
is installed** and surviving a reboot. Somebody thought about the side effects of a restore
rehearsal on the people who use the thing, which is a failure mode most backup testing ignores
entirely.

## What this costs

**Proton Pass now holds the only copy of the backup identity**, and the repo says so plainly: *"It
is in Proton Pass, and nowhere else."* Lose that item and every encrypted archive is lost — no other
key opens them. The compounding detail: orga's `stack` archive is where the second copy of
[[Yuvomi]]'s database key lives, so losing Proton Pass leaves that key's only copy on the orga node
itself, inside archives nothing can decrypt.

The README names the mitigation — a second identity kept offline, on paper or on disconnected
media, added as a second line to `backup-recipients.txt` (post-quantum, same kind) so every later
archive opens with either. **As of `00203f6` that second identity does not exist.** See
[[Home lab open questions]] 25.

For the [[Hermes VM]] specifically this narrows the recovery window: without the identity, only the
**two plaintext days on pve's own disk** can be restored, where previously every image on the NAS
was directly usable.

## See also

[[Home lab]] · [[Home lab secret management]] · [[Home lab decisions]] ·
[[Home lab open questions]] · [[Home lab repository]] · [[Hermes VM]] · [[Media VM]] · [[Yuvomi]]
