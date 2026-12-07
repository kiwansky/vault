---
title: Vault dashboard
type: project
created: 2026-12-06
updated: 2026-12-07
tags: [vault, dashboard, tooling, hermes]
confidence: high
---

A read-only web view of this vault at `https://hermes.iwansky.dev/vault/`, served from the
[[Hermes VM]]. It began on 2026-12-04 as a single training page at `/gym` and was widened on
2026-12-06, at Keven's request, into a general dashboard with one section per part of the vault
worth looking at. More sections are expected.

## Sections

| Address | Section | Reads |
|---|---|---|
| `/vault/` | Overview: one card per section, today's journal entry, page counts, inbox, recent activity | everything below, `inbox.md`, `log.md` |
| `/vault/health` | The training dashboard described on [[Training plan]], unchanged in content | `data/training/`, `data/nutrition/` |
| `/vault/journal` | Daily notes by month, newest first; `/vault/journal/YYYY-MM-DD` for one day | `journal/`, plus `data/` for the per-day chips |

`/gym` still works and redirects to `/vault/health`.

## How it behaves

Every page is built from the vault at the moment it is requested. Nothing is cached to disk and
nothing is generated ahead of time, so a logged set or a new journal line is visible on the next
load. The dashboard never writes: the logging tools stay the only writers of `data/`, and the
journal is still written through conversation.

The journal view exists to put Keven's own entries in front. A day file is shared with the
scheduled jobs, which write a morning brief and an evening scaffold into it; those are shown
folded, and his sections are shown open. Each day also carries small chips for what was logged in
`data/` that day (workout, cardio, protein, bodyweight), which come from the data files and not
from the journal text. Search, the person filter and the two toggles need JavaScript; everything
else, including the folding and the calendar links, works without it.

## Decisions (2026-12-06)

- **JavaScript is allowed**, reversing the no-JS rule the training page was built under. Keven's
  reasoning: the application is getting more complex. It is used as enhancement only, with no
  dependencies and no build step, and the Content-Security-Policy admits scripts from the
  service itself and nowhere else.
- **Authentication is HTTP Basic** with a single user. Keven chose it over passkeys and over a
  login form. It is enforced inside the application rather than as proxy middleware, so a
  routing mistake cannot expose the vault, and the service serves nothing at all until a
  password has been set. The password is set in a shell on the host and lives outside the vault.
- **Data is always read from the vault.** No second store, no export step.
- **Vault formats are not changed for the dashboard without discussing it first.** Where the
  dashboard would benefit from a firmer format, that is raised with Keven; formats stay
  human-readable.
- **The journal day file got a fixed format**, the first change made under that rule. Keven
  agreed to all three parts the same day; see the next section.

Operational detail (unit, port, Traefik route, setting the password, reload behaviour) is in
`/workspace/native-deployment.md`. Code: `/workspace/tools/vault_server.py` and
`/workspace/tools/vaultdash/`.

## What the journal view relies on

The journal format was never designed to be parsed, and the first version of the journal view
had to infer three things from habit. On 2026-12-06 Keven agreed to make all three explicit. The
rules are written down in `AGENTS.md` under *Day file format*; the files stay plain Markdown.

- **Who wrote a section.** Three level-2 headings are reserved for the assistant — `Morning
  brief`, `Evening` and `Assistant notes` — and every other section is Keven's entry. Nothing
  sits above the first heading. The one existing violation was fixed: the opening line of
  `journal/2026-12-03.md`, written by the assistant, moved under `Assistant notes`, so that day
  is no longer counted as having an entry.
- **What the evening scaffold contains.** It has the fixed sub-headings `On record`, `Prompts`
  and `Still open`, and each prompt is a task-list checkbox that is ticked when a later entry
  answers it. The dashboard shows "2 of 3 prompts open" on the folded scaffold. The 21:00 job's
  prompt was changed to write this shape.
- **Whether an entry was written up later.** Marked by a first line reading "Recounted on" and
  the date it was written, in italics and parentheses.

The two evening scaffolds that predate the agreement, 2026-12-04 and 2026-12-05, were converted
to the new shape the same day at Keven's request. Lead-ins became the fixed sub-headings, the
prompts became checkboxes with their wording unchanged, the "inbox is empty" line moved under
`Still open`, and the empty `Reflection` placeholder on 2026-12-04 was dropped. Which lines were
prompts was taken from what the job had actually sent as prompts that evening.

Two of the six prompts were ticked, each on the evidence of a later entry:

- 2026-12-04, whether he trained and whether the first baseline session was on for Monday — the
  2026-12-05 entry says he started training that Saturday rather than waiting for Monday.
- 2026-12-05, who the Weihnachtsmarkt was with and how it was — the entry recounted on 2026-12-06
  says it was with [[Fabiola Papke]] and [[Heike Pradth]] and calls the question answered. It
  does not say how it was.

The other four are open. The 2026-12-04 job also sent two prompts by message that it never wrote
into the file; those were not added. The recounted note on 2026-12-05 keeps its longer wording,
which is still recognised.

As of 2026-12-06, 14:30, no scaffold has been written by the job itself in the new shape; the
first is due that evening.

## Sharing a hostname with the WebUI

The dashboard lives on the same hostname as the Hermes WebUI, and the WebUI installs a service
worker that covers the whole hostname. That caused two problems, both found on 2026-12-06 after
Keven reported that the sign-in dialog did not open on his phone.

- **No sign-in dialog.** The worker loads every page on the hostname itself, and a browser does
  not show the password dialog for a request made by a service worker; the "sign-in required"
  page just appeared. The dashboard now asks for the password at one address, `/vault/login`,
  which the worker leaves alone, and every other page redirects there until the browser is
  signed in. HTTP Basic, Keven's choice, is unchanged.
- **A copy of the last page kept on the device.** The worker stored the most recently opened
  vault page as the WebUI's offline page and would have shown it without any sign-in while the
  server was unreachable. Pages are now sent in a form the worker cannot store. By the same
  mechanism this will have applied to the earlier `/gym` page too; that was not checked.

What was checked and what was not: with the WebUI's actual worker in front of a test copy of the
dashboard, in Chrome, the sign-in address is loaded by the browser itself, pages load through the
worker once signed in, and the worker no longer keeps a copy. The dialog itself could not be
observed, because the test browser has no window to show one, and nothing was tested on the
phone. That the worker is the cause on the phone is an inference from the server log (the
phone's requests arrived and were answered with the challenge) and from how the worker behaves.

The fix depends on a rule inside the WebUI's worker that could change with an update. Mechanics
and what to check if the dialog disappears again are in `/workspace/native-deployment.md`.

## Its own hostname — `vault.iwansky.dev`, 2026-12-07

Keven decided the dashboard should get a hostname of its own, which closes the open question
below. The reverse-proxy half is **done and verified**; the DNS half is his to deploy.

**Done on the hermes VM** (`/etc/traefik/dynamic/vault-dashboard.yml`, a file Ansible does not
manage — that VM has `provision.yml` only and its interior is deliberately manual):

- `vault-host` routes `vault.iwansky.dev` with the dashboard's own paths straight to the service
  on `127.0.0.1:8789`.
- `vault-root` catches everything else on that host, the bare root included, and redirects to
  `/vault/`. This is needed because **the application refuses an empty `--prefix`**
  (`vault_server.py`, `cmd_serve`) and builds its links from `/vault`, so it cannot serve the
  true root as it stands.
- The original `hermes.iwansky.dev/vault` router is kept unchanged, so existing links and
  bookmarks keep working.
- Let's Encrypt issued a certificate for `vault.iwansky.dev` within seconds. **The DNS-01
  challenge via IONOS does not need the name to resolve anywhere**, which is why the certificate
  exists before the lab DNS record does — and why the whole chain could be verified ahead of the
  deploy with `curl --resolve vault.iwansky.dev:443:127.0.0.1`.

Verified that way: root → `302 /vault/`, `/vault/` → `303 /vault/login?next=/`, `/gym` →
`308 /vault/health`, `/vault/login` → `401` with the Basic challenge, certificate `CN=vault.
iwansky.dev` valid to 2027-03-07, and `hermes.iwansky.dev/vault` unchanged.

**Outstanding, and the only thing left:** the lab DNS name. It is one line in the home-lab
registry — `vault: hermes` under `lab_services` in `group_vars/all.yml` — released through git
flow and applied with `ansible-playbook dns/deploy.yml` (README 5.2). Prompt prepared for him at
`/workspace/vault-dns-prompt.md`. Nothing is needed at IONOS (the public zone holds no internal
records) and nothing in NetBird (the whole zone is already delegated there).

**What this does and does not fix.** On the new origin there is no WebUI service worker, so both
problems below stop existing rather than being worked around. The `/vault/login` indirection and
the uncacheable page form **stay in the application** — they are what keeps the old address
working, and removing them would re-break it.

Still imperfect: the address is `vault.iwansky.dev/vault/`, with a redundant path segment,
because of the prefix guard above. Serving at the true root is a small, contained change — the
mount prefix is joined in exactly one place (`vaultdash/web.py`, `Ctx.url`) plus the guard in
`cmd_serve` — but it is a change to the application, so it is his call rather than something to
slip in with a proxy edit.

## Open questions

- Serve at the true root, dropping `/vault/` from the new hostname? Needs the prefix guard in
  `vault_server.py` lifted — see above for why it was not done unasked.
- Should `hermes.iwansky.dev/vault` eventually be retired, or kept as a permanent alias?
- Which section comes next?

## See also

- [[Training plan]] — the content of the Health section
- [[Fitness and health]]
- [[Hermes VM]] — the host
- [[LLM Wiki]] — the pattern the vault follows
