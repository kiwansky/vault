---
title: Hermes VM
type: project
created: 2026-12-04
updated: 2026-12-29
tags: [home-lab, hermes, agent, proxmox-backup, pet, capacity]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

The machine this assistant runs on: VM 120, `192.168.10.16` / `::16`, 4 cores / 8 GiB / 32 GiB,
Debian 13, `hermes.iwansky.dev` — and since 2026-12-07 also `vault.iwansky.dev`, the
[[Vault dashboard]]'s own name. Part of the [[Home lab]], and its only **pet**.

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

### Since 2026-12-18 the image leaves pve encrypted, and that changes this VM's recovery

`vzdump` cannot encrypt to a file storage, so the nightly job was restructured (`661ab0f`,
`00203f6`): it now writes the image to **pve's own disk** and calls a hook
(`proxmox/files/vzdump-ship.sh`) that brings it to the NAS. VM 120's mode is `enc`, so **only
`<name>.age` reaches the share**. A failed copy or encryption makes the backup *fail*, with PVE's
alert — the right call, since a silent fallback to plaintext would defeat it.

What this means concretely for restoring this machine:

- The `qmrestore` recipe above **no longer works directly against the NAS copy.** An encrypted image
  must first be brought back onto pve's disk with `proxmox/image-fetch.sh`, which needs the age
  identity — and that identity lives only in Proton Pass ([[Home lab backup encryption]]).
- **pve keeps two plaintext days on its own disk.** Those are the only copies restorable without the
  identity, and they are on the same host whose failure would be the reason to restore.
- `tests/hermes-image-drill.sh` restores the encrypted image as a VM **with no network card**, which
  is the correct precaution: a second live copy of this agent would otherwise come up with the same
  credentials and start acting.

So the image is better protected at rest and marginally harder to recover, and the recovery now has
a dependency that is neither in the lab nor on the NAS. The mitigating fact is unchanged and worth
restating: **the vault at `/workspace/brain` pushes to a private GitHub repo**, so the knowledge this
agent accumulates does not depend on the image at all — only its configuration, auth and session
history do.

One review finding: the converge step runs `pvesh set` with the full option block including
`--enabled 1` under `changed_when: false`. That is intentional for GUI drift, but it means an
operator who disables the nightly job for a maintenance window gets it silently re-enabled by any
converge run, with no output saying so.

## Capacity: measured 2026-12-07, no expansion warranted yet

Keven asked whether RAM and storage should be grown. Measured on the running VM:

| Resource | Allocated | In use | Headroom |
|---|---|---|---|
| RAM | 8 GiB | 2.1 GiB (plus 1.8 GiB buff/cache) | 5.7 GiB available |
| Disk | 32 GiB | 9.9 GiB | 21 GiB free, 33 % used |

Load average was 0.02 after nearly 10 hours of uptime. **Neither resource is a constraint**, so
growing either would be changing a number without a problem behind it.

The disk's composition matters more than its total, because most of it is fixed cost rather than
growth: `/usr` 2.2 GiB of OS, Docker 1.6 GiB (the self-hosted Honcho stack's images), `.hermes`
3.8 GiB —
of which tools 1.5 GiB, cache 873 MiB, the agent itself 763 MiB. The filesystem was created
2026-11-03, so 9.9 GiB covers roughly five weeks *including* that one-off base. About 1.9 GiB is
reclaimable today without touching the VM at all: 766 MiB of Docker build cache, the agent cache,
and 262 MiB of apt cache.

**The real finding is not size — it is that the VM has no swap at all.** With 8 GiB and a spiky
workload (a Chromium instance for the browser tool, parallel subagents, Honcho's deriver), a spike
has nothing to degrade into and the kernel OOM-kills instead. That is a reliability gap a small
swap file or zram closes for free, and it is worth more than extra RAM at this utilisation.

Two mechanical facts about changing the shape, read off `hermes/provision.yml` on 2026-12-07:

- **`vm_memory_mb` does converge.** The "Apply VM config" task runs with `update: true`
  unconditionally, so editing `hermes/vars.yml` and re-running `provision.yml` writes the new
  memory. The VM still needs a stop/start to see it — no memory hotplug or ballooning is
  configured.
- **`vm_disk_size` does *not* converge.** The "Grow the system disk" task is gated on
  `when: vm_clone.changed`, so it only ever runs on the initial clone. Raising that value in
  `vars.yml` on an existing VM changes nothing, silently — a later disk increase is a manual
  `qm resize` plus a filesystem grow inside the guest, or a change to that condition. Worth knowing
  *before* the day the disk is actually full.

Growing the disk also enlarges every nightly `vzdump` image on the NAS, against `keep-daily=3`.

Revisit when available RAM under normal load drops below roughly 1.5 GiB, or the disk passes about
70 % (~22 GiB used) — whichever comes first. A disk-usage alert would make that trigger fire on its
own rather than being noticed late.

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
(system) fronting `hermes-webui.service`, `hermes-gateway.service` and
`vault-dashboard.service` (user units, linger enabled). The vault itself lives at
`/workspace/brain` and pushes to a private GitHub repo, so **the vault is the one part of this VM
that is not solely dependent on the nightly image**.

**Two names point here, and the distinction matters.** `hermes.iwansky.dev` is the WebUI, with
the [[Vault dashboard]] also mounted under `/vault`; `vault.iwansky.dev` is the dashboard on its
own origin, served at the root. The second name exists because the WebUI's service worker takes
the whole origin as its scope and prevents the browser's password dialog from ever appearing —
a separate origin has no such worker. `lab_services` gained `vault: hermes` in home-lab commit
`0bf34f4`; **the Traefik route and the application's per-host mount are not Ansible-managed**,
because this VM's interior is manual by design, so they live only in the nightly image and in the
runbook.

## A push channel became technically possible on 2026-12-11

Until now this agent has had **no way to reach Keven unprompted** — no Telegram, Discord, Slack,
mail or notification transport is configured, so everything it produces waits in the WebUI or on
disk until he opens it. That is why nothing here ever promises a notification, and why the morning
brief is on demand rather than scheduled.

The [[ntfy]] rollout changes what is *possible*, and nothing yet about what is *configured*:

- The server is **reachable from this VM** — `ntfy.iwansky.dev` resolves to `fd9c:bcf1:429a::17`
  and its health endpoint answers, checked 2026-12-11.
- Its ACL is `everyone:lab-*:wo`, so publishing to a `lab-*` topic **requires no credential**. No
  token would have to be issued or stored for this to work.
- **An actual publish from here has not been attempted**, deliberately: a message to a subscribed
  topic buzzes his phone, which is not something to try unannounced. So "Hermes could notify him"
  is a reading of the configuration, not a verified capability.

Two caveats that survive even if it is wired up. Delivery depends on the orga node being up
([[Home lab open questions]] 20) — but **not** on an unverified subscription any more: Keven tested
the alert chain on 2026-12-11 and the message reached his phone, so the receiving half of a
hypothetical Hermes push is already known to work. Nothing about this is Ansible-managed on this VM
— like the Traefik route above, any sender would live only in the image and the runbook.

### Reminders were [[Yuvomi]]'s job — and that leaves a hole on 2026-12-29

On 2026-12-11 Yuvomi gained a notification channel to `lab-family`, so task and appointment
reminders reached his phone from the system that owned those records. That settled a boundary
rather than merely adding a feature: this agent read those records and must not also remind him
about them, or one reminder arrives twice from two sources — exactly the duplication the
single-source rule existed to remove (schema, *Records versus reasoning*).

**Yuvomi is retired as of 2026-12-29, so those reminders stop, and nothing replaces them.** The
household records themselves were discarded on his decision (only the four open tasks were kept,
as prose in `inbox.md`). Stated plainly because it is a capability that silently disappears: there
is no task or appointment reminder reaching his phone any more, from any system. Hermes cannot
step in — the argument below still holds, and a reminder needs a record to fire from, which no
longer exists. If he wants that back it is a new decision about where household records live, not
a notification setting.

So the useful remainder for a Hermes topic is narrow, and it is **failure states of things only
this VM knows about**: a cron job that errored, a vault push that stopped working. Not briefs, not
recaps, not logged measurements — he abandoned fixed-hour briefs on 2026-12-08 precisely because a
scheduled summary goes stale, and a push carrying one would repeat that mistake with a vibration
attached. The honest limit: `OnFailure=` catches a job that *crashed*, never one that never
started, and an absence check on this VM cannot be run *by* this VM.

## See also

[[Home lab]] · [[Vault dashboard]] · [[ntfy]] · [[Home lab decisions]] ·
[[Home lab backup encryption]] · [[Home lab open questions]] · [[About Keven]]
