---
title: DNS VM
type: project
created: 2026-12-04
updated: 2026-12-04
tags: [home-lab, dns, unbound, ipv6, quad9]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

The [[Home lab]]'s resolver: VM 110, `192.168.10.15` / `::15`, 2 cores / 2 GiB / 16 GiB. Runs
`unbound`, serving `*.iwansky.dev` **on the local network only**. Boots first
(`startup: order=1`) because every machine after it resolves through it.

A full VM rather than an LXC on purpose — earmarked as the future home of other central services.

## The zone is generated, not written

Unbound's lab config is a Jinja template rendered from the registry in `group_vars/all.yml`:

- `lab_hosts` → A records for machines
- `lab_hosts6` → AAAA records, **only** for machines with static ULAs
- `lab_services` → A records pointing a service name at the machine serving it, so Traefik on
  that node routes by Host header

This is the mechanism behind the lab's strongest property: DNS records and reality cannot drift,
because both are generated from the same data ([[Home lab decisions]]).

**No backup, by design** — the whole service is one rendered config file, so disaster recovery
*is* re-provisioning.

## Upstream and access control

Non-lab queries forward to **Quad9** (`9.9.9.9`, `149.112.112.112`) over **TLS**, because plain
recursion would put every query on the wire unencrypted. `fritz.box` names go to the FRITZ!Box.

Access is restricted to `127/8`, `::1`, `192.168.10.0/24` and the ULA `/64`.

`systemd-resolved` was retired on the cloud image in favour of the node's own unbound. Nodes also
pin `nas`, `pve` and `dns` in `/etc/hosts` from the registry, so early boot and the NAS mounts
never depend on this VM — an explicitly broken circular dependency.

## Two traps

**AAAA records must follow reality.** A machine may only appear in `lab_hosts6` *after* it
actually carries the address. An AAAA pointing at a dead address breaks the name for
IPv6-preferring clients — exactly the phones the ULA work was done for — while IPv4-only clients
see nothing wrong. This rule is enforced by a comment, not by code.

**Rebuilding this VM breaks the whole network's DNS.** The FRITZ!Box *Local DNS server* field must
be set back to its initial value before removing it, and to `192.168.10.15` again afterwards. The
repo shouts this in capitals in several places, which is appropriate.

Phones additionally prefer an RA-announced IPv6 resolver over the DHCPv4 one, so the FRITZ!Box
must announce `fd9c:bcf1:429a::15` via RDNSS or lab names silently fail on mobile.

## Observations from review

- The unbound config is validated **in isolation** (`unbound-checkconf` on the fragment), so a
  fragment that is individually valid but conflicts with the merged config passes validation,
  replaces the live file, and only fails at restart — with no backup copy and no rollback.
- `home-assistant` is emitted **twice** in the zone: once from `lab_hosts` and again from
  `lab_services` as a self-mapping (`home-assistant: home-assistant`). Harmless to unbound, but a
  modelling smell — a future edit to one of the two produces two different answers for one name.
- `searchdomains` is `fritz.box` everywhere, so bare lab short names do not resolve on any node
  even though every node resolves through a server authoritative for `iwansky.dev`.

## See also

[[Home lab]] · [[NetBird VM]] · [[Home lab decisions]] · [[Home lab open questions]]
