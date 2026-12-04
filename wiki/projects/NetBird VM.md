---
title: NetBird VM
type: project
created: 2026-12-04
updated: 2026-12-04
tags: [home-lab, netbird, wireguard, remote-access, vpn]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

The [[Home lab]]'s way in from outside the home: VM 140, `192.168.10.18` / `::18`,
1 core / 1 GiB / 8 GiB. A NetBird **routing peer** and nothing else. Added 2026-12-04, the
newest machine in the lab.

Cattle with no backup: a rebuild enrols a new peer with a new setup key and leaves a stale peer
to delete in the dashboard.

## The deliberate boundary

This machine is the clearest example in the lab of a conscious decision about *what
config-as-code should own*:

| Ansible owns | The NetBird dashboard owns |
|---|---|
| the VM | the route to `192.168.10.0/24` |
| the client from NetBird's apt repo | the access policies |
| the enrolment (`netbird up`) | the `iwansky.dev` nameserver assignment |
| | session-expiry settings |

It has `provision.yml` and `configure.yml` but **no `deploy.yml`** — nothing is pushed to it, so
it has no preflight either. The repo's own guidance is explicit: *do not try to model the routes
and policies in Ansible.*

Defensible, and honest about the trade-off it creates (below).

## Load-bearing details

- **`--disable-dns` on enrolment.** Without it the client rewrites the node's `resolv.conf`.
  A NetBird nameserver group must never be applied to this peer.
- **Masquerade stays on.** Remote traffic therefore arrives in the lab from `192.168.10.18`, so
  unbound's access control and the FRITZ!Box need no change. Turning it off would require a
  static route on the FRITZ!Box and adding the NetBird range to unbound's ACL.
- Enrolment is gated on `netbird status --check ready`, so the setup-key prompt only fires when
  the peer is not already enrolled.

## Risks worth knowing

- **Lab DNS from outside silently depends on masquerade.** Unbound allows only the LAN and ULA
  ranges; queries from NetBird peers work *solely* because masquerade rewrites their source to
  `.18`. Turning masquerade off — or adding a non-masqueraded route — breaks name resolution from
  outside while leaving raw IP connectivity working. A confusing failure mode, and the dependency
  is not documented in the repo.
- **The peer's load-bearing state is outside git and outside every test.** A dashboard mistake —
  the nameserver applied to the wrong group, a policy widened to all peers, session expiry left on
  — is invisible to every playbook. The only machine-side assertion is "Management: Connected".
- **IP forwarding and NAT are implicit.** Nothing in `netbird/` sets `net.ipv4.ip_forward` or any
  nftables rule; the lab relies on the client doing it when the dashboard grants a route. If a
  client version changes that behaviour there is no sysctl file to fall back on and no task that
  would detect the loss.
- **Enrolment flags are never converged.** A peer brought up by hand *without* `--disable-dns`
  still reports ready, so the playbook never corrects it — and `configure` would keep rewriting
  `/etc/resolv.conf` while the client keeps clobbering it, giving a resolver that flaps depending
  on who ran last.

## See also

[[Home lab]] · [[DNS VM]] · [[Home lab decisions]] · [[Home lab open questions]]
