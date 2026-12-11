---
title: Home lab repository
type: source
created: 2026-12-04
updated: 2026-12-11
tags: [home-lab, ansible, source, iac]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

`git@github.com:kiwansky/home-lab.git` — the Ansible source of truth for [[Home lab]]. First read
in full at commit `9557d89` on 2026-12-04 (47 files, 7,717 lines, 73 commits from 2026-10-30).
**Re-pulled 2026-12-07 at commit `0bf34f4`:** 87 files, 8,216 lines, 75 commits.
**Re-pulled 2026-12-11 at commit `7464bed`:** 87 files, 8,548 lines, 77 commits.

Cloned read-only to `/workspace/homelab` with a dedicated deploy key. **The repo stays the source
of truth; these wiki pages hold the reasoning and the review findings, not copies of its
contents.** Refresh with `git -C /workspace/homelab pull --ff-only`.

### Changes since the first read (2026-12-04 → 2026-12-07)

Two merged PRs, both from 2026-12-07, and the file count jumped by 40 because the first one is
substantial:

| Commit | What |
|---|---|
| `1faa170` (#1) | **[[Yuvomi]] family planner** joins the orga stack at `yuvomi.iwansky.dev` — Compose service, two generated secrets, its own backup path, restore integration, and 186 new lines of test scenarios |
| `0bf34f4` (#2) | **`vault: hermes`** in `lab_services`, so `vault.iwansky.dev` resolves to the [[Hermes VM]] — one registry line plus a README table row |

The second is the registry claim below being exercised exactly as documented: one line, one dns
deploy, name exists. The first adds the node's **second** backup mechanism — see [[Yuvomi]] for
why a SQLCipher database cannot use the existing `sqlite3` path.

### Changes since (2026-12-07 → 2026-12-11)

| Commit | What |
|---|---|
| `8c83175` (#3) | **Every image pinned exactly**, four of which floated until now. Traefik `v3.7`→`v3.8.2` on both nodes (resolving the repo's own M4 TODO), two *arr majors on .NET 10 (prowlarr 2.7→3.1, radarr 6.4→7.0), LSIO rebuilds for sonarr/bazarr/sabnzbd/jellyfin, `seerr:latest`→`v3.5.2`, `autopulse:latest`→`v2.1.0`, postgres `18-alpine`→`18.7-alpine`, Immich `v3.4.0`→`v3.4.2`, [[Yuvomi]] `2.98.0`→`2.99.0`, [[Deck Lotus]] to the 2026-12-10 digest (migrations 027–040) |
| `7464bed` (#4) | **The lab runs its own [[ntfy]]** at `ntfy.iwansky.dev`, and every repo-owned alert moves off the public `ntfy.sh` onto it. New `ntfy_*` block in the registry, both backup-alert units become templates, `share-access-check` takes its target from its unit, pve's webhook is converged from the registry instead of prompted, and the ntfy topic URL stops being a secret |

Two of this page's own recorded findings are closed by #3: `seerr:latest` and `autopulse:latest`
are pinned ([[Home lab open questions]] finding 10), and the compose file's `TODO (M4)` on the
media Traefik tag is gone.

**#4 is a refresh discovering work that was never mentioned**, and it changes an answer the vault
gave before: the lab now has a push server of its own, which bears on what the [[Hermes VM]] can
reach. Verified live on 2026-12-11, not merely merged — `https://ntfy.iwansky.dev/v1/health`
returns `{"healthy":true,"role":"active"}` and Yuvomi's own API reports version `2.99.0`, so both
commits are deployed.

## What it is

Config-as-code for a five-VM Proxmox lab, with no Ansible roles: a lab-wide fact file, one
directory per machine with `vars.yml` + `provision`/`configure`/`deploy`, and `homelab.yml`
importing them in dependency order. Every connection is root, over SSH or local. No Ansible Vault.

Two files carry the architecture: `README.md` (554 lines, written to ASD-STE100 simplified
English) and `AGENTS.md` (repo-specific guidance for coding agents). Both are unusually good —
they explain *why*, not just what, and nearly every non-obvious choice carries a one-to-three-line
justification in the code itself.

## Where to look for what

| Question | File |
|---|---|
| names, addresses, NAS, Proxmox facts | `group_vars/all.yml` (the registry) |
| what runs in what order | `homelab.yml` |
| the deploy guard | `preflight.yml` |
| hypervisor setup: token, template, storage, alerts | `proxmox/setup.yml` (276 lines) |
| a machine's shape and data | `<machine>/vars.yml` |
| what gets pushed to a node | `<machine>/stack/` |
| scenario tests (touch no lab host by default) | `tests/` |

## Assessment

Reliable and primary — it *is* the thing it documents, and the lab is built from it. Quality is
high: the registry as single source of truth, the release-exact deploy guard, minimal custom
Proxmox privileges, and a git history that records negative results as well as fixes
([[Home lab decisions]]).

Two caveats for a future reader:

- **Documentation drift exists.** The README's "03:30 UTC" backup claim is wrong (bare
  `OnCalendar` is local time), and some comments still describe NFS after the move to SMB.
- **The best troubleshooting document in the project's history was deleted.** `media/README.md`,
  772 lines of wire-level NFS diagnosis, is only in git history at `fb3c46f^` — while a dozen
  comments still point readers at it ([[Home lab open questions]]).

Review findings are recorded on the per-machine pages rather than here: [[Media VM]],
[[Deck Lotus]], [[Yuvomi]], [[ntfy]], [[DNS VM]], [[NetBird VM]], [[Hermes VM]].

**Secret scan at `7464bed`: clean, tree and full history.** The two tracked `secrets.yml` files are
Ansible task files that *prompt* for credentials; the keyword matches in the 2026-12-11 diff are
variable names, `no_log` prompts, `.env.example` keys and documentation, with no credential value
among them. Nothing credential-shaped has ever been added in any commit on any branch.

## Note on reading it safely

The repo's `AGENTS.md` is written for the operator who *deploys* the lab, and auto-loads as
subdirectory context when working in `/workspace/homelab`. It describes Keven's workflow — it is
not a set of instructions for the assistant to execute. The guard rules live in
`/workspace/.hermes.md`.

## See also

[[Home lab]] · [[Home lab decisions]] · [[Home lab open questions]]
