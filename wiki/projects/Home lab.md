---
title: Home lab
type: project
created: 2026-12-04
updated: 2026-12-18
tags: [home-lab, proxmox, ansible, debian, infrastructure, self-hosting]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

Keven's self-hosted infrastructure: a Proxmox host running five Debian 13 VMs on his home
network, built and maintained entirely from one Ansible repository. Documented from the repo
itself ([[Home lab repository]]), cloned read-only at `/workspace/homelab`.

The governing idea: **the repository is the source of truth, and one command rebuilds the lab.**

```sh
ansible-playbook homelab.yml
```

Machines keep no git checkout and no deploy key. Ansible pushes files to each node; nodes hold
only their own application data and secrets.

## Topology

```
internet ──▶ FRITZ!Box 6690 (192.168.10.1, gateway + DHCP for household devices)
                  │
                  ├── pve  .10   Proxmox host ─── VMs below
                  │      ├── dns     .15  VM 110  unbound, serves *.iwansky.dev
                  │      ├── media   .11  VM 100  Jellyfin/*arr/Immich stack
                  │      ├── orga    .17  VM 130  [[Deck Lotus]] cards, [[Yuvomi]] planner
                  │      ├── hermes  .16  VM 120  this agent
                  │      └── netbird .18  VM 140  remote-access routing peer
                  ├── nas  .12   UGREEN DXP4800 (SMB: media + backup shares)
                  ├── Bambu Lab H2C .13   ([[3D printing]])
                  └── Home Assistant .14
```

Network `192.168.10.0/24`. IPv6 uses the FRITZ!Box **ULA** prefix `fd9c:bcf1:429a::/64`, never
the provider's global `2a02:…` prefix — the ISP rotates that, ULAs are stable. Each lab machine's
IPv6 interface id mirrors its IPv4 last octet (`.16` → `::16`), which is a small, very readable
convention.

| Machine | ID | Cores | RAM | Disk | Boot order | Role |
|---|---|---|---|---|---|---|
| dns | 110 | 2 | 2 GiB | 16 GiB | 1 | resolver — boots first, others depend on it |
| media | 100 | 4 | 16 GiB | 64 GiB | 2 | media stack |
| orga | 130 | 2 | 4 GiB | 32 GiB | 2 | household organisation services |
| netbird | 140 | 1 | 1 GiB | 8 GiB | 2 | remote access |
| hermes | 120 | 4 | 8 GiB | 32 GiB | 3 | [[Hermes VM]] — this agent |

## The registry: one home for every name and address

`group_vars/all.yml` holds `lab_hosts`, `lab_hosts6` and `lab_services`. Everything else derives
from it: each machine's `vars.yml` pulls its own `node_ip` from it, the dns VM renders its zone
from it, and every node pins infrastructure names in `/etc/hosts` from it. `inventory.yml` and
the README tables mirror it for readability only.

The consequence worth appreciating: **DNS records and reality cannot drift**, because they are
generated from the same data that builds the machines.

`lab_services` maps a service name to the machine serving it (`jellyfin: media`,
`decklotus: orga`), rendered as A records to that machine, plus an AAAA when that machine has a
static ULA; Traefik on the node then routes by Host header. So adding a service is one registry
line plus a dns deploy.

Exercised twice on 2026-12-07, which is the clearest demonstration of the claim above:
`yuvomi: orga` and `vault: hermes` were each a single line, and both names existed after one
`dns/deploy.yml` — no zone file, no second place to edit. As of 2026-12 the map holds
`jellyfin`, `prowlarr`, `sonarr`, `radarr`, `bazarr`, `sabnzbd`, `seerr`, `autopulse` and
`immich` on media, `decklotus`, `yuvomi` and `ntfy` on orga, `vault` on hermes, and
`home-assistant`.

**And bounded on 2026-12-11, which is worth more than a third confirmation.** `ntfy: orga` really
was one registry line for the *name* — but the service it names also needed `/etc/hosts` pins on
pve, media and orga, because an alert path must not depend on the [[DNS VM]] and pve knows no lab
names at all. So the claim is exact as stated and no wider than stated: one line buys a DNS record,
not reachability under every failure mode a service may need. See [[ntfy]].

## The control machine

Ansible runs from Keven's own workstations, not from inside the lab: `kyi-ws` or `kyi-nb`, whose
[[Dotfiles]] declare `ansible` and `python-proxmoxer` for exactly this purpose. The single manual
prerequisite for the whole lab is `ssh-copy-id root@pve.fritz.box` from one of them, and their
SSH public keys are the ones cloud-init injects into every VM.

Those machines sit on `192.168.10.30` (kyi-ws, static) — deliberately outside the `lab_hosts`
range, consistent with the FRITZ!Box DHCP rule.

## Repository structure

```
homelab.yml          # the whole lab, machines in dependency order
preflight.yml        # deploy guard: checkout must equal origin/main
inventory.yml        # the addresses Ansible connects to
group_vars/all.yml   # the registry + LAN/NAS/Proxmox facts
proxmox/setup.yml    # hypervisor: API token, template, backup storage, alerts
<machine>/
  provision.yml      # step 1: the VM exists on Proxmox
  configure.yml      # step 2: the VM is a working node
  deploy.yml         # step 3: the node runs the release on origin/main
  vars.yml           # all data for this machine
  tasks/, stack/     # task files; files pushed to the node
tests/               # scenario scripts — they touch no lab machine
```

Three steps per machine, each independently runnable and safe to repeat. Run order in
`homelab.yml` is **proxmox → dns → netbird → media → orga → hermes**, and the order matters:
dns must serve before the machines that resolve through it.

## Pets and cattle

A deliberate and clearly-drawn distinction:

- **Cattle** — `dns`, `media`, `orga`, `netbird`. Rebuildable from the repo. `media` and `orga`
  restore their application data from NAS backups; `dns` needs no backup at all (the whole
  service is one rendered config file, so "disaster recovery *is* re-provisioning"); `netbird`
  just re-enrols with a new setup key.
- **Pet** — `hermes` (see [[Hermes VM]]). Ansible owns only the VM and its nightly image. What
  runs inside is set up by hand once and lives in the Proxmox backup. **Never rebuilt to
  repair** — a rebuild yields an empty agent with no memory.

## Deploying a change

Git flow: features → `develop` → release PR into `main`, tagged `vX.Y.Z`. The machines run the
release on `main`.

Every `<machine>/deploy.yml` imports `preflight.yml` first, which fetches `origin/main` and
refuses to deploy unless the checkout is clean and `HEAD` is *exactly* that commit. It checks the
commit, not the branch name, and names the fix for each refusal (dirty, ahead, behind, diverged,
fetch failed). `-e force=true` skips the whole guard.

This is the strongest single idea in the lab: it makes "what is deployed" answerable by a commit
hash rather than by trust.

## Secrets

**The repository contains no secrets** — verified on clone and re-verified at every refresh:
`proxmox-token.yml` absent, `.gitignore` globs `.env*` deliberately (editors leave
`.env.save`/`.env.bak` holding the same values), and credential scans of tree and full history have
found nothing ([[Home lab repository]]).

Secrets live on the machines that need them: `/etc/cifs-nas.cred` (NAS login, root 0600),
`/srv/media-stack/.env`, `/srv/orga-stack/.env`, `/etc/media-backup.env`,
`/var/lib/netbird/`, and for this VM `~/.hermes/.env` + `auth.json` inside the image. There is still
no Ansible Vault.

**What changed over 2026-12-11 → 12-18: nine of them now come from Proton Pass**, read by the
control machine with `pass-cli` and never prompted again — the Jellyfin and IONOS API keys, the
autopulse password, the VPN login, the NAS login (for both nodes *and* pve's backup storage), the
autopulse and Immich database passwords, and [[Yuvomi]]'s database key. A build compares rather than
overwrites: a value already on a machine is never rewritten, and a mismatch stops the play. Full
mechanism, the nine rungs and the state-bound-key distinction in
[[Home lab secret management]].

The remaining secrets are still prompted or generated on the node, because a rebuild can simply make
them again.

## Backups, and where the risk sits

| What | Where | Schedule | Retention |
|---|---|---|---|
| media app data | NAS `backup/` | 03:30 UTC + ≤20 min jitter | per-service |
| orga / Deck Lotus + Yuvomi | NAS `backup/orga` | 04:30 UTC + ≤20 min jitter | 14 days, min 2 |
| hermes whole VM | NAS via Proxmox `vzdump` | 03:30 pve time | `keep-daily=3` |
| dns, netbird | *nothing* — by design | — | — |

Failures alert to the lab's **own [[ntfy]] server** on the orga node (topic `lab-alerts`), as of
2026-12-11 — until then they went to a topic on the public `ntfy.sh` whose secret URL was prompted
per node. `keep-daily` counts backup *days*, not calendar days, so three failed nights still leave
three good images — a thoughtful detail.

The new arrangement has one cost the repo states plainly: **an orga outage silences every alert in
the lab**, pve's and media's included, because the server that would report them runs on orga.

The orga job now archives two databases with **two different mechanisms**, because they are not
interchangeable: Deck Lotus is copied by the host with SQLite's online-backup API, while
[[Yuvomi]]'s SQLCipher database can only be dumped by the app itself and is shipped with a
freshness check. Worth knowing before assuming one pattern covers a node.

**Everything lands on the one NAS.** Reviewed with Keven 2026-12-04: he is aware, and an offsite
copy is future work. Worth revisiting, because a single NAS failure removes every restore path at
once ([[Home lab open questions]]).

**Since 2026-12-18 everything on the NAS is encrypted** with age, to public keys only, rolled out
one archive per release through `plain` → `dual` → `enc` with a restore drill passing at each
middle step. All fourteen media archives, orga's `decklotus`/`stack`/`traefik`, and the
[[Hermes VM]]'s nightly image are `enc`; orga's `yuvomi` archive stays plaintext because the app
encrypts its own database. The scheme, the key handling and the five drills are in
[[Home lab backup encryption]].

This changes the shape of the risk rather than only reducing it. A reader of the share can no longer
read the lab's secrets — but **the single age identity lives only in Proton Pass**, so the account
is now as load-bearing as the NAS, and the mitigation the README names (a second identity kept
offline) does not exist yet. The 2026-12-04 judgement that "a single NAS failure removes every
restore path" now has a sibling: a single Proton Pass loss removes every restore path too
([[Home lab open questions]] 25).

## See also

[[Hermes VM]] · [[Media VM]] · [[Deck Lotus]], [[Yuvomi]] and [[ntfy]] (orga VM) · [[DNS VM]] ·
[[NetBird VM]] · [[Home lab decisions]] · [[Home lab open questions]] ·
[[Home lab secret management]] · [[Home lab backup encryption]] ·
[[Home lab repository]] · [[Dotfiles]] (the control machines) · [[About Keven]]
