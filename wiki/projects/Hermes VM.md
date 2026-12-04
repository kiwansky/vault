---
title: Hermes VM
type: project
created: 2026-12-04
updated: 2026-12-04
tags: [home-lab, hermes, agent, proxmox-backup, pet]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

The machine this assistant runs on: VM 120, `192.168.10.16` / `::16`, 4 cores / 8 GiB / 32 GiB,
Debian 13, `hermes.iwansky.dev`. Part of the [[Home lab]], and its only **pet**.

## Why it is a pet

Every other machine is rebuildable from the Ansible repo. This one is not, because its value *is*
its accumulated state: memory, skills, session history, `auth.json`, the configured cron jobs. A
rebuild yields an empty agent.

So the split is deliberate and unusual:

- **Ansible owns**: the registry entry, the VM (ID 120, static addressing via cloud-init,
  `agent: enabled=1`, boot order 3 — explicitly "not load-bearing"), and the nightly backup job.
  It has **only `provision.yml`** — no configure, no deploy.
- **Manual, once** (README 4.6): prerequisites, the unprivileged `hermes` user with passwordless
  sudo and lingering, the installer, the setup wizard, the gateway service.

The repo's warning is in capitals, and correct: **do not rebuild this VM to repair it.** Restore
the image instead.

```sh
qm stop 120
qmrestore nas-backup:backup/vzdump-qemu-120-<timestamp>.vma.zst 120 --force
qm start 120
```

The same restore is the documented rollback after a bad `hermes update`.

## The nightly image

Job `hermes-nightly`, 03:30 pve time, **snapshot mode with guest-agent freeze**, zstd, to the
`nas-backup` CIFS storage on the NAS. `qemu-guest-agent` is load-bearing here — it is what lets
the snapshot freeze the filesystem for a consistent image, which is why it's a manual
prerequisite on a new VM.

Retention `keep-daily=3`, and the semantics are thoughtful: it counts **backup days, not calendar
days**, so three failed nights in a row still leave the last three good images.

The job is created and converged with `pvesh` over SSH as root on pve, not via the API token.

Reviewed with Keven 2026-12-04: three days' retention is accepted for now.

One review finding: the converge step runs `pvesh set` with the full option block including
`--enabled 1` under `changed_when: false`. That is intentional for GUI drift, but it means an
operator who disables the nightly job for a maintenance window gets it silently re-enabled by any
converge run, with no output saying so.

## Security posture

The `hermes` account has **no password and no SSH access** — reach it with `su - hermes` as root —
but **passwordless sudo on purpose**, so the agent can administer its own VM. Hermes asks for
approval before a `sudo` command and never puts `sudo` on a permanent allowlist.

The repo is clear-eyed that *"the messaging allowlists are the only perimeter"* in front of a bot
with a terminal.

Current state as of 2026-12-04, after migrating off Docker Compose: `terminal.backend` is
`local`, so the agent's shell runs directly on this VM — which can reach `pve:22`. Setting
`terminal.backend: docker` would restore a sandbox boundary at the cost of the agent's ability to
manage this host. Noted in `/workspace/native-deployment.md`; an open decision
([[Home lab open questions]]).

## What actually runs inside

Documented separately in `/workspace/native-deployment.md` (the runbook): `traefik.service`
(system) fronting `hermes-webui.service` and `hermes-gateway.service` (user units, linger
enabled). The vault itself lives at `/workspace/brain` and pushes to a private GitHub repo, so
**the vault is the one part of this VM that is not solely dependent on the nightly image**.

## See also

[[Home lab]] · [[Home lab decisions]] · [[Home lab open questions]] · [[About Keven]]
