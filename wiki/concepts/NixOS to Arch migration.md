---
title: NixOS to Arch migration
type: concept
created: 2026-12-04
updated: 2026-12-04
tags: [nixos, arch-linux, decman, migration, declarative]
sources: [raw/clippings/2026-12-04-dotfiles-repo.md]
confidence: high
---

Keven moved his two personal machines from **NixOS to Arch Linux** while keeping a declarative
configuration, using [[decman]] instead of Nix. Committed 2026-11-04 as
`Convert NixOS configuration to decman setups for desktop and notebook` — the first real commit
in the [[Dotfiles repository]].

The old configuration lived in `/etc/nixos/`; the new one is [[Dotfiles]].

## What carried over

The **module shape** survived intact, and that is why the conversion worked. A NixOS module
co-locates packages, config and services for one concern; each decman module here does exactly
the same with a Python class. The mapping is explicit — the README carries a table pairing every
module to the NixOS option it replaces:

| decman module | replaced NixOS option |
|---|---|
| `base` | the implicit base system, `time.timeZone`, `i18n.*`, `networking.hostName` |
| `users` | `users.users.kyi` |
| `networking` | `networking.networkmanager`, static `eth0` |
| `bluetooth` | `hardware.bluetooth` |
| `zsh` | `programs.zsh` + home-manager `programs.zsh` |
| `niri` | `programs.niri` + home-manager `~/.config/niri` |
| `dux` | `programs.dms-shell`, `programs.dsearch` |
| `greeter` | `services.displayManager.dms-greeter`, `security.polkit`, gnome-keyring |
| `firefox` | `programs.firefox` policies |
| `gaming` | `programs.steam`, `boot.kernelModules` |
| `hardware/kyi_ws` | that machine's `hardware-configuration.nix` |

Note that **home-manager's role was absorbed too**: decman's `File(owner=USER)` handles user-level
dotfiles, so system and user configuration live in one tool rather than two.

## What changed by necessity

- **`boot.kernelModules` → `/etc/modules-load.d/`**, and this mattered: see the simpledrm/NVIDIA
  story in [[Dotfiles]]. NixOS's abstraction had been hiding a real ordering requirement.
- **`hardware.nvidia.modesetting` → `modprobe.d` options** written by hand.
- **`hardware.graphics.enable32Bit` → explicit `lib32-*` packages** plus the `[multilib]`
  repository enabled in a managed `pacman.conf`.
- **The `networkmanager` group doesn't exist on Arch** — NetworkManager is controlled through
  polkit and `wheel` membership instead.
- **The bootloader, disk layout and initramfs left the configuration entirely.** On NixOS these
  were declared; on Arch the installer owns them and decman does not touch them. A real reduction
  in what "declarative" covers.
- **The user password became a manual step** (`passwd kyi`).
- **Predictable interface names** meant the static wired profile had to match *any* wired
  interface rather than hardcoding `eth0`.
- **Rootless Docker had to be assembled by hand** from four packages plus a subuid range, where
  NixOS had `virtualisation.docker.rootless`. The result is well documented but noticeably more
  work ([[Dotfiles]]).

## Documented intentional differences

The README keeps an explicit list, which is good practice — it separates "not done yet" from
"deliberately not done":

- `XDG_CONFIG_HOME` export dropped — it was already the XDG default.
- `programs.steam.remotePlay.openFirewall` dropped — a stock Arch install runs no firewall, so
  there are no ports to open.
- `spawn-at-startup "waybar"` left in the niri config although waybar isn't installed (it wasn't
  on NixOS either) — a known no-op, flagged as removable.
- Hostnames became `kyi-ws`/`kyi-nb` rather than `nixos`.

## What was lost, and what was kept anyway

The honest trade: **atomic rollback is gone.** Nix generations let you boot the previous system;
decman converges in place with no equivalent. Nothing in the repo claims otherwise, and nothing
replaces it.

What survived: a single source of truth, reproducibility across two machines from shared modules,
and no configuration drift (enforced by decman removing undeclared packages).

One inherited quirk worth noting: the `files/niri/dms/*.kdl` files are rewritten on every run, so
UI-made changes are lost — **but that was equally true on NixOS**, where they were read-only store
symlinks. The limitation was carried over knowingly rather than introduced.

## See also

[[Dotfiles]] · [[decman]] · [[Dotfiles repository]]
