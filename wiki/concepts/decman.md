---
title: decman
type: concept
created: 2026-12-04
updated: 2026-12-04
tags: [decman, arch-linux, declarative, configuration-management, tooling]
sources: [raw/clippings/2026-12-04-dotfiles-repo.md]
confidence: medium
---

A declarative configuration manager for Arch Linux
([kiviktnm/decman](https://github.com/kiviktnm/decman)), installed from the AUR. The tool Keven
uses to apply his [[Dotfiles]] to both personal machines.

The idea: describe the desired system state in **Python**, then let decman converge the machine to
it — packages, config files, systemd units, users. Roughly NixOS's model without NixOS, which is
exactly why it was chosen ([[NixOS to Arch migration]]).

## The model

A configuration is a Python file that appends `Module` instances to `decman.modules`. Each module
may declare:

| Mechanism | Purpose |
|---|---|
| `@pacman.packages` | packages from the official repos |
| `@aur.packages` | packages built from the AUR |
| `@systemd.units` | system units to enable |
| `@systemd.user_units` → `{user: {units}}` | per-user units |
| `decman.systemd.enabled_user_units` | alternative, module-level user-unit registration |
| `files()` → `{path: File}` | managed files, with `owner`/`permissions` |
| `directories()` → `{path: Directory}` | whole managed trees |
| `symlinks()` → `{path: target}` | managed symlinks |
| `on_enable` / `on_change` / `after_update` | hooks for imperative follow-up |

`File` takes either `source_file=` (copy from the repo) or `content=` (inline), which lets a module
generate small files without a separate source. The hooks matter because convergence alone can't
express everything — Keven's config uses `on_change` to re-run `locale-gen` and
`try-reload-or-restart sshd`, and `after_update` to tighten `~/.ssh` permissions.

decman **manages itself**: `base.py` lists `decman` as an AUR package, the same way
`nixos-rebuild` is part of NixOS.

## The defining behaviour

**decman removes packages that are not in the configuration.** The pacman and AUR plugins make the
installed set equal the declared set — anything else is removed or demoted to a dependency.

This is the whole value proposition and the whole operational cost: no configuration drift, no
mystery packages, but `pacman -S` is no longer available as a casual action. Review the plan
before each run.

## Gotchas learned the hard way

From the [[Dotfiles repository]]'s git history — seven commits on 2026-11-07 wrestling with the
user-unit API, including a revert and re-apply:

```
Add SSH agent module for automatic key management
Fix ssh_agent: use user_units_enabled instead of user_units
Fix ssh_agent: use user_units with dict return type
Fix ssh_agent: return dict for systemd.user_units
ssh-agent: enable socket to start agent on demand
ssh-agent: use decman.systemd.enabled_user_units instead of decorator   ← applied
Revert "ssh-agent: use decman.systemd.enabled_user_units instead of decorator"
ssh-agent: use decman.systemd.enabled_user_units instead of decorator   ← re-applied
ssh-agent: remove systemd.user_units decorator
```

The resolution, visible in the final code: **two mechanisms exist for user units and they are not
interchangeable.** `@systemd.user_units` is a decorator returning `dict[str, set[str]]` (used by
`dux.py` and `devtools.py`); `decman.systemd.enabled_user_units.setdefault(USER, set()).update({…})`
is a module-level mutation done in `__init__` (used by `ssh_agent.py`). Mixing them, or returning
the wrong shape, fails in ways the commit titles capture.

Two more operational constraints, both documented in Keven's README:

- **User units can only be enabled while that user's systemd instance is running.** decman must be
  run from a session where the user is logged in, or the enable silently does not happen.
- **AUR builds default to `/tmp`**, which is tmpfs. A large build tree (orca-slicer pulling all
  its dependencies) consumes RAM until the kernel kills the compiler. Fix:
  `decman.aur.build_dir = "/var/tmp/decman/build"`, set in both entry points.

## Assessment

`confidence: medium` on decman as a *tool* — everything here is inferred from Keven's
configuration and its history, not from decman's own documentation, which has not been ingested.
The behaviours described are observed in working code, but the API surface is almost certainly
larger than what one config exercises.

Worth noting the project is a small single-maintainer AUR package, which is a real
bus-factor consideration for a machine's entire configuration — though the mitigation is decent:
the config is plain Python and the files are plain files, so a migration away would be mechanical
rather than a rewrite.

## See also

[[Dotfiles]] · [[NixOS to Arch migration]] · [[Dotfiles repository]]
