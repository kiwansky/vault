---
source: git@github.com:kiwansky/dotfiles.git
kind: git repository (declarative Arch config, decman)
commit: 80f1b9371c4d65882fb8aa5b3e3a7d17ba96a440
commits_total: 29
retrieved: 2026-12-04
clone_path: /workspace/dotfiles (read-only deploy key)
secret_scan: clean - no credential-shaped files or content in the tree or anywhere in history;
  files/ssh/authorized_keys holds public keys only (public by design)
---

# dotfiles repository - provenance record

Read-only clone made 2026-12-04 at commit `80f1b9371c4d65882fb8aa5b3e3a7d17ba96a440`.
Records WHAT was read so the derived wiki pages stay auditable. Not a copy of the contents.

## File inventory (51 files)

```
.gitignore
README.md
files/firefox/policies.json
files/ghostty/config
files/git/config
files/greetd/config.toml
files/greetd/pam-greetd
files/locale.conf
files/locale.gen
files/modprobe/btusb.conf
files/modprobe/nvidia-modeset.conf
files/networkmanager/wired-static.nmconnection
files/niri/config.kdl
files/niri/dms/alttab.kdl
files/niri/dms/binds.kdl
files/niri/dms/colors.kdl
files/niri/dms/cursor.kdl
files/niri/dms/layout.kdl
files/niri/dms/windowrules.kdl
files/niri/dms/wpblur.kdl
files/niri/outputs-kyi-nb.kdl
files/niri/outputs-kyi-ws.kdl
files/pacman.conf
files/ssh/10-key-only.conf
files/ssh/authorized_keys
files/sudoers-wheel
files/vconsole.conf
files/zsh/zshrc
kyi-nb.py
kyi-ws.py
modules/__init__.py
modules/apps.py
modules/audio.py
modules/base.py
modules/bluetooth.py
modules/devtools.py
modules/dux.py
modules/firefox.py
modules/gaming.py
modules/ghostty.py
modules/git.py
modules/greeter.py
modules/hardware/__init__.py
modules/hardware/kyi_nb.py
modules/hardware/kyi_ws.py
modules/networking.py
modules/niri.py
modules/ssh.py
modules/ssh_agent.py
modules/users.py
modules/zsh.py
```

## Full commit history (newest first)

```
2026-12-04 apps: add obsidian
2026-11-24 README: document rootless Docker and the AUR build dir
2026-11-24 devtools: add rootless Docker
2026-11-24 apps: build orca-slicer from source, move AUR build dir off tmpfs
2026-11-09 hardware/kyi-ws: disable btusb autosuspend for the RTL8761BU dongle
2026-11-08 Remove opencode.json and update devtools.py
2026-11-08 Remove Bambu Studio from AUR packages
2026-11-08 feat(apps): add orca-slicer-unstable-bin AUR package
2026-11-07 fix: rename bambustudio-bin to bambu-studio for consistency
2026-11-07 ssh-agent: use decman.systemd.enabled_user_units for user-level socket
2026-11-07 ssh-agent: remove systemd.user_units decorator
2026-11-07 Revert "ssh-agent: use decman.systemd.enabled_user_units instead of decorator"
2026-11-07 ssh-agent: use decman.systemd.enabled_user_units instead of decorator
2026-11-07 zsh: set SSH_AUTH_SOCK for systemd socket activation
2026-11-07 ssh-agent: enable socket to start agent on demand
2026-11-07 Fix ssh_agent: return dict for systemd.user_units
2026-11-07 Fix ssh_agent: use user_units with dict return type
2026-11-07 Fix ssh_agent: use user_units_enabled instead of user_units
2026-11-07 Add SSH agent module for automatic key management
2026-11-07 kyi-nb: add authorized_keys for bidirectional SSH access
2026-11-07 Rename hardware modules to kyi_nb/kyi_ws so Python can import them
2026-11-07 Rename desktop to kyi-ws and notebook to kyi-nb
2026-11-07 Add desktop SSH key to authorized_keys
2026-11-07 Remove claude-code and mistral-vibe from devtools
2026-11-07 Add an ssh module: sshd at boot, key-only logins, notebook key on the desktop
2026-11-07 Add ansible, python-proxmoxer and mistral-vibe to the devtools module
2026-11-07 Load NVIDIA modules at boot so greetd starts after the DRM device exists
2026-11-04 Remove libva-mesa-driver, merged into mesa
2026-11-04 Convert NixOS configuration to decman setups for desktop and notebook
```
