---
source: git@github.com:kiwansky/home-lab.git
kind: git repository (Ansible IaC)
commit: 9557d89d9ededdbca4a567b21a714145b29c1cc6
commits_total: 73
retrieved: 2026-12-04
clone_path: /workspace/homelab (read-only deploy key)
note: Source of truth for Keven's home lab. No secrets in the repo (verified on clone).
---

# home-lab repository — provenance record

Read-only clone made 2026-12-04 at commit `9557d89d9ededdbca4a567b21a714145b29c1cc6`.
This file records WHAT was read, so the wiki pages derived from it stay auditable.
The repository itself is the living source of truth; this is not a copy of its contents.

## File inventory (87 files)

```
.gitignore
AGENTS.md
README.md
ansible.cfg
dns/configure.yml
dns/deploy.yml
dns/provision.yml
dns/stack/unbound-lab.conf.j2
dns/tasks/base.yml
dns/tasks/deploy-files.yml
dns/vars.yml
group_vars/all.yml
hermes/provision.yml
hermes/vars.yml
homelab.yml
inventory.yml
media/configure.yml
media/deploy.yml
media/provision.yml
media/stack/.env.example
media/stack/docker-compose.yml
media/stack/media-backup.env.example
media/stack/scripts/backup.sh
media/stack/scripts/restore.sh
media/stack/scripts/share-access-check.sh
media/stack/systemd/docker.service.d/nas-media.conf
media/stack/systemd/media-backup-alert.service
media/stack/systemd/media-backup.service.j2
media/stack/systemd/media-backup.timer
media/stack/systemd/mnt-nas-backup.automount
media/stack/systemd/mnt-nas-backup.mount.j2
media/stack/systemd/mnt-nas-media.automount
media/stack/systemd/mnt-nas-media.mount.j2
media/stack/systemd/share-access-check.service.j2
media/stack/systemd/share-access-check.timer
media/stack/traefik/dynamic/middlewares.yml
media/stack/traefik/dynamic/sabnzbd-fileprovider.yml.disabled
media/stack/traefik/dynamic/tls.yml
media/tasks/base.yml
media/tasks/deploy-files.yml
media/tasks/media-user.yml
media/tasks/nas-mounts.yml
media/tasks/restore.yml
media/tasks/secret-prompt.yml
media/tasks/secrets.yml
media/tasks/skeleton.yml
media/tasks/stack.yml
media/tasks/units.yml
media/vars.yml
netbird/configure.yml
netbird/provision.yml
netbird/tasks/base.yml
netbird/tasks/netbird.yml
netbird/vars.yml
orga/configure.yml
orga/deploy.yml
orga/provision.yml
orga/stack/.env.example
orga/stack/docker-compose.yml
orga/stack/orga-backup.env.example
orga/stack/scripts/backup.sh
orga/stack/scripts/restore.sh
orga/stack/systemd/mnt-nas-backup.automount
orga/stack/systemd/mnt-nas-backup.mount.j2
orga/stack/systemd/orga-backup-alert.service
orga/stack/systemd/orga-backup.service.j2
orga/stack/systemd/orga-backup.timer
orga/stack/traefik/dynamic/tls.yml
orga/tasks/base.yml
orga/tasks/deploy-files.yml
orga/tasks/nas-mount.yml
orga/tasks/orga-user.yml
orga/tasks/restore.yml
orga/tasks/secret-prompt.yml
orga/tasks/secrets.yml
orga/tasks/skeleton.yml
orga/tasks/stack.yml
orga/tasks/units.yml
orga/vars.yml
preflight.yml
proxmox-token.yml.example
proxmox/setup.yml
proxmox/vars.yml
requirements.yml
tests/orga-backup-scenarios.sh
tests/orga-scenarios.sh
tests/preflight-scenarios.sh
```

## Full commit history (newest first)

```
2026-12-04 chore: remove the docs folder and the changelog
2026-12-04 feat(netbird): add the netbird routing peer machine
2026-11-18 docs(agents): align address reservations with readme 4.2 (#17)
2026-11-18 docs: promise card values at most a week old (#15)
2026-11-18 docs: explain when a lab address needs a dhcp reservation (#14)
2026-11-18 feat(orga): let household members sign up for the card collection (#13)
2026-11-16 chore(release): 1.0.0 (#10)
2026-11-16 feat(orga): add the orga machine with the card collection (#6)
2026-11-13 docs: describe the home lab, its personas and its features (#4)
2026-11-11 docs(agents): document the release-exact deploy preflight and git flow (#2)
2026-11-11 feat(deploy): refuse checkouts that are not exactly origin/main (#1)
2026-11-11 Add the hermes VM: provisioned and imaged by Proxmox, set up by hand inside
2026-11-10 gluetun: clamp MSS, the Proton config disables mssfix
2026-11-10 Switch the vpn container to gluetun
2026-11-10 Bump Immich to v3.4.0
2026-11-08 Rebuild Immich on v3.3.6 in the stack's conventions; undo the LSIO downgrades
2026-11-08 Fix Immich server startup: Explicitly set command to run ./start-server.sh
2026-11-08 Fix duplicate networks key in docker-compose.yml
2026-11-08 Deploy Immich on media VM with pinned versions and 16 GB RAM
2026-11-08 docs(AGENTS): update high-signal guidance for agents
2026-11-07 Hardcode public SSH keys for cloud-init distribution
2026-11-04 IPv6 for the lab: static ULAs and AAAA records
2026-11-04 Remove the nix-shell environment
2026-11-04 Trade the flake for a plain shell.nix
2026-11-04 proxmox API: explicit validate_certs false
2026-11-04 localhost runs modules under ansible_playbook_python
2026-11-04 Declare the control-machine toolchain in a flake; drop the .pyenv hack
2026-11-04 Rewrite the root README per ASD-STE100; retire the media README
2026-11-04 proxmox: minimal Sys.Modify role -- VM startup order needs it
2026-11-04 Boot the resolver first: Proxmox startup order for the VMs
2026-11-04 dns: forward non-lab queries to Quad9 over TLS; fritz.box to the FRITZ!Box
2026-11-03 Point the VMs at the lab resolver: static DNS is configured, not advertised
2026-11-03 dns: retire systemd-resolved on the cloud image; resolve via own unbound
2026-11-03 Add the dns VM: unbound serving the lab registry; registry in group_vars
2026-11-03 Promote NAS identity to group_vars: it is lab infrastructure
2026-11-03 Single-source the stack's identity: template the units that carry it
2026-11-03 Ansible-ize the Proxmox side: API token and cloud-init template as code
2026-11-03 Restructure: per-machine directories, three clean steps, one lab orchestrator
2026-11-03 Replace pull-based deploys with ansible push: no checkout, no deploy key
2026-11-03 Fix the mount verification and a facts deprecation, from the first full run
2026-11-03 Drop nodiratime from the cifs mounts: kernel 6.12 rejects it
2026-11-03 Fixes from the first live provision run
2026-11-03 Fix two issues found validating the playbooks
2026-11-03 Replace bootstrap.sh with Ansible: Proxmox VM provisioning + node configuration
2026-11-03 Retire the NFS debugging tooling; rename the canary to share-access-check
2026-11-03 Switch both NAS shares from NFS to SMB
2026-11-03 Add the NAS-side permission normalization sweep
2026-11-02 Exclude the Enhanced plugin's cdn-cache from its backup
2026-11-02 Back up and restore the Jellyfin Enhanced plugin's settings
2026-11-02 Put sabnzbd back in restore.sh: its GUI restore is unreachable on a rebuild
2026-11-02 Make restore.sh --only surgical: stop and start just the targeted services
2026-11-02 Put bazarr back in restore.sh: it has no web-UI restore
2026-11-02 Narrow restore.sh to the services with no in-app restore of their own
2026-11-02 Prime and retry Jellyfin's wizard user POST so a restore cannot end userless
2026-11-02 Restore the whole stack from the NAS backups, not just provision around them
2026-11-02 Restore the whole stack from the NAS backups, not just provision around them
2026-11-02 Walk the operator through bootstrap instead of assuming they know it
2026-11-02 Bootstrap also claims DNS and the node's hostname
2026-11-02 Make bootstrap claim the node's static IP before anything NFS-shaped
2026-11-02 Bootstrap a fresh node end to end with one re-runnable script
2026-11-02 Clear by restarting the service, not by propagation that never happens
2026-11-02 Keep nosharecache on the host media mount so a remount can actually clear
2026-11-02 Mount the media library once on the host, bind it into the consumers
2026-11-02 Prove the NAS answers mode 0000, and stop bad replies from sticking
2026-11-02 Record which kind of GitHub key the node actually has
2026-11-02 Deploy by pulling on the node, not by rsyncing to it
2026-11-01 Give each media consumer its own NFS superblock; it is not the fix
2026-11-01 Make the onset tracer trustworthy, and record what the NAS ruled out
2026-11-01 Catch the onset of the NFS access-cache denials, not just the symptom
2026-11-01 Add an NFS access-cache detector and document stack operations
2026-10-31 Give the vpn container a stable hostname so SABnzbd stays reachable
2026-10-31 Move media stack to NFS storage behind Traefik, keep SABnzbd on the VPN
2026-10-30 Import existing media stack before NFS/Traefik refactor
```
