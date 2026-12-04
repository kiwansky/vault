---
title: Dotfiles
type: project
created: 2026-12-04
updated: 2026-12-04
tags: [dotfiles, arch-linux, decman, niri, wayland, declarative]
sources: [raw/clippings/2026-12-04-dotfiles-repo.md]
confidence: high
---

Keven's workstation configuration: a **declarative Arch Linux setup** driven by
[[decman]], covering his two personal machines. Not a conventional dotfiles repo — it manages
packages, config files, services and users together, and it is a direct conversion of a previous
NixOS configuration ([[NixOS to Arch migration]]).

Source: [[Dotfiles repository]], cloned read-only at `/workspace/dotfiles`. 1,921 lines,
20 modules, 29 commits.

## The two machines

Both share every module in `modules/`; each has its own decman entry point.

| | `kyi-ws` | `kyi-nb` |
|---|---|---|
| Entry point | `kyi-ws.py` | `kyi-nb.py` |
| CPU / GPU | Intel + NVIDIA (`nvidia-open`) | AMD + AMD (`mesa`, `vulkan-radeon`) |
| Network | static wired `192.168.10.30/24` | DHCP / Wi-Fi via NetworkManager |
| Extras | `authorized_keys` (accepts kyi-nb's key), RTL8761BU dongle quirk | `power-profiles-daemon` |

`.30` sits deliberately outside the [[Home lab]]'s `lab_hosts` range, consistent with the
FRITZ!Box DHCP rule — these are household machines, not lab infrastructure.

**These are the lab's control machines.** `modules/devtools.py` installs `ansible` and
`python-proxmoxer`, which is exactly the control-machine toolchain [[Home lab]] requires. So the
lab is deployed *from* here.

## The desktop

A full Wayland stack, all declared:

- **niri** — scrolling-tiling Wayland compositor, with `xwayland-satellite` and the GNOME/GTK
  portals for screencast and file dialogs. Config is a 648-line `config.kdl`.
- **Dux Shell** (formerly DankMaterialShell/DMS) — the shell itself (`dms.service`), `dux-gop`
  for system monitoring, `matugen` for dynamic theming, `dux-search` as a launcher.
- **greetd** with the Dux greeter, which starts niri and the shell. Plus polkit and
  gnome-keyring (PAM-unlocked at login).
- **ghostty** terminal, **zsh** with oh-my-zsh (`lambda` theme, 10 000-line history).

The naming is confusing by inheritance, and the README says so: the project renamed DMS → Dux, but
the binary is still `dms` and the greeter is still `dms-greeter`, so both names appear throughout.

## Module shape

Each module is one Python class co-locating everything that function needs — pacman packages, AUR
packages, config files, systemd units, and hook methods (`on_enable`, `on_change`,
`after_update`). That is the NixOS module idea carried over intact, and it is the main reason the
conversion worked ([[NixOS to Arch migration]]).

Twenty modules: `base`, `users`, `networking`, `ssh`, `ssh_agent`, `bluetooth`, `audio`, `zsh`,
`niri`, `dux`, `greeter`, `ghostty`, `firefox`, `git`, `gaming`, `devtools`, `apps`, plus
`hardware/kyi_ws` and `hardware/kyi_nb`.

Module order in the entry point matters: `make_user_manager()` runs **first**, so files owned by
`kyi` can be installed on a fresh system before the user would otherwise exist.

## Operational rules that matter

**decman removes packages that are not in the configuration.** The README puts this in capitals,
and it is the single most important fact about living with this setup: `pacman -S` is effectively
forbidden. New software goes into a module, and the decman plan should be reviewed before each run
continues. This is the Nix guarantee preserved on Arch — convergence, not accumulation.

Other rules worth remembering:

- **AUR builds happen in `/var/tmp/decman/build`**, not the default `/tmp`, because a large build
  tree on tmpfs consumed RAM until the kernel killed the compiler.
- **decman can only enable user units while `kyi`'s systemd user instance is running** — so run
  it from a session where `kyi` is logged in, or `dms.service` and friends silently don't enable.
- **The installer owns the bootloader, disk layout and initramfs** (systemd-boot); decman does
  not touch them.
- **`files/niri/dms/*.kdl` is rewritten on every run**, so changes made in the DMS settings UI —
  dynamic theme colours, display layout — are lost. The README documents the escape hatch: remove
  the files from the repo and drop `outputs_kdl` from the niri module. Notably this was *also*
  true on NixOS (read-only store symlinks), so the behaviour was inherited deliberately rather
  than introduced.
- **Set the user password manually once** (`passwd kyi`) — it is deliberately not declared.

## Security posture

- **sshd accepts public keys only** — `10-key-only.conf` disables password auth. The `ssh` module
  additionally chmods `~/.ssh` to 0700 in `after_update`, because decman would otherwise create it
  with the umask default (0755); sshd tolerates that, but it shouldn't be world-readable.
  A careful touch.
- The README's warning is the right one: *"do not lock yourself out: add the key before you remove
  another."*
- **ssh-agent via systemd socket activation** (`ssh-agent.socket`), with `AddKeysToAgent yes` and
  `SSH_AUTH_SOCK` exported from `.zshrc`.
- **Firefox is managed by enterprise policy** (`/etc/firefox/policies/policies.json`): Proton Pass
  force-installed, and Firefox's own "offer to save logins" disabled — consistent with Keven using
  Proton as his password manager rather than the browser.
- **Rootless Docker**, see below.

## Rootless Docker

Documented better than most production setups. `dockerd` runs as a **systemd user unit of `kyi`** —
no root daemon, no `docker` group — with `DOCKER_HOST` pointed at
`$XDG_RUNTIME_DIR/docker.sock` from `.zshrc`, and a declared subuid/subgid range
(100000–165535) for container user mapping.

Two non-obvious decisions, both explained in the module's docstring:

- **`docker.service`, not `docker.socket`.** The rootless script does not use the listener systemd
  hands over, so under socket activation the first `docker` command after login hangs.
- **`docker-buildx` is required**, not optional: BuildKit is built into dockerd, but the CLI and
  compose only use it when the plugin is present — otherwise they fall back to the legacy builder,
  which rejects `RUN --mount`.

Consequences: containers stop at logout unless `loginctl enable-linger kyi` is set (deliberately
not declared), and rootless Docker can't publish ports below 1024 without
`net.ipv4.ip_unprivileged_port_start=0`.

## Hardware war story

`hardware/kyi_ws.py` loads the NVIDIA modules via `/etc/modules-load.d/` rather than leaving it to
udev, and the comment explains exactly why: greetd starts after `sysinit.target`, so the NVIDIA
DRM device must already exist. Without it, **niri bound to the firmware framebuffer (simpledrm),
which `nvidia-drm` removed about two seconds later — leaving the screen frozen on the boot
messages.** Precisely the sort of diagnosis that is painful to rediscover.

That NVIDIA GPU has a second consequence outside this repo: Bambu Studio won't run on `kyi-ws`
without manual fixes, and the AUR fork carrying a community NVIDIA fix was removed — which is
what moved Keven to OrcaSlicer ([[3D printing]]). Under [[decman]] an un-packageable workaround
is especially costly, since software has to be declarable rather than hand-patched.

Also here: the Realtek RTL8761BU Bluetooth dongle (`0bda:8771`) hangs after USB autosuspend and
gets reset by the kernel, killing scans — so autosuspend is disabled via `modprobe.d`.

## Known drift

The README's module table says the `apps` module installs **`bambu-studio (AUR)`**, but
`modules/apps.py` actually installs **`orca-slicer`** (plus `obsidian` and `signal-desktop`).
The git history shows the switch (`Remove Bambu Studio from AUR packages` →
`add orca-slicer-unstable-bin` → `build orca-slicer from source`), so the table is simply stale.
Relevant to [[3D printing]]: the slicer changed, and that table would mislead a future reader.

## See also

[[decman]] · [[NixOS to Arch migration]] · [[Dotfiles repository]] · [[Home lab]] ·
[[3D printing]] · [[About Keven]]
