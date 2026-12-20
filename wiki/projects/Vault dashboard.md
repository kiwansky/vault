---
title: Vault dashboard
type: project
created: 2026-12-06
updated: 2026-12-20
tags: [vault, dashboard, tooling, hermes]
confidence: high
---

A read-only web view of this vault at `https://vault.iwansky.dev/` (and still at
`https://hermes.iwansky.dev/vault/`), served from the
[[Hermes VM]]. It began on 2026-12-04 as a single training page at `/gym` and was widened on
2026-12-06, at Keven's request, into a general dashboard with one section per part of the vault
worth looking at. More sections are expected.

## Sections

| Address | Section | Reads |
|---|---|---|
| `/vault/` | Overview: one card per section, today's journal entry, page counts, inbox, recent activity | everything below, `inbox.md`, `log.md` |
| `/vault/health` | The training dashboard described on [[Training plan]], unchanged in content | `data/training/`, `data/nutrition/foods.json`, and **[[Yuvomi]]** for bodyweight, cardio and protein |
| `/vault/sessions` | Session recaps, summarised; `/vault/sessions/YYYY-MM-DD` for the full prose of one | `data/training/sessions.csv`, `data/chores/durations.csv`, and the `### Workout …` sections of [[Training plan]] |
| `/vault/journal` | Daily notes by month, newest first; `/vault/journal/YYYY-MM-DD` for one day | `journal/`, plus the same two sources for the per-day chips |

`/gym` still works and redirects to `/vault/health`.

### The Health section has an off-vault dependency

Since the 2026-12-09 migration, **three of the Health section's four series come from Yuvomi over
the network**, not from the vault: bodyweight, cardio and protein. Only the strength sets are read
from `data/training/sessions.csv`. That makes this the one section that can be *partly* unavailable,
and the failure is silent by default — every Yuvomi-derived block is guarded by whether its data is
non-empty, so an outage makes the blocks vanish rather than complain.

**Fixed 2026-12-15 after an audit found the overview card fabricating a zero.** With Yuvomi
unreachable the front page printed `Cardio this week 0/2 — easy, hard owed`: a count of a series it
had failed to read, carrying a verdict, while protein and bodyweight dropped off the card without a
word. `/vault/health` itself had carried the outage banner all along; `vaultdash/health.py` built
the overview card and the journal chips from the collected data without ever looking at
`yuvomi_error`. Now each affected figure reads `unknown` with the reason, the card carries a note,
and every journal day chip-set says the Yuvomi series are unknown rather than leaving a gap that
reads as "nothing logged". The terminal views in `dashboard.py` gained the same banner and exit 4.

## How it behaves

Every page is built from the vault at the moment it is requested. Nothing is cached to disk and
nothing is generated ahead of time, so a logged set or a new journal line is visible on the next
load. The dashboard never writes: the logging tools stay the only writers of `data/`, and the
journal is still written through conversation.

The journal view exists to put Keven's own entries in front. A day file is shared with the
assistant, whose sections are shown folded while his are shown open. **As of 2026-12-08 the
assistant's only recurring section is `## Evening`**, written on request rather than by a job;
`## Morning brief` is retired but still classified as the assistant's, so the day files that have
one keep rendering correctly. A day with no assistant section at all is normal and needs no
handling — `vaultdash/journal.py` classifies by a dict lookup on the heading, so an absent
heading is simply a miss. Each day also carries small chips for what was logged that day (workout,
cardio, protein, bodyweight), which come from the data sources and not from the journal text — the
workout chip from `data/training/sessions.csv`, the other three from [[Yuvomi]]. Search, the person
filter and the two toggles need JavaScript; everything else, including the folding and the calendar
links, works without it.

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
  prompt was changed to write this shape; **that job was retired on 2026-12-08** and the scaffold
  is now written on request, but the shape it established is unchanged and is what the view parses.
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

As of 2026-12-06, 14:30, no scaffold had been written by the job itself in the new shape. The job
wrote its last ones over the following two days and was retired on 2026-12-08; scaffolds are
written on request from then on.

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

- `vault-host` routes the **whole** `vault.iwansky.dev` host to the dashboard, no path
  predicate: that origin belongs to it.
- The original `hermes.iwansky.dev/vault` router is kept unchanged, so existing links and
  bookmarks keep working. This is not sentiment — until the lab DNS name is deployed it is the
  only address reachable from a browser.
- Let's Encrypt issued a certificate for `vault.iwansky.dev` within seconds. **The DNS-01
  challenge via IONOS does not need the name to resolve anywhere**, which is why the certificate
  exists before the lab DNS record does — and why the whole chain could be verified ahead of the
  deploy with `curl --resolve vault.iwansky.dev:443:127.0.0.1`.

**Served at the bare root, 2026-12-07.** The first version of the route redirected `/` to
`/vault/`, because the application refused an empty mount prefix. Keven asked for the real thing,
so the application now takes **two mounts in one process, chosen per request from the `Host`
header**: `--root-host vault.iwansky.dev` is served at `/`, `--prefix /vault` everywhere else.

The design point worth keeping: *serving the root everywhere and having Traefik strip `/vault`
does not work.* The app would emit root-relative links like `/health`, and on
`hermes.iwansky.dev` those resolve to the Hermes WebUI rather than the dashboard. A per-request
prefix is what lets one process render correct links for both addresses. Keying on `Host` is safe
because Traefik routes by Host, so only a value matching one of its rules ever reaches the
service, and a forged header changes nothing but the link prefix on the forger's own page.

Also in the application now: on the root host, a stray `/vault/...` folds onto the root with a
308 instead of answering 404, so a bookmark of the old address with the hostname swapped still
works. The sign-in indirection at `<prefix>/login` and the `Vary: *` header **stay** — neither is
needed on the new origin, since no service worker lives there, but both are what keep the old
address usable. The guard cookie's `Path` follows the request's prefix, so the two do not
interfere.

Verified before and after, against the real TLS chain with `--resolve`: on the new host `/`,
`/health`, `/journal` and `/static/*` all answer at the root, `/vault/health` folds to `/health`,
`/gym` folds to `/health`, `/login` issues the Basic challenge; on the old host everything still
answers under `/vault/`, `/gym` still redirects to `/vault/health`, and the WebUI at
`hermes.iwansky.dev/` is untouched. Authenticated page rendering and link generation were checked
on a throwaway instance with a test credential — the live service's per-host mount is proven by
its redirect targets (`/login?next=/health` versus `/vault/login?next=/health`). Open-redirect
protection on `?next=` re-checked and intact.

**Outstanding, and the only thing left:** the lab DNS name. — **Done the same day.** Keven
deployed it: home-lab commit `0bf34f4` added `vault: hermes` to `lab_services` in
`group_vars/all.yml` (plus the README address table), released through git flow as PR #2 and
applied with `dns/deploy.yml`. `vault.iwansky.dev` now resolves to `192.168.10.16` / `::16`,
and he confirmed the dashboard works from a browser. Nothing was needed at IONOS or in NetBird,
as predicted. The prompt that produced it was `/workspace/vault-dns-prompt.md`.

So the full address is live: **`https://vault.iwansky.dev/`**, served at the bare root, with
`hermes.iwansky.dev/vault/` still working beside it.

### Every path on the new origin is behind the gate — verified 2026-12-07

Keven asked that all pages under `vault.iwansky.dev` be secured. **They already were**, and this
was established by request rather than by reading the code — the two can disagree, and only one of
them is what a stranger meets.

| Path | Unauthenticated response |
|---|---|
| `/` | 303 → `/login?next=/` |
| `/health` | 303 → `/login?next=/health` |
| `/journal` | 303 → `/login?next=/journal` |
| `/static/app.js` | 303 → `/login?next=/static/app.js` |
| an unknown path | 303 → `/login?next=…` |
| `/gym` | 308 → `/health`, which is itself gated |
| `/vault/` | 308 → `/`, then gated |
| `/login` | 401 with `WWW-Authenticate: Basic realm="Vault"` |
| `/healthz` | **200**, body `ok` |

Three things worth keeping from that table:

- **The earlier note that `/gym` was unauthenticated was stale.** It was folded into `/health`
  when the training dashboard moved, so what used to be a separate unguarded view is now a
  redirect into the guarded one. Following the chain to its end (`--location`) lands on a 401, and
  that is the check worth running — a 308 on its own says nothing about what comes after it.
- **An unknown path redirects to sign-in rather than answering 404.** So the gate does not leak
  which pages exist, which it would if 404 came before the auth check.
- **`/healthz` is deliberately open** and is the only thing that is. It returns the four bytes
  `ok\n` and reads nothing from the vault — a liveness probe, and closing it would mean an uptime
  check has to hold the password.

No change was needed, which is the useful outcome: the design decision recorded above — auth
enforced *in the application*, failing closed, rather than as a proxy middleware — is what makes
this true by construction instead of by vigilance. A missing Traefik middleware cannot expose this
service, because Traefik was never what was protecting it.

## Material Design 3 as the design system — 2026-12-20

Keven asked for a UX and design pass with **Material Design as the guideline**. The result is M3
(Material You), dark scheme only, and it replaced the dashboard's ad-hoc styling rather than
sitting beside it.

### The structural half: one definition of a colour, enforced by the build

The stylesheet is now three layers under `vaultdash/static/`:

| File | Holds | Read by |
|---|---|---|
| `tokens.css` | every M3 system token: colour roles, typescale, shape, elevation, state-layer opacities, motion, the icon data URLs | both |
| `base.css` | the components the shell and the Health page share: body, headings, cards, metric tiles, tables, chips, banners | both |
| `shell.css` | app bar, navigation, overview, journal | the web shell only |

`assets.py` serves `/static/app.css` as the three concatenated, hashed together, and `dashboard.py`
reads the first two off disk for its inlined and standalone output. **That removes a duplication
the old code carried as a comment** — `app.css` and `dashboard.py` both defined `body`, `.card`,
`.stat` and the table rules, under instructions to "keep the two in step". There is now one
definition of a colour and no instruction to remember. `charts.py` lost its own palette too.

Two decisions inside the tokens are worth keeping:

- **Extended roles for success and warning.** M3 defines no positive or cautionary role, and this
  dashboard uses colour as a *verdict* in several places where that is load-bearing — the four
  nutrient states, the progression prescription, the owed/met banners. They are `--md-ext-*` with
  M3's own container/on-container structure, which is what the spec prescribes for custom colours.
- **No icon font and no webfont.** The CSP has no `font-src`, and the service takes no
  dependencies. Icons are Material Symbols paths: inline SVG for navigation, and `data:` URLs used
  as CSS masks (so they take `currentColor`) for the search, check and chevron glyphs. Roboto is
  requested by name and falls back to the platform face where it is absent.

### The UX half, and why each change was made rather than painted

- **A navigation bar at the bottom on compact windows.** Three destinations, M3's pattern, and
  where a thumb is — the dashboard is read on his phone. The destinations are *navigation items*
  and deliberately **not tabs**: the Health page has its own tab row, and two stacked tab bars make
  "which level does this switch?" unanswerable.
- **The overview cards' fixed 128px label column is gone.** It wrapped every long label onto two
  lines while the value hung beside it ("Strength this week"). Facts are now M3 list items — label,
  figure, supporting line, stacked.
- **Sentence case throughout.** The M3 typescale has no all-caps style, and the small uppercase
  labels both shouted and caused that wrapping.
- **Targets and density.** Calendar cells 40dp, navigation items 40dp, tabs and expanders 48dp;
  the two journal toggles became M3 switches instead of 13px checkboxes, and the search field an
  M3 search bar. Metric grids use `auto-fit`, so a short row stretches instead of leaving a hole.
- **Meaning carried by surface, not by a stripe.** A day with an entry of his is a filled card and
  one without is outlined; a compound lift is filled, an accessory outlined, an unassigned slot
  dashed. The coloured left borders are gone. The data chips became *outlined* for the same
  reason: four filled green chips outweighed the entry they sat above.
- **Accessibility.** A skip link, one focus-ring treatment, `prefers-reduced-motion`, and the
  selected states never rest on colour alone (the filter chip grows a checkmark, the open tab
  gets M3's 3dp indicator as well as the colour change).

### What was checked, and what was not

Checked on a throwaway instance with a test credential, then on the live service:

- All three pages at 1280px and at 390px; the navigation bar's active indicator was wrong on the
  first pass (it filled the whole item) and was fixed.
- `dashboard.py html` still writes a self-contained file, carrying the same tokens.
- **The CSS-only tabs still switch with JavaScript disabled**, and the charts render — `var()`
  resolves in SVG presentation attributes, which was the risk in moving `charts.py` to tokens.
- The journal filters: a selected person chip, a switched-on toggle, and the live count.
- **The auth gate table above was re-run and is unchanged** — every path still 303s to `/login`,
  `/healthz` is still the only open one.
- 23 foreground/background pairs computed against WCAG: all pass AA, the lowest at 5.41:1.

Not checked: **nothing was looked at on his actual phone**, only at a 390px viewport. And the
scheme is **dark only**, as before — a light scheme would mean a second set of surfaces, charts
and verdict colours to test rather than a free switch, so it was left out deliberately.

## The Sessions section — 2026-12-20

Keven asked for the training session recaps to be reachable on `vault.iwansky.dev` **in
summarised form**. They are at `/sessions`, with the full prose of one at `/sessions/<date>`.

### It selects from the prose rather than rewriting it

The recaps are hand-written sections of [[Training plan]], one per session:
`### Workout <A|B>, YYYY-MM-DD — <subtitle>`. **The section writes no summary of its own.** It
extracts the three parts that already carry one:

- the **subtitle**, which is the session's one-line verdict;
- the **lead paragraph**, which every recap opens with;
- the **lift table** — `| Lift | This session | Against <date> | Next <A|B> |` — the session
  condensed to one row per slot, and the densest thing on either page;
- the **finding headings** (`#### …`), which are written as statements rather than labels
  ("The leg press overshot again, and 100 kg is still not a 5–8 rep load"), so the list of
  them reads as the session's conclusions.

That is the whole design decision. Paraphrasing the prose into shorter prose would put a
second account of each session on a second surface, free to drift from the vault's; selecting
from it cannot. A recap with no `####` headings simply shows none — 2026-12-13 is such a case.

### The list comes from the data, so a missing recap is visible

**Which sessions exist is read from `data/training/sessions.csv`, never from the page.** Built
from the headings instead, the page would have shown four sessions and looked complete, when
seven are on file: the per-session write-ups only start at 2026-12-13. The three earlier ones
(2026-12-05, -07 and -11) appear as outlined cards carrying their set and lift counts with
"no write-up for this session", and the overview card says so too. Set counts, lift counts and
durations come from `data/` on both pages; the prose is never parsed for a number.

### What the build surfaced

- **`.badge.a` / `.badge.b` were in the Health-only stylesheet.** Two surfaces now label a
  session with them, so the workout badge rendered grey on the page whose entire subject is
  which workout it was. Moved to the shared `base.css`. This is the same class of bug the
  three-layer split was made to prevent, found by adding the second surface.
- **Headings inside rendered prose were smaller than the body text they introduce**, so a
  finding read as a stray line. Size now carries the distinction rather than weight: the vault's
  prose is full of `**bold**` at weight 700, which was out-shouting a 500-weight heading at body
  size. Fixed for the journal too.
- **`mdlite.render`'s `shift` is now clamped at both ends.** A recap body consists only of
  `####` headings under the page's own `<h1>`, so it is rendered with `shift=-2` to keep the
  document outline contiguous; the old `min(6, …)` would have emitted `<h2>` fine but had no
  floor, and a deeper negative shift would have produced `<h0>`.
- **The lift table reflows into one block per lift below 600px.** Four columns of prose in a
  390px window show two and a half and scroll sideways with nothing on screen saying the rest
  is there. Each cell carries its column name in `data-label`.

### Correction to the 2026-12-19 note above

That section listed "`mdlite.py` does not render Markdown tables" as an open question, from a
screenshot read during the redesign. **It was wrong and has been removed.** `mdlite` has had
pipe-table support all along (`_TABLE_SEP`, `_is_table_at`, the table branch of `render`), and
the journal's three tables were checked rendering correctly as `<table>` in the served HTML.
A defect reported against working code, which is the expensive direction to be wrong in.

### Checked

All four pages at 1280px and 390px; the parser against the real page (7 logged sessions,
4 recaps, and the non-session heading *The hinge slot is being re-based — decided 2026-12-13*
correctly not matched); the Health page's badges after the stylesheet move; `dashboard.py next`
and `html`; the sessions page **with JavaScript disabled**; and the gate — `/sessions` and
`/sessions/<date>` both 303 to `/login` unauthenticated, while an authenticated request for a
date with no session, or for a path-traversal attempt, answers 404.

## Open questions

- Should `hermes.iwansky.dev/vault` be retired now that the DNS name is deployed, or kept as a
  permanent alias? It is no longer load-bearing. Retiring it would also allow the `/login`
  indirection and `Vary: *` to come out of the application, since both exist only to survive the
  WebUI's service worker on that shared origin.
- Which section comes next?
- Is a light scheme wanted? The tokens now make it a contained change — one more block of colour
  roles — but every surface, chart and verdict colour would need checking in it.

## See also

- [[Training plan]] — the content of the Health section
- [[Fitness and health]]
- [[Hermes VM]] — the host
- [[LLM Wiki]] — the pattern the vault follows
