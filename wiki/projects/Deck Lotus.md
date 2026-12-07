---
title: Deck Lotus
type: project
created: 2026-12-04
updated: 2026-12-07
tags: [home-lab, orga, decklotus, mtg, card-collection, traefik, sqlite]
sources: [raw/clippings/2026-12-04-home-lab-repo.md]
confidence: high
---

The household's Magic: The Gathering card-collection app, and the first of the "organisation
services" on the **orga VM** (VM 130, `192.168.10.17` / `::17`, 2 cores / 4 GiB / 32 GiB).
Reachable at `https://decklotus.iwansky.dev`. Part of the [[Home lab]]; cattle, restored from
NAS backups on rebuild.

**No longer alone on the node since 2026-12-07:** [[Yuvomi]] joined the same stack, Traefik
instance and nightly backup job. The two share the `proxy` network, the wildcard certificate,
`/srv/orga-stack/.env` and `backup.sh` — so a change to any of those now touches both.

## The stack

Two services on one `proxy` network:

- **traefik** `v3.7.19` (exact patch, "moves forward only") — the only published ports (80/443).
  TLS via ACME **DNS-01** with the `ionos` provider, EC256, production CA from the start. The
  wildcard is declared on the entrypoint's default TLS, so no router carries `tls.domains`
  labels. `sniStrict: false` is **required** — the wildcard is served as the default certificate,
  so "hardening" it to true breaks every hostname on the node.
- **decklotus** `ghcr.io/madeofpendletonwool/deck-lotus:latest@sha256:9f5ae8fd…` — upstream
  publishes only `latest`, so it is pinned to a **digest** of that tag as of 2026-11-15. Runs as
  `1000:1000`, publishes no port, reached only through Traefik.

State is a single bind mount `/srv/orga/decklotus:/app/data` holding a SQLite database — **never
on the NAS**, because SQLite on a network filesystem corrupts.

The healthcheck uses `start_period: 30m` because an empty database makes the server import the
whole MTGJSON card dataset *before* it listens.

A nice touch: `orga/tasks/stack.yml` proves the app actually has an operator account with a
host-side `sqlite3 -readonly … 'SELECT count(*) FROM users WHERE is_admin = 1'` and fails the play
if it is 0 — because Deck Lotus only *logs* a failure to create the admin and then runs with no
account.

## Sign-up: the subtle part

Nothing in the lab definition controls registration. The switch is the app's own
*Settings → Access Control → "Allow public registration"*, and the state lives in
`/srv/orga/decklotus/app-settings.json` on the node. Ansible never writes that file.

**The trap:** setting `REGISTRATION_ENABLED` in Compose — *to any value, including `true`* —
locks the in-app switch. It is therefore deliberately absent, and two test scenarios enforce that:
one greps every tracked file under `orga/stack/` for it, another asserts the running container's
environment has no such variable.

**Absence of `app-settings.json` means sign-up is OPEN.** So a collection built new with nothing
to restore starts open. The risk this creates is real: any event that loses just that file while
keeping the database — a partial restore, a manual cleanup — **silently reopens public
registration**, and only a manual `--lab` test run would reveal it ([[Home lab open questions]]).

A legacy wrinkle: release 1.0.0 forced sign-up off in the lab definition, so a node from that era
may carry a settings file saying closed, which survives upgrading — it must be reopened in the app.

## Secrets

No Ansible Vault; interactive on first build, restored thereafter.

- `JWT_SECRET` is **generated, never typed** (64 chars, `no_log`).
- Prompted and regex-validated: `IONOS_API_KEY`, `ADMIN_USERNAME`, `ADMIN_EMAIL`,
  `ADMIN_PASSWORD` — the rules are Deck Lotus's own, and an admin breaking them is simply not
  created.
- `/etc/orga-backup.env` is owned `orga:orga` 0600 (unlike media's root-owned equivalent) because
  `backup.sh` runs as `orga` and archives the file, so a rebuild needs no prompt.

A documentation mismatch worth noting: `.env.example` promises "64 hex characters" for
`JWT_SECRET`, but generation uses `ascii_letters + digits` and the idempotency check only requires
32+. Harmless cryptographically, misleading to a reader.

## Backup and restore

Nightly to the NAS `backup/orga` (04:30 + ≤20 min jitter), three archives: the collection data,
the stack secrets, and the Traefik certificate store. Retention 14 days, never fewer than 2.
The database copy uses **SQLite's online backup API** on the host, so it is consistent, and
`-wal`/`-shm` and the MTGJSON downloads are excluded while `app-settings.json` is kept.

Keeping `acme.json` in the backup is a deliberate trick: a rebuild restores the certificate rather
than re-ordering it, which keeps the lab clear of Let's Encrypt's five-identical-certs-per-week
ceiling. The flip side is that a stale restored `acme.json` is the only thing standing between a
rebuild and that limit.

**Restore refuses to overwrite an existing database** (exit 3, local DB untouched, no `.env`
written) — enforced in code and covered by a test scenario.

## Testing

Unusually thorough for a home lab. `tests/orga-backup-scenarios.sh` runs 13 scenarios inside a
throwaway `debian:13-slim` container with a tmpfs standing in for the NAS and a hand-rolled
`docker` shim — it touches **no lab host**. `tests/orga-scenarios.sh` reads only the checkout by
default; `--lab` does touch production (DNS, HTTPS, read-only SSH) and includes a sign-up probe
that only fires after the server reports registration closed, then demands HTTP 403 and proves no
account was created.

Caveat: those container-based tests prove the scripts' *logic*, not their interaction with real
Docker, and they need network for `apt-get`, so they fail offline.

## Fragilities

- **No upstream versions.** Security updates require a human to find, review and bump a digest
  with no changelog or tags. Forward-only migrations mean a bad bump cannot be rolled back by
  moving the digest back — only by restoring a backup.
- **The Sunday 03:00 card-data refresh is unobservable** from the lab. If upstream's scheduler
  breaks, values go stale silently; the only check is a human noticing a stale value date.
- **`decklotus_ready_timeout` (1800 s) exactly equals the healthcheck `start_period` (30m)** — no
  margin. A slower MTGJSON import fails configure and deploy in the same breath.
- Compose's `:?` guards make a half-filled `.env` break **every** compose subcommand, including
  read-only ones like `docker compose ps`.
- `backup.sh` stages under `/var/tmp` on the same 32 GiB root disk that holds the live collection
  and all Docker images, with no disk-space precondition and no monitoring.

## See also

[[Home lab]] · [[Yuvomi]] (the other orga service) · [[Home lab decisions]] ·
[[Home lab open questions]] · [[Home lab repository]]
