---
title: Dotfiles repository
type: source
created: 2026-12-04
updated: 2026-12-04
tags: [dotfiles, arch-linux, decman, source]
sources: [raw/clippings/2026-12-04-dotfiles-repo.md]
confidence: high
---

`git@github.com:kiwansky/dotfiles.git` — the declarative Arch Linux configuration for Keven's two
personal machines ([[Dotfiles]]). Read at commit `80f1b93` on 2026-12-04: 44 files,
1,921 lines, 29 commits (2026-11-04 → 2026-12-04).

Cloned read-only to `/workspace/dotfiles` with a dedicated deploy key, verified unable to push.
Refresh with `git -C /workspace/dotfiles pull --ff-only`.

## Secret scan: clean

Checked before reading for content, because dotfiles repos are a classic place for leaked
credentials:

- No credential-shaped filenames tracked (`.netrc`, `.pgpass`, private keys, `.env`, `.npmrc`, …).
- No credential-shaped content in the working tree — every grep hit was documentation or a
  *hardening* directive (`PasswordAuthentication no`).
- **Nothing sensitive ever added anywhere in history** (checked with
  `git log --all --diff-filter=A`).
- `files/ssh/authorized_keys` holds two ed25519 **public** keys, which are public by design.

Nothing had to be withheld from the vault.

## Structure

```
kyi-ws.py / kyi-nb.py   decman entry points, one per machine (65 lines each)
modules/                20 Python modules, one per concern
files/                  the actual config files / dotfiles
```

Largest files: `files/niri/config.kdl` (648 lines — the compositor config), then
`modules/devtools.py` and `modules/base.py` (~67 each). The whole thing is small and legible.

## Where to look for what

| Question | File |
|---|---|
| what a machine gets, and in what order | `kyi-ws.py` / `kyi-nb.py` |
| shared paths, the username | `modules/__init__.py` |
| packages, locale, sudo, pacman.conf | `modules/base.py` |
| rootless Docker, Ansible toolchain | `modules/devtools.py` |
| GPU, microcode, module load order | `modules/hardware/kyi_{ws,nb}.py` |
| desktop shell and compositor | `modules/dux.py`, `modules/niri.py` |
| the operational rules and warnings | `README.md` §"Important data" |

## Assessment

Reliable and primary — it is the configuration it describes. Quality is high for a personal
config: nearly every non-obvious line carries a comment explaining *why*, the README separates
intentional differences from omissions, and the hard-won fixes (NVIDIA module load order, the AUR
build dir, the Bluetooth dongle) are recorded where they apply rather than in a changelog.

Same house style as the [[Home lab]] repo: simplified English, justify-in-place comments, a
README that explains reasoning. The two repos are clearly by the same author with the same
conventions.

Two caveats for a future reader:

- **One stale table row.** The README says the `apps` module installs `bambu-studio`; the code
  installs `orca-slicer`. The history shows the switch; the table wasn't updated
  ([[Dotfiles]], [[3D printing]]).
- **decman behaviour here is observed, not documented.** [[decman]]'s own docs have not been
  ingested, so that page is `confidence: medium` — the API is certainly larger than what this
  config exercises.

## See also

[[Dotfiles]] · [[decman]] · [[NixOS to Arch migration]] · [[Home lab]]
