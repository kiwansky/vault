---
title: Home lab decisions
type: concept
created: 2026-12-04
updated: 2026-12-18
tags: [home-lab, decisions, architecture, post-mortem]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

Why [[Home lab]] is built the way it is, reconstructed from the repository's git history
(73 commits, 2026-10-30 → 2026-12-04). Commit subjects are quoted where they carry the reasoning.

## The NFS → SMB migration (2026-11-01 → 11-03) — the lab's big war story

The most instructive episode in the history, and a textbook debugging arc.

**Symptom:** media services intermittently lost access to the NAS library under load.

**The investigation**, commit by commit, is a model of not guessing:

1. `Add an NFS access-cache detector and document stack operations`
2. `Catch the onset of the NFS access-cache denials, not just the symptom` — instrument the
   *onset*, not the aftermath
3. `Make the onset tracer trustworthy, and record what the NAS ruled out`
4. `Give each media consumer its own NFS superblock; it is not the fix` — **a negative result,
   committed and labelled as such.** Rare and valuable discipline.
5. `Prove the NAS answers mode 0000, and stop bad replies from sticking` — wire-level proof
6. `Keep nosharecache on the host media mount so a remount can actually clear`
7. `Clear by restarting the service, not by propagation that never happens`

**Root cause**, from the migration commit body: UGOS (the UGREEN NAS OS) *"transiently answers
GETATTR/ACCESS with mode 0000 under read-burst load (wire-proven 2026-11-02)"*. Other UGOS users
hit the same ~20-day-old regression and confirmed SMB as a workaround — plausible, because
*"smbd checks access itself and never goes through knfsd."*

**Resolution:** both shares moved to SMB/CIFS (`vers=3.1.1`). The NFS-era mitigations
(`acregmin`/`acregmax`, `nosharecache`, soft-vs-hard, `root_squash`) were explicitly *"retired
with cause"* rather than left as cargo cult. The access canary survived the migration as a
protocol-agnostic probe, renamed `share-access-check`; the NFS-specific tracer was retired.

Two transferable lessons: the fault was **in the appliance, not the configuration** — no amount
of mount-option tuning would have fixed it; and *writing down what you ruled out* is what made
the escape from the rabbit hole possible.

## Push, not pull (2026-11-03)

> `Replace pull-based deploys with ansible push: no checkout, no deploy key`

Originally nodes pulled from git (`Deploy by pulling on the node, not by rsyncing to it`). That
was reversed: nodes now hold **no checkout and no deploy key**. Ansible pushes files.

The win is a smaller attack surface and less state per node — a compromised node yields no git
credentials, and there is no "which commit is this node on?" ambiguity. Nodes hold only their own
application data and secrets.

## Release-exact deploys (2026-11-11)

> `feat(deploy): refuse checkouts that are not exactly origin/main`

`preflight.yml` refuses any deploy where the checkout is dirty, ahead, behind, diverged, or
cannot fetch — and names the fix for each. It compares the **commit**, not the branch name.

This converts "what is running in the lab?" from a matter of trust into a verifiable fact, and it
is the decision most responsible for the lab feeling trustworthy. `-e force=true` exists for
work-in-progress and offline deploys, which keeps the guard from being something you have to
fight.

## The registry as single source of truth (2026-11-03)

> `Add the dns VM: unbound serving the lab registry; registry in group_vars`
> `Promote NAS identity to group_vars: it is lab infrastructure`
> `Single-source the stack's identity: template the units that carry it`

Names and addresses live once, in `group_vars/all.yml`. The machines are built from it, the DNS
zone is rendered from it, `/etc/hosts` pins come from it. Records and reality cannot disagree
because they share an origin.

## Boot order, and DNS first (2026-11-04)

> `Boot the resolver first: Proxmox startup order for the VMs`
> `proxmox: minimal Sys.Modify role -- VM startup order needs it`

Setting VM startup order needs a Proxmox privilege the stock API role lacks, so a **minimal**
custom role (`ansible-sysmodify`) was added rather than granting broad rights. Least privilege
applied in a place where it would have been easy not to bother.

Related: nodes pin infrastructure names in `/etc/hosts` so early boot does not depend on the
`dns` VM — breaking the circular dependency explicitly.

## IPv6 via ULA, not the provider prefix (2026-11-04)

> `IPv6 for the lab: static ULAs and AAAA records`

The ISP's global prefix rotates; the FRITZ!Box ULA prefix does not. Hence lab addressing uses
`fd9c:bcf1:429a::/64`, with the interface id mirroring the IPv4 last octet.

The documented trap: **do not add a machine to `lab_hosts6` before it carries the address.** An
AAAA record pointing at a dead address breaks the name for IPv6-preferring clients — phones,
which prefer an RA-announced IPv6 resolver over the DHCPv4 one.

## Encrypted upstream DNS (2026-11-04)

> `dns: forward non-lab queries to Quad9 over TLS; fritz.box to the FRITZ!Box`

Non-lab queries forward to Quad9 (`9.9.9.9`, `149.112.112.112`) over TLS, because *"plain
recursion would put every query on the wire unencrypted."* `fritz.box` names still go to the box.
`systemd-resolved` was retired on the cloud image in favour of the node's own unbound.

## Jellyfin's forward-only migration (2026-11-08)

> `Never pin to an older tag than what runs: the *arr/Jellyfin databases migrate forward only
> (2026-11-08: Jellyfin 12.4→10.9.7 could not open its database)`

A real incident, preserved as a rule in `AGENTS.md`. LSIO tags are `<version>-ls<build>`;
rolling one back bricks the database. This is exactly the kind of knowledge that is expensive to
relearn.

## gluetun, and MSS clamping (2026-11-10)

> `Switch the vpn container to gluetun`
> `gluetun: clamp MSS, the Proton config disables mssfix`

The Proton OpenVPN config disables `mssfix`, so MSS is clamped explicitly instead — otherwise
large packets silently hang over the tunnel. A subtle networking failure mode, diagnosed and
pinned down.

## The hermes VM as a pet (2026-11-11)

> `Add the hermes VM: provisioned and imaged by Proxmox, set up by hand inside`

Everything else in the lab is cattle. The agent VM deliberately is not, because its value *is*
its accumulated state — memory, skills, auth. See [[Hermes VM]].

## Household services, and opening sign-up (2026-11-16 → 11-18)

> `feat(orga): add the orga machine with the card collection (#6)`
> `feat(orga): let household members sign up for the card collection (#13)`

Release 1.0.0 forced sign-up off in the lab definition; #13 moved that control into the app
itself, so household members can register without a deploy. The lesson recorded in the docs:
setting `REGISTRATION_ENABLED` in Compose at all — *even to `true`* — locks the in-app switch.
See [[Deck Lotus]].

## Remote access last (2026-12-04)

> `feat(netbird): add the netbird routing peer machine`

The newest machine. Notably, the routes and access policies deliberately live in the NetBird
dashboard, **not** modelled in Ansible — a conscious boundary on what config-as-code should own.
See [[NetBird VM]].

## Bring the notification server into the lab (2026-12-11)

> `feat(orga): run the lab's own ntfy server and send every alert to it (#4)`

The lab's alerts used to go to a topic on the public `ntfy.sh`. That worked, but the **topic URL
was the access control** — holding it granted both read and write — so it had to be prompted per
node, gitignored, and kept out of the containers' `.env`.

Running [[ntfy]] on the orga node inverts the model: `deny-all` by default, `everyone:lab-*:wo`,
one reading account. The topic names stop being secret, which is the whole payoff — **the senders
need no credential at all**, so the alert target becomes ordinary registry data (`ntfy_alert_url`)
rendered into the systemd units, and three env-file keys disappear.

Two things make this a decision rather than a swap:

- **It accepts a new single point of failure to remove a third party.** If orga is down, no alert
  from any machine reaches anyone — pve's and media's included. The README says so in as many
  words, which is the right way to ship a trade-off.
- **The server's own state is declared, not preserved.** The admin account is re-applied from
  `.env` on every start, so `auth.db` holds nothing reproducible and `/srv/orga/ntfy` is left out
  of the backup on purpose. Compare [[Yuvomi]], whose database is the one thing that cannot be
  rebuilt — the same node now holds both a pet database and a deliberately disposable service.

The iOS carve-out is instructive too: `NTFY_UPSTREAM_BASE_URL` is the one setting that would leak
message metadata to `ntfy.sh`, it exists only so iPhones can wake, and it is omitted with the
consequence named. Self-hosting held exactly where it could be held.

## Pin everything, and never downwards (2026-12-11)

> `Chore/bump images (#3)` — *"Pin every image exactly; four tags floated until now."*

The forward-only lesson from the 2026-11-08 Jellyfin incident above was already written as a rule;
this commit finishes applying it. `seerr:latest`, `autopulse:latest`, `postgres:18-alpine` and
`traefik:v3.7` all moved to exact releases, closing a recorded finding
([[Home lab open questions]] 10) and the compose file's own `TODO (M4)`.

The reasoning attached to `autopulse` is the transferable part: upstream's `latest` is a build of
`main`, **not a release**, so "latest" was never the conservative choice it looks like. The commit
also records what it checked rather than only what it changed — that Immich v3.4.2's upstream
compose leaves the pg14 and Valkey digests untouched, and that gluetun was already current.

## Secrets move to a password manager, one per release (2026-12-11 → 12-18)

> `feat(secrets): Proton Pass plumbing, no secret migrated yet (#7)`

Nine secrets moved from interactive prompts into Proton Pass across nine releases. The shape of the
migration is the decision, more than the destination:

- **The mechanism shipped first, migrating nothing.** `#7` wired the whole resolver with
  `secret_refs` empty, so every secret was still prompted exactly as before. A reader of that commit
  can verify the plumbing without a single credential having moved.
- **Each secret was adopted in place.** The item was filled with the value already on the live node,
  so the release that switched it *changed no file on the node* — stated in commit body after commit
  body. The build confirms rather than converges, which makes each rung a no-op that either passes
  or stops.
- **The easy one went first on purpose:** the Jellyfin API key, described in its own commit as "the
  harmless one". The key whose loss is final — [[Yuvomi]]'s database key — went last, ninth.
- **The build compares and never rewrites.** A value already on a machine is never replaced from the
  store; a mismatch stops the play with nothing changed.

The genuinely instructive part is `24820c9`, which noticed that its own error message was dangerous.
The resolver told the operator to *"delete the `KEY=` line on the node to take the value from Proton
Pass"* — advice that destroys data for a password that encrypts rather than authenticates, since the
store's value would land under a data directory a different value created. The fix introduces
`secret_state_bound`, naming those keys and inverting the message: **the node is right, correct the
item.** A distinction between kinds of credential, drawn in code rather than trusted to memory.

Detail in [[Home lab secret management]]. The cost is recorded as [[Home lab open questions]] 25:
the lab traded "a human must remember nine secrets" for "one account must survive".

## Encrypt the backups, one archive per release, with a drill at each rung (2026-12-11 → 12-18)

> `feat(backup): age plumbing in both backup and restore scripts; no folder switched (#17)`

The NAS held `.env` files, database dumps and whole VM images in the clear. Every archive is now
encrypted with age to public keys only — and the rollout is the part worth preserving.

Each archive went `plain` → `dual` (the same bytes written twice, encrypted and not) → `enc`
(encrypted only, the plaintext built on the node's own disk and never shipped), **one folder per
release, with the restore drill required to pass while the folder sat in `dual`.** `dual` is what
makes the drill meaningful: the plaintext is still beside the ciphertext, from the same run, so the
identity drill can prove byte-for-byte equality rather than merely that *something* decrypts. The
commit bodies record the result per folder — *"The identity drill passed for each of them in
`dual`"* — which is the same instinct as the NFS arc above: say what was proven, not what was
attempted.

Three sub-decisions carry transferable reasoning:

- **Nodes encrypt; nodes never hold an identity.** No `age-keygen` is installed on a node, and the
  recipients file is refused if it contains a secret key *even inside a comment*. Decryption happens
  on the control machine, which streams archives node → age → node during a restore.
- **Upstream's age, not Debian's.** `age-keygen` 1.4 makes post-quantum keys by default and Debian
  13 ships 1.2.1, which cannot read them — this was *tried in a Debian 13 container* rather than
  assumed, and the nodes now get a checksum-pinned `/usr/local/bin/age` 1.4.0. A dependency decision
  taken because the default key format forced it.
- **Pruning counts nights, not files**, since in `dual` one night is two files and the old
  `MIN_KEEP 2` would have retained a single night. The kind of off-by-one that only shows up as
  "why is there one backup?" six weeks later.

The accepted cost is stated in the repo rather than discovered: the single identity lives in Proton
Pass and nowhere else, so **the archives are only as recoverable as that account**
([[Home lab open questions]] 25). Detail in [[Home lab backup encryption]].

## Toolchain churn, resolved by simplifying (2026-11-04)

Four commits in one day: `Declare the control-machine toolchain in a flake; drop the .pyenv hack`
→ `Trade the flake for a plain shell.nix` → `Remove the nix-shell environment`. Settled on plain
`pip install proxmoxer requests` + `ansible-galaxy collection install`.

An honest arc: reproducible-environment tooling was tried, judged not worth its complexity for a
single control machine, and removed. The final commit in the whole history is in the same spirit:
`chore: remove the docs folder and the changelog`.

## See also

[[Home lab]] · [[Media VM]] · [[Hermes VM]] · [[NetBird VM]] · [[Deck Lotus]] · [[Yuvomi]] ·
[[ntfy]] · [[Home lab secret management]] · [[Home lab backup encryption]] ·
[[Home lab open questions]] · [[Home lab repository]]
