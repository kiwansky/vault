---
title: Home lab secret management
type: concept
created: 2026-12-18
updated: 2026-12-18
tags: [home-lab, secrets, proton-pass, ansible, architecture]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

How the [[Home lab]] gets its secrets onto the machines, after the migration to **Proton Pass**
carried out across nine releases between 2026-12-11 and 2026-12-18 (commits `52b26fc`–`d96cab8`,
read at `00203f6`). Before it, every secret was either prompted interactively on each build or
generated on the node; there was no Ansible Vault and still isn't.

The governing idea: **the control machine reads secrets, the nodes only ever receive values.**

## The mechanism

`group_vars/all.yml` holds `secret_refs` — a map from a secret's key name to the Proton Pass item
that carries it, addressed by **Share ID and Item ID, never by name**, plus the field label. A key
listed there comes from the store and is *never* prompted; a key not listed keeps its prompt or its
generator. No node receives `pass-cli` or the token.

The resolver splits in two (refactored in `aff077d`): `tasks/pass-read.yml` reads a value from the
store — reference check, session, read, one retry after a fresh login, refusal of an empty or
unusable value — and `tasks/pass-resolve.yml` wraps it with the comparison against a `KEY=value`
file on a node.

**Four outcomes, and the fourth is the important one:**

| Node state | Result |
|---|---|
| value missing | written from the store |
| value equals the store | `changed=0`, nothing touched |
| value differs | **the play stops and nothing is changed** |
| no reference, or `-e pass_offline=true` | the prompt, as before |

**A value already on a machine is never rewritten.** That single rule is what makes the scheme safe
to run against a live lab: a build cannot silently replace a working credential with a stale one
from the store.

`pass-check.yml` runs **first** — in `homelab.yml`, in media's and orga's `configure.yml`, and
since `aff077d` in `proxmox/setup.yml` too, so an expired token stops the run before play 1 rather
than after the VM template is built. Every reference must yield its value before any machine is
touched. Nothing ever falls back to a prompt on failure: the build stops and names the reference.

`-e pass_offline=true` is the deliberate way around the store — it keeps whatever is on the
machines and prompts for what is missing.

## State-bound secrets: when the node is right and the store is wrong

The subtlest idea here, introduced in `24820c9`. The resolver's message for a differing value used
to end with *"or delete the `KEY=` line on the node to take the value from Proton Pass"*. For some
keys that advice **destroys data**: the store's value would be written under data that a different
value created.

So `secret_state_bound` names those keys and the data each belongs to:

- `POSTGRES_PASSWORD` — the autopulse database on media
- `IMMICH_DB_PASSWORD` — the Immich database on media
- `YUVOMI_DB_ENCRYPTION_KEY` — [[Yuvomi]]'s encrypted database on orga **and every backup of it**

For these the message says the **node** is right, tells the operator to correct the item, and
explicitly does not suggest deleting the line. Postgres takes its password only when it creates a
new cluster: on a rebuild the fresh cluster starts from the store's value, but under an existing
data directory the value must never change.

This is the distinction between a credential that authenticates and a credential that **decrypts**,
drawn in code rather than left to the operator's memory.

## The nine secrets, in the order they moved

Each rung was its own release, and most changed no file on a node — the item was filled with the
live value first and the build then merely confirmed it ("adopted in place").

| # | Secret | Item | Note |
|---|---|---|---|
| 1 | `JELLYFIN_API_KEY` | Jellyfin Media Backup | the harmless one, deliberately first; never prompted even before, since Jellyfin issues it |
| 2 | `IONOS_API_KEY` | IONOS API | one item serves both media and orga |
| 3 | `AUTOPULSE_AUTH_PASSWORD` | Autopulse | |
| 4 | `OPENVPN_USER` / `OPENVPN_PASSWORD` | Open VPN | two fields of one item; the registry is now where "this config has a login" is stated |
| 5 | `NAS_USER` / `NAS_PASSWORD` | NAS | both lines of `/etc/cifs-nas.cred` on media and orga; a password reference without a user reference is refused — the login is a pair |
| 6 | the same NAS login for **pve's backup storage** | NAS | no new item; compared via `pvesh` and the `password=` line, never rewritten from Ansible |
| 7 | `POSTGRES_PASSWORD` | Autopulse Postgres | first state-bound key |
| 8 | `IMMICH_DB_PASSWORD` | Immich Postgres | the item's user name is unused — `IMMICH_DB_USER` is no secret |
| 9 | `YUVOMI_DB_ENCRYPTION_KEY` | Yuvomi Database | the one whose loss is final; compare-only, no format check, never written in any state |

Two details worth keeping:

- **The IONOS probe (`ab95ee1`).** A wrong IONOS key surfaces nowhere until the wildcard
  certificate is due for renewal — up to two months later. `tasks/ionos-probe.yml` now asks IONOS
  from the node whether it accepts the key (a read of the zone list): 401/403 stops the play and
  names the file and status; no answer at all is a warning and the build continues. The key appears
  in no output and on no command line. This holds for a prompted key as much as a stored one.
- **A real bug caught in flight.** The first IONOS reference carried the Share ID that the
  *operator's own login* shows, not the one the lab's token sees; fixed in the same PR. Addressing
  by ID is more robust than by name but not free — the IDs are per-share, and the lab's viewer
  token inhabits a different share than the human does.

## What this bought, and what it cost

**Bought:** a full build no longer prompts for anything that a rebuild must not lose. The nine
secrets above survive a node rebuild without a human remembering to paste them back, which is
precisely the class of failure that made the media-rebuild checklist dangerous
([[Home lab open questions]] 3).

**Cost, and it is a real one:** Proton Pass became the keystone of every recovery path in the lab.
The token is a viewer-scope personal access token that **expires after at most a year**
(`pass_pat_expires`, with `pass-check.yml` warning 30 days ahead; renewed with
`pass-cli personal-access-token renew`, which invalidates the old one). Combined with the backup
identity living there too ([[Home lab backup encryption]]), losing access to the Proton account is
now closer to a disaster than losing the NAS. See [[Home lab open questions]] 25.

The repo is explicit about this rather than quiet, which is the right way to ship it — README
section 6 states in as many words that without the identity no encrypted archive can be restored.

## Testing

`tests/secret-scenarios.sh` grew to **1,734 lines** and runs every rule above against a fake
`pass-cli` on localhost only — it touches no lab machine and no Proton account. Notable for
including *lints that fail when the documentation and the registry disagree*: the per-secret source
table in the repo's `AGENTS.md` must match `secret_refs` at every commit, and `secret_state_bound`
must list exactly the state-bound rows of that table which say `pass://`. Documentation drift is
made a test failure rather than a matter of discipline — compare the untested drift recorded as
[[Home lab open questions]] 11.

## See also

[[Home lab]] · [[Home lab backup encryption]] · [[Home lab decisions]] ·
[[Home lab open questions]] · [[Home lab repository]] · [[Media VM]] · [[Yuvomi]]
