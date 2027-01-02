# Log

Append-only chronological record. Newest at the bottom.
Entry format: `## [YYYY-MM-DD] <type> | <subject>` where type is one of
`ingest`, `query`, `lint`, `journal`, `decision`, `schema`.

Quick timeline: `grep '^## \[' log.md | tail -10`

## [2026-12-03] schema | Vault created
Initialized the second brain at `/workspace/brain` following the LLM Wiki pattern
(Karpathy, Apr 2026) plus a personal-assistant layer (`inbox.md`, `journal/`, `areas/`).
Schema written to `AGENTS.md`. Structure: immutable `raw/`, agent-owned `wiki/`,
navigation via `index.md` + this log. Nothing ingested yet.

## [2026-12-03] ingest | LLM Wiki (Karpathy gist)
First source. Raw: `raw/clippings/2026-04-04-karpathy-llm-wiki.md` (gist, 2026-04-04).
Pages created: [[LLM Wiki (Karpathy gist)]] (summary), [[LLM Wiki]] (concept),
[[Andrej Karpathy]] (person), [[Memex]] (concept, `confidence: low` — secondhand only).
`index.md` updated. Fittingly, the vault's first source is the pattern the vault implements.
Open threads recorded: index-navigation scaling limit, supervised vs batch ingest, and
ingesting Bush's "As We May Think" to verify the Memex framing is read faithfully.

## [2026-12-03] journal | Morning brief (smoke test)
First run of the scheduled morning-brief job, triggered manually at 23:09 UTC during setup.
Created `journal/2026-12-03.md` with a `## Morning brief` section. Nothing to report beyond
the three open threads above: no calendar configured, no tasks, inbox empty. Mechanics verified
end to end (read schema + index, write journal, commit).

## [2026-12-03] decision | Ingest mode: discuss-first
Keven's call: when a source arrives, discuss takeaways with him BEFORE mass-editing the vault.
Batch-ingest only on explicit instruction. Written into `AGENTS.md` step 2 of Ingest. This
resolves the open question flagged in the 2026-12-03 morning brief.

## [2026-12-03] decision | Privacy boundary: ask before writing sensitive content
Keven's call: the vault syncs to GitHub, so ask case-by-case before writing health, relationship/
therapy, financial, or third-party personal detail into it. Calendar is read-only input, never
transcribed into committed pages. Written into `AGENTS.md` ('Sensitive content - ask first') and
into the `second-brain` skill; the morning-brief and evening-journal cron prompts were rewritten
so autonomous runs omit rather than guess. No `private/` folder created yet - only on request.

## [2026-12-03] schema | Calendar + remote wired
Proton Calendar published .ics feed verified (20 events parsed, Europe/Berlin); agenda reader at
/workspace/tools/agenda.py. Timezone set to Europe/Berlin. Vault remote: private GitHub repo,
branch main, pushed via a dedicated deploy key. Gateway idle-exit disabled so cron fires on time
on the always-on home-lab host.

## [2026-12-03] decision | Privacy boundary revised: sensitive content allowed
Keven reversed the earlier same-day decision: the repo is private, so health, relationship,
financial and third-party personal detail may be written into the vault normally, without asking
and without softening. Calendar content may be recorded. `AGENTS.md` section rewritten
('Sensitive content - allowed'), `second-brain` skill updated, and the morning-brief and
evening-journal cron prompts restored to report full detail. Credentials remain excluded from
git for secrets-hygiene reasons, not privacy ones.

## [2026-12-03] schema | Profile scaffold created
Created [[About Keven]] holding what's known (role, timezone, working preferences) plus the five
profile questions that went unanswered when the form timed out. Deliberately no guessed content:
calendar first names were NOT turned into people pages, since relationships there are unknown.
The weekly review will keep surfacing these as open questions.

## [2026-12-03] ingest | Keven's profile (self-reported)
Filled in [[About Keven]] from his own account. Pages created: [[Work]] (European cloud provider,
AI inference platform, Kubernetes + Go), [[Fitness and health]] (quit smoking 2026-11-14, gym
3x/week, vegetarian), [[3D printing]] (Bambu Lab H2C), [[Reaching 62 F]] (band, bass + piano),
[[Fabiola Papke]] (wife), [[Sam]] (dog). `index.md` updated.

This also resolved several previously opaque calendar entries: 'Fabi' is almost certainly
Fabiola, the 'Sam -> ...' entries and 'Tierarzt' concern the dog, and 'Training' is plausibly
gym. Recorded as probable, not fact. Sven appears in both '3D Druck Session' and 'Prototypen
Uebergabe' entries, so he may be a 3D-printing collaborator or client - flagged as an open
question on [[3D printing]] rather than asserted.

## [2026-12-03] decision | Role boundaries: journaling in, coding out
Keven set three rules, now in `AGENTS.md` and the `second-brain` skill:
1. **Journaling is a first-class use** - help actively, write in his voice. (Supersedes the
   earlier read that he wasn't after a journaling partner.)
2. **He writes his own code.** For his projects, incl. the home lab: read, research, discuss
   architecture - no writing, refactoring or committing code, no unrequested implementations.
   Read access to his projects is to be granted. Vault tooling under /workspace/tools is exempt.
3. **Work sharing is his call** - discuss and record what he volunteers, never interrogate.

## [2026-12-03] ingest | People
Pages for [[Fabiola Papke]] (wife), [[Sam]] (dog, Golden Retriever), [[Daniela Hophan]]
(mother), [[Sven Klein]] + [[Jana Putrenkow]] (friends, a couple), [[Max Gunzinam]] (friend),
[[Marco Karpowitsch]] (friend, musician, horror-film fan). Retired the partial-name page
`Fabiola.md` in favour of `Fabiola Papke.md` and repointed its inbound links.

Calendar entries now resolve against real people: 'Essen: Daniela' is his mother; the
stadtmobil bookings are tied to Max; 'Geburtstagsfeier: Marco Karpowitsch' puts Marco's
birthday on or near 29 Nov; 'Horrofilm Abend' (2026-12-07) is plausibly with Marco given the
shared interest, recorded as plausible rather than fact. 'Milena' (2026-11-07) remains
unidentified.


## [2026-12-04] journal | Morning brief (verification run)
Created [[2026-12-04]]. Calendar clear through 06 Dec; next event Paartherapie 11 Jan 17:00
(feed parse verified against a known future event). Inbox empty. Carried forward: [[Memex]]
primary-source ingest and the [[LLM Wiki]] index-scaling question. Date taken from
Europe/Berlin, not the container's UTC clock.

## [2026-12-04] journal | Morning brief (scheduled 07:00)
Rewrote the Morning brief section of [[2026-12-04]] from the scheduled run, superseding the
00:58 verification run. Calendar still empty through 17 Dec; parser cross-checked against the
raw feed (19 VEVENTs, all resolved, dates Nov 02 → Nov 29 2026 plus Paartherapie 11 Jan and
02 Mar 2027), so the emptiness is real. No kanban or task file exists in the vault. Inbox empty.
Nothing from yesterday's open threads was closed.

Correction: the 'Horrofilm Abend' (2026-12-07) entry recorded on 2026-12-03 is **gone from the
feed** — today's fresh fetch has no December events at all. Flagged as superseded on
[[Marco Karpowitsch]] rather than deleted, per the contradiction rule; cause (cancelled, moved,
or an original misread) unresolved and needs Keven.

## [2026-12-04] ingest | Home lab repository (kiwansky/home-lab @ 9557d89)
Full read of the Ansible source of truth: 47 files, 7,717 lines, 73 commits. Three subagents read
the stacks and scripts in parallel; findings synthesised here. Raw provenance record (file
inventory + full commit history) at `raw/clippings/2026-12-04-home-lab-repo.md`.

Pages created: [[Home lab]] (hub: topology, registry, pets-vs-cattle, deploy flow),
[[Home lab decisions]] (why it is built this way, from git history), [[Home lab open questions]]
(ranked risk register), [[Media VM]], [[Deck Lotus]] (orga VM), [[DNS VM]], [[NetBird VM]],
[[Hermes VM]], [[Home lab repository]] (source assessment). `index.md` updated.

Corrections to earlier claims in this vault:
- The `immich: m` truncation I reported on 2026-12-03 was NOT a bug. The line reads
  `immich: media`; my own output window had truncated it mid-line. Immich resolves correctly.

Verified findings worth acting on:
- `media/README.md` (772 lines of wire-level NFS->SMB diagnosis) was deleted in commit `fb3c46f`
  while a dozen code comments still point readers at it. Recoverable with
  `git show fb3c46f^:media/README.md` - confirmed. Recommended for mirroring into the vault.
- Both backup timers use a bare `OnCalendar`, which systemd reads in LOCAL time, while the README
  says "03:30 UTC". Confirmed by reading the timer units.
- [[Deck Lotus]]: absence of `app-settings.json` means public registration is OPEN, and the lab
  definition never writes that file - a partial restore could silently reopen sign-up.

Discussed and accepted by Keven before this pass: `keep-daily=3` retention on the hermes image,
and the NAS as single backup target (offsite is future work). Both recorded rather than re-raised.

## [2026-12-04] ingest | Dotfiles repository (kiwansky/dotfiles @ 80f1b93)
Full read of Keven's declarative Arch config: 44 files, 1,921 lines, 29 commits. Discussed
takeaways with him before writing, per the schema default; he agreed to the proposed page set
including folding the two machines into the hub rather than giving them separate pages.

Secret scan run BEFORE reading for content (dotfiles are a classic credential-leak location):
clean in the working tree and across all history; authorized_keys holds public keys only. Nothing
withheld.

Pages created: [[Dotfiles]] (hub, both machines as sections), [[decman]] (the tool,
`confidence: medium` - observed from this config only, upstream docs not ingested),
[[NixOS to Arch migration]], [[Dotfiles repository]] (source + scan result).
Raw provenance: `raw/clippings/2026-12-04-dotfiles-repo.md`.

Propagated: [[Home lab]] gained a "control machine" section - `kyi-ws`/`kyi-nb` install ansible +
python-proxmoxer, so they are what deploys the lab, closing a gap the lab pass left open.
[[3D printing]] gained a slicer section: he switched Bambu Studio -> OrcaSlicer (2026-11-08).
[[About Keven]] now names his two machines. `index.md` updated.

Findings worth acting on:
- Documentation drift: the dotfiles README module table says `apps` installs `bambu-studio`, the
  code installs `orca-slicer`. Code is authoritative; the table misleads.
- decman's two mechanisms for systemd user units are not interchangeable - seven commits on
  2026-11-07 (incl. a revert and re-apply) establish that. Recorded on [[decman]] so it is not
  re-fought.
- Atomic rollback was lost in the NixOS move and nothing replaces it; recorded honestly on
  [[NixOS to Arch migration]] rather than glossed.

## [2026-12-04] query | Why Keven switched from Bambu Studio to OrcaSlicer
Answered from his own account, resolving an open question raised during the dotfiles ingest.
Cause chain: Bambu Studio needs manual fixes to run on his NVIDIA desktop (`kyi-ws`); the AUR
fork carrying a community NVIDIA fix was removed, so the workaround became un-installable (and
under [[decman]] software must be declarable, not hand-patched); he has since come to prefer
OrcaSlicer on its own merits. Recorded on [[3D printing]], with the knock-on noted on [[Dotfiles]]
next to the other NVIDIA quirk on that machine. Dropped the "does the H2C work fully over
OrcaSlicer" question - he has been using it for weeks, so it is answered in practice.

## [2026-12-04] decision | Vault layout: flat for now, nesting noted for later
Keven asked whether `wiki/projects/` should get a subdirectory per project. Tested it on a
throwaway copy first: nesting the six home-lab pages under `wiki/projects/Home lab/` left links
and `vault_lint.py` completely unaffected - both Obsidian and the linter resolve wikilinks
by title, not path, so a move never breaks a link. The real vault was not touched.

Recommended staying flat: 8 pages is not a navigation problem, the grouping already exists via
`index.md`, the `[[Home lab]]` hub and the titles themselves, and folders would force an
arbitrary single home on cross-cutting pages ([[Hermes VM]], [[Deck Lotus]], [[decman]],
[[3D printing]]).

His call: fine for now, note the possibility for later. Recorded in `AGENTS.md` under
"Flat by default; nesting is available", including the two triggers that should prompt a revisit
(projects/ past ~20 pages or one cluster past ~10-12; or him starting to navigate by file tree)
and the fact that nesting needs no link edits.

## [2026-12-04] decision | Training tracking: CSV data layer + server-side capture
Keven wants a training plan and progress tracking. Design discussion first, per the schema.

Named the two constraints that decide the design: capture friction is what kills training logs
(logging must take seconds at the gym), and markdown is the wrong container for numeric series -
the LLM Wiki pattern itself says tabular data belongs in a database. So: three layers, with the
programme and reasoning as wiki prose, measurements as CSV, and a review job turning one into the
other.

His choice, and better than what I proposed: **he messages his sets from the gym and the server
appends them.** I had suggested a phone app with periodic export; routing capture through chat
means only the server ever writes the CSV, so git conflicts with a phone-side clone are
structurally impossible rather than merely unlikely. No third-party app, no export step.

Decisions: core metrics only (weight x reps x RPE per set, plus bodyweight) - he explicitly
declined sleep/soreness/photos, which is the right call for habit survival. Mon/Wed/Fri.
Programme to be researched with citations first, then chosen together.

Built `/workspace/tools/training.py` (stdlib only, ~14 KB): `log`, `weight`, `report`, `show`.
Canonicalises exercise aliases so "bench"/"Bench Press"/"bp" stay one lift, refuses duplicate
entries, validates ranges, computes Epley e1RM with an explicit unreliability note above ~12 reps,
reports adherence vs the 3x/week target, and flags stalled lifts. Verified on synthetic data in a
temp dir - stall detection and alias folding both confirmed working - then the synthetic data was
deleted. The real CSVs exist with headers and ZERO rows.

Schema change: new `data/` layer documented in `AGENTS.md`, including the rule that only the agent
writes it, only via the tool, and never invents a row.

PENDING: he had no numbers to hand and asked to be chased later. `areas/Fitness and health.md`
now carries a "Baseline - NOT YET CAPTURED" block listing exactly what to ask for (bodyweight,
current lifts and working weights, session length, injuries/limitations). Nothing estimated.

## [2026-12-04] ingest | Commissioned research: resistance training + vegetarian nutrition
Two parallel research tasks, filed as cited source pages after discussing takeaways with Keven.

The honest headline, reported to him rather than buried: **programme selection is a second-order
variable for a novice.** The volume/frequency/load literatures describe small-to-moderate
differences between reasonable options and large differences between training consistently near
failure with progressive overload and not. His real rate-limiters are technique on loaded
compounds, adherence (alongside smoking cessation), and protein intake.

Also reported honestly: the frequency literature has flipped direction twice (Schoenfeld 2016 ->
Grgic 2018 -> Pelland 2025, whose hypertrophy credible interval includes zero), the famous
"10+ sets/week" result only trended at p=0.074, and the one randomised deload trial
(Coleman 2024) found scheduled deloads produced WORSE strength outcomes. Did not present any of
these as settled when they are not.

Pages: [[Resistance training evidence for beginners]] (confidence high),
[[Vegetarian nutrition for muscle gain]] (confidence medium - micronutrient section is inferred
from vegan cohorts, lacto-ovo data are sparser), and [[Training plan]] (confidence medium - sound
but unstarted and without baseline loads).

His decisions: generic full-body A/B template rather than a named routine, so it can be matched to
his gym's equipment; file both source pages; and YES on pursuing in-person form coaching.

Two things deliberately NOT done: no starting loads prescribed (no baseline data - he has none to
hand and asked to be chased), and no gym/trainer search started, because his city is not recorded
anywhere in the vault. Did not infer it from calendar entries - the stadtmobil bookings would
narrow it down, but the schema forbids inferring personal facts from the calendar, and asking is
cheap.

Nutrition page carries an explicit standing caveat: he never asked for nutrition coaching, it was
researched because protein is one of the few genuine levers, and it is not dietary advice.

## [2026-12-04] decision | Baseline protocol + equipment registry; trainer declined
Keven lives in **Karlsruhe** (recorded in user memory). He declined the trainer search - the
evidence case for supervised coaching stays on record in [[Training plan]] but must not be
re-proposed unprompted; revisit only if the log shows technique trouble or pain.

He asked two good questions: how to capture a baseline in the first session, and whether to pin
down specific machines for comparability.

Baseline: written up in [[Training plan]] as "Capturing the baseline". Key points - no 1RM
testing (a novice has neither the technique nor the RIR accuracy, and it is the highest-risk
thing in the plan); ramp in 5-rep steps and stop at form breakdown or ~RPE 8; **it takes two
sessions, not one**, because A and B cover three compounds each. Explicitly licensed
underestimating: too light costs a fortnight, too heavy costs technique or an injury. Also
recorded that no progress claims are valid for 3-4 weeks, because early gains and improving
effort calibration are indistinguishable in the data.

Machines: yes, and it matters more than he implied. Cross-machine loads are not comparable
(leverage, cable ratio, starting resistance) and seat/pin settings change the moment arm on the
same machine - so changing either silently invalidates e1RM, stall detection and PR calls, which
are all computed from the trend. Added an equipment registry table to [[Training plan]] (empty -
to fill at the first session) plus the rule to name the machine in the log, and to flag
substitutions when a machine is occupied.

Tooling hardened accordingly: `training.py` now warns via difflib when a new exercise name
closely resembles an existing one, so a typo cannot silently fork a lift's history, and a new
`exercises` subcommand lists the names in use with set counts and date ranges. Verified on
temp data: the warning fires on 'chest press technogym' vs 'Chest Press (Technogym)' and stays
quiet for a genuinely different machine. Temp data deleted; real CSVs still empty.

## [2026-12-04] journal | Evening scaffold (scheduled 21:00)
Appended an `## Evening` section to `journal/2026-12-04.md`: the day as the vault recorded it
(home lab + dotfiles ingests, OrcaSlicer answer, flat-layout decision, training tracking design
and baseline protocol, native systemd migration), plus the two things the vault does *not* record
— whether he trained today (`sessions.csv` still has zero rows) and three weeks off cigarettes —
and the open questions worth a minute (empty December calendar, the vanished 07 Dec
*Horrofilm Abend*, [[Reaching 62 F]] basics). Inbox empty, no calendar events today. Nothing
invented; the reflection section left blank for him.

## [2026-12-04] build | Training dashboard
Keven asked for a dashboard: current plan, exercises, weights, metrics, progression, and what is
planned for the next session.

The blocker was that the plan existed only as prose, so nothing could compute from it. Added
`data/training/plan.json` as the machine-readable mirror of [[Training plan]] - patterns, rep
ranges, per-exercise load increments, equipment registry, rotation. The markdown stays the
narrative; the JSON is what the tools read. They must be kept in sync.

Also added a `workout` column to sessions.csv (A/B) so the rotation is recorded rather than
guessed. Free to do now because the file was still empty - asserted that before rewriting the
header rather than assuming it.

Built `/workspace/tools/dashboard.py` (stdlib only): `next`, `overview`, `html`. The useful part
is `next`, which applies double progression per exercise and explains its reasoning - add load /
hold on high RPE / add a rep / ramp from scratch. It never invents a starting number.

Bug found by testing rather than by reading: `Chest Press (Technogym)` in plan.json did not match
the logged `Chest Press (technogym)`, because training.py canonicalises names and the dashboard
compared raw strings - so a logged lift silently appeared never-logged, which would have produced
a wrong prescription. Fixed by importing training.py's canon() and matching through it; the
reason is recorded in a docstring so it is not reintroduced.

Verified all three progression branches on synthetic data (add-load at RPE 7, hold at RPE 9,
add-reps mid-range) plus rotation alternation, then deleted the synthetic data and confirmed the
real CSVs still contain only headers. Rendered the HTML in a real browser and inspected it rather
than trusting that it was well-formed.

## [2026-12-04] build | Training dashboard exposed at hermes.iwansky.dev/gym
Keven asked to expose the dashboard via Traefik. Investigated before touching anything, which
changed the design twice.

Finding 1: `traefik.service` runs with `ProtectHome=true` and has no static file server, so it
physically cannot read /home/hermes - serving the generated HTML file directly was impossible,
not merely inadvisable. Built `/workspace/tools/gym_server.py` instead: a loopback HTTP service
that renders the page in memory per request. Better anyway - never stale, and because it serves
NO files there is no path-traversal surface, whereas a file server aimed at the vault would have
been one bug away from exposing the whole repo.

Finding 2: the `hermes/` role in the home-lab repo has no Traefik references, so this host's
Traefik was configured by hand during the native migration. Hand edits under
/etc/traefik/dynamic/ will NOT be clobbered by an Ansible redeploy. Verified rather than assumed,
because the opposite would have made this the wrong place to put the config.

Finding 3 (reported to him as a decision, not silently accepted): the WebUI at `/` requires a
login, `/gym` does not. The hostname resolves only to 192.168.10.16 and a ULA v6 address, so it
is LAN/VPN-only and not internet-reachable - but anyone on the home LAN can read his bodyweight
and lift numbers. Left open deliberately rather than inventing a password, with the basic-auth
procedure documented so he types it into a shell, never into chat.

Hardened the unit (loopback bind verified unreachable from the LAN address, NoNewPrivileges,
MemoryDenyWriteExecute, SystemCallFilter, 405 on any write method). Tested end-to-end over real
TLS: /gym and /gym/ both 200, cert verified, http->https redirect intact, and the WebUI route
still 302s to /login - i.e. the new router did not shadow it.

## [2026-12-05] journal | Morning brief (scheduled 07:00)
Wrote `journal/2026-12-05.md`. Calendar empty for Sat 05 - Mon 07 Dec; feed verified again
(19 VEVENTs, all resolved, dates 02-29 Nov 2026 plus Paartherapie 11 Jan / 02 Mar 2027), so the
empty December is real and not a parse failure. The *Horrofilm Abend* recorded for 2026-12-07 is
now two days out and still absent from the feed - escalated on the brief, flag stands on
[[Marco Karpowitsch]]. Also found yesterday's dashboard changes (the `/gym` section on
[[Training plan]] plus its log entry) uncommitted in the working tree and committed them.
Training CSVs still header-only; baseline still NOT YET CAPTURED, so Mon 08 Dec is the first
baseline session. Inbox empty.

## [2026-12-05] journal | First training session - Workout A, machine by machine
Keven trained for the first time, a day earlier than the planned Monday start, so Workout A fell
on a Saturday and the A/B rotation simply shifts. Logged live over the course of the session as he
reported each machine: 15 working sets across all six A slots, plus 30 min treadmill afterwards.

Equipment registry on [[Training plan]] is now complete for Workout A - Leg Press, Chest Press and
Seated Row (all Hammer Strength), Lateral Raise (Gym 80), Cable Pushdown, and Calf Raise on the
leg press at a different seat setting, logged as its own lift so the two histories cannot merge.
`plan.json` slots A1-A6 assigned. Workout B's six patterns remain empty: the baseline is half
captured, not captured.

Two findings worth more than the numbers. First, **his RPE calls were wrong in both directions in
the same hour** - "RPE 8" meant ~2 RIR on the chest press (which ran to effective failure) and
~6 RIR on the row (12 and 14 reps against a 6-10 window). Recorded as a table on the page, with
the consequence that rep count against the prescribed range is the trustworthy signal for now,
not his effort rating. Second, the machines' coarse pin steps (7 kg upper, 10 kg leg press) looked
like they made the plan's +2.5 kg increment impossible - until he found two 2.5 kg add-on weights
per machine, which restores it. I had written the wrong conclusion first and rewrote the section
rather than appending a correction; he then narrowed it further, since the add-ons are only
confirmed on those three machines. The cable tower turns out to step in 1.25 kg.

Cardio: intended as the easy session, it ran 20 min at HR ~165 - about 90% of an age-estimated
max, on the same day as his first leg session. "Keep it conversational" is not a usable
instruction for him while post-cessation lung recovery is flattering his perceived effort, so the
cardio prescription on the page is now bounded by heart rate: under ~145 easy, 160+ for the hard
session, and that one off leg days. 10 min sauna afterwards.

## [2026-12-05] build | Cardio series and amend command
Two tooling gaps surfaced during the session and he asked for both, so `training.py` gained:

`cardio` - a third series, `data/training/cardio.csv`, **one row per segment** rather than per
session. A single mean HR over 30 min cannot distinguish a steady easy run from 20 min near max
with a walk either side, which was the exact question his first session raised. Segment syntax is
`DURATION[@PACE][/HR]`; distance is derived from duration and pace, never entered.

`amend` - corrects rows that already exist, across all three series, with the same validation as
writing them, a before/after diff, `--dry-run`, and an atomic rewrite. It exists because numbers
arrive late: earlier the same day I had to hand-patch the CSV to add an RPE he reported after the
set was logged, which is exactly what the schema forbids. `AGENTS.md` now names amend as the
sanctioned path and hand-editing as the thing it replaces.

`dashboard.py` renders cardio everywhere: a headline card for the week, which session type is
still owed (classified by heart rate, and an HR-less session counts as the easy one so the harder
one can never be marked done on missing data), a session table with pace and percent-of-max, a
per-segment breakdown, and a duration-weighted time-in-zone bar computed only over segments that
actually carry an HR.

Heart-rate anchors live in `plan.json` under `cardio.hr`, in one place, currently `max_bpm: 182`
with `measured: false` and the source named as an age estimate - every tool that prints a zone
labels it as such. Keven has a **professional HRmax test with lactate measurement** from his
smoking years and will supply the figures; the page documents exactly which fields to change, and
notes that HRmax survives cessation but the lactate thresholds do not, so LT1/LT2 will be a
starting point rather than current values.

Both commands were exercised against a temp directory and it was deleted; two bugs found that way
and fixed before any real data was written - pace formatting produced "11:60/km" (seconds rounded
without carry) and stored distance was too coarse to round-trip a 12:00/km walk. The live store
was written only after that.

## [2026-12-05] schema | Language policy: reply in his language, store in English

Keven first asked for English-only conversation, then refined it the same day: **answer in the
language he wrote in, but write everything persisted in English.** The second form is what stands.

Reasoning: he is a German speaker in Karlsruhe who prefers English for technical work, but the
deciding factor is the store, not the chat. A vault that mixes German and English pages
fragments search and wikilink titles, and his tooling, code and the wider literature he ingests
are English anyway. Chat language is ephemeral and costs nothing to mirror; page language is
permanent, so it gets normalised.

Enforced in: `AGENTS.md` (new `## Language` section, ahead of Page conventions), the
`second-brain` skill (new Language section), and the user-profile memory entry. The three cron
prompts (morning brief, evening journal, weekly review) all read `AGENTS.md` first and so inherit
the rule without edits. Carve-outs: verbatim German quotes stay German, marked as quotes, with an
English gloss where a page leans on the claim; German proper nouns, place names and institutions
keep their canonical German form.

## [2026-12-05] fix | /gym served a stale renderer - cardio section was missing
Keven reported the cardio section absent from https://hermes.iwansky.dev/gym while
`dashboard.py overview` showed it correctly. Cause: `gym_server.py` imported dashboard.py once at
module load, so the process started 2026-12-04 22:23 was still executing yesterday's renderer.
The *data* was always read per request - which is why the page looked current and was not.
Confirmed before touching anything: the served HTML contained zero occurrences of 'Cardio'.

Fixed at the root rather than by restarting: the server now stats dashboard.py on each request
and re-imports it when the mtime changes, keeping the previous renderer if a broken edit fails to
import so a bad save cannot take the page down. Restarted the unit once to pick up the fix, then
verified end to end - /healthz 200, loopback page carries the cardio markers (Z5 20m, Owed: easy,
3.50 km, 8:34/km), https://hermes.iwansky.dev/gym 200 with the same content through Traefik, and
touching dashboard.py logged 'renderer reloaded' with no restart.

Lesson recorded on [[Training plan]]: a long-running renderer process is a second deployment
surface. "Renders fresh on every request" was true of the data and false of the code, and the
page and the CLI disagreeing is the symptom to watch for.

## [2026-12-05] ingest | Leistungsdiagnostik KIT IfSS 2025 (treadmill lactate test)
Keven supplied the PDF of a treadmill step test with lactate measurement, KIT/IfSS Karlsruhe,
2025-09-09. Filed raw at `raw/assets/2025-09-09-leistungsdiagnostik-kit-ifss.pdf`, summarised as
[[Leistungsdiagnostik KIT IfSS 2025]]. Pages touched: [[Training plan]] (cardio section rewritten,
open items), [[Fitness and health]] (baseline now half-captured, cardio series), `index.md`,
`plan.json`.

Measured: LT1 6.3 km/h at HR 130 (2.16 mmol/l), LT2/IAS 8.0 km/h at HR 155 (3.66 mmol/l),
VO2max 41.1 ml/min/kg calculated, VLaMax 0.37, resting HR 78, IAS at the 13.7th percentile for his
age group. Lab's own HR bands: LDL/RL <129, MDL 130-141, TDL 142-154, ETL 155-168.

This settles the day's open question and corrects my own figure in the restrictive direction: the
easy-session ceiling moves from a guessed 145 bpm (age formula) to the lab's 129. It also explains
this morning's session exactly - 8.0 km/h IS his IAS pace, so what he logged as easy was a
threshold run, and HR 165 sits inside ETL rather than merely "high".

Three caveats recorded rather than smoothed over. The report states no true HRmax (190 is just the
peak on the last completed step, so percent-of-max maths reads high - the tooling now prefers the
lab's bpm bands and does not depend on a max). The lab corrected its own recommendations because
the lactate curve was atypically shaped. And the test predates his 2026-11-14 cessation by 14
months, so the thresholds are a floor, not current physiology; a retest after 6-12 smoke-free
months would be the honest update.

Tooling: dashboard.py gained a zone model that uses measured lab bands when present and falls back
to percent-of-max otherwise, plus a caveat line that distinguishes "estimated", "measured but not
a true max" and "measured but pre-cessation" instead of a single boolean. Verified in all three
views and through Traefik.

## [2026-12-05] build | Protein tracking: nutrition.py and a dashboard section
Keven asked whether reporting a rough daily protein figure was worth it, then asked for the
tooling straight away rather than a trial run in chat. Built `/workspace/tools/nutrition.py`
writing `data/nutrition/protein.csv`, one row per day, plus a Protein section on the dashboard.

Two design decisions that carry the honesty of the series. First, `confidence` is a **mandatory
column** (guessed / estimated / tracked / weighed): self-reported intake is systematically wrong
and usually low, and without the field nothing downstream can tell which rows carry weight. The
report prints the mix and says so plainly when most days are soft. Second, the **target is never
stored** - it is recomputed per week as 1.6-2.0 g/kg against that week's bodyweight average from
`bodyweight.csv`, because his bodyweight is moving and a frozen goal would quietly go stale. A
week with no bodyweight gets no target rather than a guessed one.

Validation refuses implausible totals, duplicate days, and a per-meal breakdown that contradicts
the day total - including on `amend`, which re-checks the pair so changing only the total cannot
leave a stale distribution behind. Found that gap by testing amend after the first version.

Framing recorded on [[Fitness and health]]: the question is binary (near 130 g or near 80 g), so
estimates suffice and a scale is not needed; and the exercise is time-boxed to two or three weeks,
after which a long series of guessed numbers mostly measures his estimating error.

Exercised against a temp directory, then deleted it; the live store is headers-only with zero
rows, and the dashboard omits the Protein section entirely until something is logged - verified in
all three views.

## [2026-12-05] build | Protein capture moved from per-day to per-meal
Keven asked for the log to save at each report rather than once a day, which is the right shape:
he reports meals as he eats them, so a day total can only be written when the day is over - either
wait until bedtime or file a number the next meal makes wrong. I had hit exactly that an hour
earlier, holding his breakfast and lunch unlogged because dinner was unknown.

`protein.csv` is now **one row per MEAL** (date,meal,slot,grams,confidence,items,note) and the day
total is summed on read, the same way training.py stores sets rather than session totals. The live
store had zero rows, so the schema changed outright with no migration. German meal labels
(morgens/mittags/abends/...) canonicalise to English on write, like every other stored value.

Two details worth keeping. A day is reported at its **weakest** meal's confidence, never its best -
a day containing one guessed meal is a guessed day. And `items` stores the food description the
estimate came from, so a figure can be re-derived when a product's real numbers turn up; an
estimate without its basis can only be replaced, not corrected.

Validation: per-meal cap 300 g, per-day cap 500 g re-checked on amend against the derived total,
duplicate meal labels refused with a pointer to amend/--force, and multi-row --grams refused
outright. Found and fixed a cosmetic bug where a day landing exactly on the target floor printed
"0 g short of the band" instead of "in target".

Dashboard groups meals into days, shows the breakdown per day plus the most recent day meal by
meal, and keeps the weekly average as the headline. Exercised against a temp directory which was
then deleted; his real 2026-12-05 meals were logged afterwards: breakfast 33 g, lunch 64 g,
shake 32 g = 129 g so far, exactly at the bottom of the 129-161 g band. Verified live through
Traefik at /gym.

## [2026-12-05] build | Dashboard split into CSS-only tabs
The page had grown to seven stacked sections (next session, adherence, progress, bodyweight,
cardio, protein, plan) and Keven asked for structure. Split into six tabs - Next session,
Strength, Cardio, Nutrition, Body, Plan - with the headline stat cards and the baseline warning
kept above the bar, so the two things that should never be a click away never are.

Built with **hidden radio inputs and sibling selectors, no JavaScript**, preserving a property the
page was explicitly designed around ("self-contained, no network, no JS"). Reaching for a script
tag would have been the easy answer and would have quietly broken that. Two consequences handled:
a `@media print` rule re-expands every panel so printing or PDF export cannot drop hidden tabs,
and the inputs stay focusable so the bar works from the keyboard. The remaining trade-off is
real and recorded on [[Training plan]]: browser in-page search only sees the open tab.

Section HTML was not rewritten - `render_html` now appends into per-tab buckets and rebinds its
append function between sections, so the diff is structural rather than a re-layout. Tabs with no
content are omitted instead of rendering empty, verified against a store holding only a plan
(session/cardio/plan survive, the rest vanish). Each tab label carries a count of what is behind
it.

Also fixed an inconsistency the tabs made visible: the weekly protein average of 129 g against a
floor of 129.12 rendered as "under" in the dashboard while nutrition.py's day view said "in
target". Same half-gram tolerance now applied in both, because the two disagreeing is worse than
either answer alone.

## [2026-12-05] fix | Protein headline card was ambiguous, not wrong
Keven asked whether the card labelled "Protein 2026-W49" was really a weekly figure or just
today's total. It was the weekly average - and he was right to doubt it, because with one logged
day the weekly average EQUALS that day's total, so the two were numerically indistinguishable and
the label alone could not settle it.

Split into two cards: "Protein today" (running total, with meal count and "day may not be over")
and "Protein <week> avg", which says "only 1 day logged - not an average yet" below two days and
otherwise gives g/kg, the day count and the target band. A correct number the reader cannot
identify is a reporting bug, even when the arithmetic is right.

## [2026-12-05] decision | Rumpf ergänzt, Muskel-Spalte, Progressions-Bug gefunden
Keven fragte, ob Rücken und Bauch absichtlich fehlen. Antwort: Rücken war bereits abgedeckt
(horizontal + vertical pull = Rudern und Latzug, 6-8 harte Sätze/Woche, plus Erektoren aus dem
Hinge) - aber meine Tabelle benannte nur Bewegungsmuster, sodass das nicht erkennbar war. Das war
ein Darstellungsfehler von mir, kein Planungsfehler.

**Bauch fehlte wirklich.** Echte Lücke, keine Absicht - meine eigene Begründung für Zubehör
(Verbundübungen vernachlässigen kleine Muskeln) gilt für den Rumpf genauso. Ergänzt: je ein
Slot pro Einheit, A = Anti-Extension (Cable Crunch bevorzugt, weil mit Gewicht steigerbar),
B = Anti-Rotation (Pallof Press). Anti-Rotation deshalb separat, weil Kniebeuge und Kreuzheben
dieses Muster GAR NICHT abdecken.

Ergänzt: Spalte 'Trainiert' in beiden Tabellen und im Dashboard (CLI + HTML), damit die
Muster-Benennung nicht länger verdeckt, was tatsächlich trainiert wird.

Beim Verdrahten der Workout-A-Geräte in plan.json (aus der heutigen Baseline-Session, Namen
verbatim aus dem Log) hat die echte Datenlage einen **Logikfehler in prescribe() aufgedeckt**:
beim Seated Row stand 8/12/14 Wiederholungen bei 33 kg im Bereich 6-10 - also klar zu leicht -
und das Tool schlug trotzdem 'mehr Wiederholungen' vor, weil es ALLE Sätze >= hi verlangte und
Satz 1 mit 8 durchfiel. Eine Ramp-Session erzeugt genau dieses Muster. Regel ergänzt: liegt der
MITTELWERT der Wiederholungen am oberen Bereichsende oder darüber, ist die Last zu leicht und es
wird Gewicht aufgeschlagen. Ergebnis jetzt 40 kg, was exakt der Notiz in der Log-Zeile entspricht
('load too light, add a step next session'). Der Fehler wäre ohne echte Daten nicht aufgefallen.

increment_kg in plan.json auf die ECHTEN Pin-Schritte des Studios korrigiert (7 kg Chest Press
und Seated Row, 10 kg Leg Press) - die nominellen 2,5 kg gibt es an diesen Maschinen nicht.

## [2026-12-05] fix | Dashboard language: English throughout
Keven pointed out the dashboard had become a German/English mix. My fault: I answered his German
question in German and then wrote German muscle names into plan.json, which the dashboard renders
verbatim - so a chat-language choice leaked into a build artefact.

Translated: all `muscles` values and slot notes in plan.json, the "Trainiert"/"trainiert" labels
in dashboard.py (now "Trains"/"trains"), and the German sections I had added to
[[Training plan]] (the pattern-naming explanation, the core-work rationale, the volume-check
additions). Verified by scanning the rendered page for umlauts and the two labels - zero hits -
and by viewing it in a browser.

Also carried the fix into `areas/Training plan.md`, which was otherwise English; leaving it mixed
would have been the same error one layer down.

Rule recorded in plan.json's own comment block: human-readable strings in that file stay English,
because the dashboard renders them verbatim and German values reintroduce a mixed-language page.
Conversation language and artefact language are separate decisions - vault and tooling are
English, chat follows Keven.

## [2026-12-05] fix | Dashboard showed the increment but not the current load
Keven: in the plan table he could see the progression step for Workout A but not what he is
actually lifting. Correct - the table had Sets x reps and Step, and the working load only appeared
on the cards for the NEXT session. So the workout that is not next had no visible weights at all,
which is exactly the question a plan view should answer.

Added Current (last logged load x reps, with the date) and Next (the prescription, colour-coded by
action) to the plan tables for BOTH workouts, and a `CURRENT WORKING LOADS` block to the CLI
overview covering both.

Verification note: reading the rendered table back as text showed "5/8/82026-12-05", which looked
like a layout bug. It was not - the date sits in a block-level div and renders on its own line;
innerText extraction had concatenated them. Checked the HTML source and the CSS rather than
guessing from the text dump. Also worth recording: this browser harness would not scroll the page
(scrollY stayed 0, getBoundingClientRect returned 0 for a late element), so visual checks of lower
sections had to go through CDP captures or source inspection instead.


## [2026-12-05] journal | Evening scaffold
Appended `## Evening` to `journal/2026-12-05.md`: carried over today's recorded facts (Workout A
baseline, the treadmill threshold run, sauna, bodyweight 80.7 kg, the KIT lactate ingest, four
estimated meals totalling 147 g), four open prompts, and the items still unsettled from the
morning brief. Inbox empty, so no triage list. Nothing invented.

## [2026-12-06] journal | Morning brief
Schedule: Nikolaus Feier bei Jule, 18:00. Feed grew 19 -> 20 VEVENTs overnight, which answers the
December-empty question by evidence: the calendar is maintained, December is simply thin. New
unknown person "Jule" — no page, no inference drawn. Horrofilm Abend (Mon 07 Dec, plausibly
[[Marco Karpowitsch]]) still absent from every fetch since 2026-12-04 and now one day out.
Open: Workout B baseline (all seven slots unassigned), easy cardio session owed this week
(<129 bpm), /gym has no password, [[Memex]] still the only confidence:low page.

## [2026-12-06] journal | Backfilled 2026-12-05 from Keven's account
He recounted yesterday in bullets; written up as `## The rest of the day` in
`journal/2026-12-05.md`, in his voice, English, nothing added. Fabi's parents Heike and Harthmuth
were over for the day: breakfast, lunch with Fabi and Heike, Thalia Kaiserstrasse, Weihnachtsmarkt
(which answers the evening prompt - it was Fabi and Heike), "Wetten, dass..?" in the evening, three
walks with [[Sam]].

Propagated: [[Fabiola Papke]] gains her parents' first names plus an open question for their
surnames - no pages created, because the schema requires a full canonical name on first write and
the surnames are unconfirmed. [[Fitness and health]] records that the gym membership was signed on
site on 2026-12-05, same day as the first session; which gym it is remains unrecorded.

Open item captured to `inbox.md`: Bauhaus callback about Wandanker expected Monday 07 Dec morning.

## [2026-12-06] journal | Heike and Hartmuth Pradth, and the Wandanker
Follow-up to this morning's backfill. Surnames supplied, so [[Heike Pradth]] and
[[Hartmuth Pradth]] now have pages (full canonical names on first write) and are linked from
[[Fabiola Papke]], [[About Keven]] and index.md. Spelling noted as an open question on Hartmuth's
page: given as "Harthmuth" then "Hartmuth", page uses the latter.

The Wandanker turns out to be a real project, not a passing errand: anchoring their e-cargo bike
on their own space in the building's Tiefgarage against theft. Filed as
[[Cargo bike wall anchor]] with the Bauhaus callback (Mon 2026-12-07 morning) as its state, and
the inbox line removed in favour of the page. Open questions on it include the one most likely to
block: whether drilling in a shared garage needs landlord/WEG approval. Also recorded that the
household owns an e-cargo bike, which the vault did not know.

## [2026-12-06] decision | Wandanker: permission in writing, wall mount, caretaker helping
Keven supplied the blockers' answers the same day the page was filed. Landlord approval for
drilling in the Tiefgarage obtained **in writing by email** - he asked for it deliberately. The
adjacent neighbours already have an anchor in the same wall, which settles substrate and mount
type by precedent. Security bolts ship with the anchor, and the caretaker **Bob** offered to help
mount it and owns the machines.

[[Cargo bike wall anchor]] raised to confidence: high; the three open questions those answers
closed were removed rather than left standing, and what remains is procurement plus the lock and
insurance pairing. Bob recorded under a `## People` note, not as a page: only a first name is
known and the schema requires a full canonical name on first write.

## [2026-12-06] decision | Journal entries are bullet lists, and no separate journal skill
Keven asked whether a `/journal` skill would help. Answer recorded here because the reasoning will
otherwise be re-litigated: no. Slash commands are a fixed registry in the Hermes source
(`hermes_cli/commands.py`), not user-extensible - the only way to get a custom `/word` is a skill
bundle, which merely loads skills, and `second-brain` already auto-loads for note work via the
workspace context. A second skill would duplicate the journaling rules and then drift from them.

What was genuinely missing was intraday convention, so it went into the existing
`second-brain` skill: `references/journaling.md` gained a `## Format: bullets, always` section
(the file already covered the rolling-day workflow, so it was extended rather than duplicated),
and SKILL.md's language section now names the rule.

**Format decision: journal entries are bullet lists, not prose.** Holds however he delivers the
day - prose narration gets converted to bullets at the point of writing, the same translation step
as German-in/English-stored. One bullet per item, in order, his vocabulary; compression may drop
connective filler but never a fact, name, number or reason. Recorded in the Journaling section of
AGENTS.md. Cron's own morning-brief and evening-scaffold sections keep their existing shape.

Cron prompts checked per the standing-decision procedure: both the 07:00 and 21:00 jobs already
instruct themselves to read AGENTS.md (the evening one names the Journaling section), so the rule
propagates to scheduled runs with no prompt edit.

## [2026-12-06] journal | Sam's 7th birthday
Three items appended to `journal/2026-12-06.md` as a new `## The day` section, bullets, his voice,
English: 09:30 walk with [[Sam]], breakfast with Fabi, [[Heike Pradth]] and [[Hartmuth Pradth]],
and Sam's birthday — he turns 7. Morning-brief and calendar sections left untouched.

Propagated: [[Sam]]'s age open question is **closed** — birthday 6 December, born 2019-12-06,
recorded with provenance; `index.md` one-liner carries the birth date. Heike's and Hartmuth's pages
note a second consecutive day of the visit (breakfast again), so the stay spanned the weekend.

## [2026-12-06] journal | Housework batch, and a new Household area
Five more items appended inside the same `## The day` section (one section per rolling day, not a
heading per batch): 1 kg hummus made, 500 g of it a Mitbringsel for tonight's Nikolaus Feier;
laundry; Rocky sent round to vacuum; bed made; bins out.

Harvested one real fact from the routine: **Rocky**, their named robot vacuum and mop, was unknown
to the vault. No household page existed to own it, so created `areas/Household.md` — the flat, the
Tiefgarage parking space and e-cargo bike, Bob the Hausmeister, the H2C, and Rocky — pulling
together facts that were scattered across [[About Keven]] and [[Cargo bike wall anchor]]. Linked
from both plus `index.md`. Open questions on it: Rocky's make/model, whether it mops in normal use,
chore split, appliance service dates.

No protein row for the hummus: he made it, he did not say he ate any, and `data/` takes no invented
rows.

## [2026-12-06] decision | Vault dashboard replaces the /gym page
At Keven's request the single training page at `/gym` became a general dashboard at `/vault`:
an overview, **Health** (`/vault/health`, the training dashboard embedded unchanged) and a new
**Journal** section (`/vault/journal`). `/gym` redirects. New page [[Vault dashboard]]; the
"Live at" section of [[Training plan]] now points there; `index.md` updated.

Three decisions of his, recorded on the page: **JavaScript is allowed** from now on (the training
page had been built no-JS; it stays functional without it), **authentication is HTTP Basic**
(chosen over passkeys and a login form), and **data is always read from the vault**. The auth
check sits in the application rather than in Traefik and fails closed, so the dashboard serves
nothing until he sets a password in a shell on the host. That closes the "`/gym` has no password"
item the morning briefs had carried since 2026-12-05.

No vault format was changed. The journal view reads the day files as they are and has to infer
section authorship from heading names; three format questions that would firm this up are parked
under *Open questions* on [[Vault dashboard]] for discussion, per his instruction to talk formats
through before touching them.

## [2026-12-06] schema | Day file format for the journal
Keven agreed to all three format proposals raised by the [[Vault dashboard]] work. Recorded in
`AGENTS.md` as a new *Day file format* subsection under Journaling:

1. **Reserved headings.** `Morning brief`, `Evening` and `Assistant notes` belong to the
   assistant; every other level-2 section is his entry; nothing sits above the first heading.
2. **Fixed evening scaffold.** Sub-headings `On record`, `Prompts`, `Still open`; prompts are
   task-list checkboxes, ticked by the session that writes the entry answering them. Ticking is
   the only edit allowed in a job-written section.
3. **One wording for late write-ups.** First line under the heading: "Recounted on" plus the date.

Why: the dashboard was inferring authorship, prompts and late write-ups from habit, and had
already miscounted one day. Before this, the rule was only "cron sections keep their own shape".

Applied: the assistant's opening line in `journal/2026-12-03.md` moved under `Assistant notes`
(the one file change he approved), so that day no longer counts as an entry. The 21:00 job's
prompt now spells out the scaffold shape; the 07:00 and weekly prompts were re-read and needed no
change. The second-brain skill and the dashboard's journal reader follow the same contract.

Not done: the evening scaffolds of 2026-12-04 and 2026-12-05 and the longer recounted note on
2026-12-05 were left as written; converting them is an open question on [[Vault dashboard]].
Not yet verified: no scaffold has been written by the job in the new shape; the first is due
tonight.

## [2026-12-06] schema | Older evening scaffolds converted to the day-file format
At Keven's request the `## Evening` sections of `journal/2026-12-04.md` and `journal/2026-12-05.md`
were rewritten into the fixed shape (`On record`, `Prompts`, `Still open`). This closes the
conversion question on [[Vault dashboard]] and supersedes the "Not done" note in the entry above.

What changed, and nothing else: section lead-ins became the three sub-headings; each prompt became
a task-list item with its wording unchanged (on 2026-12-05 the italic-parenthesis wrapper around
each prompt was dropped); the "inbox is empty" line became a bullet under `Still open`; the empty
`Reflection` placeholder on 2026-12-04 was removed. Checked with a word-level diff against the
previous commit. Text outside the Evening sections is untouched apart from `updated:` on
2026-12-04.

Which lines count as prompts was read from the job's delivered messages of those evenings, not
guessed: on 2026-12-04 the two lines under "Not recorded, and I'd have to say so myself" had been
sent as prompts, and the "Open questions worth a minute" as open items. Two further prompts sent
that evening (which of the day's vault work he had wanted to do; the trainer and sleep-tracking
calls) were never in the file and were not added.

Ticks were decided after the fact, so the evidence is recorded here:

- **2026-12-04, ticked:** "Did I train, and is the first baseline session on for Monday?" The
  2026-12-05 entry *First training session* opens "Started training today rather than waiting for
  Monday".
- **2026-12-05, ticked:** "Weihnachtsmarkt with — who, and how was it?" The entry recounted on
  2026-12-06 says it was with Fabi and Heike and states that the question is answered. It says
  nothing on how it was.
- **Left open (4):** three weeks without a cigarette; what the chest-press and row misjudgements
  say about reading effort; what else is judged by feel; why the first session was on a Saturday.
  No later entry answers them.

The dashboard now shows "1 of 2 prompts open" for 2026-12-04 and "3 of 4 prompts open" for
2026-12-05. The longer recounted note on 2026-12-05 was not part of the request and is unchanged.

## [2026-12-06] decision | Horrofilm Abend (07 Dec) is cancelled — three-day discrepancy closed
Keven confirmed in conversation that tomorrow's horror-film evening is off and the event no longer
exists. This resolves the calendar discrepancy carried by the morning brief on 2026-12-04, -05 and
-06: the "Horrofilm Abend" read off the feed on 2026-12-03 for Mon 07 Dec disappeared from every
later fetch because it was called off, not because of a parse failure or a misread. Pages touched:
[[Marco Karpowitsch]] (the *Superseded* block replaced with a *Resolved* one; his involvement was
never confirmed and is now moot), `journal/2026-12-06.md` (`## Assistant notes`). Mon 07 Dec is
genuinely free. Job-written sections of 2026-12-04/-05 that list the item under *Still open* were
left untouched per the day-file contract.

## [2026-12-06] journal | Four open prompts answered; fixed training days retired
Keven answered the four prompts left open by the evening scaffolds of 2026-12-04 and 2026-12-05.
His answers are in `journal/2026-12-06.md` under `## Looking back at the open prompts`, as bullets
in his voice; the prompts were ticked in their own day files in this commit. All four prompts in
the 2026-12-05 scaffold are now closed, and the 2026-12-04 scaffold has none left open.

Ticks and their evidence:

- **2026-12-04, cigarettes:** "Bisher nicht geraucht, laeuft gut!" - 22 days since 2026-11-14,
  first self-report on how the cessation is going. Recorded on [[Fitness and health]].
- **2026-12-05, chest press vs. row:** he has to judge effort better and expects that to come with
  time.
- **2026-12-05, what else is judged by feel:** muscular load in training, same problem as the
  cardio pacing. Recorded under *Effort calibration* on [[Training plan]] with the consequence
  spelled out - while the estimate is unreliable, reps against the range decide load and heart
  rate decides cardio intensity; RPE stays logged because its drift is how calibration gets
  measured.
- **2026-12-05, why Saturday:** he had the time and wanted to start.

**Decision with reach: training days are no longer fixed.** The Mon/Wed/Fri schedule recorded
2026-12-04 was an assumption; his rule is three sessions a week, regularly, with sensible recovery
gaps, on whichever weekdays work. Propagated everywhere it was encoded: [[Fitness and health]]
(Gym section, plus the Saturday first session reframed as a choice rather than slippage),
[[Training plan]] (*Shape* and the status line; the missed-session argument now carries the
flexible-days rule), and `data/training/plan.json`, where `schedule.days` became null and
`schedule.day_policy` ("flexible days, min. 1 rest day between sessions") plus
`min_rest_days_between: 1` carry the rule. `dashboard.py` gained `schedule_label()` and the three
sites that joined the weekday list now render the policy - verified on `next`, `overview` and the
served HTML fragment. Adherence was always computed from `sessions_per_week`, so no number moved.
Cron prompts were re-read: none encoded the weekdays. Note: `data/training/dashboard.html` is a
stale artefact from 2026-12-05; the served page renders live, so it is unused.

Also closed on [[Fitness and health]]: two `## Open questions` answered long ago (whether gym
progress should be tracked in the vault; whether a baseline was worth recording) were resolved
rather than left standing. The quit-smoking anniversary question stays open.

## [2026-12-06] decision | Vault dashboard: sign-in moved to one address, pages made unstorable
Keven reported that the sign-in dialog for the [[Vault dashboard]] did not open on his phone. The
server log showed the phone's requests arriving and being answered with the password challenge,
so the browser was receiving it and not prompting.

Cause, inferred and not confirmed on the phone: the Hermes WebUI on the same hostname installs a
service worker covering the whole hostname. It loads every page itself, `/vault` included, and a
browser does not show the Basic-auth dialog for a request made by a service worker.

Two changes to `tools/vault_server.py`, both recorded on [[Vault dashboard]] under *Sharing a
hostname with the WebUI* and in `native-deployment.md`:

- The password is now asked for only at `/vault/login`, an address that worker leaves alone;
  every other page redirects there until the browser is signed in. Still HTTP Basic.
- Pages are sent with `Vary: *`. Testing showed the worker had been keeping a copy of the last
  vault page opened and would serve it without sign-in when the server was unreachable.

Checked with the WebUI's real worker in front of a test copy of the dashboard, in Chrome. Not
checked: the dialog itself (the test browser cannot display one) and anything on the phone.

New open question on the page: whether the dashboard should get a hostname of its own, which
would remove both problems instead of working around them. That needs a home-lab registry entry
and is his decision.

## [2026-12-06] journal | Lunch logged, second dog walk
Two items appended inside `## The day`: 2 portions of spaghetti for lunch ("same as yesterday"),
and a second walk with [[Sam]].

`data/nutrition/protein.csv` gained the lunch via `nutrition.py meal`: **64 g, estimated** —
carried over from the 2026-12-05 lunch row he pointed at (2 portions vegan Spaghetti Bolognese,
Ruegenwalder vegan Muehlen Hack ~180 g, a little Parmesan), with a note saying the grams were
carried over rather than re-derived, so a later reader cannot mistake it for a fresh estimate.
Day stands at **133 g across 3 meals** against a derived 129-162 g band (1.6-2.0 g/kg at 80.9 kg,
W49 average) - in target at 1.64 g/kg, softest meal estimated.

Not logged: no cardio row for the walk. He reported it as a dog walk, not a session, and there is
no duration or heart rate - the week's owed easy session stays owed rather than being credited to
an unmeasured walk.

## [2026-12-06] query | Open-questions sweep, and nine of them answered
Collected every `## Open questions` block in the vault (25 items on 19 pages) and sorted them by
cost-to-answer against value, rather than reporting them as one undifferentiated list. He then
answered the cheap high-value cluster in one go. Pages touched:

- [[Heike Pradth]], [[Hartmuth Pradth]] — both live in **Altwap**; the where-do-they-live question
  closed on both pages. Hartmuth's spelling **confirmed** ("Harthmuth" was the typo), so that
  question is deleted rather than left standing.
- [[Fabiola Papke]] — gained a `## Work` section: **physiotherapist**, currently in a
  **Wiedereingliederungsverfahren** (German phased return to work after a long illness, so reduced
  hours ramping up). The illness itself is deliberately **not** recorded - he did not name it.
  New question: whether the procedure has dates worth having in the calendar.
- [[Milena Zbornik]] — identity confirmed; the stale "Milena unidentified" question on
  [[About Keven]] is deleted. The page had existed since 2026-12-03 while the question kept
  standing - a contradiction the sweep found rather than the linter, which only checks mechanics.
- [[Training plan]], [[Fitness and health]] — gym is **Fit In** (Karlsruhe); **no injuries or
  limitations**; **Workout B's machines and loads get chosen live in the gym**, so the B baseline
  needs nothing from him in advance and closes by training. Session length stays unsupplied and
  will be **derived from logged sessions** instead of asked for again, since he has no routine yet
  to estimate from.
- [[Household]] — Rocky is a **Roborock S8 Max V Ultra**; vacuums and mops, separately or at once.
- [[About Keven]], `index.md` — one-liners updated to match.

Open spelling question kept on [[Heike Pradth]]: **"Altwap"** matches no German municipality;
**Altwarp** (Vorpommern) is the likely intended name. His spelling stands on the page until he
confirms, per never-silently-correct. Distance from Karlsruhe - and so how often they can be
around - hangs on the answer.

Left deliberately unasked: the five `areas/Work.md` questions, one of which is whether work
knowledge belongs in this vault at all.

## [2026-12-06] decision | Altwarp confirmed; the Pradths live 868 km away
Keven confirmed the spelling: the in-laws' home is **Altwarp**, not "Altwap" - Vorpommern-
Greifswald, Mecklenburg-Vorpommern, on the Stettiner Haff at the Polish border. The open question
raised on [[Heike Pradth]] an hour earlier is therefore closed and deleted, not left standing with
an answer beneath it. (The entry above keeps the earlier spelling because log.md is append-only;
the pages carry the corrected one.)

Checked rather than asserted: **868 km, ~8.5 h driving** from Karlsruhe (OSRM via the maps skill,
2026-12-06; straight line 665 km). Recorded on [[Heike Pradth]] with the method and date, and
referenced from [[Hartmuth Pradth]], [[Fabiola Papke]], [[About Keven]] and index.md.

Why it is worth a number: it reframes the visit. A weekend stay by in-laws who live 868 km away is
a planned trip, not a drop-in, which is the reading the 2026-12-05/06 journal entries now carry.
New open question in its place: how often they come down, and whether Christmas is a fixed visit.

Note for later: the maps skill's SKILL.md gives the script path as
`~/.hermes/skills/maps/scripts/maps_client.py`, but it actually lives under
`~/.hermes/skills/productivity/maps/scripts/`. Worth fixing in the skill.

## [2026-12-06] lint | Weekly review
First weekly review; the vault is four days old, so the window is its whole existence
(2026-12-03 → 2026-12-06). Linter: 43 pages, 6 raw sources, **1 finding** — [[Memex]] is still the
only `confidence: low` page, as it has been in every morning brief since the vault was created.
`inbox.md` empty, zero untriaged lines; the one line that existed this week (the Bauhaus callback)
was promoted to [[Cargo bike wall anchor]] and deleted the same day, which is the intended path.

Mechanical fixes applied:

- **`index.md` was missing six of the eleven people pages** — [[Daniela Hophan]], [[Sven Klein]],
  [[Jana Putrenkow]], [[Marco Karpowitsch]], [[Milena Zbornik]], [[Max Gunzinam]]. All six were
  created at vault creation on 2026-12-03 and never catalogued, so a reader starting from the
  index could not find Keven's mother. The linter does not check index coverage (it checks
  inbound links, and these had them), so this had been invisible for four days.
- Added a line to `index.md`'s *How to read this vault* pointing at `data/`. The CSV layer was
  undiscoverable from the index.
- [[Fitness and health]] stated the protein band as "At 80.7 kg that is **129–161 g/day**"
  immediately above the rule that the target is never stored. Already drifted — the W49 average of
  80.9 kg gives 129–162. Rewritten as a dated illustration of both figures, with the instruction
  to ask the tool for the live band.
- [[Cargo bike wall anchor]]: Bob's surname added as an explicit open question. It was recorded as
  "surname unknown" in a `## People` note, which is where the fact belongs but not a surface any
  sweep reads.

Surfaced, not touched: the four *Questions for Keven* on [[Home lab open questions]], untouched
since 2026-12-04 and never carried by a brief — including mirroring the deleted `media/README.md`
NFS→SMB diagnosis, which currently exists only in git history. The stale
`data/training/dashboard.html` artefact (deletion is his call). The five [[Work]] questions,
one of which is whether work knowledge belongs in this vault at all and blocks the other four.
Whether the gym "Fit In" deserves the vault's first org page. Whether the 2026-12-06 open-questions
sweep should be filed under `queries/`, which is still empty while `log.md` carries a `query`
entry.

Training, for the record rather than as a judgement: **2026-W49 closed at 1 of 3 sessions** (the
plan was written 2026-12-04 and the first session was 2026-12-05, so the week was always short),
Workout B's baseline is still uncaptured and closes by training rather than by information, and
the easy cardio session owed under 129 bpm rolls into W50 uncredited — no walk was logged as
cardio. Protein tracking is time-boxed to 2–3 weeks from 2026-12-05, so a review falls due
around 2026-12-19.

No contradictions found between pages. Nothing was resolved or deleted on judgement.

## [2026-12-06] decision | Proton Contacts is the source of truth for contact fields
Keven asked whether structured contact data could live in **Proton Contacts** while the vault keeps
only the personal/narrative layer. Answer: yes as a convention, no as a synchronisation - and the
distinction matters enough that it is written down here as well as in the schema.

**Verified before agreeing** (Proton's own documentation, 2026-12-06): Proton Contacts detail
fields - phone, address, birthday, notes - use **zero-access encryption**, decrypted only in his
browser with his password. There is no API and no CardDAV; export is a manual click producing a
`.vcf`. Two search hits advertising a "Proton API" were **Proton.ai**, an unrelated B2B company -
not Proton AG. Third-party CalDAV/CardDAV bridges exist and were not recommended: same ToS class as
hydroxide.

So the rule is a **deferral, not a lookup path**. The vault stops holding these fields and stops
asking for them; the agent answers "that is in Proton Contacts" rather than guessing.

The split, as agreed:

| Proton Contacts | The vault |
|---|---|
| birthday, postal address, phone, email, organisation field | relationship, role in his life, shared history |
| anything that is a form field | context, interpretation, what a fact means |

**The functional consequence, measured rather than assumed.** Proton Contacts birthdays do not
reach the published calendar feed: the feed's 20 events contain exactly one birthday-shaped entry,
"Geburtstagsfeier: Marco Karpowitsch", which is a manually created party event. So a Contacts-only
birthday can never surface in the morning brief. **His chosen fix: add recurring yearly events in
Proton Calendar** for the birthdays he wants surfaced. Tested that this actually works rather than
assuming it - `agenda.py` expands `FREQ=YEARLY` all-day events correctly over a four-year window.
Minor defect found while testing and *not* fixed: a 29 February recurrence falls back to 28
February and then stays on the 28th even in later leap years. Harmless for this use; his call.

Exceptions and judgement calls, decided with him:

- **Pets are exempt.** [[Sam]]'s birthday stays in the vault - a dog is not a contact.
- **A location may stay when it anchors an insight.** "Altwarp, 868 km away, so a visit is a
  planned trip" is knowledge and stays; a street address is a form field and does not.

Pages edited: [[Heike Pradth]], [[Hartmuth Pradth]], [[Daniela Hophan]], [[Marco Karpowitsch]],
[[Fabiola Papke]] - birthday and address questions removed, with a one-line pointer so a future
reader knows the absence is deliberate. Marco's page previously **inferred** a birthday "on or near
29 November" from a party event; that inference is now removed rather than kept, since a party date
is not reliably a birthday and the field is held elsewhere. [[Sam]] gained the exception note.

The `second-brain` skill carries the agent-side rule, which is what the three cron jobs load, so
the policy reaches scheduled runs. **Still pending: the governing section in `AGENTS.md`** - the
write needs Keven's approval (protected file) and had not been applied when this entry was written.
Memory could not be updated this turn either (char budget). Both are follow-ups, not decisions.

The generalisable lesson, recorded because the next such split will look identical: when the user
names an external system as source of truth, the vault's real job is to **stop asking** - and that
refusal must be written into the schema, or the scheduled lint and review passes keep manufacturing
open questions the user already answered by choosing where the data lives.

## [2026-12-06] schema | Contact-data rule written into AGENTS.md; pet exception withdrawn
Keven approved the protected-file write that the previous entry recorded as pending, and closed the
one loose end in the rule at the same time: **the calendar path needs no contact record**, so a
dog's birthday can be a recurring Proton Calendar event just like a person's. The pet exception
therefore had no reason to exist and is withdrawn - the rule now has **no exceptions**, which is
worth more than the one date it was protecting.

`AGENTS.md` gained the governing section (*Contact data: Proton Contacts is the source of truth*),
placed before *Language* so the storage conventions read together: the field/knowledge split as a
table, the zero-access-encryption finding with its verification date, the no-asking rule and why
(scheduled passes re-raise deleted questions otherwise), the calendar-is-the-reminder-path
consequence, and the two worked examples of keeping the inference rather than the field.

[[Sam]] rewritten accordingly: **"turned 7 in December 2026, entering the senior half of a Golden
Retriever's span"** - the age and what it implies for vet care stay, the date of birth goes to the
calendar. index.md matches. The `second-brain` skill lost its pets-are-exempt bullet and gained the
no-exceptions wording, so interactive and scheduled runs agree with the schema.

Memory updated too, on a second attempt: the Proton entry now records Contacts as source of truth
and unreadable by design. The first attempt failed on the char budget and on a stale `old_text` -
another session had edited the entries in between, which is the standing reason to re-read before
patching shared state rather than trusting remembered wording.

## [2026-12-06] journal | Evening scaffold for 2026-12-06
Carried over what the vault already holds about the day (two Sam walks, breakfast with the
Pradths, Sam's 7th birthday, 1 kg of hummus, housework, lunch, the conversation with Fabi about
her family; 81.1 kg; three estimated meals totalling 133 g with no dinner logged; no training or
cardio). Four prompts, all tied to what is actually missing: the Nikolaus Feier at Jule's and who
Jule is, tonight's unlogged food, whether the owed easy cardio session can count a Sunday of dog
walks, and the still-unassigned Workout B slots. Verified while writing that `/vault` now
redirects to a login page, so the morning brief's unprotected-dashboard item is closed.

## [2026-12-06] journal | Nikolaus Feier at Jule's
Appended inside `## The day` (not as a new heading, and not into the 21:00 scaffold's sections):
at Jule's Nikolaus Feier in the evening until just before 22:00, a few nachos with hummus there.
That answers two of the scaffold's four prompts - what he ate tonight, and that the party happened
- and leaves the "who is Jule" half of the first one open, which is his to answer or not.

`protein.csv`: snack **9 g, confidence `guessed`** - the first `guessed` row in the series. He gave
no quantity, so the number is a stand-in (~40 g tortilla chips + ~80 g hummus) and the note says
so, with an amend invited. The day now reads **142 g across 4 meals**, in target at 1.76 g/kg, but
its provenance is `guessed` rather than `estimated`, because an aggregate inherits its weakest row.
Worth remembering when the week is averaged: the figure looks better than its evidence.

[[About Keven]] gained an open question for **"Jule"**: she hosted the party and is the only
December entry in the calendar, but no surname was given, so no page was created - a half-named
page would have to be retired and relinked later, while an open question costs one answer. The
morning brief has flagged her twice now; recording it on the hub page means it survives, which
journal prose does not.

## [2026-12-06] journal | Julia Proest ("Jule") gets a page
Surname supplied, so the name the morning brief had flagged twice becomes a page:
**[[Julia Proest]]**, full canonical name on first write. Close friend of both Keven and
[[Fabiola Papke]], one of Fabiola's **witnesses (Trauzeugin) at their wedding**, studied law, works
as a **Beamtin for the state of Baden-Wuerttemberg**. The policy area is unrecorded - he could not
name it offhand, so it is an open question rather than a guess.

Linked from [[Fabiola Papke]] (the Trauzeugin relationship, on her page because it is hers),
[[About Keven]] and index.md. The journal bullet now points at the page. The "who is Jule" open
question on [[About Keven]] is deleted, not annotated.

**Found while propagating, and the more interesting yield: the wedding itself is unrecorded.** The
vault has said "married to Fabiola" since 2026-12-03 and now knows who stood witness, but holds no
date and no place - so it could not answer "when is your anniversary" or place the Trauzeugin fact
in time. Raised as an open question on [[About Keven]], with the note that an anniversary Keven
wants surfaced is a calendar entry, not a vault field, per the contact-data rule set earlier today.
That is the rule's first real test and it holds: the vault records the relationship, the calendar
would carry the date.

## [2026-12-06] decision | Reversed: contact fields are recorded in the vault after all
Keven reversed this morning's single-source rule a few hours after setting it. His reasoning, and
it is the right one: **Proton Contacts cannot be read by this agent, so making it the only home for
birthdays and addresses did not centralise that data - it removed it.** Duplication is the lesser
problem; if the two copies drift, that gets solved when it happens rather than pre-empted now.

New rule: **recorded in the vault, mastered in Proton Contacts.** Record birthday, address, phone,
email and similar fields when he volunteers them, and ask when they matter. Two guards keep the
duplication honest:

- **Attribute and date every such field** (`(Keven, YYYY-MM-DD)`), so a stale value is visibly a
  value from a given day rather than a timeless truth. A birthday will not drift; an address will.
- **Proton Contacts wins any conflict** - update the page, do not record both sides as contested.
  That is a deliberate, narrow exception to the never-overwrite-a-contradiction rule, because
  unlike two sources disagreeing, here one side is known to be authoritative.

What carries over from the superseded rule, because it was never about ownership: **a date on a
wiki page is a record, not a reminder.** Nothing scans person pages for upcoming dates, and
Contacts birthdays do not reach the published feed either, so a birthday he wants surfaced still
needs a recurring yearly Proton Calendar event. Holding the date in the vault does not make the
morning brief mention it.

Touched, per the standing-decision procedure: `AGENTS.md` (section rewritten in place and
retitled, with the reversal and its reason stated rather than appended beneath the old rule), the
`second-brain` skill, memory, and the five person pages that had carried the no-asking pointer -
[[Heike Pradth]], [[Hartmuth Pradth]], [[Daniela Hophan]], [[Fabiola Papke]], [[Marco Karpowitsch]].
Birthday questions are back on each, Marco's "on or near 29 November" inference is restored as an
open question, and [[Sam]]'s date of birth (2019-12-06) is back on his page and in index.md.
Cron prompts needed no edit: all three read `AGENTS.md` at the start of every run.

**The lesson, which is the part worth keeping:** before accepting an external system as sole source
of truth for a data class, check whether this agent can actually *read* it. "Authoritative" and
"reachable by the thing that has to answer the question" are different properties, and conflating
them cost a full reversal across schema, skill, five pages and memory inside one day. Recorded in
the skill so the next such proposal gets the check before the rule.

## [2026-12-06] journal | Prompt tick, and the easy cardio session expires tonight
Ticked the evening prompt his 22:00 message answered (what he ate at the party) - it should have
been ticked in the commit that wrote the answer, not in a later pass. The tick is where "closed" is
stored and the dashboard counts the unticked ones, so a late tick means the dashboard reported one
too many open prompts for half an hour.

Two prompts are left **deliberately unticked because each has a live unanswered half**: "how was
the party, and who is Jule" (Jule answered in full - [[Julia Proest]] now has a page; how it went
not reported) and "when do I go, and do I pick the machines beforehand" (the machines question is
settled - chosen live at Fit In - the timing is not). Ticking a half-answered prompt would record
his silence as an answer.

**Finding worth more than the tick: the owed easy cardio session expires tonight.** The training
week is ISO W49, which ends today - it is Sunday - and `training.py report` shows W49 with exactly
one cardio session, the 2026-12-05 threshold run. So the "1 of 2 done, 0 easy" the morning brief
and evening scaffold have both carried all day is not a task for later this week; there is no later
this week. It lapses at midnight unless he walks tonight. Reported to him rather than silently
rolled into next week, because a target that quietly re-bases is a target that never binds.

## [2026-12-06] journal | Party recounted, Workout B planned for Monday
Four items appended inside `## The day`, and the two half-answered evening prompts are now ticked
in full: the party was good, they arrived just after 18:00, Fabiola left around 20:30 and he got
home around 22:00, another dog walk after that, and he expects to go to the studio tomorrow and
start Workout B. All three evening prompts that had answers are ticked; the easy-cardio one stays
open because it is a decision, not a question about the past.

[[Julia Proest]] updated with the timings and that Fabiola was there too - the page now records a
shared evening rather than a party Keven attended alone, which is the detail that makes the
"close friend of them both" description legible.

**Not logged, deliberately:** no cardio row for the late dog walk. He mentioned it as a walk, not a
session, and gave no duration or heart rate - and this is exactly the case where a row would be
tempting, since the week's owed easy session expires at midnight tonight. Writing an unmeasured
walk into `cardio.csv` to close a gap would be fabricating the evidence that the gap is closed.
**W49 therefore ends 1 of 2, 0 easy**, and the record says so.

Workout B's timing is now a stated intention rather than an open question, so the dashboard's
`NEXT SESSION: Workout B` has a date behind it. The seven unassigned slots are filled live at
Fit In tomorrow, per the 2026-12-06 decision - nothing to prepare beforehand.

## [2026-12-06] decision | W49 closed 1 of 2 cardio, not rolled into W50
Keven's call on the last open evening prompt: **close the week as it actually was.** The easy
cardio session did not happen, the two dog walks do not substitute for it, and the new training
week starts regularly tomorrow. All four of today's prompts are now ticked.

Recorded on [[Training plan]] under *Cardio* as its own dated subsection, because the reasoning
generalises beyond this week:

- **An unmeasured walk is not a logged session.** Nothing went into `cardio.csv` - a walk with no
  duration and no heart rate cannot be shown to have been under 129 bpm, and a row written to close
  the gap would fabricate the evidence that the gap was closed.
- **A missed target is not re-based.** The shortfall stays attached to W49 instead of becoming
  "owed" in W50. Adherence only carries information if a missed week is allowed to read as missed;
  silently carrying debt forward makes every later figure a fiction.

His phrasing was the operative part - *"was der Wahrheit entspricht"* - and it is the same standard
the `data/` rules already enforce for invented rows, applied by him to a week he could have had
counted differently. Worth noting because it is the user, not the schema, choosing the honest
record over the flattering one.

W50 starts with Workout B tomorrow at Fit In; seven slots get filled live.

## [2026-12-06] query | Gap sweep: 42 open questions on 21 pages, one stale contradiction fixed
Second sweep of the vault's own `## Open questions` today, run before answering because five pages
changed since the morning pass. Grouped by cost-to-answer rather than listed flat.

**Fixed in passing, the same class of defect the morning sweep found with Milena:**
`areas/3D printing.md` asked *"Who is Sven?"* while [[Sven Klein]] has had a `confidence: high`
page since 2026-12-03 - and the area page did not even wikilink him, so the graph showed no edge
between Keven's main hobby and the friend who shares it. Question deleted, the mention turned into
links to [[Sven Klein]] and [[Jana Putrenkow]], `## See also` extended. The duplicate
prototype-handover question now lives only on Sven's page, which owns it.

That is twice in one day that a question outlived its answer because answers get filed on a
different page than the question. Worth watching as a pattern: the open-questions list is written
once and closed by hand, so every new page should prompt a grep for questions it just answered.

Reported to him as four groups: one-answer-fills-several (birthdays, the Pradths' occupations,
Marco's instrument), blocking something concrete (nothing today - Workout B's slots close by
training tomorrow), waiting on an external event (Bauhaus callback, Memex ingest), and deliberately
not asked (the five `areas/Work.md` questions plus the work-shaped ones on [[About Keven]]).

## [2026-12-06] query | Gap sweep answered: 7 new pages, 44 -> 51
He answered most of the cheap-and-high-value cluster in one message. Vault went from 44 to 51
pages; the lint stays at its single Memex finding.

**Birthdays.** [[Fabiola Papke]] born **1993-06-27**. [[Marco Karpowitsch]]: **29 November
confirmed**, year unknown - so the inference the morning sweep had deleted comes back as a
*recorded fact* for the day with the year as the remaining question, which is a different and much
smaller gap than "exact birthday unknown".

**The Pradths visit roughly once a year**, which the 868 km explains, and **Christmas is not a
fixed occasion** - Fabiola sometimes goes up instead, not in 2026. That reframes last weekend: the
journal now describes an unusual event rather than a routine visit, which is the sort of thing a
later reader would otherwise get wrong.

**[[Daniela Hophan]]** lives in **Lingenfeld** (Pfalz) with her husband, so **[[Walther Hophan]]**
is a new page. Measured rather than estimated: **37.6 km / ~31 min from Karlsruhe** (OSRM,
2026-12-06) - and the check corrected my own guess, since Lingenfeld is in the Landkreis
**Germersheim**, not the Rhein-Pfalz-Kreis. Recorded as the contrast it is: his mother is an
afternoon's drive away, his in-laws a day's journey.

**New page [[Wedding]]**, because the marriage is two events a year apart and no person page can
own that: **civil ceremony Rheinsheim 2022-10-01**, **celebration Hofgut Maisenburg 2023-09-03**.
Filed under `concepts/` as a shared household fact rather than on either partner's page. Three
witnesses, two of them new pages: [[Myriam Leyser]] (Fabiola's second) and [[Johannes Reus]]
(Keven's), alongside [[Julia Proest]]. Open question kept: which of the two dates he counts as the
anniversary - and the reminder for it is still a calendar event, not this page.

**[[Reaching 62 F]] rewritten**: **instrumental post-rock**, four-piece, line-up as a table -
[[Benjamin Ashbrooks]] guitar, [[Rupert Benda]] keys/synth, [[Christian Zander]] drums, Keven bass
and bass synth. Three of the page's four questions closed; status and releases remain, plus a new
one asking whether [[Marco Karpowitsch]], also a musician, connects to the band at all.

**Flagged rather than silently corrected:** he wrote "Benjaming Ashbrooks". *Benjamin* is assumed
and the page says so in an open question - a first name is exactly the field where a silent fix
becomes an invented fact, and the full-canonical-name rule makes a renamed person page expensive.

Also not inferred: whether "Hophan" is Daniela's married name, and so whether Walther is Keven's
stepfather or his father. The surname does not settle it (Keven's is Iwansky), so it is an open
question on both pages.

Still deliberately unasked: the five `areas/Work.md` questions. He asked what they are, so they
were reported to him as a list - which is not the same as interrogating him for the answers.

## [2026-12-06] decision | New job at Schwarz Digits, and the current role stays undocumented
The substantial news of the day, and it changes how `areas/Work.md` is maintained rather than just
what it says. **Keven starts at [[Schwarz Digits]] in January 2027 as Senior Professional Software
Engineer, Data / AI Platform**, with [[Michael Wolber]] as his Engineering Manager.

**His boundary, stated plainly and worth honouring exactly:** he does not want the vault
"verunreinigt" with detail about the current role that he will not need in four weeks. So the four
questions `Work.md` had carried since 2026-12-03 - team shape, which recurring work to support,
who the platform serves, which inference stack - are **withdrawn, not left open**. Answering them
would produce precisely the pages he is declining. The page says so in place, so a later reader
(or a weekly review) sees a decision rather than an oversight. One new question replaces them:
whether he wants work knowledge recorded **once the new job starts**, since a no about the old job
does not carry over to the new one.

Two new pages. **[[Schwarz Digits]] is the vault's first `orgs/` page** - the category had been
empty since the schema was written. Grounded rather than asserted from memory (Wikipedia and
stackit.com, read 2026-12-06): the IT and digital division of the Schwarz Gruppe (Lidl, Kaufland),
based in Bad Friedrichshall, with **STACKIT** as its Neckarsulm-based sovereign-cloud arm, built
from 2018 so the group's own KRITIS-classed infrastructure could run on a European platform and now
sold externally too.

The analytically useful part, recorded on the page: this is a **lateral move within European
sovereign cloud**, not a change of domain - he goes from an inference platform at a European cloud
provider to a data/AI platform at one whose first customer is its own retail parent. So the
assistant's technical defaults (Go, Kubernetes) carry over unchanged, while the concerns worth
tracking shift from inference serving to data pipelines, model stores and the training/inference
split. `Work.md` now says that rather than leaving it to be re-derived.

Two corrections closed in the same pass: **[[Benjamin Ashbrooks]]**' first name confirmed (the
"Benjaming" was a slip, and the page records the confirmation rather than silently dropping the
question), and **[[Walther Hophan]]** is Daniela's **new partner, explicitly not Keven's father** -
so "Hophan" is her married name and the descent question on both pages is settled.

Vault at 53 pages; lint unchanged at its single Memex finding.

## [2026-12-06] decision | Schwarz Digits: Bad Friedrichshall on paper, fully remote in practice
Closes the entity/site question raised on [[Schwarz Digits]] an hour earlier: he is employed at the
**Bad Friedrichshall** headquarters and works **fully remote, five days a week from home**.

Measured rather than asserted: **93 km / ~1 h by car** from Karlsruhe (OSRM via the maps skill,
2026-12-06; straight line 64 km). That is the number that makes the arrangement legible - a daily
commute would be two hours of driving, so remote is what makes the job possible without moving,
and an on-site day is a deliberate trip rather than a variation of the normal week.

Recorded on [[Work]] with two consequences that will matter for ordinary scheduling questions: his
working day happens in the flat [[Household]] describes and on the same LAN as the [[Home lab]],
and calendar entries during work hours are at home unless they say otherwise. Replaced the closed
question with the one it raises - how much on-site presence is expected anyway (onboarding, team
events, planning).

Memory updated on this turn's first attempt after yesterday's budget failures: the user profile now
carries the new employer, the remote arrangement and the manager, and four neighbouring entries
were shortened to make room. Worth noting as a recurring cost - the profile is at 99% of its
budget, so every future fact there displaces an existing one.

## [2026-12-07] journal | Morning brief for 2026-12-07
Empty calendar (verified: 20 VEVENTs, all parsed, feed ends 2026-12-06; next is Paartherapie
11 Jan 2027). Carried forward: Bauhaus callback expected this morning ([[Cargo bike wall anchor]]),
Workout B with seven unassigned slots, W50 cardio reset to 0/2, and no weigh-in yet this week so
W50 shows no protein target. Also committed the breakfast row logged before the run.

## [2026-12-07] journal | Rolling day 2026-12-07 opened; breakfast logged
Up at 06:30, breakfast reported live: porridge with ~50 g oats, 125 ml vly Barista, half a handful
of raisins and half a banana, plus a coffee with vly Barista. One meal row in
`data/nutrition/protein.csv` — 11 g, estimated. Components: oats 6.3 g (12.5 g/100 g, from
[[Vegetarian nutrition for muscle gain]]), vly 125 ml 2.5 g, raisins ~0.6 g, banana ~0.6 g, coffee
splash of vly ~0.8 g. The vly Barista figure (2.0–2.1 g protein/100 ml) was checked against the
REWE, Coop and fatsecret label listings on 2026-12-07; earlier rows had used ~1.3 g for a coffee
splash without a stated per-100-ml basis, which is consistent with a smaller pour rather than a
different product. Oats and the 125 ml were measured; raisins, banana and the coffee pour are
guessed, and the row's note says which is which.

Nothing else logged: no training, no cardio, no weigh-in — so W50 still has no protein target.

## [2026-12-07] decision | Morning brief moved to 06:00 CET
Keven's call (2026-12-07): the `Morning brief` cron job runs at 06:00 instead of 07:00. Reason in
evidence the same morning — he was up at 06:30 and reporting breakfast before the 07:00 run had
created the day file, which forced this session to wait for the job rather than write into a file
it would have created. Cron expression now `0 6 * * *`, Europe/Berlin, next run 2026-12-08 06:00;
the job's prompt carried no hardcoded time, so nothing else needed changing. The 21:00 evening
scaffold and the Sunday 17:00 weekly review are unchanged. Recorded in the day file under
`## Assistant notes`.

## [2026-12-07] journal | Bodyweight 81.8 kg; W50 protein target now derivable
Weigh-in logged via `training.py weight`: 81.8 kg on 2026-12-07, third reading on file after
80.7 (12-05) and 81.1 (12-06). W50 therefore has a protein target again — **131–164 g**
(1.6–2.0 g/kg at the week's average, currently a single reading). W49's 129–162 g was never
carried forward; the band is recomputed per week by design.

`training.py report` prints `trend ~+0.90 kg/week` off W49 (n=2) against W50 (n=1). Recorded here
as **not a usable rate**: one reading is standing in for a week, and three consecutive mornings
spanning 1.1 kg is ordinary food-and-water variation. [[Training plan]] already reads bodyweight
as a weekly average only, and [[Vegetarian nutrition for muscle gain]] documents why the signal is
especially noisy now (post-cessation change, creatine water retention). Noted in the day file
under `## Assistant notes` so the number is not quoted back as a measured rate later. No page
claims a rate of gain, and none was added.

## [2026-12-07] decision | Morning brief narrowed; calendar sparseness explained
Keven's steer (2026-12-07): the morning brief is too comprehensive. It should stop reporting what
he ate and his protein intake — both are already in the day file and `data/nutrition/` by the time
the brief runs — and focus on what is coming up, dates, tasks and to-dos, with a small optional
suggestion to close a vault gap as a side task.

Rewrote the `Morning brief` cron prompt (`7d1169a7af7a`) accordingly. Sections are now Today,
Coming up (7 days, widened from 3), Dated or waiting, Worth attention today (capped at five, an
explicit shortlist rather than the backlog), Inbox (omitted when empty), and an explicitly optional
"close a vault gap" offer of two or three varied suggestions. Added an explicit do-not-report list:
nutrition, bodyweight and training numbers and anything derived from them, plus the absence of a
to-do integration. A *planned* session not yet done may still appear as a one-line to-do without
numbers, since that is a commitment rather than a measurement.

**Worth recording as a general lesson: the old prompt never mentioned nutrition or bodyweight.**
It asked for "open/unfinished items"; the `second-brain` skill's awareness of `data/` did the rest,
and the brief grew into a dashboard dump on its own. A scheduled brief needs its exclusions stated,
not merely left unrequested.

Also explained, and new to the vault: **the calendar is thin because Keven migrated from Gmail to
Proton Mail and has not finished moving everything over** (his account, 2026-12-07). Filed as
[[Email, calendar and tasks]] with the mail, calendar and tasks situation and three open questions.
That closes a question the briefs of 2026-12-04 through 2026-12-06 carried and re-verified daily:
the sparse December was treated as possibly a parse failure, then as evidence the calendar was
unmaintained. It was neither. The prompt now forbids re-raising it, forbids presenting an empty day
as established free time, and keeps the parse sanity-check while silencing its arithmetic unless
the counts actually disagree.

Left unchanged: the 21:00 evening scaffold still carries meals and bodyweight under `### On
record`, which is appropriate there — that section is a journalling aid summarising what the vault
captured, not a briefing. Flagged to him rather than changed unasked.

## [2026-12-07] query | Is Yuvomi a good fit for shared calendar, tasks and meal planning
Keven asked whether `yuvomi.cloud` would serve three needs self-hosted: a calendar for shared
appointments, to-do lists for the couple and for each of them, and meal plus shopping planning.
Filed as [[Yuvomi for shared calendar, tasks and meals]], linked from
`index.md` (first entry under Filed queries) and from [[Email, calendar and tasks]].

Verdict: strong for tasks and for meal/shopping planning, **poor for the calendar** — and the
calendar is the one requirement his current setup already meets.

The finding that decides it: **Proton Calendar implements no CalDAV**, so Yuvomi (two-way with
Google and CalDAV, one-way push to Outlook) can exchange only one-way read-only ICS with it in
either direction — Proton's published feed in, Yuvomi's export feed out. No appointment can be the
same editable event in both systems, which forces a choice of owner. Since he and Fabiola already
share their own Proton calendars with each other, Yuvomi is a downgrade for that specific point.
Verified against independent 2026 sources, consistent with the Proton Contacts finding of
2026-12-06.

Recommended: adopt it for meals, shopping and tasks, subscribe both Proton calendars read-only,
and defer calendar ownership — the only expensive-to-reverse decision in the set.

Two things worth carrying forward. **Yuvomi ships a built-in MCP endpoint** plus OpenAPI 3.1 and
Bearer tokens, with its task/event visibility enforced on that path too, so it is the cleanest
answer yet to the to-do integration question raised earlier the same day. And the **project risk is
real**: repo created 2026-03-24, a release every two to four days (v2.98.0 on 12-02), 98 minor
versions and 279+ migrations in 8.5 months, ~1654 of ~2100 commits from a single maintainer, 210
open issues, renamed from Oikos over a trademark conflict. Offset by a genuinely cheap exit — MIT,
one SQLite file, documented API, backups with pre-restore rollback.

Deployment would land on `orga` (VM 130) per [[Home lab]]'s registry-plus-Traefik pattern. Flagged
that the SQLCipher `DB_ENCRYPTION_KEY` is unrecoverable and must **not** be stored in this vault.

No decision taken; three open questions recorded on the query page, the first being whether
Fabiola wants a household app at all — the vault knows nothing about her preference.

## [2026-12-07] decision | Yuvomi integration brief written; Hermes VM capacity measured
Keven decided to go ahead with Yuvomi the same day the assessment was filed, without waiting on its
open questions. Asked for a prompt he can hand to a coding agent: orga VM, into the Docker Compose
stack, a backup mechanism, served at `yuvomi.iwansky.dev`.

Written to `/workspace/yuvomi-orga-integration-prompt.md` — deliberately outside the vault, since it
is a working artefact for an agent rather than knowledge. Built by reading the `orga` stack in the
read-only home-lab clone, so it speaks the repo's own conventions (wildcard cert already on the
Traefik entrypoint so no per-router `tls.domains`, nothing publishes a port but Traefik, state on
local disk under `/srv/orga/<service>` never the NAS, `user: "1000:1000"`, exact image pins moving
forward only, secrets prompted by `configure.yml` into `.env`). Status section added to
[[Yuvomi for shared calendar, tasks and meals]].

The finding that justified the research time: **the node's `decklotus` backup pattern cannot be
copied.** It takes a consistent snapshot with `sqlite3 ".backup"`, and Yuvomi's database is
SQLCipher-encrypted, so the CLI cannot open it — a step modelled on it fails every night, or
"gets fixed" into a plain copy of a live database that restores corrupt. The supported route is
Yuvomi's own scheduled backup into a bind mount, archived by the existing nightly job. Second-order
finding worth as much: that step must check **freshness**, not existence, or the node's backup chain
reports success while the app's scheduler has been dead for a week. Also flagged: the SQLCipher key
is unrecoverable and must live in his password manager, never in the repo or this vault; and the
database backup excludes document binaries stored outside it.

Separately he asked whether the [[Hermes VM]] needs more RAM and storage. Measured rather than
guessed: 2.1 GiB of 8 GiB in use, 9.9 GiB of 32 GiB disk (33 %), load 0.02. **Neither is a
constraint, so no expansion recommended** — recorded with the numbers, the composition of the disk
(mostly fixed base cost, ~1.9 GiB reclaimable today) and revisit triggers on the page. The real
finding there is different from the question asked: **the VM has no swap at all**, so a memory spike
OOM-kills instead of degrading — worth more than extra RAM at this utilisation.

Two mechanical facts read off `hermes/provision.yml` and recorded on the page: `vm_memory_mb`
converges on a re-run (`update: true`, though the VM needs a stop/start to see it), while
`vm_disk_size` does **not** — its task is gated on `when: vm_clone.changed`, so raising it on an
existing VM silently does nothing. That is the kind of thing that is cheap to know now and expensive
to discover on the day the disk fills.

## [2026-12-07] journal | First dog walk of the day
Appended to today's entry. **Not logged as cardio**, deliberately: he reported a dog walk as a dog
walk, with no duration and no heart rate, so logging it would both invent those measurements and
mark the week's owed easy session complete on the strength of them. W50 cardio stays at 0/2, and
the easy session (under 129 bpm, 15-30 min) is still owed.

## [2026-12-07] decision | Hydration tracking built; the coffee factor is 1.0, not 0.5
Keven asked for fluid intake tracked across the day - coffee and shakes included - converted into
a water equivalent so he can see whether he drinks enough.

Built into the existing `nutrition.py` rather than a new tool, following the convention
`training.py` already sets: one writer per data directory, several series inside it. New files:
`data/nutrition/hydration.csv` (one row per drink) and `data/nutrition/hydration_plan.json` (the
factor registry, the target band, every source). New narrative page [[Hydration tracking]], linked
from `index.md` and [[Fitness and health]], which gained a subsection mirroring the commands.

**The finding that changed the feature: the "water equivalent" conversion he imagined is mostly a
myth.** Coffee and tea count 1:1, the same as water.

- Maughan et al. 2016, Am J Clin Nutr 103:717-23, the study that defined the beverage hydration
  index: 72 euhydrated fasted men, 1 L per drink, 4 h urine collection. Coffee, hot and iced tea,
  cola, diet cola, lager, orange juice, sparkling water and a sports drink were all **not
  different from still water**. Full-fat milk 1.50, skimmed 1.58, oral rehydration solution 1.54 -
  significantly *better* than water.
- Killer et al. 2014, PLoS ONE 9(1):e84154: 50 habitual male coffee drinkers, 4 x 200 ml/day vs
  the same volume of water, three days, free-living. No difference in body mass, urine volume,
  specific gravity or total body water.

Caffeine is a genuine mild diuretic in an acute high dose, and that mechanism does not survive
into net daily balance for a habitual drinker - a clean case of a true mechanism implying a false
outcome. Encoding coffee at 0.5 would have manufactured a deficit and had him chasing it. The
factor column still earns its place: milk and ORS above 1.0, higher-ABV alcohol plausibly below.

Design decisions worth not re-deriving:

- **Factors are applied at READ time from the registry, never stored per row**, so updating the
  evidence reclassifies the whole history in one edit. A drink absent from the registry contributes
  **zero** and is named as such in every view, rather than being silently counted as water.
- **The target is NOT scaled by bodyweight, unlike the protein target in the same tool.** Protein
  scales with mass because the evidence does; EFSA's water adequate intake is flat across adult
  men, so scaling it per kg would dress a practitioner heuristic up as the authority's figure. The
  30-35 ml/kg heuristic is kept in the JSON as a cross-check only. This deliberate inconsistency is
  documented in both files so a later session does not "fix" it.
- **Liquid cooked into food is not a drink.** The 125 ml of vly in his porridge is food moisture,
  and the band is a beverage target with the food share already subtracted.
- The `shake` factor is held at **1.0 rather than borrowing dairy milk's 1.5**: his base is a
  pea-protein drink and no plant-milk BHI exists. Under-counting is the safe direction here.
- Fluid confidence has **three** levels (guessed/estimated/measured), not protein's four - there is
  no "weighed" for a drink.
- Every row carries a **time**, because the structural problem in a hydration day is its shape, not
  its sum. The tool reports the spread, the longest gap and the share after 18:00.

Target band: **2000-2500 ml/day from drinks**, +500 ml on a day with a logged session or cardio
segment (read from `data/training/`, never stored). Floor from EFSA Journal 2010;8(3):1459 - 2.5 L
total water for adult men *including* food moisture, food 20-30 %, so ~2.0 L from beverages.
Flagged `measured: false` throughout, and the 500 ml training allowance is named in the JSON as the
weakest number in the file since his sweat rate has never been measured.

Exercised against a throwaway directory: every refusal branch (unknown drink, factor out of range,
volume out of range, day ceiling, multi-row amend, contradictory flags, wrong confidence
vocabulary, unregistered relabel, missing plan file), the training-day band, the back-loading and
large-bolus warnings, and a round-trip of odd values (150 ml x 0.9 = 135, 333 ml, bare-hour times).
The protein side was re-tested end to end for regressions. Temp data deleted; the live store is
headers-only and reads cleanly.

**PENDING, and the reason this entry carries the full rule text:** the `AGENTS.md` directory map
still lists only `protein.csv` under `data/nutrition/`. The write to that protected file was
offered and its approval prompt **timed out, which is not consent**, so it was not applied and has
not been retried. Until Keven approves it, the schema document is silent on two files the tooling
already writes. The pending addition is exactly:

```
data/nutrition/hydration.csv   one row per DRINK:
                               date,time,drink,slot,volume_ml,factor_override,
                               confidence,items,note
data/nutrition/hydration_plan.json
                               the beverage-hydration-index registry, the target band,
                               and the source of every factor
```

Revisit trigger recorded in the JSON and on the page: after 2-3 weeks, re-read the model against
the real rows. A self-reported series answers a binary question, and past that point it mostly
measures his estimating error. Open question that would most improve the data: his usual mug and
glass sizes, so volumes stop being guessed.

## [2026-12-07] schema | Hydration files added to the directory map (the pending write, approved)
Keven approved the `AGENTS.md` write that had timed out earlier the same day, so the schema now
documents the two files the tooling was already writing. Applied:

- the directory map under `data/` gained `hydration.csv` with its columns and
  `hydration_plan.json` with its purpose, exactly as the earlier entry recorded it;
- the writer rule's parenthetical now reads `nutrition.py` **(protein, hydration)** instead of
  `(protein)` — without it the schema named the file in one section and denied its writer in the
  next.

No other part of `AGENTS.md` was touched. The governing rules for the new series (read-time
factors, the flat non-bodyweight-scaled target, food moisture not being a drink) live on
[[Hydration tracking]] and in `hydration_plan.json`; the schema holds the file shapes, which is
the division it already uses for the other series.

## [2026-12-07] journal | First fluid row: the breakfast coffee, volume guessed
Logged the morning coffee retroactively: 250 ml at 06:50, factor 1.0, **confidence `guessed`**.
The volume was never reported, so the row's note carries the assumption in full — one standard mug
at ~250 ml, with the observation that a Tasse would be ~150 — and says that the ~40 ml vly splash
is the same liquid already counted inside the breakfast protein row's arithmetic. A single `amend`
replaces the figure once the real size is known, instead of the row needing to be re-derived.

Read back through `nutrition.py show --series hydration` as the first write of a new identifier:
the row parses, `coffee` resolved to the registry entry rather than forking a variant, and
`drinks` now reports it as `[1 row(s) on file]`.

**Capture convention Keven set in the same message, now recorded on [[Hydration tracking]]:** he
states volumes directly when he knows them, and he will measure and record his habitual mug and
glass sizes so the recurring drinks stop being guessed. That turns the standing open question from
"unknown" into "pending his measurement", which is why it stays open rather than being closed with
an assumption.

Day stands at 250 ml of 2000-2500 ml. Not a finding - the day is four hours old.

## [2026-12-07] training | Workout B run live, baseline complete, two logging traps caught
Workout B happened at Fit In (~11:50-13:10) with Keven reporting every set as he went and picking
each machine on the floor, the way the 2026-12-06 decision set out. All seven B slots now carry a
machine, a setting and a working load, so `plan.json` has `baseline_captured: true`, the equipment
registry on [[Training plan]] is complete at fourteen rows, and `dashboard.py next` plans Workout A
from data instead of reporting a gap.

Baseline as logged: Pull Through (Cable, knee height) 26.25 kg 5/8/12 - Shoulder Press (Hammer
Strength, seat 3) 20 kg 5/5/4 - MTS Latzug (Hammer Strength, seat 12) 30 kg/side 5/10/10 - Leg
Curl standing (Gym 80, pad 5) 20 kg/leg 8@25 then 10/12 - Cable Curl (rope) 16.25 kg 10/9 - Face
Pull (Cable, rope) 11.25 kg 12/12 - Suitcase Carry 20 kg 3x30 m.

**The substantive finding: his effort misjudgement is equipment-specific, not a general bias.**
The 2026-12-05 session gave errors in both directions and read as noise. Seven more lifts split
them cleanly - cable pull-through called RPE ~8 at 5 reps then produced 12 on the AMRAP, cable curl
"nothing left" at 10 then 9 on the following set, while the plate-loaded shoulder press call was
accurate to one rep. Mechanism worth stating because it predicts: cables supply neither inertia
nor a visible moving stack, so the heaviness cues are missing. Rule recorded on [[Training plan]]:
on cables take one more ramp step than feels right and always finish with a true AMRAP; on plate
and pin machines trust his call. Four points against three - re-check after the next rotation.

**Three measurement conventions now pinned, two of them factor-of-two traps.** The MTS Latzug has
an independent stack per arm, so load is logged **per side**; the standing leg curl is unilateral
by construction, so load and reps are **per leg**; the shoulder press is plate-loaded with unknown
sled tare, so its numbers are internally comparable and comparable to nothing else. The suitcase
carry's metres live in the reps column, which makes its e1RM meaningless - same convention as
seconds for a plank.

**A nominal plan increment turned out not to exist.** The shoulder press takes 2.5 kg plates in
pairs, so 5 kg is its floor and the plan's +2.5 kg upper-body step is unavailable - 25 % on a 20 kg
working load. That lift progresses by reps first. `increment_kg` is now recorded per slot from
measurement rather than inherited, and the registry gained a granularity table (cables 1.25, pin
machines 2.5, this press 5).

**Fixed two `training.py` name bugs that would have forked lift histories silently.** `canon()`
capitalises word by word, turning "MTS" into "Mts"; and the generic alias table mapped
`shoulder press` to "Overhead Press", a third name for one station. Added an explicit Fit In
machine alias block overriding the generic entries, verified 22 spellings and short forms resolve
onto the 13 canonical names on file, and corrected the three MTS rows already written to
`sessions.csv`. Keven also corrected the machine's name mid-session: it is the **MTS Latzug**.

**Answered and recorded because it will recur:** the ab machine cannot take the B core slot. It is
anti-extension, which workout A already covers; substituting it would leave anti-rotation
untrained, the exact gap the core slots exist to close.

Process note: the vertical pull took eight sets because its ramp started far too light and carried
two ten-rep warm-ups - worth fixing for the next new machine. But the session's *length* had a
different cause, and his is the better account: the time went into **finding the machines and
working out how to perform the exercises**, a one-off orientation cost now that the registry is
complete. The session-length open item therefore records that 2026-12-07 does **not** answer it;
the first B session on familiar machines is the first timeable one. Today's duration is not
evidence that the template is too long.

**Cardio: the hard W50 session, done straight after Workout B** - 15 min at 7:30/km, HR 160-165,
logged at the 162 midpoint. The first cardio session that matched its own intent: 7:30/km is his
measured IAS pace, 162 is inside the ETL band (155-168), 15 min is the top of the 10-15 window.
The 2026-12-05 error was running an intended easy session at threshold for want of usable numbers;
these numbers were used. One deviation recorded rather than smoothed over: the plan puts the hard
session on a non-leg day and B is a leg session. It ran after the lifting, so nothing that mattered
was compromised, and W50 opening with B left no leg-free slot. The conclusion is about the rule,
not his choice - the constraint is really "no hard run *before* leg work", and if the placement
recurs the plan's wording should change. W50 at 1 of 2; the easy session (under 129 bpm) is still
owed and does belong on a non-leg day.

Left open: the MTS Latzug leg pad is stepless with no scale, so seat 12 is half a setting until a
reference mark exists; the Gym 80 leg curl's add-ons were not checked; and Workout A's core slot
is still unassigned, since A ran on the day core work was added to the plan.

## [2026-12-07] infra | Vault dashboard gets its own hostname: Traefik done, DNS prompt prepared
Keven asked for a Claude Code prompt to make `vault.iwansky.dev` work, and for any Traefik
changes to be made directly. Both delivered; the split follows from who owns what.

**Traefik on this VM, done and verified** (`/etc/traefik/dynamic/vault-dashboard.yml`). Three
routers now share the one loopback service: `vault-host` serves the app's paths on the new
hostname, `vault-root` redirects everything else there (including `/`) to `/vault/`, and the
original `hermes.iwansky.dev/vault` router is untouched so existing links keep working. A
`.bak` copy was briefly written into `dynamic/` and moved straight out to `/etc/traefik/backups/`
— the file provider watches that directory and a parsed backup would have meant duplicate router
names.

**Why the application still answers at `/vault/` on its own hostname:** `cmd_serve` in
`vault_server.py` explicitly rejects an empty `--prefix`, and every link is built from the
prefix. So the bare root cannot be served as the code stands, hence the redirect. Lifting the
guard is a contained change — the prefix is joined in one place, `vaultdash/web.py`'s `Ctx.url`
— but it is a change to his application rather than to the proxy, so it was left as his call and
recorded as an open question instead.

**The certificate arrived before the DNS record, and that is the useful general fact.** ACME here
uses the IONOS DNS-01 challenge, which proves control of the zone and never resolves the name, so
Let's Encrypt issued `CN=vault.iwansky.dev` seconds after the router appeared, while the name
still resolved nowhere. That makes a new route fully testable before any DNS work:
`curl --resolve vault.iwansky.dev:443:127.0.0.1`. Verified that way — root `302 -> /vault/`,
`/vault/` `303 -> /vault/login?next=/`, `/gym` `308 -> /vault/health`, `/vault/login` `401` with
the Basic challenge, cert valid to 2027-03-07, old address unchanged.

**The home-lab side is one line**, which is why the prompt is short and mostly constraints:
`vault: hermes` under `lab_services` in `group_vars/all.yml`, released through git flow, applied
with `ansible-playbook dns/deploy.yml` (README 5.2). The unbound template renders the A record
from `lab_services` and adds the AAAA automatically because `hermes` is in `lab_hosts6`.

Reading the repo settled three things that keep the prompt from going wrong, all stated in it as
prohibitions: **the hermes VM's interior is not Ansible-managed** (it has `provision.yml` only,
by design), so the Traefik edit is mine and permanent rather than something to model in Ansible;
**the public IONOS zone holds no internal records** and needs none; and **NetBird needs no
change** because the whole `iwansky.dev` zone is already delegated in its dashboard. The prompt
also forbids adding `vault` to `lab_hosts6`, which would be a category error — that map is for
machines, and a wrong AAAA there breaks the name for phones.

Prompt at `/workspace/vault-dns-prompt.md`; it stops at the release and hands him the deploy
command rather than running it. Runbook `/workspace/native-deployment.md` and
[[Vault dashboard]] updated; the service-worker section's "would be gone if it got its own
hostname" is now "decided and half-built", with the note that the `/vault/login` indirection
stays because it is what keeps the old address working.

## [2026-12-07] tooling | Vault dashboard serves the bare root: two mounts, one process
Keven asked for the real thing rather than the redirect: `vault.iwansky.dev/` should *be* the
dashboard, not bounce to `/vault/`. Done in `tools/vault_server.py`.

**The approach, and why the obvious one is wrong.** The tempting fix is to mount the app at the
root everywhere and let Traefik strip `/vault` for the old address. That breaks it: the app would
emit root-relative links like `/health`, and on `hermes.iwansky.dev` those resolve to the Hermes
WebUI, not the dashboard. So the mount is now **per request, chosen from the `Host` header** -
`--root-host vault.iwansky.dev` serves `/`, `--prefix /vault` serves everything else. One
process, two correct link spaces. Keying on `Host` is sound here because Traefik routes by Host:
only a value matching one of its rules reaches the service, and a forged header changes nothing
but the link prefix on the forger's own page.

The old address is **not** kept out of sentiment: `vault.iwansky.dev` has no lab DNS record yet,
so `hermes.iwansky.dev/vault/` is the only address a browser can reach until he deploys it.
Flipping it to a redirect today would have made the dashboard unreachable.

Changed: `normalise_prefix()` (so `/` means the bare root and the old `--prefix must not be
empty` guard is gone), `normalise_host()` (lower-case, port stripped including the bracketed
IPv6 form, trailing dot stripped), `Server.prefix_for()`, and `do_GET` now resolves the prefix
per request. `_guard_cookie` takes the prefix as an argument instead of reading the server's, so
the cookie's `Path` follows the request (`/` vs `/vault/`). On a root host a stray `/vault/...`
folds onto the root with a 308 rather than a 404, which covers a bookmark of the old address with
the hostname swapped.

**Kept deliberately:** the sign-in challenge at `<prefix>/login` and the `Vary: *` header.
Neither is needed on the new origin - no service worker lives there - but both are what keep the
old address usable, so removing them would re-break it. Noted in the module docstring so a later
session does not "simplify" them away.

Traefik simplified in step: `vault-host` is now a bare `Host(vault.iwansky.dev)` rule with no
path predicate and no redirect middleware, since the app owns that origin and answers at the
right depth itself.

**Tested on a throwaway instance first** (port 8799, its own generated test credential, both in
`$TMPDIR` and deleted afterwards) rather than against the live service, because the authenticated
paths need a credential and his real one is not mine to use. Covered: both hosts unauthenticated
and authenticated, assets, deep journal paths, 404s, `/healthz`, the login redirect per host, the
guard cookie's `Path`, and the rendered HTML's links - `href='/health'` on the root host,
`href='/vault/health'` on the old one, zero `/vault/` leakage into the root-host pages.
Open-redirect protection on `?next=` re-verified (`https://evil.example/`, `//evil.example/` and
`/login` all fold to `/`). Then the live unit and Traefik, re-verified end to end with
`curl --resolve` against the real TLS chain.

What is NOT machine-verified: the authenticated pages on the *live* service, since that needs his
password. The live per-host mount is proven by its redirect targets
(`/login?next=/health` versus `/vault/login?next=/health`), and the rendering code path is
identical to the one tested. A browser load is his to confirm. — **Confirmed by Keven the same
afternoon: "Es funktioniert."**

## [2026-12-07] ingest | Repo pull: Yuvomi deployed, vault DNS live
Pulled all three read-only clones as asked. `dotfiles` unchanged at `80f1b93`; `homelab`
`9557d89 -> 0bf34f4`, two merged PRs, both substantive. `brain` is this vault and needed no pull.

**`0bf34f4` (#2) — the vault DNS name.** Exactly the one line the prompt specified,
`vault: hermes` under `lab_services`, plus a README address-table row. `vault.iwansky.dev` now
resolves to `192.168.10.16` / `::16` and he confirms the dashboard works from a browser. Nothing
at IONOS, nothing in NetBird — as predicted. This also exercised [[Home lab]]'s registry claim
end to end for the first time since it was written: one line, one dns deploy, name exists.

**`1faa170` (#1) — [[Yuvomi]] is deployed**, which is the bigger news and was not something I
was told: the family planner assessed that morning went live the same day at
`yuvomi.iwansky.dev`, 40 new files. New page [[Yuvomi]] for the running service, keeping
[[Yuvomi for shared calendar, tasks and meals]] as the assessment that led to the decision.

The satisfying part is that the assessment's central warning survived contact with the
implementation **and shaped it**: Yuvomi's SQLCipher database cannot be copied by the host's
`sqlite3`, the way [[Deck Lotus]]'s is, so the app dumps itself at 02:00 and `backup.sh` ships
the newest dump only when it is younger than 26 hours *and* the app's own `check-backup.js`
opens it with the instance key. The age check is the non-obvious half — without it a dead app
scheduler would have left last week's file shipped every night while the job reported success.
Two further predictions were acted on too: documents stay inside the database so nothing lands
outside an archive, and the unrecoverable `DB_ENCRYPTION_KEY` lives in the stack `.env` with a
`configure` guard that refuses to mint a new key while a database exists.

Pages touched: new [[Yuvomi]]; [[Yuvomi for shared calendar, tasks and meals]] (status: deployed,
predictions confirmed); [[Home lab]] (topology, registry, the node now carrying **two** different
backup mechanisms); [[Home lab repository]] (re-read at `0bf34f4`, 87 files / 8,216 lines / 75
commits, with a changes-since table); [[Hermes VM]] (second hostname, and the note that the
Traefik route and per-host mount are *not* Ansible-managed); [[Deck Lotus]] (no longer alone on
the node — shares stack, certificate, `.env` and backup script); [[Vault dashboard]] (DNS done);
[[Email, calendar and tasks]] (the to-do-app question is settled, the integration question is
not); [[Household]] (a chore tool now exists but is unused); `index.md`.

Recorded as the honest gap rather than smoothed over: **deployment is not adoption.** Nobody has
confirmed the household uses the planner, the Proton calendars may or may not be subscribed in,
and whether [[Fabiola Papke]] wants a household app at all was never asked — it is now an open
question on three pages instead of one.

## [2026-12-07] schema | Yuvomi becomes the single source; Proton dropped from scope
Keven's decision, and it reverses the 2026-12-06 reversal — coherently, because the premise
changed rather than his taste. Three instructions: ignore Proton for contacts entirely, stop
duplicating Yuvomi-held data in the vault, keep the sync **unidirectional** (Yuvomi → vault), and
make Yuvomi the only inbound path for calendar appointments.

**Why this is not a flip-flop.** The 2026-12-06 rule duplicated contact fields on purpose,
because the authoritative copy was Proton Contacts — zero-access encrypted, no API, unreadable by
this agent — and "an authoritative copy the agent cannot read is useless at the moment a question
is asked". [[Yuvomi]] is readable. The reason to duplicate has *disappeared*, so single-sourcing
now delivers what it is supposed to. `AGENTS.md`'s contact section was replaced wholesale by
*Single source of truth: Yuvomi owns the records, the vault owns the reasoning*, which states that
derivation so a later session cannot flip it back by accident.

**The boundary needed drawing precisely, because over-applying the rule would gut the vault.**
Written down explicitly: the vault must not hold a *copy of a record* (a field you would go to
Yuvomi to edit — birthday, address, task, status, appointment, shopping item), but it keeps
everything Yuvomi cannot hold — inference and consequence, relationships, character, history,
decisions, and **journal entries**. "Went to the vet with Sam" is a day's record, not a duplicate
of a calendar entry; "Sam is entering the senior half of a Golden Retriever's span" is vault
material while his date of birth is Yuvomi's. Also recorded: `data/` training, nutrition and
hydration stay put — Yuvomi's health module is not a substitute, and migrating them would lose the
`confidence` semantics and the `amend` workflow.

Two consequences stated rather than left to be discovered:

- **Do not ask for what Yuvomi holds.** An unknown birthday is a lookup, not an open question.
  Six person pages had `- Birthday.` as an open question; removed (Daniela Hophan's whole section
  went, as that was its only item). Asking him for data the system can read is the friction this
  change removes.
- **If Yuvomi is down, the agent knows nothing** about tasks, appointments or birthdays — the old
  scheme at least had a stale copy. Correct behaviour is to say the source is unavailable, never
  to answer from memory or re-introduce a copy "just in case".

**Deliberately NOT done: the existing birthday values were left in place.** Fabiola 1993-06-27
([[Fabiola Papke]], [[About Keven]]), [[Sam]] 2019-12-06, [[Marco Karpowitsch]] 29 November. They
are not in Yuvomi yet, so deleting them today would destroy the data rather than de-duplicate it.
They come out **after** a read confirms Yuvomi holds them, which needs the API token — a step in
the integration, not a cleanup to do blind.

Calendar: [[Email, calendar and tasks]] now records the decision and what the cutover actually
needs. `agenda.py` still reads the Proton `.ics` feed and that is still the live path. The honest
finding is that the cutover is **not** a one-line source swap:

- **Where appointments originate is unresolved**, and it decides the design. Proton as front end
  with Yuvomi subscribing to its feed makes the chain Proton → Yuvomi → Hermes, where the middle
  hop can go stale silently — the same failure class the Yuvomi backup age-check exists to
  prevent. Appointments created *in* Yuvomi means one hop and no staleness question.
- **Whether subscribed ICS events are exposed through the API at all is unverified**; Yuvomi may
  keep them as a separate read-only layer. First thing to test once a token exists.
- `agenda.py`'s cache fallback is right against a direct feed and **wrong** against a mirror: it
  would mask exactly that staleness. It needs a freshness assertion instead.

## [2026-12-07] decision | Yuvomi integration: scope, calendar origin and the completion loop
The three blocking questions answered, so the integration has a design rather than a wish.

**Scope: read and write on every module.** Broader than I would have started with — I suggested
read-only first, or write limited to tasks and shopping. His call stands and avoids a second setup
round, so the guardrail moved from *scope* to *trigger*: writes happen as actions on request or
standing instruction, never as background reconciliation, and nothing ever pushes vault content
into Yuvomi. Finance and health are in scope but explicitly not casual. `AGENTS.md` gained
*Writing to Yuvomi — allowed on all modules, but only as an action*.

**Calendar: Proton stays the front end**, Yuvomi subscribes read-only, Hermes reads Yuvomi. He
chose the option that keeps [[Fabiola Papke]] and the phones untouched, knowing the cost, and that
is a defensible trade. Recorded honestly on [[Email, calendar and tasks]] rather than softened:

- **A hard gate first.** Whether Yuvomi's API returns events that came from an ICS *subscription*
  is unverified. If it treats them as display-only, this exact configuration cannot deliver the
  calendar and the decision reopens. Test before touching code.
- **A real regression, accepted knowingly.** Today `agenda.py` reads Proton directly and is always
  current; through a mirror, an appointment added this morning may be invisible to the morning
  brief until the subscription refreshes.
- **The cache fallback has to go.** "Last good copy" is correct against a direct feed and actively
  harmful against a mirror — it masks the one failure the extra hop introduces. Proposed instead:
  take the data from Yuvomi as the rule requires, but keep reading the Proton feed as an
  *independent freshness check* and warn on drift. Undecided.

**The completion loop is his design and it is better than what I offered.** I had framed the
journal question as "which heading does a machine-written task list get" and offered three
answers. He reframed it: when he tells a session he did something, journal it as usual **and tick
the matching task off in Yuvomi**; when he completes something there without saying so, it lands
in his day entry eventually. So nothing machine-shaped is ever appended — the entry is a bullet in
his voice like any other — and the day-file contract needs no fourth reserved heading. The problem
dissolved rather than being decided.

Conventions written down because this writes into *his* section: record only what Yuvomi states
(the task and that it is done — not the hour, not how it felt, which would be fabrication under
the hard rules however natural it reads), keep it to the task rather than a changelog of the
board, and deduplicate from a **state file of item IDs outside the vault**, since "unless I
already told you" is bookkeeping, not inference.

## [2026-12-07] correction | Keven's age was wrong in four places — he is 36, not 38
The vault had been reasoning with **38** since 2026-12-04. [[Yuvomi]] holds his birth date:
**1989-12-09**, so he is **36** and turns 37 on 2026-12-09 — two days from the correction.

Where it came from: the research briefing for [[Resistance training evidence for beginners]]
opened with "Keven, ~38, M, vegetarian". An **assumption in a prompt**, never checked, which then
propagated into every page that reasoned from it. The raw clipping keeps the wrong figure because
`raw/` is immutable and records what was actually sent — the error is part of that artefact's
history, not something to tidy away.

Fixed in four places: two statements in [[Training plan]] (one of which was the superseded
`220 − 38` HRmax formula — wrong method *and* wrong input, though nothing depended on it since
HRmax is measured at 190), and two in the evidence source page. Nothing in the conclusions moved:
Morton et al. 2018's age effect is a gradient, not a cliff at a particular year, so "plan for the
lower half of novice ranges" survives being two years younger.

**Ages are now written as a decade band, not a number** ("mid-thirties"), so the pages cannot go
stale on a birthday. The date itself stays Yuvomi's record; [[About Keven]] carries the month only
because several pages reason about his age and one of them had it wrong.

**And one duplicate could finally be removed:** [[Fabiola Papke]]'s birth date, now confirmed
present in Yuvomi, is gone from her page and from [[About Keven]]. [[Sam]]'s and
[[Marco Karpowitsch]]'s are **not** in Yuvomi yet, so they stay — removing them first would
destroy data rather than de-duplicate it, which was the explicit condition set on 2026-12-07.

**Lesson worth keeping: an unverified figure in a prompt becomes a fact in the vault.** The
briefing said "~38" with a tilde, and the tilde did not survive the first copy. Anything demographic
that arrives as an assumption needs either a source or a question before it is written down.

## [2026-12-07] integration | Yuvomi API and MCP investigated; MCP server configured
Ran against the live instance with Keven's token. Findings and the applied configuration are on
[[Yuvomi]]; what matters here is what changed in the plan as a result.

**MCP is the whole API, not a subset.** Nine tools, but three of them (`list_api_operations`,
`get_api_operation`, `call_api_operation`) are a gateway to **728 operations**. That settles the
MCP-vs-REST question in favour of MCP, with the gateway as the escape hatch.

**The REST surface is far larger than the assessment assumed** — 529 paths across 38 modules,
including `Birthdays`, `Contacts`, `Health`, `Budget`, `Inventory`, `Housekeeping`, `Documents`,
`Reminders`. The earlier verdict "strong for tasks and meals, poor for calendar" was written from
the unofficial docs and understated the system.

**The calendar gate passed**, and the staleness question got a better answer than the one proposed
the same day: subscriptions expose `last_sync`, so freshness is read from Yuvomi itself rather than
by comparing against Proton's feed. The proposal to keep reading Proton as an independent check is
**superseded** — it would have meant two sources to honour a one-source rule. Noted because the
earlier entry argued for it.

**A trap worth recording:** the `mcp` Python extra was not installed. Without the SDK, Hermes logs
"MCP SDK not available" and **skips the server silently** — a correct-looking config that does
nothing. `hermes pm install --extra mcp` first, then configure. Also: `hermes pm install mcp`
fails with `unknown package: mcp`, because it is a dependency extra and not a pm package.

**The security consequence of the full-scope token is stated plainly on the project page rather
than left implicit.** `call_api_operation` runs with the token's rights, which reach
`auth/2fa/disable`, the backup module and the system routes. Keven chose read+write everywhere and
"act on behalf of me", so the limit is now a rule about which routes are never touched casually —
and a rule is weaker than a scope. That trade is his to make; it is recorded so nobody later
mistakes it for an oversight.

## [2026-12-07] journal | Evening scaffold for 2026-12-07
Appended `## Evening` to `journal/2026-12-07.md` in the fixed shape: on-record carry-over, four
unticked prompts, and the still-open list. `inbox.md` is empty, so nothing to triage. Prompts
cover the back-to-back lift/hard-cardio/sauna load, the cable-versus-plate effort finding, where
the owed easy session goes before the week closes Sunday, and whether the rest of the protein
shelf gets checked after the collagen in the KoRo bar. No prompt ticked; no other section touched.

## [2026-12-07] journal | Gudrun gets a page; the completion loop runs for real
Two household tasks came in by conversation and were ticked off in [[Yuvomi]] rather than only
written down — "Einkaufen" (task 1) and "Gudruns Akkus laden" (task 5). First real use of the
completion loop in the direction the design calls for: he says it, the journal records it in his
voice, and the board stops showing it as open. Also folded in the two completions he never
mentioned at all, the cellar errands at 17:22 and 17:23.

**"Gudrun" is the e-cargo bike**, which closes the gap the morning brief raised as an optional
side task the same day. New page [[Gudrun]], linked from [[Household]],
[[Cargo bike wall anchor]] and `index.md`; the question in the day file's `## Assistant notes` is
struck through with the answer rather than deleted, so the sequence stays legible.

Filed as a concept rather than a project: the bike is a thing the household owns, while the
*work* on it is [[Cargo bike wall anchor]], which already exists. Kept to what is actually known
— named, lives in the Tiefgarage, has more than one removable battery, charging is a recurring
errand that gates any cargo trip. Make, model, insurance and what it is used for day to day are
open questions, not guesses: a page that invents a model number would be worse than no page.

**A correction worth recording against myself.** I reported the two cellar completions to him as
16:22 and 16:23 straight from the API. `completed_at` is UTC, so the real times are 17:22 and
17:23 — the exact trap the morning-brief prompt had just been written to warn about. Fixed in the
day file, and the rule now sits with the completion-loop conventions in the skill. An hour's
offset is small enough to read as plausible, which is what makes it dangerous in a record meant
to be his own account of his day.

Deduplication state is at `~/.hermes/state/yuvomi-journalled.json`, outside the vault because it
is bookkeeping. **Keyed on the completion id, not the task id** — a recurring task completes many
times and each completion is its own event, so a task-keyed file would silently swallow every
repeat after the first.

## [2026-12-07] journal | Four prompts answered; the cable finding revised by his own account
He worked through all four of the evening prompts the same night. Ticked in `## Evening`, answers
written as bullets in his section of the day file.

**The second answer overturns this page's own hypothesis, and that is the entry's point.** The
vault had proposed a *perceptual* mechanism for why he underestimates effort on cables: constant
smooth resistance, no mass to decelerate, no visible plate stack, so the cues that say "heavy" are
absent. He said instead: *"Ich bin am Kabelzug recht unsicher was die Ausführung angeht."* He stops
because he does not trust the movement yet, not because he misreads the load.

His explanation is better on two counts. It explains the same seven data points without any claim
about proprioception, and he has direct access to the experience where the page had only numbers.
**It also predicts differently, which is what makes it useful:** technique uncertainty fades as
movements become familiar, so the cable error should *shrink* over the next sessions, while a
perceptual deficit would persist. The open item now says to read the direction of the error, not
just its size — the next full rotation settles it without further argument.

The practical consequence changes too. Read as a perception problem, the fix is to load more
aggressively to compensate; read as unfamiliarity, the load is not what to push and reps at a
manageable weight are the answer — which is what the plan's rep ranges already prescribe. Noted
without acting on it: the CLOSED *in-person form coaching* item sets its own trigger as "technique
problems … show up in the log", and a self-reported execution doubt is a partial match. It stays
closed per his 2026-12-04 instruction; recorded only so the trigger is traceable.

**The cardio rule was reworded, as this vault predicted it would have to be.** It said "keep it
away from leg-session days where practical", and on 2026-12-07 the page already noted that if the
pattern repeated, "the rule needs rewording rather than his schedule needing to bend". It repeated
the same evening: asked where the owed easy session goes, he answered *"am liebsten nach dem
nächsten Workout"*. The rule now reads **do not put a hard run *before* leg work; the same day
after lifting is fine** — which is what the constraint always meant. A rule that makes the normal
case look like a deviation every week is the wrong rule.

Two answers needed no vault change: he felt good in the evening, workout noticeable but not
unpleasant; and the collagen in the KoRo bar needs no follow-up sweep of the protein shelf — "jetzt
weiß ich ja Bescheid". The shelf-check idea is dropped rather than parked.

## [2026-12-07] decision | Bauhaus chase and Bob Bopp become Yuvomi records
Bauhaus never called back. On his instruction the chase is a **dated task in [[Yuvomi]]** (task 12,
due 2026-12-08, assigned to him) rather than a line on [[Cargo bike wall anchor]] — correct under
the new split: a commitment with a date is a record, and the board is what the morning brief reads,
while a page is not scanned for obligations.

**Bob's surname is Bopp**, remembered 2026-12-07, which closes an open question that had been
blocking a person page. He is now a Yuvomi contact in the `craftsman` category. Two judgements:

- **The first name stays unwritten.** Keven thinks it may be Oliver and said so with explicit
  uncertainty, so it is in the contact's notes as unconfirmed and in neither name field. A guessed
  first name would be indistinguishable from a known one once stored.
- **Still no vault person page, deliberately.** The naming rule wants the full canonical name on
  first write, and "Bob Bopp" may yet be "Oliver Bopp"; creating it now risks a
  retirement-and-relink, while waiting costs one answer. The relationship stays on the project
  page, which is vault material anyway — Yuvomi holds the record, the vault holds why he matters.

**A Yuvomi write-path bug, found by verifying instead of trusting the response.** `job_title`,
`nickname` and `last_name` are returned by the contacts API and accepted on write without error,
but **not persisted** — a `GET` afterwards shows them still `null`. Two related findings: the write
format is **camelCase** (`jobTitle`, `lastName`), not the snake_case the responses use, and
`lastName` carries a `dependentRequired` constraint on `firstName`, so the name parts can only be
set as a pair. The role therefore had to go in the `name` field to be visible at all, which is
recorded in the contact's notes so a later reader does not "tidy" it back out. General lesson, now
in the skill: on a write API, read the record back before reporting success.

## [2026-12-07] lint | vault.iwansky.dev is fully gated; the /gym note was stale
Asked to make sure every page under the new hostname is secured. **It already is, and nothing
needed changing** — but the claim was tested by unauthenticated request rather than by reading the
code, because those two can disagree and only one of them is what a stranger meets. Table of
results on [[Vault dashboard]].

The standing note that `/gym` had no password was **stale**: it was folded into `/health` when the
training dashboard moved, and the chain now ends at a 401. Following redirects to the end is the
check that matters; a 308 on its own says nothing about what comes after it. Two details worth
keeping: an unknown path redirects to sign-in rather than answering 404, so the gate does not leak
which pages exist; and `/healthz` is the single open endpoint, returning `ok` and nothing from the
vault.

The reason there was nothing to fix is the earlier design decision, not luck: auth lives **in the
application** and fails closed, so a missing proxy middleware cannot expose the service. Traefik
was never what was protecting it.

Also corrected on [[Household]]: it still said Yuvomi was "not in use yet", which the live board
contradicted — eleven tasks, four completed that day, birthdays and a contact. The genuinely open
part is narrower and now stated as such: whether [[Fabiola Papke]] uses it. The two laundry tasks
sitting unassigned where every other task names Keven are the first evidence that the shared half
is unsettled.

## [2026-12-08] journal | Morning brief (06:00 CET, first run at the new time)
Written to `journal/2026-12-08.md` under `## Morning brief`. Source: [[Yuvomi]] throughout —
events, tasks and birthdays; subscription `last_sync` 05:57 CET, so the mirror was current and no
staleness warning was needed. Today: Friseur 16:30–17:30, plus three tasks due — table
reservation (urgent), the Bauhaus chase about the Wandanker's security class (high), Kochen at
12:00. No overdue open tasks; yesterday's three were all completed. Coming up: his birthday
Wed 09 Dec (37), Geburtstagsessen the same evening, Retro Games e.V. mit IONOS Thu 10 Dec,
Christbaum kaufen due Fri 11 Dec. `inbox.md` empty, so the section was omitted. `vault_lint.py`:
59 pages, 1 finding ([[Memex]], still the only one).

## [2026-12-08] journal | Backfilled 2026-12-07 evening; bodyweight 2026-12-08
Reported in conversation the next morning. `data/training/bodyweight.csv`: 81.4 kg on 2026-12-08,
so W50 now averages 81.6 kg over two readings and the week's protein band is 131-163 g.
`data/nutrition/hydration.csv`: 200 ml water at 23:30 on 2026-12-07 (estimated, his own figure) -
day total 2.88 L -> 3.08 L, 80 ml above the training-day band.
`data/nutrition/protein.csv`: a second evening meal at 21:30 on 2026-12-07 - one portion of vegan
Spaghetti Bolognese plus a small leftover of spaghetti aglio e olio with Parmesan, 40 g, labelled
`late dinner` because the writer refuses a duplicate `dinner` label on one date. Logged as
**guessed**: the bolognese half is carried over from the estimated two-portion meal (~32 g) but the
leftover was never quantified (~8 g assumed), and a row inherits its weakest component. Day total
144 g -> 184 g across five rows, i.e. 2.25 g/kg, and the day now reads as guessed rather than
estimated. Journal: new `## Late evening` section in `journal/2026-12-07.md` with the recounted
marker, `updated:` bumped to 2026-12-08, and an assistant note recording the revised totals; the
21:00 scaffold's 144 g / 2.88 L left as written, since it records what was known then. Weigh-in
noted under `## The day` in `journal/2026-12-08.md`. No prompts were ticked - none of yesterday's
four touch the evening meal.

## [2026-12-08] journal | Breakfast logged; 2026-12-07 late dinner amended; Parmesan settled
`data/nutrition/protein.csv`: amended 2026-12-07 `late dinner` 40 g guessed -> **42 g estimated**
after he supplied the leftover size ("half a portion"). The grams moved by 2 g; the provenance
moved from guessed to estimated, so the whole of 2026-12-07 now reads as estimated (186 g total,
2.28 g/kg). Added 2026-12-08 breakfast at 12 g estimated - the same porridge as yesterday but with
150 ml vly Barista instead of 125 ml. `hydration.csv`: the breakfast coffee, 250 ml at 07:30,
volume still guessed because mug sizes have never been measured (same assumption as yesterday).
**Not logged:** the NoWhey Pro shake he said he was about to drink - a row for an uneaten meal
would be a fabricated measurement. Pre-computed at ~36 g (30 g powder x 86.7 % = 26 g + 500 ml vly
= 10 g) for when he confirms.
Pages touched: [[Fitness and health]] gained the rennet-free Parmesan fact under *Diet*, with the
reason the question was worth asking - *Parmigiano Reggiano* mandates animal rennet by its DOP
rules, so a genuine Parmesan is never vegetarian and only the generic German *Parmesan* can be
rennet-free; the check still applies to Grana Padano and Pecorino Romano. Assistant notes in
`journal/2026-12-08.md` record the amend, the Parmesan decision, and that he is splitting the
shake (30 g today vs 75 g yesterday) as his own change of practice rather than advice taken.

## [2026-12-08] journal | Shake logged, 36 g
He confirmed the announced NoWhey Pro shake was drunk, so the row held back in the previous entry
went in at the pre-computed figure: **36 g, tracked** (30 g powder x 86.7 % pack declaration =
26 g, plus 500 ml vly Barista = 10 g), with a 500 ml beverage row in `hydration.csv`. He asked to
"add it to the breakfast"; it was logged as its **own occasion** instead, because the two were
separate events and one 48 g row would hide the very distribution the smaller shake was meant to
improve - the per-meal grain is what makes the day's spread readable. Said so in the reply rather
than silently diverging. Day so far: 48 g of 131-163 g, 0.75 L of 2.0-2.5 L.

## [2026-12-08] journal | Wandanker: the blocker is a custom build, not the security class
Keven corrected two claims on [[Cargo bike wall anchor]] that the page had been carrying since
2026-12-06 and that two morning briefs had repeated. (1) The anchor's **security class is not a
problem** - the page had it as mattering more than availability, and it is simply not the question.
(2) The anchor **has to be specially manufactured to fit the household's key system**, so it takes
the same key as their existing locks; an off-the-shelf anchor does not meet the requirement at all.
What Bauhaus has to clarify is therefore whether they can **set such a special order in motion**,
not whether they stock one. Rewrote the state section: this is no longer "essentially procurement"
but a special order with an open feasibility question in front of it. Replaced the stale open
question with a dated `Resolved:` block keeping the evidence trail, and added the question Bauhaus
will actually need answered - which key system, and which existing locks the anchor must share a
key with, which the vault does not hold. Noted that "fixings are included" describes the catalogue
product and may not survive a custom build.
Journal: dog walk and the Wandanker correction added to `## The day` in `journal/2026-12-08.md`.
No Yuvomi task matched the dog walk, so nothing was ticked and none was created.

## [2026-12-08] decision | Morning brief and evening recap move from cron to on-demand
Keven's call. Both scheduled jobs are **removed** (`Morning brief`, was `0 6 * * *`, id
7d1169a7af7a; `Evening journal prompt`, was `0 21 * * *`, id 79091dc11ae5) and replaced by the
`daily-brief-and-recap` skill, which runs when he asks. The `Weekly review` job (Sundays 17:00) is
deliberately untouched: the week is genuinely the unit of work, so staleness does not apply.

His reasons, both demonstrated rather than theoretical:
- **A brief at a fixed hour goes stale before it is read.** Today's 06:00 run was correct when it
  wrote; five tasks and a stadtmobil booking were created between 06:55 and 07:24, and he read the
  file at 10:40. Nothing in the file said it was incomplete. The same mechanism had kept the
  wall-anchor security-class question alive across two briefs.
- **21:00 is not when he journals** - he does it shortly before bed and is often up later, so the
  scaffold was either premature or already overtaken.
- **Both were too wordy.** "Die Infos sind okay, aber zu viel Text drum herum, mehr auf den Punkt."
  The skill now caps the brief at about fifteen lines, one line per item, tables for anything with
  a time, and forbids section preambles and hedging that changes nothing.

Two things fixed along the way, neither asked for:
- **The brief no longer writes to the vault at all.** It had been writing appointments, tasks and
  due dates into `## Morning brief`, which this schema has forbidden as duplicated Yuvomi records
  since 2026-12-07; the job predated that rule. A brief is a view of live state, so it is spoken,
  not stored - which also makes repeat requests harmless. The recap still writes `## Evening`,
  because its prompts are durable and get ticked later, and it is now required to be idempotent:
  update an existing section in place, never append a second, never reset a ticked prompt.
- **The three verified Yuvomi filter quirks moved out of the cron prompt into the skill.** They had
  been sealed inside a 6,842-character prompt in `~/.hermes/cron/jobs.json` where no interactive
  session could read them, so they were being rediscovered by hand.

A proposed "tripwire" job - silent unless something hard was pending - was **withdrawn, not
built.** He asked the right question: how would it notify him? Verified 2026-12-08: this machine
has no Telegram, Discord, Slack, ntfy or mail transport, only the WebUI and local files, so such a
job's only output is a file he must remember to open - the failure it was meant to prevent.
[[Yuvomi]] is the vehicle if push is ever wanted: it exposes notification channels (Gotify, ntfy,
webhook; email not ready), web push with VAPID, and a reminders module, with **zero channels
configured and no reminders** as of today.

**Pending protected write to AGENTS.md** (needs his explicit approval, so the schema is currently
silent on a rule already in force). *Day file format* still attributes the reserved headings to
the jobs. The new text for that table's "Written by" column: `## Morning brief` becomes
"the cron job, until 2026-12-08 - no longer written; kept reserved so past day files still parse",
and `## Evening` becomes "the assistant, on request before bed (was the 21:00 job until
2026-12-08)". The dashboard needs no change: `vaultdash/journal.py` classifies by heading through
a dict lookup, so a day file with no `## Morning brief` section is simply a day without one.

## [2026-12-08] schema | AGENTS.md updated for the on-demand brief and recap (approval given)
The protected write named as pending in the previous entry is **done** - Keven approved it
explicitly. The schema now matches the behaviour that was already in force, so no page reads as
dangling any more. Changes, all in place rather than appended under the superseded text:

- *Day file format* reserved-headings table: `## Morning brief` is now "nobody - retired
  2026-12-08", `## Evening` is "the assistant, on request before bed". Added the paragraph saying
  why the retired heading **stays reserved**: the day files from 2026-12-04 to -08 have one, and
  dropping the reservation would reclassify those sections as Keven's own entries.
- *Day file format* intro: dropped "the scheduled jobs ... write into it" and recorded that the
  weekly review is the only job left, writing to `log.md` rather than a day file.
- *Journaling*: the evening-scaffold bullet now states the on-demand trigger, his reason (he
  journals shortly before bed and is often up later than 21:00) and the **idempotency rule** -
  update an existing `## Evening` in place, never append a second, never reset a ticked prompt.
  Added a bullet saying the morning brief writes nothing to the vault.
- The scaffold's example run note changed from the hardcoded `*(21:00 CET scaffold.)*` to
  `*(Scaffold, written on request at HH:MM CET.)*` - the old template would have had every future
  scaffold claim a fire time that no longer exists.
- The prompt-ticking rule now says "a past day's scaffold" rather than "a job-written section",
  with the carve-out that today's recap may be rewritten in place - otherwise the two rules
  contradict each other the moment he asks for a recap twice.

Three stale claims elsewhere, found by grepping the vault for the retired jobs and fixed in the
same pass:

- [[Vault dashboard]] described the journal view as folding away sections written by scheduled
  jobs. Rewritten: the assistant's only recurring section is `## Evening`, the retired heading
  still classifies correctly, and a day with no assistant section needs no handling because
  `vaultdash/journal.py` classifies by dict lookup - an absent heading is a miss, not an error.
  No code change needed, verified by reading the module.
- `areas/Email, calendar and tasks.md` claimed the Yuvomi integration was "not built yet - no
  token exists and nothing in Hermes talks to it", which has been wrong since 2026-12-07. Replaced
  with the live state and a pointer to the skill's `references/yuvomi-reads.md`; the section
  heading went from "integration in progress" to "integrated". Its staleness-window section also
  reasoned about an appointment being invisible "to the morning brief"; now reasons about an
  on-request read, which genuinely softens the risk - the read happens when he asks, not hours
  earlier.
- [[Cargo bike wall anchor]] justified putting the Bauhaus chase on the board because "the board
  is what surfaces in the morning brief". Reworded to "what a brief reads"; the reasoning survives
  the trigger change.

Journal files and earlier `log.md` entries that mention the jobs were deliberately **left alone**:
they record what was true then. `vault_lint.py`: 60 pages, 1 finding ([[Memex]], unchanged).

## [2026-12-08] decision | Memory pruned to 75%; three entries were duplicates of better sources
Keven asked for the cleanup after the previous consolidation left the store at 99% (2,197/2,200).
The finding: a full memory store was not holding too many facts, it was holding the same facts
twice, and the memory copy is the one nobody maintains.

Removed as duplicates, each verified reachable in its surviving home first:
- the `vault_lint.py` invocation - already in the `second-brain` skill verbatim, which loads on any
  vault work;
- the decman rule for `kyi-ws`/`kyi-nb` ("never `pacman -S`") - [[decman]] states it with its
  reasoning and [[About Keven]] names both machines, so the vault held strictly more;
- most of the read-only-clone entry - the workspace's own `.hermes.md` is auto-loaded every session
  and describes `/workspace/homelab` in more detail than memory did.

Shortened: the systemd entry, which **named a runbook that does not exist** (`native+honcho-
deployment.md`; the real files are `native-deployment.md` and `honcho-deployment.md`). That was the
actively harmful entry - a pointer to a missing file costs more than no pointer. It now points at
the real runbooks and says to read them before touching services, instead of carrying a half-copy
of their `systemctl --user -M hermes@.host` workaround.

The hygiene lesson itself went to the `hermes-agent` skill
(`references/personal-assistant-setup.md`, under *Keep the four layers distinct*) rather than into
memory - writing it as a memory entry had consumed 440 chars and immediately re-filled the budget
to 95%, which proved the point it was making. Memory: 6 entries, 1,657/2,200 chars.

Note for a future session: the **user profile is also at 99%** (1,370/1,375) and was deliberately
left alone - those are facts about him, so trimming is his call, not a maintenance task.

## [2026-12-08] decision | User profile trimmed to 87%, and the communication style is now settled
Reworked with Keven in the same pass as the memory prune, by one test applied to every entry:
**would its absence cause wrong behaviour before there is any reason to open the vault?** If not,
the vault owns it. That keeps "vegetarian" (a meat suggestion is already made before a lookup
could happen) and drops "Bambu Lab H2C" (if 3D printing comes up, [[3D printing]] gets read
anyway). Profile 1,355 -> 1,207 chars.

Trimmed, each verified reachable in the vault **before** removal - the band page, the H2C, the
cessation date, the 3x/week schedule in `data/training/plan.json`, and Sam's breed were all
confirmed present: the Schwarz Digits detail (now a pointer to [[Work]]), "Wants Hermes for ..."
(lived on this page and is a month of lived practice besides), the hobby list, the quit-smoking
date, the gym frequency, Sam's breed, and the `wiki/people/` pointer.

**Added, and the real yield of the exercise: his communication style.** Concise and to the point;
no section preambles, no restating the request, no hedging that changes nothing. This closes the
"will be tuned as we go" placeholder that had sat on [[About Keven]] since 2026-12-03. The
evidence was two independent corrections in two days, both about length and neither about content
("too comprehensive" 2026-12-07; "zu viel Text drum herum, mehr auf den Punkt" 2026-12-08) - so
the operative reading is that he corrects **verbosity, never missing detail**. Asked directly
whether anything else about the manner was wrong (tone, questions, disagreement, formatting):
"Sonst passt erst mal alles." Recorded on the page with its date and evidence, so a later session
does not re-litigate it as taste.

Also closed on [[About Keven]]: the open question about home-lab read access, wired up 2026-12-04
and superseded by the clones plus the lab's own pages. One open question remains - goals for the
next year and what is worth ingesting deeply.

## [2026-12-08] decision | Honcho deriver tuned to extract only durable facts
Keven asked whether the integration could be adapted to our use case. It could, in one API call,
and the result is verified rather than asserted.

**Diagnosis.** The upstream extraction prompt (`src/deriver/prompts.py`,
`minimal_deriver_prompt`) asks for "explicit atomic facts about the target peer" and has **no
notion of durability**. So "keven requested that the AGENTS.md changes be made" is a correct
extraction and a useless conclusion. Nothing was broken; the prompt is underspecified for a user
who already keeps a system of record. The audit earlier today found 21 conclusions, mostly
conversation logs, plus two harmful ones: an inverted qualifier ("fixed-time recaps are
impractical" became "recaps are impractical") and a single weigh-in stored as a standing fact.

**The lever:** `reasoning.custom_instructions` and `peer_card.custom_instructions`, set per
workspace via `PUT /v3/workspaces/hermes`. The workspace configuration had been empty - everything
ran on defaults. Now ~1,900 chars (~480 of the 2,000-token budget) telling it to keep standing
preferences, decisions with their reasoning, boundaries and relationships; to skip transient
conversation state, measurements, planner records and day-level events, each with the owning
system named; and to preserve qualifiers.

**Verified in a throwaway workspace**, never against the live one - test messages would otherwise
become fabricated facts in his real memory. Ingested one message mixing six things: a config
request, a completed dog walk, a bodyweight, a food item, a non-negotiable dietary rule and a
qualified statement about briefings. Forced a deriver drain. Result: **exactly two conclusions** -
the dietary rule and the briefing preference with its qualifier intact. Everything transient was
dropped. Workspace deleted and its removal confirmed by querying the table.

Documented in `/workspace/honcho-deployment.md` (new section, with the read/clear commands and the
`/v3`-not-`/v2` trap) and generalised into the `hermes-memory-provider` skill, which already
carried the audit half from an earlier pass.

**Honest assessment of Honcho's value so far, since he asked.** The half that works is hybrid
search over **raw messages** - it recalled his original Wandanker message and its prior history
across sessions, which no local file does. The **derived** half has contributed nothing the vault,
the CSVs or [[Yuvomi]] did not already hold, and actively misled once by injecting yesterday's
bodyweight. Expected, and worth stating: these systems are built for users without a curated
knowledge base. Keep it for the cross-session message search; the tuning above is what makes the
derived half stop costing attention.

## [2026-12-08] journal | Midday meal substituted and re-divided; Linus Biffar's defence
Pages touched: [[Linus Biffar]] (new), `journal/2026-12-08.md`, `index.md`,
`data/nutrition/protein.csv`, `data/nutrition/hydration.csv`.

Keven ate **two portions of the meal [[Yuvomi]] had planned for tonight** at midday instead, and
reported it in three instalments that each changed the number. The sequence is worth keeping
because the final correction is not a nutrition fact but a measurement one:

1. **34 g, estimated** - half the recipe (zuckerjagdwurst, 4 servings), udon taken as the
   pre-cooked vacuum type because the recipe adds them straight into a thickened sauce.
2. **45 g, estimated** - he had substituted **dried Mie noodles** for the udon, none others being
   available, and used the full 400 g. Mie declare 10.6-12 g/100 g dry (REWE Beste Wahl, Alnatura,
   Bon Asia packs, checked 2026-12-08), so 200 g dry carries ~22 g against pre-cooked udon's ~11 g.
3. **22 g, guessed** - the pot actually yielded **~8 portions, not 4**, because 400 g of dried Mie
   swells to roughly 900-1000 g. His two portions are therefore a **quarter** of the pot. The
   ingredient list never changed; the denominator did.

**The lesson for later substitutions: swapping a pre-cooked ingredient for a dried one changes
the recipe's yield, not only its protein density** - and the yield is the divisor on every portion
row derived from it. Confidence fell to `guessed` because the row now hangs on his own "bestimmt
8": at 6 or 10 portions it would read 30 g or 18 g, a factor of 1.7 across a plausible range,
which swamps the care taken over the pack figures. **A portion row divided by an estimated yield
is a guessed row however well-sourced its ingredients are.**

Two further rows, both with their own provenance caveat:

- **Water 1200 ml as a single day-aggregate row**, timestamped with the 14:10 report time rather
  than a drink time, because he gave one round figure for the whole day. The day view's `Spread`
  reading and its over-1000-ml-in-one-go warning are artefacts of that aggregation. Inventing
  individual servings to make the spread readable would have been fabricated rows, which the
  schema forbids outright, so the row carries the caveat instead.
- **Dinner 14 g, estimated** - one sealed 200 g EDEKA / GUT&GUENSTIG High Protein Griesspudding.
  A sealed single unit would normally be `tracked`, but the pack was not in hand, the flavour was
  unnamed, and the sources disagree: EDEKA's own front-of-pack claim is 14 g per cup for both
  variants (barcodes 4311501022979 and 4311501022986), while Open Food Facts' crowd entries for
  those same barcodes give 14.2 g and 16 g. EDEKA's figure used, as the brand owner's declaration.
  Larger unresolved risk: "von Edeka" is read as the own brand, and an Ehrmann cup bought there
  declares 20 g.

**[[Linus Biffar]] created** - a friend of Keven's whose doctoral defence he went into Karlsruhe to
celebrate on the evening of 2026-12-08. Full name given, so the page is correctly titled from the
first write. `confidence: medium` and four open questions: the subject and university (Karlsruhe
suggests the KIT, but that is an inference from the party's location and nothing more), how they
know each other, whether he belongs to a circle the vault already holds, and whether
[[Fabiola Papke]] knows him - she was not mentioned as coming along.

**Nothing written to [[Yuvomi]].** The meal plan still lists the udon one-pot as tonight's dinner,
which is now wrong in detail - he ate it at midday and had a pudding in the evening - but a meal
plan entry is a record, not a task completion, and the schema permits writes only on an explicit
request or the completion loop. The "Kochen" task was already `done` when read. Flagged to him
rather than silently reconciled.

## [2026-12-08] journal | Linus Biffar filled in - and a 3-4 year training history the vault never had
Pages touched: [[Bouldering]] (new), [[Linus Biffar]], [[Johannes Reus]], [[Fabiola Papke]],
[[About Keven]], [[Fitness and health]], [[Training plan]], `journal/2026-12-08.md`, `index.md`.

All four open questions on [[Linus Biffar]] closed in one answer: **Verfahrenstechnik at the KIT**,
known **through [[Johannes Reus]]**, and [[Fabiola Papke]] knows him too. The page is now
`confidence: high`. Johannes turns out to be the hub of a circle the vault had seen only one name
from, which is worth remembering the next time an unplaced friend appears.

**The incidental detail was the valuable one.** Keven mentioned in passing that he bouldered with
Linus **~3x a week for the last three to four years**, and has stopped now that he goes to the gym.
Nothing in the vault held this - not [[Fitness and health]], not [[About Keven]], not the
commissioned research. New concept page [[Bouldering]] carries it.

**It corrects a premise, not a detail.** [[Resistance training evidence for beginners]] was
commissioned 2026-12-04 with a briefing that called him a *novice, ~3 weeks in*, and
[[Training plan]] inherits that word throughout. The briefing was not wrong - the fact was simply
not available - but two things follow:

- **He is new to external loads; he is not untrained.** Three to four years of 3x/week climbing is
  real training for back, arms, grip and trunk, with years of connective-tissue adaptation.
- **The 3x/week target is not a habit being built.** It is the frequency he already sustained for
  years in another modality, so the adherence risk is lower than a true beginner's. The
  "building a gym habit" phrasing on [[Fitness and health]] was understating his position.

**A third explanation for the baseline RPE errors, and it fits better than the one on file.**
[[Training plan]] held an *equipment* hypothesis (cables misjudged, plate/pin judged correctly),
itself superseded by his own first-hand account of technique uncertainty on cables. Re-sorting the
same seven data points by **movement pattern** gives a cleaner fit: **every pull undershot and
neither push did**, and the equipment hypothesis's two misfits disappear - the Seated Row is
selectorised and the MTS Latzug is a pin machine, both of which it predicts he judges correctly.
Bouldering supplies the mechanism the vault lacked: years of bodyweight pulling leave real capacity
with no reference for where its limit sits under load, while pressing is genuinely new and
therefore honestly reported.

Recorded as **inference made 2026-12-08, not his claim and not measured**, and explicitly **not**
displacing his own explanation - that one is first-hand, and the two are compatible. They are left
to be settled by a prediction rather than an argument: his predicts the error shrinks on every
unfamiliar movement including pushes; this one predicts it persists on pulls and that **pull loads
climb faster and settle disproportionately high** against his pressing, visible in
`data/training/sessions.csv` over the coming months.

**Lesson worth keeping: a passing clause in a social answer can invalidate a page's governing
premise.** The question asked was who a friend is; the answer rewrote the training history. The
schema's instruction to harvest passing mentions earned its keep here - had the bouldering been
left in the journal bullet, every training page would have gone on calling him untrained.

Four open questions on [[Bouldering]] deliberately left open rather than guessed: why he stopped,
whether it is stopped or paused, what grades (the push/pull reading is stronger the harder the
sessions were), and whether he ever trained pressing or legs in those years.

## [2026-12-09] journal | Bodyweight 81.4 kg; breakfast carried over from yesterday's row

Created `journal/2026-12-09.md` with his two bullets. `data/training/bodyweight.csv` gained
81.4 kg (unchanged from 2026-12-08); the W50 average is now 81.5 kg over three readings and the
tool's ~+0.63 kg/week figure spans a single week of averages, so it is not yet a measurable trend.

Breakfast logged to `data/nutrition/protein.csv` at **12 g, estimated — carried over from the
2026-12-08 row rather than re-derived**, because he reported it as "das uebliche Porridge und
Kaffee" with no amounts. The note records that "the usual" is ambiguous between the two logged
variants (150 ml vly Barista on 2026-12-08 = 12 g, 125 ml on 2026-12-07 = 11 g), that the more
recent one was used, and that this is one observation carried forward rather than a second
confirming estimate. Coffee logged to `hydration.csv` at 250 ml, guessed, the same unmeasured mug
assumption as the previous two days; the timestamp is the report time, not a drink time.

Day so far: 12 g against a 130-163 g band (1.6-2.0 g/kg at the W50 average), 250 ml against
2000-2500 ml. The thin first meal is unchanged from 2026-12-08.

## [2026-12-09] journal | Dog walk; household starting

Two bullets appended to `journal/2026-12-09.md`: dog walk done, household next. **Nothing ticked
in [[Yuvomi]]** - the walk has no task on the board, and the household work was reported as
starting, not finished, so there is nothing to complete yet.

Household open for today (read live, not copied): Kueche putzen and "Kueche aufraeumeb" (both
urgent), Staubsaugen, Waesche waschen; undated Waesche falten and Waesche einraeumen; Altpapier
due tomorrow. Flagged to him that "Kueche aufraeumeb" looks like a typo'd duplicate of the
Kueche-aufraeumen task he completed on 2026-12-08 - his call, not touched.

## [2026-12-09] journal | Shake and lunch logged; MORE Nutrition, vegan salami and the Gouda question

`data/nutrition/protein.csv` gained two rows, both **estimated**: shake 35 g (~11:30, his own "2
hours ago") and lunch 28 g. `hydration.csv` gained the 500 ml shake. Day 75 g of a 130-163 g band,
750 ml of 2000-2500 ml, with the Geburtstagsessen still to come.

**New product: MORE Nutrition.** Not the Rocka NoWhey Pro of 2026-12-07/08 - dairy-based (milk
protein 91 % as whey concentrate plus calcium caseinate, cream powder, lactase), vegetarian, no
collagen. Its 30 g serving declares 23-27 g across product lines and flavours, so the powder is
logged at the ~25 g midpoint and the row reads 33-37 g; not `tracked` because the tub was not in
hand and neither line nor flavour was named. Added to the verified-vegetarian list on
[[Fitness and health]] with the dairy-not-vegan distinction stated.

**Vegan salami is a weak protein source, which the name actively hides.** Ruegenwalder Muehle's
Vegane Muehlen Salami declares 5.7-7.2 g/100 g (manufacturer page and YSF, checked 2026-12-09)
against ~20 g/100 g for the pork original, while seitan-based vegan salamis run 20-25 g/100 g. The
class spans 3x, so the brand has to be known before slices can be costed - four slices are ~2 g or
~6 g. Recorded on [[Fitness and health]]; the low figure was used because the supermarket
mainstream is the soy/pea type.

**Open question: the household Gouda's rennet.** Plain *Gouda* is not a protected name, so unlike
*Parmigiano Reggiano* - which mandates calf rennet, and which is why the 2026-12-08 Parmesan
clearance was worth asking for - the coagulant is a per-producer fact that the name cannot settle.
Both animal-rennet and *mikrobielles Lab* Goudas are sold in German supermarkets. Recorded as
unverified on [[Fitness and health]] rather than assumed in either direction; one look at the pack
makes it a standing clearance.

Nothing ticked in [[Yuvomi]] - no task matches either item.

## [2026-12-09] journal | Dinner logged; the day drops to guessed

`data/nutrition/protein.csv` gained a **dinner row, 23 g, guessed**: miso soup, a vegetarian sushi
platter and 3 mochi. Day total **98 g of a 130-163 g band**, 32 g short.

**The row's confidence is the finding, not its value.** The day read estimated across breakfast,
shake and lunch; a period inherits its weakest row, so the day is now guessed. The cause is one
unquantified item - the only figure he stated was the mochi count (3), while the platter carries
~16 g of the ~23 g on an ASSUMED 16 pieces. Recorded in the row note with the alternatives: 12
pieces = 19 g, 20 pieces = 27 g. One answer converts the row to estimated and the day with it.

Figures used: cooked sushi rice 2.7 g/100 g (range 2-3 g, ReisBereich and EAT SMARTER, checked
2026-12-09); nori 40 g/100 g on ~8 g; mochi at the ice-cream figure ~1 g each (Edeka 35 g cup,
fatsecret) rather than daifuku's ~2.4 g (Vytal), the conservative direction. Miso soup ~4 g from
paste and tofu cubes.

**The miso soup is deliberately absent from `hydration.csv`** - soup is food moisture, as the vly
cooked into the porridge was, and *soup* is not in the beverage registry. No improvised row.
**The evening's drinks were not reported at all**, so the day's 750 ml is an undercount and must
not be read as his intake; said so in the reply rather than filling the gap.

No vegetarian question arises here: a vegetarian platter is rice, nori and vegetables, and mochi is
rice flour with bean paste or ice cream. The Gouda rennet question from the lunch row stands.

Nothing ticked in [[Yuvomi]] - no task matches a meal.

## [2026-12-09] lint | Day file truncated by a write bug, restored from git

`journal/2026-12-09.md` lost its frontmatter, title and every earlier section in the dinner
commit: the append was written as `open(p,"w").write(open(p).read() + note)`, and Python opens the
file for writing - truncating it - BEFORE the read inside the argument list is evaluated, so the
file was reduced to the new note alone. `vault_lint.py` caught it as NO FRONTMATTER on the next
run, which is the only reason it did not survive the night.

Restored from `HEAD~1` and re-applied both edits; the full file was then read back and its two
level-2 headings verified present. **Lesson: never append to a vault file with a `w`-mode open
whose content expression reads the same path - read into a variable first, or open in append
mode.** The vault's own rule to use `read_file`/`patch` rather than shell or ad-hoc Python for
page edits exists for exactly this; `patch` was used for the day's other edits and was safe.

## [2026-12-09] journal | Evening drinks logged; the day's distribution readings are artefacts

`data/nutrition/hydration.csv` gained two rows: **energydrink 900 ml, guessed** (Holy Energy across
the day, stamped 22:39 = the REPORT time) and **softdrink 200 ml, estimated** (lemonade with
dinner, ~19:30 as a midpoint of the 18:30-21:00 meal, not a reported clock time). Day closes at
**1850 ml of a 2000-2500 ml band**, 150 ml short - a near miss, where the pre-report 750 ml read
as a serious deficit. Both factors 1.0; the energy drink's is the registry's unmeasured-but-reasoned
figure, the soft drink's is measured (Maughan 2016).

**The day's distribution output is an aggregation artefact and was disowned in the reply rather
than quoted.** One row carrying 900 ml at the report time makes the tool print "59 % after 18:00"
and "longest gap ~8 h", neither of which describes his drinking - he had the Holy Energy spread
across the day. Today therefore cannot answer the distribution question at all, which is the same
limitation as the 1.2 l water aggregate on 2026-12-08. Two aggregates in two days is worth noting:
the per-drink grain only exists when he reports drinks as he has them, and he mostly does not.

Protein unchanged at 98 g, guessed. Nothing ticked in [[Yuvomi]].

## [2026-12-09] decision | A drink can be logged as a period, not a moment (time_end)

**Keven's idea, and it was the right diagnosis.** He asked whether reporting the span he drank
something over would let the distribution be estimated from it. It does, and it fixes a defect
rather than adding a nicety: he reports day totals, so a single clock time carried the whole volume
at the hour he *reported* it, and the readings came out FALSE, not merely vague. Today's own data
is the case in point - "59 % after 18:00" and "longest gap ~8 h" about Holy Energy he drank from
morning to night.

**Shape.** `data/nutrition/hydration.csv` gains an optional `time_end` after `time`. Empty = a
moment (old behaviour, unchanged); present = the period, with derived readings spreading the volume
evenly across it. `nutrition.py drink ... --from 09:00 --to 22:00` on a new row,
`amend --series hydration --time-end` / `--clear-time-end` on an existing one.

**Four design calls worth keeping:**

- **Even spreading is a model and says so.** Any reading built on a window prints MODELLED with
  the reason. The justification for accepting a model at all: a point stamp is *also* a model and a
  strictly false one, so a window is weakly true where a point is strongly wrong.
- **Interpolation happens at READ time; nothing is written back into the row.** Same pattern as the
  hydration factors, so a better model later reclassifies the whole history in one edit. Splitting
  an aggregate into plausible per-serving rows was rejected outright - fabricated observations.
- **The bolus warning became a rate check.** "Over 1000 ml in one go" is a claim about rate, so
  applying the single-drink threshold to a period's total warns about a gulp he said he did not
  take. Windowed rows are now flagged on implied ml/hour against renal clearance - which also
  catches 1.2 L in 30 min, a genuinely fast case the old threshold missed entirely.
- **A period may not cross midnight**, at write and at amend: such a drink belongs to two days and
  neither row would be right. Refused with the reason.

**Verification.** Pure functions unit-checked by loading the module by path: `fmt_hour` round-trips
every representative HH:MM exactly and renders 24.0 as `24:00` rather than wrapping to `00:00`;
`late_share` checked across moments, periods spanning the cutoff, and the degenerate end<=start
case; `longest_dry_gap` checked with overlapping and merged windows (a day-long window correctly
yields NO gap, where the point stamp manufactured 8 h). Every branch then exercised against a
THROWAWAY root: window and moment writes, all three write refusals, both amend refusals, dry-run,
clear-and-restore, the bolus and rate branches separately, the backload line, show and report. The
before/after was run as two parallel temp stores on today's real drink pattern: the sum is
identical at 1850 ml and both false readings disappear. Synthetic stores deleted; the real series
re-read clean afterwards.

**Migration.** 13 existing rows rewritten through the tool's own atomic `rewrite_rows` with
`time_end` empty - their current semantics exactly, and NO window invented for a row whose period
was never reported. Asserted afterwards: row count unchanged, every `time_end` empty, volumes
unchanged. Pre-migration copy kept outside the vault for this session only.

**Pages touched:** [[Hydration tracking]] gains *A drink can be a period, not a moment* and its
`updated:`; `hydration_plan.json`'s revisit trigger now records that the distribution signal was
broken before this change, so the keep-or-stop decision is weighed on later readings only. No
other tool reads `hydration.csv` - checked - so the dashboard needed no change and no service
restart.

**PENDING, needs Keven's approval: `AGENTS.md` is a protected agent-instruction file** and its
directory map still lists the old hydration columns. The exact pending edit, under
*`data/` - structured data, deliberately not prose*, replaces

    data/nutrition/hydration.csv   one row per DRINK:
                                   date,time,drink,slot,volume_ml,factor_override,
                                   confidence,items,note

with

    data/nutrition/hydration.csv   one row per DRINK:
                                   date,time,time_end,drink,slot,volume_ml,
                                   factor_override,confidence,items,note
                                   time_end empty = a moment; set = the period it was drunk
                                   over, spread evenly at read time (never stored)

Until that lands the schema is silent on a column the tooling already writes, which is worth
knowing when reading the map rather than the directory.

**Open:** the periods for the two aggregates on file - 900 ml Holy Energy today and 1.2 l water on
2026-12-08 - are NOT invented. Each needs one `amend` once he states the span.

## [2026-12-09] schema | AGENTS.md updated for the hydration time_end column (approval given)

Keven approved the pending write from the `time_end` decision entry above, and it landed exactly
as proposed - the directory map's `hydration.csv` line now reads
`date,time,time_end,drink,slot,volume_ml,factor_override,confidence,items,note` with two lines
stating that an empty `time_end` is a moment while a set one is the period, spread evenly at read
time and never stored.

Nothing else in the protected file was touched: the diff is 4 insertions and 2 deletions confined
to that block, and the level-1/2 heading count is unchanged at 30 against HEAD.

**Verified the three copies of the column list now agree**, which is the point of the entry rather
than the wording: the tool's `HYD_FIELDS`, the live CSV header and the schema map were read back
and compared programmatically - all three identical. The schema is no longer silent on a column
the tooling already writes.

Still open and NOT invented: the periods for the two aggregates on file (900 ml Holy Energy
2026-12-09, 1.2 l water 2026-12-08). One `amend` each once he states the spans.

## [2026-12-09] journal | Holy Energy span recorded; today's distribution readable for the first time

He gave the span as "etwa 9 bis 22 Uhr", so the 900 ml energydrink row was amended from the 22:39
point stamp to **09:00-22:00** via `amend --time --time-end` (dry-run first, one row selected).
Applied to **today's row only** - he answered with one span where two aggregates were open, so
nothing was assumed for the 2026-12-08 water.

**The figures reversed, which is the point of the change rather than a detail.** Stamped at the
reporting hour the day read *59 % after 18:00* and a *~8 h gap*; with the period recorded it reads
**25.8 % after 18:00** and a longest dry gap of **0.93 h**. Computed by loading the module by path
rather than eyeballed, because the number quoted back to him is now the one he will act on. The
row stays `guessed`: the span is his approximation and the even spread is MODELLED.

**2026-12-08 is still a point stamp at 14:10, and its reading is an artefact in the OTHER
direction** - 14:10 sits before the cutoff, so that day reports *0 % after 18:00*, which is no more
a finding than yesterday's 59 % was. Worth stating because a 0 % looks like a clean result rather
than a missing field. Left unamended.

The day file's earlier "readings are artefacts" note was **replaced in place with a dated
`Resolved:` block** keeping the evidence trail - what was recorded, what contradicted it, what
settled it - rather than appending a third layer underneath it.


## [2026-12-09] decision | Bodyweight, cardio and protein moved from vault CSVs to Yuvomi

Keven noticed Yuvomi (v2.98.0) tracks vitals, activities and nutrition, and asked whether the
raw series could live there instead of the vault. Agreed and executed for **bodyweight →
`/health/vitals`** (type=weight), **cardio → `/health/activities`** (one record per SEGMENT)
and **protein → `/health/nutrition/entries`** (one record per MEAL). **Strength sets
(`sessions.csv`) and hydration stay in the vault** — Yuvomi has no fields for set/reps/RPE or
for the hydration factor registry, and bending the schema would lose exactly the structure the
series exist for.

Fields Yuvomi lacks ride as note tags: `[segment: N] [avg_hr: X]` on activities;
`[confidence: c] [slot: N] [time: nominal|reported|logged] [label: …]` on nutrition entries.
`[time: nominal]` marks the migrated rows' placeholder slot times — the CSV era never stored
clock times, so those are stated as approximations rather than laundered into facts.

**Order was migrate → verify → only then delete.** All history written (5 weigh-ins, 4 cardio
segments, 21 meals), read back and field-compared against the CSVs programmatically: 0
mismatches in all three series. Only after that were `data/training/bodyweight.csv`,
`data/training/cardio.csv` and `data/nutrition/protein.csv` removed.

Tooling: new `/workspace/tools/yuvomi_health.py` is the single API client; its loaders return
rows in the exact old CSV dict shapes, so every downstream computation (weekly averages,
derived protein targets, e1RM context, dashboard) survived unchanged. `training.py`,
`nutrition.py` and `dashboard.py` now read/write those series via Yuvomi; smoke-tested
end-to-end including duplicate refusal and amend dry-runs. If Yuvomi is unreachable the tools
exit 4 and the dashboard shows an explicit warning — the series are then UNKNOWN, not zero and
not the last cached number. Raw data in Yuvomi, reasoning here: journal and area pages keep
referencing the numbers, they just cite a different store.

## [2026-12-09] journal | Birthday evening recorded; sushi piece count lifts the day off guessed

His entry for the day, in his voice: the birthday dinner was good, with [[Fabiola Papke]],
[[Daniela Hophan]] and [[Walther Hophan]] at the table. The broken heating and the bathroom grout
go to the landlords tomorrow with photos, and who repairs them follows from their answer rather
than being assumed here. Next training session planned for tomorrow. Tomorrow's Retro Games e.V.
event is **not confirmed** - he has to check with a colleague whether it is happening, so it is
recorded as in the balance rather than as a plan.

**The platter was ~26 pieces, not the 16 I assumed, and that reverses the dinner reading.** The
row went from a GUESSED 23 g to an estimated 32 g and the day from a guessed 98 g to an estimated
**107 g**, because the dominant component is now his stated count instead of my assumption. Read
the row as 28-36 g: the per-piece weight and filling mix are still estimates. This is the
clearest case yet for the convention of naming a row's weak point - the 23 g row said which
single field would move it, so one answer fixed it instead of a plausible figure standing
unchallenged.

**He declined to evaluate the tracking split**: one day is too short. Filed as deliberately
unsettled and carried to the weekly review rather than written up as a verdict either way.

Pages touched: [[Daniela Hophan]], [[Walther Hophan]] - both now record the birthday dinner.
Walther's page keeps its open question open on purpose: being at a family occasion is not evidence
that Keven sees him independently of Daniela.


## [2026-12-10] decision | A per-food nutrient registry: products researched once, not per report

Keven, reporting breakfast: *"Speichere die Naehrwerte (nicht nur Protein) ab, so dass wir diese
nicht jedes mal berechnen muessen."* So the derivation behind a figure now lives in
`data/nutrition/foods.json`, with each food's source and the date it was checked.

**Where it had to live, and why that was his question.** He asked whether Yuvomi could hold the
nutrients for a *recipe* — he suspected it only did so for tracked meals, and he was right.
Checked against OpenAPI 2.98.0: `/health/nutrition/entries` stores all eight nutrients
(energy, fat, saturated fat, carbs, sugar, protein, salt, fibre) **per consumed meal**, and
`null` there means "not stated" rather than zero; the recipe schema has nutrient fields for
none of them (title, notes, recipe_url, meal_types, servings, ingredients, image), and pantry
rows are inventory. So there is nowhere in the system of record for a reusable per-100-g figure,
and the registry is not a second copy of a record — it holds the *research behind* a number,
which is reasoning and therefore vault material. Logged meals still go only to Yuvomi.

**Provenance of a figure is a separate axis from provenance of an amount**, and conflating them
was the trap worth avoiding. Each food is `label` (this product's own declaration) or `reference`
(a composition table for a generic food, +-10 % at best). A row inherits its weakest component's
class — one reference food caps it at `estimated` however carefully it was weighed — mirroring
the rule that a day inherits its weakest meal. The amounts are a softness the tool cannot see,
so `--confidence` stays a judgement call and the computed ceiling is only an upper bound.

**A nutrient that any component leaves undeclared is written null for the whole meal, never
part-summed.** The Dr. Oetker pudding declares no fibre, so today's breakfast stores fibre as
null rather than the 7.3 g its other components contribute — a partial sum presented as a total
is the error the field exists to prevent.

Tooling (`/workspace/tools/`, vault-owned): `nutrition.py foods` lists the registry,
`--show` explains one entry, `--compute` totals a component list without logging;
`meal --from` and `amend --from` compute a row and fill all eight Yuvomi columns.
`yuvomi_health.log_protein`/`amend_protein` gained an optional `macros` argument. Recipes are
stored as **components and computed at read time**, never as a frozen total — the same reason
the protein target is derived rather than stored.

Verified: registry list/show/compute, alias resolution, near-match hints, and every refusal
branch (unknown food, malformed component, unknown recipe, `--from` with `--grams`, neither
given, `--from` on the hydration series, multi-row `--from`); the write path was exercised
against a stubbed API in a temp dir so no fabricated rows reached Yuvomi, asserting that the
seven columns are present, that `fiber_g` is absent rather than zero, that the confidence
ceiling applies, and that a label-only meal may stay `tracked`. The whole tool surface was
re-run afterwards (`day`, `report`, `show`, `drinks`, `amend --dry-run`, `training.py`,
`dashboard.py next/overview/html`). Temp dir deleted.

**First entries, with the figures that moved.** vly Barista (Open Food Facts 4280001939066),
Dr. Oetker High Protein Pudding Griess (oetker.de table, 7.5 g/100 g, consistent with its
"30 g Protein pro Becher" claim for the 400 g tub), ja! Zarte Haferflocken (rewe.de 6343171),
raisins and banana (USDA FoodData Central, the two reference-class entries). Two corrections
fell out of the research:

- **The oats were being costed with a generic 12.5 g/100 g; ja! declares 13.5 g.** The porridge
  rows of 2026-12-07/08/09 are therefore ~0.4 g low on that component — inside their stated
  error, so they were left as written rather than amended, and the registry entry says so.
- **Two Open Food Facts barcodes for the same ja! article carry a different recipe version**
  (371 kcal, 6.7 g fat, 13.2 g protein). REWE's live page is used because it describes the
  article currently sold; the alternative is recorded on the entry.

Today's breakfast (porridge, coffee, one 400 g tub of the pudding) was logged at 41 g and then
amended from the registry to **41.4 g with all seven other columns** — 704 kcal, 15.1 g fat,
100.3 g carbs, 41.2 g sugar, 0.94 g salt, fibre null. Read back from Yuvomi field by field
rather than trusted from the writer's success message. Confidence stays `estimated`: the raisins
and banana are reference-class, and "half a banana" is a portion estimate read as 50 g of flesh.

The *Bananen Porridge* recipe he saved is in Yuvomi as recipe 5 (1 serving, breakfast, 50 g oats
/ 25 g raisins / 125 ml vly Barista / half a banana) — it was absent when he mentioned it, and
the registry mirrors it as `@bananen porridge` for the arithmetic only.

**Pending protected write:** `AGENTS.md`'s directory map does not yet list `foods.json`. The
exact text to add under the `data/` block is:

```
data/nutrition/foods.json      per-100-g/ml nutrients for recurring products and foods,
                               each with `source_class` (label|reference), its source and
                               the date checked; plus component lists for repeated meals.
                               Read by nutrition.py `foods`, `meal --from`, `amend --from`
                               to fill all eight Yuvomi nutrient columns. A row inherits
                               its weakest component's class. NOT a copy of a Yuvomi
                               record: Yuvomi stores nutrients only per consumed meal and
                               its recipe schema has no nutrient fields (OpenAPI 2.98.0).
```


## [2026-12-10] build | Dashboard gains an "Other nutrients" section; a CLI/HTML contradiction caught and fixed

Keven asked for the dashboard to show the new nutrient figures. Added to both the served Health
page and `dashboard.py overview`, deliberately conservative because exactly **1 of 22 meals**
carries nutrients so far:

- **No part-sums.** A day total is shown only when *every* meal of that day declares the
  nutrient; otherwise an em-dash plus the coverage ratio (`0/1`), so the page says *why* a figure
  is missing instead of leaving a gap that reads like a zero.
- **No averages or trends** — a banner states the coverage ("1 of 22 meals, on 1 of 6 logged
  days") and that these are single days.
- **The section is omitted entirely** when no meal has nutrients, rather than rendering a
  scaffold of zeroes.
- **Energy split** by Atwater factors (4/9/4), shown only where energy and all three
  macronutrients are complete, with a note that the shares need not total 100 %.

**The defect worth recording: the two views disagreed about the same number.** The HTML gated the
energy split on a day being *complete across all seven nutrients*, while the CLI gated on the
split being *computable* (energy plus the three macronutrients). Today's row has no fibre figure,
so the terminal printed "protein 24 %, fat 19 %, carbs 57 %" while the served page said there was
no split yet. Both gates were individually defensible, which is what made it invisible in review —
and two tools contradicting each other on one number is worse than either verdict alone, because
nothing on the page tells the reader which is the bug. **It was caught by looking at the rendered
page, not by the assertions**, which had only ever checked each view against itself.

Fixed by gating both on `shares` itself. Verified against live data and synthetic fixtures: the
two views now agree, the rendered percentages equal the CLI's, the contradictory "no split yet"
note is gone, a day with energy but a missing macronutrient still yields no split in *both*
views, and a fully complete day still renders.

**Second defect, in the reload path.** `vault_server.py` watched `dashboard.py` and `training.py`
but not `nutrition.py` or `yuvomi_health.py`, so a change to the adapter left the running process
serving the version it started with — the data files are re-read every request, which is exactly
what makes such a page look current while its code is stale. Both added to the watchlist. Note
that `vault_server.py` is the outer process and does not reload itself, so that fix needs a unit
restart to take effect.

Served-page verification ran against a **throwaway instance on port 8899 with a random
credential** generated for the test and deleted afterwards — the real dashboard is password
protected, that password is Keven's, and guessing or inventing one is not an option. Proven over
HTTP, not just in the renderer: the section is actually served, touching `dashboard.py` makes the
running process re-import it, and a deliberately broken renderer returns 200 from the previous
module instead of taking the page down. Three failures on the way there, each a wrong assumption
rather than a code fault: the login is HTTP Basic rather than a form POST, the credential file is
a flat record rather than a `users` map, and a stray server from an earlier aborted run still held
the port. The first aborted run also left its `auth.json` behind because the cleanup block
referenced a variable that did not exist yet — shredded, and the lesson is that a test which
writes a credential must create it *after* the point where the script can still fail.

`dashboard.py` was confirmed byte-identical to its pre-test state afterwards (the test edits it on
purpose), no stray listener remains, and the live unit on port 8789 was untouched throughout.


## [2026-12-10] build | Nutrition tables consolidated; colour coding only where a range is defensible

Keven asked to merge the Protein and "Other nutrients" tables into one overview and to
colour-code the nutrients "where it makes sense". The merge was mechanical; **which nutrients
get a range was the actual work**, because a colour reads as a verdict and a target invented to
fill a column is worse than an uncoloured number.

**Coloured, with the authority recorded in the tooling and shown in the page's legend:**
protein 1.6-2.0 g/kg/day (derived per week from bodyweight, as before), fibre >= 30 g/day (DGE
Richtwert, reaffirmed 2021), salt <= 6 g/day (DGE Orientierungswert; WHO is stricter at < 5 g,
and the German figure is used because his labels and national guidance are written against it),
saturated fat <= 10 % of energy (DGE Richtwert). All checked 2026-12-10.

**Left uncoloured on purpose**, each with its reason on hover so an uncoloured figure does not
read as an oversight:

- **Energy** - no measured requirement and no calorie goal on file, so a verdict would rest on a
  constant nobody measured. The vault already records that a large surplus is not wanted.
- **Sugar** - the stored column is TOTAL sugar while WHO's < 10 % limit is on FREE sugars (added
  sugar and juice, not the sugar in a banana, raisins or milk). This is the wrong-constant trap
  in its purest form: the arithmetic would be faithful and the verdict still wrong, and it would
  flag fruit as a problem every day he eats porridge.
- **Fat and carbohydrate** - the reference values are shares of energy, which is distribution
  guidance rather than a target, and there is no energy goal to anchor them.

**Two gates stop the colours from lying, and the second is the one worth remembering:**

1. *A part-summed day gets no verdict at all.* With no day total there is nothing to judge;
   without this gate every day the food registry does not yet cover would glow red.
2. *A minimum is never judged on today, a maximum always is.* At breakfast every daily minimum
   is unmet and saying so is noise, whereas exceeding a ceiling is already true and nothing later
   in the day undoes it. Floors and ceilings are therefore separate kinds in the model rather
   than one generic range check - a single "is it in the band" test would have marked today's
   41 g of protein as a failure at 08:00 every single morning.

Verified over ten branches on synthetic fixtures: floor pending on today vs. under on a past day,
ceiling judged on today, part-summed day yielding no verdicts, saturated fat withheld when the
day's energy is incomplete, the four no-range nutrients each having a documented reason, no
bodyweight yielding no protein verdict rather than a guessed band, and both boundary cases
(exactly 30 g fibre and exactly 6 g salt count as met, not missed). Then checked over HTTP
against a throwaway instance: the colours, the legend, the DGE citation, the free-sugar caveat
and the absence of the old duplicate section are all actually served, and today's row carries no
"under" mark.

Two layout defects were caught by **looking at the rendered page**, not by the assertions: the
coverage cells wrapped onto two lines, and spelling out "% of energy" inside a cell widened the
column enough to wrap every neighbouring figure. Both fixed; this is the second time in one day
that the screenshot found what the tests could not.

The served-page check was rebuilt after being deleted in the previous pass - it has now caught a
defect on both occasions, so it is worth keeping rather than treating as throwaway scaffolding.


## [2026-12-10] ingest | Grundumsatz measurement (KIT, 2025-08-22): a measured basal rate that does not settle the energy question

Keven supplied a PDF of an indirect-calorimetry measurement to answer the gap the nutrition
dashboard had just documented — that the energy column carried no range because nothing measured
existed. Filed as [[Grundumsatz measurement KIT 2025]]; raw at
`raw/assets/2025-08-22-kit-grundumsatz-measurement.pdf`. No PDF or OCR tooling is installed on
this machine, so it was read by rendering it in the browser and looking at the pages.

**Measured GU 1454 kcal/d against a predicted norm of 1797, i.e. −19 %.** MetaLyzer 3B-R2 via
mask, 39:58 recording, 79.0 kg / 176 cm, RQ 0.85, substrate split 172 g carbohydrate, 73 g fat,
16 g protein per day.

**The finding that matters more than the headline is the report's own quality score: 14, on a
scale it defines as 100 perfect and 40 the edge of admissible.** V̇O₂ deviation 27.7 % and V̇CO₂
28.7 % across the analysed window say the same; the page-2 trace is visibly spiky. The −19 % gap
is therefore *not* established as a feature of his metabolism — it is equally consistent with a
measurement that never settled. This is the issuer's-own-caveat rule in its sharpest form: the
number is quotable, the confidence is not, and dropping the score would have presented an
unsettled reading as a fact for every later page to reason from.

**It also does not answer the question it was sent to answer, for a structural reason.** GU is
*basal* metabolic rate; a daily requirement is GU × an activity factor, and no PAL for Keven has
been measured or agreed. At a plausible sedentary-plus-training PAL of 1.4–1.7 the requirement is
~2000–2500 kcal/d on the measured basal rate and ~2500–3050 on the predicted one. **The choice
between those two anchors is worth about 500 kcal/day**, and the quality score is precisely what
stops it being made confidently — so the dashboard's energy column stays uncoloured and its
hover reason now states this instead of "nothing measured exists".

Three reasons it does not describe him today, pulling in opposite directions so they cannot be
netted into a correction: it predates his smoking cessation (2026-11-14, and nicotine raises
resting expenditure, so the figure reads high for a non-smoker), his bodyweight has moved 79.0 →
81.7 kg (raising absolute GU), and sixteen months of elapsed time now include structured
resistance training.

Also recorded: the two KIT reports disagree on his height (176 cm here, 174 cm three weeks later
in [[Leistungsdiagnostik KIT IfSS 2025]]). Noted on the page as a transcription matter affecting
nothing the vault computes, so a later reader does not re-raise it as a finding.

Pages touched: [[Grundumsatz measurement KIT 2025]] (new), [[Fitness and health]] (the energy
bullet now cites the measurement rather than claiming none exists), `index.md`, and
`dashboard.py`'s no-range reason for energy. Open: whether to adopt a PAL and switch the column
on — put to Keven rather than decided here, because the assumption is his to make.


## [2026-12-10] decision | Re-measurement deferred to spring 2027; train first

Keven's answer to the open question from the ingest above: **no PAL, no repeat measurement yet.**
Train for a while and regain a base level of fitness first, then book the repeat for **spring
2027**.

The reasoning is sound enough to write down rather than just record: a measurement taken now would
describe a detraining baseline he is actively leaving behind, and the training itself would
supersede it within months. Deferring is not avoidance here — it is waiting for the measurement to
be worth taking.

What this closes, and must stay closed:

- **The nutrition dashboard's energy column stays uncoloured, and no activity factor is adopted.**
  This is now an *accepted* gap with a date on it, not an unfinished item. The hover reason in
  `dashboard.py` says so, so a later session does not read the blank as something to fix by
  picking a PAL.
- **Neither staleness is an open question any more.** Not in a brief, not in an evening scaffold,
  not in a lint pass, until spring 2027. Both source pages carry the decision and the date.
- [[Leistungsdiagnostik KIT IfSS 2025]] is stale for the same two reasons (smoking cessation,
  elapsed time) and its own "repeat after six to twelve smoke-free months" recommendation now has
  a date attached. **Both tests belong in one visit** — the lactate thresholds keep driving the
  cardio prescription as an explicit floor until then.
- When the repeat happens: ask for the **steady-state quality score**, not only the kcal figure,
  and insist on the same protocol (MetaLyzer, mask, fasted, morning). Without the score the new
  number is as unfalsifiable as the old one.

Pages touched: [[Grundumsatz measurement KIT 2025]] (new status section),
[[Leistungsdiagnostik KIT IfSS 2025]] (the dangling repeat recommendation now resolved to a
date), `dashboard.py`'s energy hover text. Nothing was written to Yuvomi: he said he will plan
the appointment himself, and a write needs an actual request.


## [2026-12-10] decision | A PAL band assembled for comparison — stated as a construction, not a calculation

Keven: *"Lass uns fuers erste den PAL berechnen damit wir wenigstens etwas zum Vergleichen
haben."* Done, with one correction built into the answer: **PAL cannot be calculated.** It is
defined as total expenditure ÷ basal rate, and the total is exactly the unknown. The band below
is *assembled* from DGE reference categories, which makes it an estimate with assumptions, and
saying so is the difference between a usable reference and a fabricated target.

**PAL 1.58–1.73**, from a base of 1.45–1.60 plus a training increment of 0.13:

- **The base straddles two DGE bands on purpose.** He works **fully remote, five days a week,
  with no commute** — the most sedentary reading of a desk job, at the floor of DGE's 1.4–1.5.
  But the journal records **2–3 dog walks a day**, which is real daily movement and argues up
  into 1.6–1.7. Picking either band would have thrown away half the evidence.
- **The sport increment is 0.13, not the DGE's 0.3.** That 0.3 is for 30–60 min of exercise
  **4–5×/week**; the live log shows **2 sessions/week** (1 strength, 1 cardio) against targets of
  3 and 2. Judging the increment off the *plan* rather than the *log* would have inflated the
  whole band — the figure has to come from what he actually did. Pro-rating a categorical
  increment is itself an assumption, recorded as such, and it rises on its own as adherence does.
- **Both basal anchors are carried**, so the result is **2297–3109 kcal/d**: 2297–2515 on the
  measured GU, 2839–3109 on the predicted norm.

**811 kcal wide, and that width is the finding.** A band that cannot separate a surplus from a
deficit cannot be a calorie target, so the dashboard shows it as a labelled estimate below the
table and the energy column **stays uncoloured** — consistent with the rule set this morning that
a colour is a verdict. Useful as a sanity check on a logged day; useless as a goal.

**The empirical route will beat it and needs no new data source:** intake at stable bodyweight
*is* the expenditure. Once logged energy covers whole days and the weight trend is long enough to
read, energy balance measures the requirement directly — no activity factor, no basal anchor, no
DGE category. That makes consistent logging worth more than any refinement of these figures, and
it is the reason not to invest further in the PAL construction.

Stored as `ENERGY_REFERENCE` in `dashboard.py`, flagged `measured: False` with its assumptions
and sources, rendered identically in the CLI and the served page.

**One near-miss worth recording.** The first version hardcoded the band into the energy column's
hover text ("2300–3115") while the renderer computed 2297–3109 from the constant — the identical
drift-by-duplication bug that produced the CLI/HTML contradiction earlier today, caught this time
by a test that greps the source for kcal literals that could diverge from the computed band. The
prose now names no figures at all. A second finding from the same check was **my own test being
wrong, not the code**: its first regex flagged every year (2026, 2025) as a stray kcal literal.
Fixed the check rather than reporting a defect.

Pages touched: [[Grundumsatz measurement KIT 2025]] (new PAL section), [[Fitness and health]],
`dashboard.py`. Verified over six assertions: arithmetic against the constant, the measured flag,
CLI and HTML quoting the same six figures, no drift-prone literals, the estimate labelled
everywhere it appears with all three assumptions rendered, and the energy column still returning
no verdict.


## [2026-12-10] decision | Wearable data capture researched and parked as a future option

Keven: *"Notiere das als ein Projekt fuer die Zukunft, ich werde jetzt keine neue Uhr und keinen
Gurt kaufen, aber in der Zukunft ist das eine Option."* Filed as
[[Local wearable data capture]].

**The question arrived as "would heart rate help us?" and the useful answer inverted it.** For the
energy question — the one it was asked in service of — **no**: wrist energy expenditure is
unusable, with validation across 29 brands putting the error above 30 % for all of them. The
decisive point is not the width but the **authority**: the vault already carries an 811 kcal band
that openly shows its assumptions, and a device figure of similar width rendered like a
measurement would be strictly worse. What the device *would* fix is the **assumed PAL base**, via
measured steps — and separately it would supply a **resting-heart-rate trend**, which is the
cheapest objective evidence that training is working before the spring 2027 repeat measurement.
That is a better answer to his underlying question than the metric he asked about.

**The hardware decided itself, and the right move was to say so rather than engineer around it.**
He owns a Pixel Watch and wants the data out of Google's cloud. That path is closed by
construction: the watch syncs only through the companion app, which needs network access, and
Gadgetbridge does not support Wear OS health data — its own maintainers recommend Garmin for local
ownership. The Health Connect route would have delivered *a second local copy*, not *instead of the
cloud*, and was doubly dead on a /e/OS Fairphone with no Play Services. **His "that complicates
things" was wrong in a useful direction**: the de-googled phone did not complicate the problem, it
eliminated the branch that could not satisfy his own constraint.

**His own log picked the model, against the price ladder.** His cardio is treadmill work
([[Training plan]]: LT1 6.3 km/h, LT2 8.0 km/h, both indoor), so GPS quality — the feature the
entire Garmin price ladder is built on — buys nothing, which is what justifies the cheapest
supported model (Forerunner 165, 159 €) over the mid tier (Forerunner 255, 245–287 €). And since
his cardio is **prescribed by heart rate**, the 26,99 € chest strap fixes the measurement the
prescription consumes, which beats any tier upgrade. Reading the log before specifying the device
is what produced both calls.

**Written so it survives: the selection criteria are separated from the picks.** Prices and models
turn over within months while the criteria (local extraction without an account, the specific
metric in the client's matrix, the eliminated feature, fix accuracy before buying a tier) stay
valid — so a later session re-derives the pick instead of inheriting a stale recommendation. Three
risks are named rather than hedged, the unverified pairing question foremost.

Also recorded: the vendor landscape moved under this question — the **Fitbit Web API shut down
2026-11-02**, Google Fit's REST API is ending, and the successor Google Health API gates health
scopes behind review with a **personal-use exemption** for single-user clients. Irrelevant once
the cloud is the objection, but worth having written down before the next such question.

**Sleep has no home yet, and that is left open rather than solved.** [[Yuvomi]]'s health module has
no sleep endpoint, so sleep would need a new vault series — a protected schema write with its own
approval — and the page asks the prior question instead: what decision would actually rest on
sleep data? Nothing does today.

Pages touched: [[Local wearable data capture]] (new), [[index]], [[Fitness and health]].

## [2026-12-10] journal | Dog walk, and tonight's event confirmed

Day file for 2026-12-10 created with his entry: weigh-in at 82 kg, the porridge breakfast, a dog
walk 08:35–09:10, and the **Retro Games e.V. event tonight confirmed** — the one item carried over
unresolved from 2026-12-09's *Still open*. [[Yuvomi]] already held the appointment; what was open
was only whether it would go ahead, so his check closes it and the time and place stay in Yuvomi.

**The walk is journalled but deliberately not logged as cardio.** The cardio series is one row per
segment with a prescribed heart-rate zone, and daily dog walks are the routine movement the
activity-factor base is *assembled from* — logging them as sessions would double-count them in the
PAL construction and dilute the adherence figure against a 3/week target. No Yuvomi task matched
either report, so nothing was ticked.


## [2026-12-10] schema | Activity durations tracked, with a name registry because titles are not keys

Keven asked whether reported activity durations could be tracked and then used when planning his
day. Built: `data/chores/durations.csv`, `data/chores/activities.json`, and
`/workspace/tools/chores.py` as their sole writer. Page: [[Activity duration tracking]].

**Checked [[Yuvomi]] first, and it cannot hold this.** `TaskCreateInput` (OpenAPI 2.98.0) has no
duration field, and `GET /tasks/completions` records who and when but not how long. The API's
three minute-fields all belong elsewhere: `minutes_worked` is the **paid** housekeeper with an
hourly rate — logging his own chores there would corrupt billing data — `duration_min` is the
cardio series, `goal_minutes` is fasting. So this is the sanctioned case for a vault series, and
the schema entry says *why* rather than just *what*, so a later session does not "tidy" it into
Yuvomi.

**The design was decided by his own board, not by preference.** Reading the live task list turned
up three things at once: `Spülmaschine aus- und einräumen` (13) and `Geschirrspülmaschine Ein und
Ausräumen` (33) are **one job under two titles**; `Küche aufräumen` (14/28/37) and `Küche putzen`
(29) are **two jobs whose titles differ by one word**; `Hundedecken auf der Couch frisch machen`
(17) and `Hunde Decken Waschen` (32) are probably one job but unconfirmed. A title-keyed series
would therefore have **split one activity and merged two others in the same dataset**. Hence
canonical names plus umlaut-folded aliases — the `foods.json` pattern. The unconfirmed pair is
recorded as an open question instead of being merged on a guess.

**Three gates, each because the alternative lies.** Confidence is mandatory and ordered
`guessed < reported < clocked`, with `clocked` *refused* unless start and end times are actually
on the row — a recalled figure cannot be laundered into a measurement. **No typical figure under
three observations**: a mean of one has no spread and still renders like an answer, so the tool
prints "1 observation (35 min) — too few" and says how many more it needs. And the band is the
answer, never the midpoint: a plan sums lows and highs separately, and flags any activity whose
spread exceeds 2.5x as scope-dominated.

**`chores.py board` is the payoff and it is deliberately honest about its gaps.** It prices
today's open tasks through the registry and **separates priced from unpriced**, stating that the
true total is higher by an unknown amount — a partial sum presented as a total would be worse than
no estimate at all. First live run: 10 open items, 4 decodable but unpriced, 6 unmapped. Most of
the 6 are **one-off errands** (a Bauhaus enquiry, reporting the broken heating, mounting a kitchen
panel), which belong *outside* the registry: a registry of things that happen once predicts
nothing.

First row: **Dog walk, 2026-12-10, 08:35-09:10, 35 min, clocked** — his own report, and the tool
correctly refused to turn it into a planning figure.

**The doubt is written on the page rather than discovered later:** the spread may prove too wide to
plan against, exactly as this morning's 811 kcal energy band is too wide to be a target. The
difference is that collecting these costs nothing, so two or three weeks settles it empirically.

Verified with 25 assertions against a throwaway vault, since deleted: alias resolution in both
spellings, the two kitchen jobs staying separate, the observation floor suppressing then enabling
a band, `clocked` refused without times, `--start/--end` plus `--minutes` refused as
contradictory, an unregistered name refused *with* a near-match suggestion, a walk across midnight
yielding 20 min rather than a negative, the duplicate guard and its `--allow-duplicate` override,
`amend` recomputing minutes and lifting confidence, an ambiguous `amend` refusing rather than
guessing, a 13-hour chore refused as a typo, and every stored value round-tripping.

Schema: `AGENTS.md` directory map gained both files with their columns, and `chores.py` was added
to the list of sanctioned writers. Keven approved the protected write.


## [2026-12-10] decision | Both registry open questions answered; the blanket jobs are split

Keven: *"'Hundedecken Waschen' ist nicht der selbe Job wie 'Hundedecken frisch machen'. 'Wäsche
waschen': Nur die Handarbeitszeit."* Both open questions on
[[Activity duration tracking]] closed within an hour of the series being built.

- **`Dog blankets` became `Dog blankets: freshen on the couch` and `Dog blankets: wash`**, each
  with its own aliases. Verified by resolving both Yuvomi titles through the registry and
  asserting they return *different* canonical names, and that the retired merged alias
  `dog blankets` is now refused rather than silently resolving to one of them — a stale alias
  would re-merge the series invisibly. `board` now prices them separately.
- **`Laundry: wash` is hands-on time only, confirmed** — the machine's running time does not
  occupy him. The note now records it as confirmed rather than assumed.

**The design choice paid for itself immediately.** The suspicion that the two blanket jobs were
one was recorded as an open question instead of being acted on, so the correction cost one edit.
Had the aliases been merged on the guess, the two jobs' observations would have been pooled into a
single series with no way to separate them afterwards — the spread would have looked like scope
variance in one activity rather than two distinct activities, and nothing in the data would have
revealed the error. This is the general case for *asking* about an ambiguous key rather than
picking the likelier reading.

Also recorded in `references/tracked-data-and-dashboards.md` (skill), so the next series keyed on
free-text titles starts from the collision check rather than discovering it.


## [2026-12-10] decision | Pot yield confirmed: two protein rows lifted to estimated, grams unchanged

Keven, after eating two more portions of the 2026-12-08 one-pot noodles: *"Es kommt ziemlich genau
auf 8 Portionen raus."* Both affected rows amended `guessed` -> `estimated`; **22 g stands on
each.**

**Why this counts as evidence and the earlier "bestimmt 8" did not.** The original figure rested
on a yield he estimated *before* the pot was eaten, and that denominator scales the entire row —
at 6 or 10 portions it would read 30 g or 18 g. With four portions now out, the remaining food
*measures* the yield, so the division is observed rather than assumed. Same number, different
standing.

**The grams not moving is the finding.** The 2026-12-08 row was written to name its weak component
rather than to look precise ("weigh or count the portions next time and this becomes estimated
again"), and that is what made one answer enough to settle it. Had the row simply carried a
plausible 22 g with no stated denominator problem, nothing would have prompted the question and
the confidence would have been wrong in both directions — overstated then, unimprovable now. This
is the clearest instance so far of the rule paying out: **record the assumption, not just the
number.**

Still **not `tracked`**: the ingredient figures are pack declarations and reference tables (Mie
10.6-12 g/100 g dry across three brands, midpoint used; fried tofu ~16 g/100 g; vegetables
~1.5 g/100 g), and the portions were counted rather than weighed. Both rows read 20-25 g.

Knock-on worth stating: **2026-12-08's whole-day confidence rises with it**, since an aggregate
takes its weakest row and that lunch was the only `guessed` entry on the day. The day now reads 84
g `estimated` rather than `guessed`.

The recipe's own serving count stayed unused throughout, and the confirmation vindicates that:
Yuvomi recipe 1 and zuckerjagdwurst.com both say **4 servings**, the pan produced **8**, exactly
the doubling predicted from substituting 400 g of dried Mie for pre-cooked udon. An ingredient
substitution invalidates the serving count while leaving the ingredient list intact.

Pages touched: `journal/2026-12-08.md` (dated `Resolved:` block under the existing account, which
was left in place), `journal/2026-12-10.md`.


## [2026-12-10] journal | Day written up; three recap prompts closed

His answers to tonight's scaffold, all three ticked in the same commit as the entry.

**Retro Games e.V. kept, the IONOS meeting deliberately not.** *"Ich mag das Retro Games sehr,
leider war das IONOS Treffen dort heute sehr distanziert und abgekuehlt."* The sentence contains
two different kinds of fact and they go to different places. The **club** is a durable interest
and was added to the hobby list on [[About Keven]], refining the bare "Gaming" line rather than
sitting beside it as a second bullet. The **meeting** is current-role detail, which his explicit
2026-12-06 decision keeps out of [[Work]] — he leaves in January 2027 and does not want the vault
filled with what he will not need in four weeks. It stays in his day entry, because a journal
records what happened while a `Work` page documents the job; those are not the same write. Open
question added: member or visitor, which decides whether the club earns its own page.

**The two landlord reports did not happen and were NOT re-dated.** Both Yuvomi tasks lapse
tonight. Moving a due date is a write that needs his word, and a task silently pushed forward
every evening it is missed stops binding at all — so they were named in the chat reply, where
overdue records belong, and left alone in the system of record.

**Training: Friday and Sunday, which the plan actually permits.** W50 holds 1 of 3 strength
sessions (Mon 2026-12-07, workout B), so Fri 11 + Sun 13 closes the week with Saturday between
them, satisfying `min_rest_days_between: 1`. Tomorrow is **workout A**, Sunday B. Checked rather
than assumed: **the easy cardio is also still owed** — the plan asks two cardio sessions a week
and W50's only one was the 2026-12-07 treadmill run at **HR 162**, 33 beats above the 129 bpm
ceiling, so it was the hard session again, not the easy one. Reading the adherence line alone
would have missed that.

Pages touched: `journal/2026-12-10.md` (his entry, three prompts ticked, assistant notes),
[[About Keven]] (hobby list + open question).

## [2026-12-11] ingest | Home lab repository refreshed: 0bf34f4 -> 7464bed
Pulled `/workspace/homelab` on request (`git pull --ff-only`, fast-forward, read-only clone
unchanged in that respect). Two new commits, both deployed already, neither previously mentioned:

- `8c83175` (#3) **Chore/bump images.** Every image pinned exactly; four tags floated until now.
  Traefik v3.7 -> v3.8.2 on both nodes (closes the repo's own `TODO (M4)`), prowlarr 2.7 -> 3.1 and
  radarr 6.4 -> 7.0 (majors, .NET 10), LSIO rebuilds for sonarr/bazarr/sabnzbd/jellyfin,
  seerr `latest` -> v3.5.2, autopulse `latest` -> v2.1.0, postgres 18-alpine -> 18.7-alpine,
  Immich v3.4.0 -> v3.4.2, Yuvomi 2.98.0 -> 2.99.0, Deck Lotus to the 2026-12-10 digest
  (migrations 027-040).
- `7464bed` (#4) **The lab runs its own ntfy** at `ntfy.iwansky.dev` (v2.38.4, digest-pinned), a
  service of the orga stack. Every repo-owned alert (media backup, NAS share check, orga backup,
  Proxmox vzdump) moves off a secret `ntfy.sh` topic URL onto `lab-alerts`. Access is `deny-all`
  plus `everyone:lab-*:wo`, so senders need no credential and only the operator's account reads;
  the server's state is declared from `.env` on every start and is in no backup.

**Verified live rather than assumed:** `https://ntfy.iwansky.dev/v1/health` returns
`{"healthy":true,"role":"active"}`, the name resolves to `fd9c:bcf1:429a::17` (the orga VM's ULA),
and Yuvomi's own `openapi.json` reports `2.99.0`. So both commits are deployed, not just merged.

**Secret scan at `7464bed`: clean, tree and full history.** The keyword hits in the diff are
variable names, `no_log` prompts, `.env.example` keys and prose; nothing credential-shaped has ever
been added on any branch.

What the refresh actually changed in the vault, beyond version numbers:

- **A recorded finding closed.** [[Home lab open questions]] 10 (`seerr:latest`,
  `autopulse:latest`) is resolved by #3. Marked closed on that page and on [[Media VM]] rather than
  deleted, so the arc stays readable.
- **A vault claim bounded.** [[Home lab]] said adding a service is "one registry line plus a dns
  deploy". `ntfy: orga` exercised that a third time and also needed `/etc/hosts` pins on pve, media
  and orga, because an alert path must not depend on the dns VM. The claim is exact as stated and
  no wider: one line buys a name, not reachability under every failure mode.
- **Three new risks** (20-22): the alert path now depends on the orga node (documented in the repo,
  so accepted rather than a discovery); alert delivery is unverified end to end because a
  write-only topic accepts a post whether or not a phone is subscribed; and anyone on the LAN or
  NetBird can forge an alert, which is the deliberate price of credential-free senders.
- **Deployment recorded separately from adoption.** The server is healthy; whether the Android app
  is subscribed to `lab-alerts` is unknown and is now a question for Keven.
- **It changes an answer about this agent.** The lab now has a push server that the [[Hermes VM]]
  can reach, and whose ACL would let it publish without a token - the first push channel the agent
  could technically use. **Not tested**: a post to a subscribed topic would buzz his phone
  unannounced, so the page records a reading of the configuration, not a verified capability.

Pages touched: [[ntfy]] (new), [[Home lab repository]] (new SHA, counts, changes-since table,
secret-scan note), [[Home lab]] (registry map, alert section, bounded claim), [[Media VM]]
(image table, monitoring path, finding closed), [[Yuvomi]] (2.99.0, concrete notification target),
[[Home lab decisions]] (two new decisions), [[Home lab open questions]] (findings 10, 20-22,
questions), [[Hermes VM]] (push channel), `index.md`.

## [2026-12-11] query | ntfy alert chain confirmed working by Keven
He reported that he had already tested the [[ntfy]] alerting and it works; asked which of two
possible tests he meant, he confirmed: the **alert chain to the phone** — the app is subscribed to
`lab-alerts`, and the README test (`systemctl start orga-backup-alert.service`) arrived.

This closes [[Home lab open questions]] 21, raised only hours earlier in the same day's repo
refresh. First-hand report, and it settles exactly the half that cannot be checked from this VM: a
write-only topic accepts a post whether or not anyone is listening, so no amount of probing from
here could have distinguished a working subscription from none.

**Deliberately recorded narrower than "it works".** The test exercised the sender that runs on the
orga node itself. The [[Media VM]]'s two senders reach ntfy across the network via the
`/etc/hosts` pin, and pve's is a base64-templated webhook — different mechanisms. So the topic, the
account and the phone are proven for all senders; each sender's own path is proven only for orga.
Left as a minor follow-up rather than a finding.

**What this does NOT change:** Hermes still has no push channel. The agent publishing to a `lab-*`
topic remains untested and unconfigured — his test was of the lab's own alert units, not of
anything this agent sends. The receiving half is now known to work, which is worth having, but the
standing rule stands: never promise him a notification.

Pages touched: [[ntfy]] (fragility 3 and its open question), [[Home lab open questions]]
(finding 21 closed, question answered), [[Hermes VM]] (push-channel caveats narrowed), `index.md`.

## [2026-12-11] ingest | Per-app ntfy notifications configured; two new findings
Keven reported that he has set up the remaining senders against the lab's [[ntfy]], one day after
the server went up: Sonarr/Radarr/Prowlarr via *Settings -> Connect*, Bazarr via Apprise
(`ntfys://`), Seerr, Jellyfin via the Webhook plugin -> `lab-media`; [[Yuvomi]] via a notification
channel at `http://ntfy:8080` -> `lab-family`. Closes the open question raised the same morning.

**Closed his own open item on Seerr.** He noted he was unsure whether his version has an ntfy
agent. It does: upstream PR #1599 added a native one (merged 2025-05, released), so the pinned
v3.5.2 offers *Settings -> Notifications -> ntfy.sh* with server, topic, tags and priority. No
webhook workaround needed.

Two findings came out of checking what a rebuild does to this, which is the part nobody would
check later:

- **Finding 23 (new): the Jellyfin Webhook plugin's config is in no backup.** Not a guess - his own
  `backup.sh` states it as verified: *"Jellyfin's own backup does NOT include plugin data (verified:
  0 plugin files in the archive, no plugin toggle in its manifest)"*, and the script compensates for
  exactly ONE plugin by name (`Jellyfin.Plugin.JellyfinEnhanced.xml`). So a media rebuild returns
  with Jellyfin notifications silently absent, the failed-sign-in alert included. Suggested fix is
  one line of scope: back up the whole `plugins/configurations` directory. The plugin's exact
  filename is INFERRED from standard Jellyfin layout, not read off the node; the backup exclusion is
  the verified half, and it is the half that matters.
- **Finding 24 (new): every per-app notification is unmanaged state with no test.** These live in
  each app's own UI, so no playbook creates them and no scenario covers them - same category as the
  [[NetBird VM]] dashboard. Filed with a per-sender survival table on the [[ntfy]] page: the *arr
  apps' and Bazarr's settings ride in the databases that need a HAND restore, Seerr's are in the
  `settings.json` that `backup.sh` copies, Yuvomi's are in its SQLCipher dump, Jellyfin's are
  nowhere.
- **Existing finding 3 widened** rather than duplicated: a media rebuild that skips the manual *arr
  restore now also loses the health-issue notifications, so the thing that would report a problem
  is itself missing.

Also recorded: keeping `lab-alerts` separate from `lab-media` is what makes the scheme work (a
quiet channel is informative, a merged one is not), and `lab-media` only stays useful if Grab and
Import stay off - those fire per episode while Health Issue fires twice a month.

**Noted as unverifiable rather than assumed.** `everyone:lab-*:wo` is write-only: this agent can
publish but cannot read a topic, only his account can. So all of the above rests on his report and
no probe from this VM can confirm it - stated on the page instead of being quietly treated as
checked.

**A standing fact changed, and memory was corrected.** Reminders now reach him from Yuvomi, the
system that owns tasks and appointments - so reminding him is explicitly NOT this agent's job, or
one reminder arrives twice from two sources. The remainder worth a Hermes topic is narrow: failure
states only this VM knows about (a cron job that errored, a broken vault push), never briefs or
logged numbers. Memory's "Yuvomi could push but zero channels configured" was stale and is fixed;
"Hermes has no push channel" stands.

Pages touched: [[ntfy]] (topics table, chatter tuning, where-the-config-lives + survival table,
unverifiability section, open questions), [[Home lab open questions]] (findings 23-24, finding 3
widened, question closed), [[Media VM]] (app notifications), [[Yuvomi]] (channel in use),
[[Hermes VM]] (reminders are Yuvomi's job; what a Hermes topic should carry).

## [2026-12-11] journal | Holy Energy period, KoRo bar - and the collagen finding generalised
Two logs he reported at 14:30: 600 ml Holy Energy over 08:00-14:30 (hydration CSV, guessed - a
round recalled total; it is a PERIOD row so the day's spread is modelled, not stamped at the
reporting hour), and one KoRo protein bar (Yuvomi, snack, 18 g, tracked).

**The bar is NOT VEGETARIAN, and that is the second one in five days.** He named the flavour as
Salted Caramel when asked, which mattered: KoRo's range splits by LINE, so the flavour alone could
not settle it. The **Crispy Protein Bar Salted Caramel Style** (PBAR_002, EAN 4255582819953) lists
`Kollagenhydrolysat` in its ingredients and carries "Enthaelt Kollagenhydrolysat" as a product
bullet - read off the live product page today, since no extract backend is configured and the
spec PDF could not be parsed (no pdftotext or python pdf lib on this host).

**Generalised from one product to a rule, which is the part worth keeping.** The 2026-12-07 finding
read as "this flavour has collagen". Checking KoRo's own spec sheets across the range shows it is
the line: Crispy (all five flavours checked) and Deluxe both contain it, while the Deluxe Vegan and
the Veganer/Bio bars do not. Shorthand now on [[Fitness and health]]: **at KoRo only the explicitly
vegan or Bio bars are vegetarian**, and the cost of switching is small - the vegan line is
21-25 g/100 g against Crispy's 30-32, about 4-6 g per bar.

**A secondary source was wrong and the primary one caught it.** A comparison round-up (checked
2026-11-24) stated KoRo's Crispy line is "kollagenfrei" per the category description. Two product
pages disprove it. Recorded as a reading pitfall: an aggregator's vegan column is not evidence.

Precision kept straight on both the page and the registry entry: VERIFIED is that this product
contains the ingredient (its own page). INFERRED is the footnote's wording - the "³nicht
vegetarisch" text is not rendered on this page and is taken from KoRo's sheets for PROTEIN_061/062/
063 plus the REWE listing for Chocolate Caramel Style.

Registry: added `koro crispy protein bar salted caramel` to `data/nutrition/foods.json`
(370 kcal, 30 g protein, 16 g fat, 34 g carbs of which 28 g polyols, 7 g fibre, 1.19 g salt per
100 g; `vegetarian: false`), so the next such row is one lookup and carries the flag. Read back
through `nutrition.py foods` before logging. The polyols need no energy correction - EU labelling
counts them as carbohydrate and the declared kcal already prices them lower.

Day so far: 29 g protein across 2 occasions against a 132-164 g band, 850 ml fluid against
2000-2500 ml. Both still open.

Pages touched: `data/nutrition/foods.json` (new entry), [[Fitness and health]] (collagen section
generalised to a line table, aggregator pitfall, amino-acid note updated). No journal day file
written - he reported measurements, not a day.

## [2026-12-11] decision | Cable Pushdown: V-bar -> rope, permanently
Keven switched the triceps pushdown attachment mid-session. Reason is availability, not
preference: the gym holds exactly one V-bar and many ropes, so the V-bar is the attachment most
likely to be occupied when he arrives. A handle he can only sometimes get is a worse standard than
a slightly different handle he can always get, because an ad-hoc substitution every second session
forks the series with nothing on the row to say which handle was used.

Consequence recorded rather than discovered: rows up to 2026-12-05 are V-bar, rows from 2026-12-11
are rope, and the two are not directly comparable. The rope removes the rigid support and lets the
hands separate at lockout, so the same 18.75 kg gave 12 reps on the V-bar and 10 then 7 on the
rope. The drop is the handle, not a regression.

Pages touched: [[Training plan]] (registry row, new dated section under the measurement
conventions), `data/training/plan.json` (`equipment.settings`), and the 2026-12-11 row notes in
`data/training/sessions.csv`.

## [2026-12-11] decision | Two progression bugs found mid-session: RPE cut and stale increments
Logging workout A exposed a disagreement between the plan and the tool that computes from it.
Both were fixed and both are recorded on [[Training plan]].

1. `dashboard.py prescribe()` tested `max(rpe) <= 8.0` for "effort low enough to add load", while
   the page and `plan.json` put the cut at RPE 9 ("<=2 RIR"; 8.5 is 1.5 RIR). The gap caught
   exactly the half-steps a verbal "1-2 reps left" gets logged as. Found on Seated Row
   40x10/10/10 @8.5: the tool said repeat, the rule said add load. Now `< 9.0`. No wrong load was
   ever lifted - the defect was in recommendations, which were one session too conservative.

2. `plan.json`'s `increment_kg` still carried the bare pin steps (7.0 chest press and seated row,
   10.0 leg press and calf raise) from 2026-12-05, although the SAME DAY's reasoning established
   that the 2x2.5 kg add-ons make 2.5 kg available on those machines and the page says to use them
   rather than jump a pin step. Every load the dashboard proposed for those four slots was a whole
   pin step: 47 kg off a 40 kg seated row, +17.5 %. Now 2.5 upper body, 5.0 lower body.

The second is the more general lesson, and it is why both were worth a log entry: a reasoned
correction written only in prose leaves the machine-readable mirror computing from the superseded
figure, and the tool's output looks authoritative either way. The page already said "keep the two
in sync"; this records what the drift cost.

Also: the registry table named the squat machine "Seated Leg Press (Hammer Strength)" while the
series is logged as "Leg Press (Hammer Strength)". Unified to the logged name, since wikilink-style
near-duplicates in an exercise name fork the history.

Pages touched: [[Training plan]] (progression section, increment section, registry row),
`data/training/plan.json`, `/workspace/tools/dashboard.py`.

## [2026-12-11] decision | A's core slot filled: Captain's Chair Leg Raise
The plan's last unassigned slot closed. Keven asked for alternatives to the cable crunch, chose a
hanging leg raise, then sent a photo of the station he was at - a captain's chair (forearm pads,
back pad, footplates), not a free hang. Corrected before anything was logged.

The reusable lesson is the correction, not the choice: an exercise agreed in words is not the
exercise until the equipment is seen. Hanging and captain's chair are used interchangeably in
conversation but are different exercises, and one name over both would fork the series exactly as
two machines would.

It also retires the argument that selected it. The hanging variant was picked because ~4 years of
bouldering mean grip and hang time are not his limiter - the usual reason the movement fails for
beginners. On a captain's chair the forearms rest on pads, so that advantage is simply unused. A
later session should not cite the bouldering reasoning for this slot.

Logged as bodyweight (BWxreps, load 0): e1RM and PR calls are meaningless, the rep count is the
whole signal. Progression is reps to 15, then a dumbbell between the feet. Form cue recorded
because it decides what the exercise trains: the pelvis must curl off the back pad at the top -
a supported back makes hip-flexor-only reps easy, which would leave the anti-extension slot
nominally filled and functionally empty.

Pages touched: [[Training plan]] (core section rewritten, registry row), `data/training/plan.json`.

## [2026-12-11] journal | First captain's chair sets, and two follow-up fixes
Logged BWx15/12/8, knee-raise variant. The drop-off is the finding: 15 to 8 reps across three
sets, -47 %, on a slot with no load to lower. On a loaded lift that pattern means the load is too
heavy; here it can only mean the pattern is untrained, so the next sessions progress by holding
the reps UP across all three sets rather than by changing anything.

Two fixes followed from the first bodyweight row the vault has ever held:

1. `dashboard.py prescribe()` rendered it as "0 kg, aim for 15 reps" - a load of zero reads as a
   load rather than as its absence. Now "bodyweight". Same class as the metres (suitcase carry)
   and seconds (plank) exceptions: when a series carries something other than kilograms, the
   output has to say so.
2. The progression note said "reps, then a dumbbell between the feet", which skips a step for the
   bent-knee variant he actually performed. The ladder is now explicit: 15 reps on all three sets
   bent-knee, then straight legs (expect ~8-10), then 15 again, and only then external load.
   Loading a bent-knee raise would buy less than straightening the legs, for free.

Pages touched: [[Training plan]], `data/training/plan.json`, `/workspace/tools/dashboard.py`,
`data/training/sessions.csv`.

## [2026-12-11] decision | Dashboard charts, and why most of them refuse to draw
Keven asked for series that change over time to be visualised "at least where it makes sense".
The qualifier turned out to be the whole job: on the day it was built, two of the four charts
correctly declined.

Implemented as inline SVG in a new `tools/charts.py`. He explicitly allowed JavaScript; none was
needed, and avoiding it keeps the standalone HTML file's self-contained guarantee intact while
the file, the served page and a PDF export render identically.

The gate: 5 observations spanning 6 days before a trend may be drawn, and a stated reason
printed instead when the series is shorter - an absent chart is otherwise indistinguishable from
a broken one. Drawn: bodyweight (7 daily readings, weekly average overlaid) and protein per day
(7 days against the derived band). Refused: estimated 1RM (best lift has 2 sessions) and mean
cardio HR (2 sessions). This is the same rule [[Training plan]] already states in words - no
progress claim is meaningful in the first 3-4 weeks, because adaptation and improving effort
calibration look identical in the data.

Four `data/` rules had to be carried into the rendering, because a chart can launder away the
caveats the columns exist to preserve: confidence is drawn as fill (hatched = guessed) so a soft
row looks soft; today's partial day is an open dashed bar, not a short solid one; the protein
band is per-day and recomputed, showing a gap where a week has no bodyweight rather than
carrying one forward; and e1RM is omitted above 12 reps and for lifts whose reps column holds
metres (NO_E1RM).

Two defects found and fixed while building: the target band was drawn centre-to-centre and so
stopped half a bar short at each end, reading as though the target did not apply on the first
and last day; and `vault_server._scan()` had to gain `charts.py`, or the running service would
have kept serving the previous renderer while the page still looked current.

Side finding, not acted on: the bodyweight chart makes 2026-12-11's 84.4 kg visible as an
outlier against a series whose day-to-day spread is 0.3-0.7 kg (previous day 82.0). The row
stands as measured and he was asked to confirm it; nothing was altered.

Pages touched: [[Training plan]] (Dashboard section). Code: `tools/charts.py` (new),
`tools/dashboard.py`, `tools/vault_server.py`.

## [2026-12-11] journal | W50 cardio closed 2 of 2; the first genuinely easy session
25 min treadmill after Workout A, five 5-min segments, 5.5 -> 6.5 km/h, HR 110/110/115/118/120,
duration-weighted mean 115. Every segment under the 129 bpm ceiling.

Two findings, both recorded on [[Training plan]]:

The prescription-by-heart-rate change has now paid off. On 2026-12-05 an intended easy session
ran at HR 165 - his measured threshold - because it was prescribed by feel. This one sat ten
beats under the ceiling throughout.

More interesting: he raised the speed through the session while the heart rate stayed in band,
and the last two segments ran at 6.5 km/h - ABOVE his measured LT1 pace of 6.3 km/h - with HR at
118-120 against an LT1 heart rate of 130. That is the first direct evidence for what the page so
far only asserted in words: the 2025-09-09 lab test predates his 2026-11-14 cessation by 14
months, so its thresholds are a floor rather than current physiology, and his easy pace today is
faster than the test says. One session is not a retest, but it points the same way.

Placement needed no caveat, which is itself the result: the rule was reworded on 2026-12-07 to
forbid a hard run BEFORE leg work rather than on the same day, and an easy run after Workout A is
squarely inside it. The earlier wording would have flagged this as a deviation.

W50: cardio 2 of 2, strength 2 of 3 with workout B planned for Sunday 13 Dec.

The cardio chart added earlier today still refuses to draw at 3 sessions (5 needed), which is the
gate working as designed rather than a gap.

Pages touched: [[Training plan]] (Cardio section).

## [2026-12-11] journal | Session length answered; Rocka product confusion resolved
Three writes off one message, plus a correction nobody asked for.

SESSION LENGTH, the open item on [[Training plan]] since 2026-12-04, now has its first usable
observation: 1 h 8 min, 14:52-16:00, workout A, lifting only. He answered the start by saying he
began the session with this chat session, and the session's first message is timestamped
14:52:04; the end is bounded by the last strength set reported at 15:59:36 and cardio announced
at 16:01:40. Logged `reported`, NOT `clocked` - message timestamps measure messages, not a
session, and the distinction is the whole value of the confidence column here.

It needed a new `Strength training` activity in `data/chores/activities.json`, category
`training` - the registry held only household and pets. Its scope_note records the rule that
matters: the LIFTING portion only, because cardio is its own Yuvomi series with its own
durations, and counting it here would double-count the same hour. `chores.py` then refused to
derive a planning figure from one observation (floor is three), which is the tool working.

ROCKA: "Rocka Nutrition NoWhey Pro / Pro Protein" in earlier shake rows was one name for two
different products. Pro Protein (faba bean + pea, 80 g protein/100 g, 24 g per 30 g scoop) and
No Whey Pro (the other performance line, 24-26 g per serving) are distinct. Both 100 % vegan and
soy/whey-free, so his dietary status is unaffected - but the per-100 g figures differ, and they
differ BY FLAVOUR too: Pro Protein Vanilla declares 406 kcal / 5.8 g fat / 7.6 g carbs / 1.9 g
fibre / 2.4 g salt against Chocolate's 404 / 6.1 / 5.9 / 2.7 / 2.5. Protein is 80 g/100 g in
both, which is exactly why a protein-only row never exposed the difference and the first
eight-column row did. Vanilla added to `data/nutrition/foods.json` from the manufacturer
declaration, checked today.

Today's shake logged `tracked` from the registry: 36 g protein, 392 kcal across all eight
columns (30 g powder in 600 ml vly Barista). Fluid logged separately at 600 ml - same event,
two measurements, the split in use since 2026-12-08.

Also amended: the training-session Holy Energy row ran 15:43-16:40, a window taken from a photo
timestamp because the session start was unknown. Now 14:52-16:40. The volume stays `guessed` -
knowing the window does not make the spread observed.

Bodyweight 84.4 kg CONFIRMED by him as what the scale showed, against a series whose day-to-day
spread is 0.3-0.7 kg. The row stands as measured and is no longer a suspected typo.

Pages touched: [[Training plan]] (session-length open item), [[Fitness and health]] (vegetarian
list, new section on the two Rocka lines), `data/chores/activities.json`,
`data/nutrition/foods.json`.

## [2026-12-11] journal | The 2026-12-08 pot closes out at exactly 8 portions
Last portion eaten and logged (11 g, estimated). The batch's denominator is now confirmed from
both ends and the question is closed.

What made it worth raising: the logged portions summed to 5 (2 on 12-08, 2 on 12-10, 1 now)
against the "ziemlich genau 8 Portionen" he read off the pot on 12-10 - and that yield is exactly
what had lifted both earlier rows from guessed to estimated. The gap had two readings with very
different consequences: either ~3 portions went unlogged, in which case 8 holds, or the pot
yielded ~5, in which case the whole-pot 88 g divides by 5 and every row from the batch was ~13 g
per day too low. Logged the new row as `guessed` and asked rather than picking one.

He answered: Fabiola Papke ate 3. So 5 + 3 = 8, the yield is corroborated by the portion count
rather than only by his estimate, and today's row was amended back up to `estimated` - the same
standing as the other two, not a downgrade.

The generalisable part, and it is the second time this batch has paid out: a portion-counted
batch is self-auditing, because the portions eaten accumulate toward a yield that was stated
once. That only works if every portion is logged AND the yield is written down as a number rather
than folded into the grams. A row that had simply carried a plausible 22 g with no stated
denominator would have made this arithmetic impossible to run.

Worth noting for future batch rows: household members eating from the same pot is now a known
source of the discrepancy, so the question to ask is "did anyone else eat from it", not "did you
mis-estimate the yield".

Pages touched: none - this is a data correction with its reasoning, and the rows carry it.

## [2026-12-12] journal | 2026-12-11 and 2026-12-12 day files created

Neither day had a file: nothing writes one unprompted since the 2026-12-08 cron retirement, and
nobody had journalled either day. Both created from scratch.

2026-12-11 holds a single recounted bullet (the paper recycling), marked `*(Recounted on
2026-12-12.)*`. 2026-12-12 holds the weigh-in, the breakfast, the finished meal planning and the
three things he named as still ahead (shopping, cooking, measuring the cellar).

**Contradiction recorded rather than resolved.** He recounted the paper recycling as "gestern"
(the 11th); Yuvomi's task 31 carries due date 2026-12-10 and completion id 24 is stamped
2026-12-10T20:25:53Z, i.e. 21:25 CET on the 10th. Filed under his date with a dated `Contested`
block on the 11th, because a completion timestamp records when the box was ticked, not when the
bin went out. One word from him moves it.

**Nothing was ticked off in Yuvomi by this agent.** He had created the missing tasks himself
(41 Essensplanung, 42 Einkaufen, 43 Kochen) and had already ticked Essensplanung. Einkaufen,
Kochen and `Keller ausmessen` (id 40) stay open on purpose: work he reported as *about to start*
is not a completion, and the board holds several open items in those categories.

**Nothing reached `data/chores/durations.csv`.** The paper recycling, the shopping and the cooking
are all registered activities, but he reported that they happened (or will), never how long they
took, and a duration row needs minutes.

**Backlog found in the completion loop:** `~/.hermes/state/yuvomi-journalled.json` recorded
completions only to id 5 (2026-12-07) while Yuvomi is at id 28, so completions 6-27 never reached
any day file. Not bulk-imported - several belong to days whose entries are already written. The
file now also records ids 24 and 28, the two this session journalled.

Pages touched: journal/2026-12-11.md (new), journal/2026-12-12.md (new).

## [2026-12-12] decision | Barebells added to the food registry; its hydration factor left open

Barebells Milkshake Vanilla added to `data/nutrition/foods.json` from the photo he sent: 58 kcal
and 7.3 g protein per 100 ml, manufacturer's table confirmed column-for-column by Open Food Facts
barcode 7340001805420 (the 330 ml bottle). Logged as a `tracked` snack, 24.1 g protein, and as a
`measured` 330 ml hydration row. Same product as the 2026-12-07 row.

**Open design question, deliberately not decided alone.** The hydration row uses the registry's
`shake` factor of **1.0**, whose own source note justifies that figure by his shakes being
PEA-PROTEIN based (vly Barista) with no plant-milk BHI available. Barebells is not that - it is
dairy (low-fat milk ~66 %, milk protein concentrate ~31 %), and the registry's `milk` entry carries
a MEASURED 1.50 from Maughan 2016. At 1.5 this row would count 495 ml instead of 330 ml.

Left at the default so the series does not fork from the identically-handled 2026-12-07 row; both
would move together if Keven decides a dairy protein drink takes the milk factor. Flagged to him
in chat. The honest framing: `shake` is currently a factor named after a *vessel* rather than a
composition, and it now holds two products whose only shared property is the word "shake".

Also logged: 600 ml Holy Energy over 10:00-17:17, a period row with BOTH ends reported by him -
the first Holy row where the start is his rather than assumed.

Pages touched: none - registry and series rows carry their own reasoning.

## [2026-12-12] journal | Dinner: 3 fajita wraps with Like Chicken, 8 new registry foods
Logged dinner **37.7 g protein / 633 kcal, `guessed`** (Yuvomi health entry; 2026-12-12 now
109 g across 3 meals, 23 g below the 132-165 g band). He ate 3 of the wraps from the Vegane
Fajitas planned as Yuvomi recipe 2 / meal 3, with two substitutions he reported: 200 g Portobello
Pilze -> a 180 g pack of LikeMeat Like Chicken, and plain tortillas -> EDEKA Herzstuecke High
Protein Wraps. That pair changes the dish nutritionally (the mushrooms carried ~3 g protein, the
Like Chicken carries 32 g), so it is registered as its own fork rather than derived in chat:
`@vegane fajitas mit like chicken` in `data/nutrition/foods.json`, counted in **filled wraps (8)**
because that is the unit he reports in, while Yuvomi counts 4 servings of 2 wraps.

Registry grew by eight foods: **EDEKA Herzstuecke High Protein Wraps** (edeka24.de own table,
310 kcal / 19 g protein per 100 g, 8 pieces per 320 g pack = 40 g and 7.6 g protein each) and
**LikeMeat Like Chicken** (likeyoulikeit.de, 104 kcal / 18 g protein), plus USDA SR Legacy
references for red bell pepper, onion, garlic, olive oil, shoyu soy sauce and lime juice, each
with its fdc id and a sugar cross-check.

Three judgements worth keeping:

- **`guessed`, and one term is why**: the filling share divides by however many wraps the batch
  actually filled. 8 assumed (pack of 8, recipe calls for 8 tortillas); 6 would make his three
  wraps 42.6 g / 720 kcal. Asked him the same evening, together with the SKU question - plain
  Like Chicken strips (18 g/100 g) assumed over the sibling **Like Chicken Filet** (14 g/100 g,
  173 kcal), which would read 35.0 g. Two 180 g packs sold under almost the same name, so the
  registry note forbids substituting one entry for the other.
- **The wraps' `vegan` field is `null`, not `true`.** Declared allergens are gluten and wheat
  only so vegetarian is certain, but emulsifier E471 may be animal- or plant-derived, EDEKA does
  not say which, and the pack carries no vegan logo. Recording the unknown as false or true would
  both be wrong.
- **Salt: 4.08 g in this meal alone** (batch share of 2 EL soy sauce at 13.7 g salt/100 g, plus
  the three wraps), after 4.40 g at breakfast - against WHO's < 5 g/day.

`Kochen` (task 43, due today) ticked in Yuvomi on his report; completion 31. Found `Keller
ausmessen` (40) already completed by him at 17:11 CET without a mention (completion 30) and
folded it into his day entry as a bullet. **There is no completion-loop state file on this
machine**, so the day file's assistant note is the only record that completions 30 and 31 have
reached the journal.

Fixed `check_patch_seams.py` in the `second-brain` skill: it applied markdown checks to any file
given to it and so reported a confident "no YAML frontmatter" against `foods.json`. A `.json`
argument is now checked for parse validity instead, other non-markdown files are skipped, and
SKILL.md says to pass the patched `data/` files too. Verified in both directions.

## [2026-12-12] journal | Dinner row lifted guessed -> estimated on his confirmation
Asked the two open terms of the dinner row the same evening and both came back confirming the
assumptions, so **confidence lifted `guessed` -> `estimated`, grams unchanged at 37.7 g**:

- **The batch filled '~8' wraps** - his own count, where the row had been resting on my forward
  inference from the pack size. This is the term that scales the entire filling share: at 6 wraps
  the row would have been 42.6 g / 720 kcal. Corroborated from two independent directions (the
  EDEKA pack holds 8 pieces; the parent recipe calls for 8 tortillas), which is why the '~' is
  good enough here.
- **The product was the plain LikeMeat Like Chicken strips**, not the Like Chicken Filet, which
  would have read 35.0 g.

It stays short of `tracked`: the vegetable gram weights and tablespoon conversions are still the
registry's assumptions rather than measurements, and reference-class components cap any row built
from this recipe at `estimated` regardless. Read it as 35-41 g. The recipe note in `foods.json`
now records the yield as CONFIRMED rather than assumed, so a later session does not re-open the
same arithmetic - the failure the 2026-12-08 Udon batch rows already cost a correction for.

## [2026-12-13] journal | Dinner of 2026-12-12 completed: the two recommended sides added
He reported the morning after that the wraps had been eaten **with the guacamole and the
lime-coriander rice, "as recommended in the recipe"**. Those were missing from the row entirely,
so the 2026-12-12 dinner went **37.7 -> 46.5 g protein and 633 -> 1188 kcal**, and the day closed
at **118 g, 14 g below the 132-164 g band** (it had read 109 g).

Registry additions, bringing the day's total to fifteen foods and three recipes: `@guacamole`
(Yuvomi recipe 4) and `@limetten koriander reis` (Yuvomi recipe 3), plus USDA SR Legacy entries
for avocado, tomato, jalapeno, fresh coriander leaves, dry basmati rice, spring onion and table
salt. Per-unit weights are USDA's own servings wherever one exists - 1 lime yields 44 g of juice,
1 TL salt 6 g, 1 EL olive oil 13.5 g, 1 medium spring onion 15 g, 1 jalapeno 14 g, 1 medium tomato
123 g, 1 EL chopped coriander 1 g - so the EL/TL conversions are sourced rather than assumed.

Three judgements:

- **The side multiplier is record-derived, not invented.** All three Yuvomi recipes count 4
  servings and were saved within six minutes of each other on 2026-12-07, which is itself evidence
  that he saved them as one meal; so a serving is 2 wraps plus a quarter of each side, and his 3
  wraps are 1.5 servings = x0.375 of all three batches. The same multiplier across the plate falls
  out of the records rather than being chosen.
- **CONFIDENCE WENT BACK DOWN estimated -> guessed, hours after being lifted.** That is not a
  reversal of the earlier judgement: the terms that were settled (the ~8 wrap yield, the Like
  Chicken SKU) are still settled, and a NEW unreported term entered with the sides - how much rice
  and guacamole he actually put on his plate. It scales 554 of the row's 1188 kcal, so half a
  proportional share reads 42 g / 911 kcal and a double share 55 g / 1742 kcal. Worth recording
  because a confidence that moves twice in one evening looks like indecision in the series
  unless the reason is written down: each flag was correct for what was known at the time.
- **Salt crossed the guideline inside a single meal: 5.26 g** against WHO's < 5 g/day, after a
  breakfast row of 4.40 g. The rice's half-teaspoon of salt (1.13 g of his share) is why
  `table salt` is in the registry at all - omitting a recipe's salt line understates exactly the
  column this household's data keeps flagging.

Open, and cheap to close: whether his share of the sides was roughly proportional, and the flesh
weight of the avocados (300 g assumed for two, USDA's own per-fruit serving would make it 402 g
and +163 kcal). Both asked.

## [2026-12-13] journal | All four open terms of the 2026-12-12 dinner closed; row now estimated
Asked the remaining questions and every one came back confirming the assumption, so the row went
**`guessed` -> `estimated` with the figures unchanged at 46.5 g protein / 1188 kcal**. The terms,
and what each would have cost if the answer had gone the other way:

- **his share of both sides was roughly proportional** (1.5 of 4 servings, matching 3 of 8 wraps),
  which validates the x0.375 multiplier that had been derived from the three recipes' matching
  4-serving counts. Half a share would have read 42 g / 911 kcal, double 55 g / 1742 kcal.
- **the avocados were normal-sized**, confirming the registry's 150 g of flesh per fruit against
  USDA's larger 201 g serving (+163 kcal).
- the **~8 wrap yield** and the **plain Like Chicken SKU**, both already settled on 2026-12-12.

**The useful lesson is an answer that looked like a correction and was not.** Asked about avocado
size he volunteered that he had made the guacamole at DOUBLE quantity - four avocados. The tempting
read is "the row is understated, double the guacamole term", and it would have been wrong: he
served himself a normal portion, so the second batch is leftovers rather than extra on the plate.
A batch multiplier and a portion multiplier are different numbers, and here the two readings were
17 % apart on energy (46.5 g / 1188 kcal versus 49.6 g / 1391 kcal). One question separated them,
and the answer left the row untouched. Rule now in the `@guacamole` registry note: a bigger batch
scales the BATCH, so ask whether it reached the plate before scaling any row.

**Leftover guacamole exists from that double batch**, and per the batch rule a later row from it
carries this row's per-portion figure (202 kcal, 3.0 g protein per 3/8 batch) rather than a second
derivation.

Nothing left open on this meal. The day's softest row is now the breakfast, still `guessed` on the
homemade hummus placeholder alone - his own recipe quantities would lift it.

## [2026-12-13] query | Is the protein requirement raised only on training days?
Answer: no, it is a daily target. Filed as
[[Protein target applies every day, not only on training days]], linked from [[index]],
[[Vegetarian nutrition for muscle gain]], [[Training plan]] and [[Fitness and health]].
Core point: Morton et al. 2018's ~1.62 g/kg plateau is a TOTAL DAILY figure by construction -
every trial in the pool measured intake averaged across training and rest days - and no RCT has
tested between-day cycling at all (the distribution literature is within-day only). Recorded a
CONTRADICTION rather than smoothing it: Phillips et al. 1997 report FSR still +34 % at 48 h,
MacDougall et al. 1995 report a return to near baseline by 36 h; left unresolved because the daily
target does not depend on the tail. Also recorded Moore et al. 2024, the one study comparing rest
against training days, which found requirements LOWER on training days (n=7 endurance runners,
IAAO - caveated, not prescriptive). CORRECTION logged on the page: an earlier answer in the
session presented the MPS time course as a settled 24-48 h and cited MacDougall for the 4 h/24 h
figures without mentioning that the same paper reports the 36 h return to baseline.
Consequence for tooling: none - nutrition.py already renders the band per day from the week's
bodyweight average and ignores training status, which is the correct behaviour. Only the hydration
target rises on a session day.

## [2026-12-13] decision | Hinge slot: cable pull-through retired, replacement still open
Keven's call mid-session ("notiere dass wir naechstes mal das Geraet wechseln"). Recorded on
[[Training plan]] (new dated section plus the Workout B table), in `data/training/plan.json`
slot B1, and as an open item. Evidence: two AMRAPs that refused to move - 12 reps at 26.25 kg
@RPE 8 on 2026-12-07, then 12 reps at 31.25 kg @RPE 8 today after a deliberate four-step jump.
+5 kg bought zero reps and no extra perceived effort, which is the ceiling the slot note
predicted when the lift was chosen: the limiter is the cable pulling him forward, not his hips.
The reported e1RM (43.8 kg, up from 36.8) therefore measures the apparatus, and carrying the
arithmetic forward would have prescribed ~37.5 kg for 5 reps - five stack steps at once.
NOT a failed progression: 8/8/12 at max RPE 8 formally satisfied double progression, and the
rows stay as logged. Rows to 2026-12-13 are a CLOSED segment of the hinge series; the
replacement starts a new baseline.
REPLACEMENT NOT CHOSEN - he said the machine changes, not which one. plan.json keeps the slot
pending with an explicit do-not-prescribe-from-these-rows note rather than a guessed exercise;
hip thrust and RDL are the candidates from the 2026-12-07 selection. Put to him for a decision.

## [2026-12-13] journal | Workout B: Pallof press takes the anti-rotation slot, two machine slots deferred
Live-logged session. Slots 3 (MTS Latzug) and 4 (standing Leg Curl) were occupied, so the three
cable-tower slots were pulled forward and those two deferred - face pull before cable curl so the
curl would not pre-fatigue it.
PALLOF PRESS now owns slot 7, replacing the Suitcase Carry that substituted for it on 2026-12-07.
Baseline 11.25 kg PER SIDE x 15, pulley at chest height, set on his decision. The ramp (6.25 x 5,
8.75 x 5, then 11.25) never found a position limit - he ran the third set to the top of the
working range instead - so the baseline rests on a HELD position rather than on one step below a
failure, and three-set capacity is still unobserved. He confirmed, asked twice, that he actively
watched the three breakdown signs and none occurred, so the rows say 'checked, none present'
rather than 'not reported'; the two are indistinguishable in data afterwards.
The carry stays a SEPARATE series: different movement (loaded carry vs anti-rotation press) and
its reps column holds metres. Recorded in plan.json so no later session merges them.
Also corrected mid-session: the Shoulder Press increment is 4 kg total (2 kg per side), not 5 kg -
he spotted 2 kg plates the 2026-12-07 inventory missed. An earlier reply this session asserted
'no 2.5 kg option, the step is 5 kg'; wrong on the plates, but the hold at 20 kg is unaffected
because it follows from reps and RPE, not from the step size. Its logged load is also confirmed as
the SUM of both sides (10 kg per side), settling an ambiguity he raised - unlike MTS Latzug and the
standing Leg Curl, which are per side.
Session results: Pull Through 8/8/12 @31.25 (slot retired, see the decision entry), Shoulder Press
6/6/5 @20 kg (RPE 9.75 on set 3, hold), Face Pull 13/15 @11.25 (RPE 6 - step to 12.5 kg next time
despite the formal condition not being met), Cable Curl 12/12 @16.25 (RPE 8 then 9, hold).

## [2026-12-13] journal | Workout B complete: all seven slots, W50 target closed
Second full B session, logged live slot by slot; written up on [[Training plan]] as its own dated
section. 10/10/8 MTS Latzug @30 kg per side, 13/12/12 Leg Curl @20 kg per leg, plus the earlier
Pull Through, Shoulder Press, Cable Curl, Face Pull and Pallof rows. THIS IS THE FIRST WEEK TO
HIT 3 SESSIONS - W49 managed one, W50 now reads 3/3.
Every slot gained reps at an unchanged load and only two of seven earn more weight next time
(Face Pull 12.5 kg, Pallof 12.5 kg per side). That is double progression working, not a stall.
THE RPE COLUMN OVERRULED TWO PRE-WRITTEN FIGURES. The Latzug's planned 32.5 kg and the Leg Curl's
planned 22.5 kg are SUPERSEDED, not deferred: both came from 2026-12-07 ramps with a maxed final
set and no effort recorded anywhere, which is exactly what an RPE column replaces. Both lifts
reported effort for the first time today (RPE 9, RPE 8) and both read as hold. The Face Pull went
the other way - 15 reps at RPE 6 steps up despite set 1's 13 leaving the formal condition unmet.
CONTRADICTION LEFT STANDING: on the Latzug, set 2 (10 reps) was RPE 9 and set 3 (8 reps, stopped
at form limit) was RPE 8 - the shorter form-limited set reported as easier. Either an RPE is off
or 'form limit' means a technique stop with effort in reserve. Not reinterpreted; one question
next session. The load holds under either reading.
PATTERN FORMING: push finishes near failure (Shoulder Press RPE 9.75 today, 9 on 12-07; Chest
Press >=9.5 in both A sessions) while every pull finishes with reps in reserve. Two sessions per
pattern, so a watch item rather than a finding.
EQUIPMENT CORRECTIONS, both his own observation: Shoulder Press increment 5 -> 4 kg (2 kg plates
the earlier inventory missed) and its logged load confirmed as the SUM of both sides; MTS Latzug
seat 12 -> 9, confirmed a mis-record rather than a changed setting, so the rows stay ONE
comparable segment and all three 2026-12-07 rows were amended retroactively.
UNANSWERED AFTER THREE ASKS: Gym 80 Leg Curl add-on weights, which now block a real decision
(without them the only step is 20 -> 25 kg, the 25 % jump that already failed on 2026-12-07), and
the MTS Latzug leg pad still has no reference mark.

## [2026-12-13] journal | Voluntary third cardio session after Workout B
15 min treadmill, 3 x 5 min at 6 km/h, HR 115 throughout - logged as three segments because that
is how he reported it, though a single row would have said the same: identical pace and HR, no
internal structure. Easy by any reading: 115 bpm is ~15 bpm BELOW the measured LT1 of 130, so
active recovery rather than a second stimulus.
Order is what the plan's reworded cardio rule permits - no hard run BEFORE leg work, same day
after lifting is fine. W50 was already 2/2 on cardio, so this was voluntary and nothing was owed;
the week closes 3/3 strength and 3 cardio sessions.
TOOL INCONSISTENCY NOTED, not yet fixed: `training.py cardio` printed zones as % of the observed
peak (190 bpm -> 61 %, Z2) while `dashboard.py next` reports the measured LT1 130 / LT2 155 bands
from the 2025-09-09 KIT test. The plan's own rule is that lab bands beat percentage-of-max
arithmetic, so the cardio writer is using the weaker model. It changed nothing here - 115 bpm is
easy under both - but it will misclassify sessions near the thresholds. Worth aligning.

## [2026-12-13] lint | Weekly review
Window 2026-12-07 to 2026-12-13 (W50), run at 17:00 CET. Busiest week on record: 82 `log.md`
entries, against 67 for the whole vault before it. `vault_lint.py`: 71 pages, **one finding** —
[[Memex]] still `confidence: low` pending its primary source. `inbox.md` empty, no untriaged
lines, and **no unticked journal prompt anywhere** in the series.

Fixed mechanically in this pass:

- `index.md` described `data/` as holding bodyweight, cardio and protein, which stopped being true
  on 2026-12-09 when those moved to [[Yuvomi]]; it also omitted `foods.json` and the `chores/`
  series entirely. Rewritten, `updated:` bumped, and two summary lines corrected — the
  [[Email, calendar and tasks]] line still called the to-do integration "still-missing" (live since
  2026-12-07/08) and the [[Yuvomi]] line understated its scope.
- [[Training plan]]'s 2026-12-05 resolution block still asserted in the present tense that cardio
  lives in `data/training/cardio.csv`; now carries the dated move to Yuvomi `/health/activities`.
- Outside the vault: `~/.hermes/state/yuvomi-journalled.json` was missing completions 29, 30 and 31
  although `journal/2026-12-12.md` documents all three as journalled — a later importing pass would
  have written yesterday's shopping, cellar measurement and cooking into the journal a second time.
  Backfilled, plus an explicit note that ids <= 27 predate the file and must not be read as
  "needs journalling".
- The `second-brain` skill still pointed at `agenda.py` as the calendar read. It reads the upstream
  feed directly with the last-good-copy fallback the 2026-12-07 decision requires removing, so the
  skill now routes calendar reads through the system of record and marks the tool as a deliberate
  cross-check only. (`daily-brief-and-recap` already said this; the two skills disagreed.)
- Committed one uncommitted hydration row (the 12:28-14:19 Holy Energy period of 2026-12-13),
  written by the 14:19 session and left unstaged.

Surfaced for Keven, not acted on: the only contested block in the vault (the paper-recycling date, in
`journal/2026-12-11.md`) stays open; the completion-loop backlog of ids 6-27 needs his call before
any import; the hinge slot and two deferred B machines are open on [[Training plan]]; the
`training.py cardio` zone model disagrees with the measured LT1/LT2 bands (noted 2026-12-13, still
unfixed); [[Cargo bike wall anchor]] is blocked on his key-system information with task 12 five
days overdue, and Tuesday's CARGOESBIKE handover is the cheap place to ask. Nothing was deleted and
no contradiction was resolved.

## [2026-12-14] decision | Machine photographs enter the vault as equipment evidence
Keven offered to photograph the gym machines; first two filed immutably as
`raw/assets/2026-12-07-leg-curl-standing-gym80.jpg` and
`raw/assets/2026-12-07-mts-latzug-hammer-strength.jpg`, linked from the equipment registry on
[[Training plan]]. New section *Photographs of the machines*.

Confirmed by photo, previously inferred: the MTS Latzug's 2.5 kg add-on (stack sticker
`2.5 KG INCREMENT WEIGHT`) and its 5 kg plates; the standing Leg Curl's unilateral station, so the
per-leg convention rests on the equipment rather than the exercise name. New fact: the Latzug
stack tops out at **60 kg per side**, so his 30 kg is mid-range.

Two things the photos did NOT settle, both recorded as still open: the Gym 80 Leg Curl's add-on
weights (stack behind a mesh guard, invisible side-on — needs a frontal shot through the pin
opening), and the Latzug's stepless leg pad.

**A wrong inference was drawn and he corrected it**, which is the reusable part: the ratcheted rack
visible in the images adjusts the SEAT, not the leg pad, so the registry's "leg pad stepless" was
right all along and the agent's proposed correction was wrong. Narrowing retained: the seat's
notches are countable, so seat 9 is reproducible and only the leg pad lacks a reference mark.
A photo taken for one question contains mechanisms that invite guesses about adjacent ones — ask,
don't record.

Also fixed: the registry table still read **seat 12** for the MTS Latzug, superseded on 2026-12-13
in the prose, the session rows and `plan.json` but never in the table itself — the same
prose-corrected-but-mirror-stale failure this page documents for `plan.json` increments.

## [2026-12-14] decision | Third machine photo: Lateral Raise
`raw/assets/2026-12-05-lateral-raise.jpg` filed and linked from the equipment registry on
[[Training plan]].

Settled: the station is a **seated machine with upper-arm pads driven by a single shared stack**,
so its logged load is a TOTAL and must not be read like the MTS Latzug's per-side figures.

NOT settled, for the second machine running: the **increment**. The stack is a background object
in the frame; the selector pin is visible but the printed plate numbers are ~10 px tall and
resolve at no crop. The cause is framing, not the machines, which promotes the earlier
"photograph the selector pin head-on" note from an aside to the practical lesson of all three
photos.

No manufacturer branding is in frame, so the registry's "Gym 80" is unconfirmed by this image
(the Leg Curl photo did carry a visible gym80 logo). Left as written rather than questioned in
the page — it was his own entry.

Both pivot discs carry an engraved **2** beside a detent hole. Consistent with the registry's
"grip position 2", but NOT recorded as the same adjustment: that is exactly the adjacent-mechanism
guess the 2026-12-14 Leg Curl correction warns against, so it is a question to him instead.

## [2026-12-14] decision | Lateral Raise grip position confirmed
He confirmed that the engraved `2` on the two pivot discs IS the registry's "grip position 2" —
the adjacent-mechanism question raised rather than guessed after the Leg Curl correction earlier
today. Recorded in the registry row and `plan.json`: the setting is therefore REPRODUCIBLE, which
the bare "grip position 2" did not establish. Asking rather than inferring was the right call
twice out of two.

## [2026-12-14] journal | Eye doctor: foreign body removed; day file opened
Pages touched: [[2026-12-14]]. He reported an unplanned eye-doctor visit - a foreign body in the
eye, removed under a topical anaesthetic. NOT on the Yuvomi calendar and no task matched, so
nothing was ticked off there; the only record near that window is the stadtmobil booking
07:00-10:00 CET (event 38), which is NOT assumed to be the trip. No diagnosis, no follow-up and
no instructions were reported - absent rather than negative, and flagged as such on the day file.

## [2026-12-14] decision | Garlic baguette enters foods.json as a class proxy
`data/nutrition/foods.json` gained `garlic baguette`: the MEDIAN of ten German part-baked frozen
garlic/herb-butter baguette labels off Open Food Facts (309 kcal, 7.2 g protein, 8.3 g saturated
fat, 1.04 g salt per 100 g), source_class `reference`. The class is tight (302-332 kcal, 6.4-8.6 g
protein), so the brand barely matters; the PIECE WEIGHT is what multiplies a row - 44-48 g as a
declared serving versus 18-22 g cut at the table. His "maybe a small baguette" re-read five pieces
as one whole pack, bounding the total at 160-180 g: the 2026-12-14 snack row was amended 150 ->
170 g (12.2 g protein / 525 kcal) and deliberately LEFT `guessed`, because a hedge is not an
observation. Same failure mode as the 2026-12-10 pizza piece and the 2026-12-11 chips bag.

## [2026-12-14] decision | Instant-noodle cups: Nissin's "pro 100 g" is the PREPARED dish
`data/nutrition/foods.json` gained `nissin big soba chili` (115 g cup), the FIRST entry to carry
`prepared_basis: true` - the flag the file's header warned about before any entry needed it.
Nissin heads its table "Nährwerte pro 100g" unqualified and every retailer copies it, so the
naive 115 x 2.04 = 235 kcal per cup is wrong by roughly half. Two independent proofs: (1)
MANUFACTURER-INTERNAL - Nissin's Soba Cup Protein Chili is a 92 g cup (coop.ch 7469652)
advertised on Nissin's own page as "18g Protein je Becher" against a declared 8.2 g/100 g, which
requires ~220 g of product; same for the Protein Yakitori Chicken (90 g cup, 18 g claimed,
8.6 g/100 g). (2) PHYSICAL - the cup is 73.2 % palm-oil-fried wheat noodle, and 84 g of that
carries 330-400 kcal alone, so 235 kcal for the cup is impossible. GENERALISE THIS: treat every
unqualified "pro 100 g" on an instant-noodle or add-water product as suspect until the pack
weight and the energy density agree. The 2026-12-14 lunch row is logged `guessed` at 11.7 g
protein / 449 kcal on a prepared weight of 220 g that is RECONSTRUCTED from the cup's fat and
carbohydrate columns, not read off a label; protein is the column that fits worst and is the one
that matters. A photo of the pack's back would close it.

## [2026-12-14] journal | Eye: outcome reported, corneal abrasion healing on its own
Pages touched: [[2026-12-14]]. He reported the outcome of the morning's eye-doctor visit: slight
corneal injury, NO drops, NO patch, expected to heal unaided, no follow-up mentioned. That closes
the gap flagged this morning - the treatment plan is explicitly nothing, which is a finding
rather than missing information. Nothing scheduled to check it, by design; a superficial abrasion
closes in ~24-72 h, so persisting pain, photophobia or blurring past that is the point where it
stops matching what he was told. STILL UNREPORTED and deliberately not assumed: the SOURCE of the
foreign body. If it came from something he does (grinding, drilling, cellar work, the bike) the
exposure repeats and eye protection is the only lever; wind-blown needs nothing. No vault page
created - this is a transient injury, not an `areas/Fitness and health` fact.

## [2026-12-14] journal | Eye foreign body: source was cycling on 2026-12-12
Pages touched: [[2026-12-12]], [[2026-12-14]]. The open source question is answered: something
blew into his eye while CYCLING on 2026-12-12, two days before the removal. A bullet was added to
that day's entry marked as reported later; the 12-14 note carries the causal link. Corrects this
morning's half-reading - wind-borne means no workshop-protection question, but cycling is still a
REPEATING exposure, so glasses are the only lever. Not pushed as a recommendation. Also recorded:
the ~24-72 h healing expectation runs from the removal on 12-14, not from the ride, since the
abrasion is from the removal while the irritation predates it by two days.

## [2026-12-14] journal | Ikea trip, two restaurant rows, five new registry entries
Pages touched: [[2026-12-14]]. Ikea with [[Fabiola Papke]] and [[Myriam Leyser]], 15:00 to just
after 20:00; the EUR 300 kitchen-purchase voucher collected and cutlery trays bought; cooking done
afterwards so tomorrow's food is prepared except the dressing. Two meal rows logged `guessed`:
Plantbullar with fries and peas (22.6 g protein / 850 kcal) and apple strudel with vanilla sauce
(7.9 g / 526 kcal). Five entries added to `data/nutrition/foods.json`: `ikea plant balls` (label,
OFF 1204835920000 corroborated by fatsecret and fddb within 4 %), `french fries restaurant`,
`green peas cooked`, `apple strudel` (USDA SR Legacy 170698 / 170017 / 175032) and `vanilla sauce`
(category average, the file's weakest entry).

TWO PICKING TRAPS RECORDED IN THE ENTRIES, both of which halve or double a row if taken wrong:
Plantbullar (pea protein, 11.2 g/100 g) is NOT Groensaksbullar (chickpea/carrot, 5-8 g); and
restaurant fries are deep-fried at 312 kcal/100 g, NOT the USDA oven-heated entry at 158-168.
Rahmsosse and Preiselbeeren are standard on the Ikea dish and were DELIBERATELY EXCLUDED - he
named three components and a menu description is not a report.

Day closed at 100 g protein across six meals against a 133-166 g band; fluid 750 ml with nothing
logged after 10:10, which reads as unreported rather than none. FREE SUGAR is the column the day
actually fails: ~54 g in the dessert alone against a 57-78 g daily guideline. Nothing ticked in
Yuvomi for the cooking - `Kochen` (43) was the 12-12 instance and is already done, so there was
no record to close and none was invented. No chores duration either: he reported that he cooked,
never how long.

## [2026-12-15] query | Tomorrow's plan checked against board and calendar
Not written to a day file - the brief is spoken, per the schema. His stated plan for 2026-12-15:
morning home office, finish the food, tidy AND clean the kitchen; afternoon Fabi to Dr. Jansing
with [[Gudrun]], Gudrun to the CARGOESBIKE inspection at the Hauptbahnhof, office socialising,
then collect Gudrun. Yuvomi holds two of these as events (stored UTC, CET = +1): event 37
15:15-15:45 CET and event 34 16:30-16:45 CET at Victor-Gollancz-Str. 1. THE 45-MINUTE GAP is the
tight part and tighter than it looks, because the same bike does both legs. CONNECTION THE BOARD
MAKES AND THE PLAN DOES NOT: task 47 `Bei Cargo Bike wegen Wandanker nachfragen` is due
2026-12-15 and he will be at CARGOESBIKE that afternoon - the live question on [[Cargo bike wall anchor]] is whether any supplier
can set a CUSTOM, KEYED-ALIKE anchor in motion after Bauhaus
never called back, and a cargo-bike dealer is a plausible route to it. No Yuvomi tasks were
created for the morning block: he states a plan, he creates his own tasks (as on 2026-12-12).

## [2026-12-14] journal | Rahmsauce added to the Ikea row; vegan status lost
Pages touched: [[2026-12-14]]. He confirmed the Rahmsauce was on the plate, so the dinner row -
which had excluded it deliberately, because he had named three components and a menu description
is not a report - now carries 70 ml of it: 850 -> 903 kcal, 22.6 -> 23.4 g protein, salt 2.67 ->
3.51 g. THE SAUCE BARELY TOUCHES PROTEIN; the column it moves is salt. `data/nutrition/foods.json`
gained `cream sauce`, a +-40 % class figure built from the PREPARED-state declarations of the
German catering mixes a restaurant kitchen works from (Knorr Professional 61 kcal, Feinschmecker
67 kcal per 100 ml) but set at 75 kcal to cover a cream-finished sauce. The plate is VEGETARIAN
BUT NO LONGER VEGAN as logged. Preiselbeeren stay excluded under the same rule the sauce was
excluded under - he named the sauce, not the berries.

## [2026-12-14] decision | Four tasks created in Yuvomi for 2026-12-15 on his instruction
Created and assigned to Keven (`assigned_to: 1`), all due 2026-12-15, verified by reading the
board back: 49 `Dressing für das vorbereitete Essen machen` (high), 50 `Küche aufräumen`
(medium), 51 `Küche putzen` (medium), 52 `Gudrun nach der Inspektion abholen` (high). WHAT WAS
DELIBERATELY NOT CREATED, and why, so a later pass does not "complete" the board: bringing Fabi
to Dr. Jansing and taking Gudrun to CARGOESBIKE already exist as calendar events 37 and 34, and a
task would duplicate an existing record; home office and the office socialising are not tasks.
The PICK-UP is its own task because nothing covers it - event 34 ends 16:45 CET at the handover
and collecting the bike is a separate later trip. The kitchen was split into two tasks on
purpose, matching `data/chores/activities.json`, where 'Tidy the kitchen' and 'Clean the kitchen'
are separate activities precisely because Yuvomi has carried them under near-identical titles.
NOTE FOR THE TOOLING: `mcp__yuvomi__create_task` has NO assignee field - assigning requires
`call_api_operation` with operation_key `post_tasks` and the body under `payload`, carrying
`assigned_to`. Member ids come from GET /api/v1/family/members (Keven 1, Fabiola 2);
/api/v1/household/members is a 404.

## [2026-12-15] lint | Full reconcile of the vault tooling, its data and the dashboard
Keven asked for a consistency and correctness audit across the tools, the `data/` series and the
served dashboard. `vault_lint.py` was clean (72 pages, one finding: [[Memex]] still
`confidence: low`), and so were the series themselves: no duplicate `(date,exercise,set)` rows,
contiguous set numbering, no hydration slot collisions or inverted time windows, every drink and
activity resolvable in its registry, no alias collisions umlaut-folded, 34/34 foods carrying
`source_class`, `source` and a checked date. The defects were all in DERIVED figures, in outage
behaviour, and in documentation that had drifted from the code. Three were fixed.

**1. e1RM was published for a lift measured in metres.** The suitcase carry logs 20 kg × 30 m per
side, with the metres convention stated in every row's note — prose no code reads. The exclusion
lived as a hardcoded `NO_E1RM = {"Suitcase Carry"}` in `dashboard.py` that guarded the e1RM CHART
and nothing else, so `training.py report`, `dashboard.py overview` and the progress table on
`/vault/health` each reported a **"40.0 kg e1RM"** — Epley's formula applied to a distance. Fixed
by making the unit DATA: `plan.json` gained a `rep_units` map keyed by canonical exercise name
(absent = repetitions; `Suitcase Carry: metres`), read by both tools, and `e1rm()` in each now
takes the unit and returns None for anything that is not repetitions. All six call sites pass it.
Keyed by exercise rather than by plan slot deliberately — the carry is a substitute and sits in no
slot, so a slot-keyed field would have missed the exact row that was broken. The reps column now
renders as `30 m`, and the report says "measured in METRES, not repetitions" instead of
mislabelling a loaded lift as "bodyweight only". Pages updated: [[Training plan]].

**2. A Yuvomi outage produced a fabricated zero on the dashboard's front page.** Bodyweight, cardio
and protein have lived in Yuvomi since 2026-12-09; every section that renders them is guarded by
whether its data is non-empty, so an outage made them VANISH rather than complain. Verified by
pointing `YUVOMI_BASE` at a dead port: `nutrition.py`, `training.py` and `chores.py board` all
refused correctly with exit 4, `/vault/health` carried its banner — but `dashboard.py next` and
`overview` exited 0 with the sections silently gone, and the overview card at `/vault/` printed
**`Cardio this week 0/2 — easy, hard owed`**, a count of a series it had failed to read, carrying a
verdict and prescribing a session. `vaultdash/health.py` never looked at `yuvomi_error` at all.
Fixed: a shared banner plus exit 4 on both terminal views, the cardio block in `next` now says
UNKNOWN and explicitly refuses to call a session owed or not owed, `summary()` returns an explicit
`unknown` per affected figure with a note, `day_facts()` marks each day's chips as incomplete
instead of leaving a gap that reads as "nothing logged", and `cmd_html` exits 4 so a cron run
cannot overwrite a good page with a gutted one in silence. Pages updated: [[Vault dashboard]],
[[Hydration tracking]]. VERIFICATION NOTE, stated rather than glossed: the terminal down-path was
exercised directly and the service was restarted and confirmed serving (`/vault/healthz` 200,
`/vault/health` 303 to the gate); the RENDERED down-path of the overview card was not re-exercised,
because the probe script's approval prompt timed out and routing around it is forbidden.

**3. Documentation drift, corrected.** [[Vault dashboard]] described `/vault/health` as reading
`data/training/` and `data/nutrition/` with **no mention of Yuvomi** — i.e. it omitted the one
source that can fail; it also described the per-day chips as coming from the data files when three
of the four come over the network, and still spoke of the 21:00 scaffold job retired on 2026-12-08.
[[Hydration tracking]] said the +500 ml training-day allowance was "read from `data/training/`"
when `is_training_day()` reads `sessions.csv` AND Yuvomi cardio. `updated:` bumped on all three
pages touched.

### Found and NOT acted on: the task list is not the whole task table
`GET /api/v1/tasks` returns 15 rows. Probing ids directly reached 36, and `archived=true` accounts
for 18 more — but **ids 8, 28 and 29 appear in neither list while answering fine individually**
(`Tischreservierung bestätigen lassen`, `Küche aufräumen`, `Küche putzen`). This matters because
the skill's licence for a flat "it is not in the system" rests on the premise that an unparameterised
list endpoint returns the complete table. That premise does not hold here. Cause unknown; it is
Yuvomi's own listing semantics, not this tooling. Until it is understood, an absence inferred from
the list alone should be qualified. (Incidentally confirms the `activities.json` rationale: ids 13
and 33 really are one job under two titles, visible only by direct fetch.)

### Open gaps, his call
- **Hydration and chore durations have no dashboard view at all** — both are tracked series with a
  registry and, for hydration, a target band, yet neither appears in `dashboard.py` or `vaultdash/`.
- **`chores.py board` resolves 0 of 9 open titles.** One is a genuine alias gap (`Müll runter
  bringen` against the registry's `muell raus bringen`/`muell rausbringen`); the rest are new or
  different jobs. The tool is honest about it — it names the unmapped titles and says the true
  total is higher than the priced figure — so this is a data gap, not a defect.
- **`agenda.py` still reads the Proton `.ics` feed with its last-good-copy fallback**, while the
  schema declares Proton out of scope and never mentions the tool. Already recorded as an open item
  on [[Email, calendar and tasks]].

### PENDING, blocked on approval: three corrections to AGENTS.md
`AGENTS.md` is a protected agent-instruction file and the approval prompt timed out, which is not
consent, so **the schema is currently silent or wrong on three things the tooling already does.**
The exact pending edits, so they can be applied verbatim later:

1. In the `data/` directory map, `sessions.csv` is documented as
   `date,exercise,set,weight_kg,reps,rpe,note` — **seven columns; the file has eight.** It should
   read `date,workout,exercise,set,weight_kg,reps,rpe,note`, with `workout` noted as the session's
   A/B rotation label.
2. **`data/training/plan.json` is missing from the directory map entirely**, although it is
   versioned, load-bearing and now carries the `rep_units` registry. The entry to add, after
   `sessions.csv`: the machine-readable plan mirrored from [[Training plan]] — schedule,
   progression rule, both workouts' slots with rep ranges and per-machine `increment_kg`, cardio
   zones, the equipment registry, and `rep_units`, which records what the `reps` column MEANS per
   exercise (absent = repetitions; suitcase carry = `metres`), with e1RM and rep progression
   suppressed on every surface for a non-reps unit.
3. Under *What stays in the vault, and is not duplication*, the bullet still claims the `data/`
   training and nutrition series are "not to be migrated into [Yuvomi] without a separate
   decision — the confidence semantics and the `amend` workflow would be lost." **That decision was
   taken on 2026-12-09, seventy lines above in the same file**, and the confidence semantics
   survived it as `[key: value]` note tags. The bullet should be narrowed to what actually stays:
   strength sets (`sessions.csv`) and hydration, because Yuvomi's schemas cannot hold a per-set
   exercise/weight/reps/RPE row or a per-drink hydration factor — with bodyweight, cardio and
   protein named as having moved.

## [2026-12-15] schema | The three pending AGENTS.md corrections are applied
Keven gave the explicit instruction to carry out the items that had been blocked for want of
approval, which is the consent the timed-out prompt did not constitute. **The PENDING block in the
entry above is now closed** — all three edits landed in `AGENTS.md`, and the schema no longer
disagrees with the tooling:

1. `sessions.csv` now documents all eight columns, `workout` included, and is annotated as the A/B
   rotation label.
2. `data/training/plan.json` has a directory-map entry, covering the schedule, the progression
   rule, the slots, cardio zones, the equipment registry and the new `rep_units` map — including
   why it is keyed by exercise rather than by slot.
3. The *What stays in the vault* bullet is rewritten to name only strength sets and hydration,
   with the superseded wording **kept as an attributed quotation** rather than deleted, because
   the point worth preserving is that the stated fear (losing the confidence semantics and
   `amend`) proved unfounded: both survived the move as note tags and the same writers.

Also completed in the same pass, both previously blocked:

- **The credential scan over the vault ran and is clean.** Patterns for bearer tokens, API keys,
  private keys, provider-prefixed tokens and the calendar feed's `CacheKey`/`PassphraseKey`
  returned exactly one hit — `Authorization: Bearer ${YUVOMI_API_TOKEN}` in [[Yuvomi]], which is a
  `${VAR}` placeholder in a config example, i.e. the correct way to document it. No secret is
  committed.
- **The rendered Yuvomi-down path of the overview card is now verified**, closing the gap the
  previous entry recorded honestly as unexercised. With the base URL on a dead port the card
  returns `Cardio this week: unknown`, `Protein today: unknown`, `Bodyweight: unknown`, each with
  the reason, plus the section note; the journal chips for the last logged day read
  `Workout B · 21 sets` followed by `protein/bodyweight/cardio unknown — Yuvomi unreachable`. The
  fabricated `0/2 — easy, hard owed` is gone. Strength figures still render, correctly, from the
  vault CSV.

## [2026-12-15] session | Workout A coached live, 7 slots, 54 min

Logged slot by slot through `training.py` (16 rows, `data/training/sessions.csv`) while he
reported from the gym. Duration logged to `data/chores/durations.csv` as the **second**
`Strength training` observation (54 min, `reported`, bounds are message timestamps, cardio and
the sauna excluded). Full write-up: [[Training plan]], *Workout A, 2026-12-15*.

**decision — the A core slot is retired.** His call, mid-session after set 2: the Captain's Chair
Leg Raise is replaced from the next A session by a machine that guides the form. Reason, and it is
not a failed progression: the slot's single failure mode is the form cue (the pelvis must curl off
the back pad, or it is hip-flexor work with the trunk braced and the slot is functionally empty),
and a back-supported bodyweight raise cannot enforce it. He reported actively trying to lift the
pelvis and the reps fell 15/12/8 → 12/7/10, which is what a correctly performed version costs. The
ab crunch machine was recommended — legitimate here because this slot *is* anti-extension, unlike
in workout B where it cannot substitute for the Pallof press — with the cable crunch second. **He
named neither**, so `plan.json` slot 7 is `null` with a pending note. Rows 2026-12-11 and
2026-12-15 are a closed segment; the replacement ramps a new baseline.

**defect found and fixed — the mirror was prescribing a retired lift.** Checking `dashboard.py`
after editing slot 7 surfaced that workout B's hinge slot still carried
`"exercise": "Pull Through (Cable)"` although its note had said *retired, pending re-baseline, do
NOT prescribe from these rows* since 2026-12-13. The code reads the field, not the note, so `next`
and `overview` were both publishing *"Pull Through (Cable) → 32.5 kg × 5–8 (up from 31.25 kg)"* —
**with B as the next session.** Nothing was lifted on it. Same failure class as the 2026-12-11
add-on increments, in a new location: a reasoned decision written only in prose leaves the mirror
computing from the superseded figure. Retiring a lift means setting `exercise` to `null`.

**measurement — the last open registry row is closed.** He read the Gym 80 lateral raise stack:
**2.5 kg steps from 5 to 20 kg, then 5 kg from 25 kg upward.** `plan.json` had carried an assumed
**1.25 kg** that no measurement ever supported. Material, not cosmetic: his 25 kg working load sits
exactly at the boundary where the stack coarsens, so the next step is +20 % on a 12–15 rep
accessory — the same shape as the shoulder press (+20 %) and the leg curl (+25 %, which collapsed
to 8 reps on 2026-12-07). Opens a new question: whether that machine has add-on weights, now live
because the slot is one rep (15/14) from closing its range.

**finding — the leg press has never been tested.** 8/8/**23** at 80 kg, the largest overshoot in
this series. Set 3 was stopped at the range top in every previous session, so the working load was
never calibrated against failure and 5 kg has been added each time to a number that started too
low. The tool's ~141 kg e1RM and its "PR" are invalid above ~12 reps and must not size the next
load. Recommended and recorded as his call: **100 kg**, set 3 a true AMRAP, step again if it runs
past 8.

**finding — the chest press fatigue reading is retired.** 8/8/7 at 47 kg with **RPE 9 on set 1**,
where 2026-12-11's near-failure came only on set 3 and rest had been flagged as the lever
beforehand. Three A sessions have produced 8/8 and never the third 8, so 47 kg is at its three-set
ceiling rather than the third set being mismanaged. Options put to him: hold, accept 8/8/7, or drop
set 3 alone to 44.5 kg.

**finding — first RPE 10 ever reported on a pull** (seated row, 9 reps at 42.5 kg). Cuts against
the bouldering-derived reading that every pull undershoots and no push does; leaves the
equipment-split hypothesis untouched, since a pin machine judged accurately is what it predicts.
One row settles neither.

**segment break — the pushdown ran on a second cable tower** (usual one occupied, different stack
steps, rope and top pulley otherwise identical). 9/9 at 17.5 kg is not comparable to 10/7 at
18.75 kg, and the flat no-drop-off shape cannot be read as improved endurance either. The
registry's standing *"tower not identified"* gap is now blocking: three sessions, three implements.
Next A session resumes from the 18.75 kg rope baseline on the usual tower.

Three increments rose today and behaved three different ways — the same +5 kg on the same machine
gave a 23-rep AMRAP (leg press) and a clean absorption (calf raise), while +2.5 kg produced
failure (seated row). An increment table cannot predict that; only the AMRAP can.

## [2026-12-15] decision | Four slots settled, and the RPE instrument questioned

His answers to the recap of the Workout A session above. Four decisions applied to
[[Training plan]] and `data/training/plan.json`; one question left open deliberately.

**decision — hinge slot: the hip thrust machine.** Replaces the cable pull-through retired
2026-12-13, from the two candidates its selection note recorded. `exercise` set, `increment_kg`
left **null** rather than inheriting the cable tower's 1.25 kg. Two things must be settled standing
at it: the exact station (plate-loaded belt thrust, selectorised glute drive and smith-rack thrust
are different exercises, and the name is the series key forever) and the measured step. Ramps a new
baseline.

**decision — A core slot: the ab crunch machine** ("Bauchpresse"). Legitimate here because the slot
*is* anti-extension; the same machine stays forbidden in B's anti-rotation slot. Cost recorded on
the page: the captain's chair's free progression steps (reps → straight legs → load) are gone, so
the slot now progresses like any other accessory.

**decision — leg press 100 kg** next A session, three sets of 5–8 with set 3 a true AMRAP, step
again if it runs past 8. Sized from the 8/8/23 overshoot, explicitly not from the invalid ~141 kg
e1RM.

**decision — chest press holds at 47 kg.** The per-set drop to 44.5 kg stays on the page as the
option if the third 8 does not arrive.

**measurement + rule change — the lateral raise rep range is now 12–20.** He confirmed the Gym 80
machine has **no add-on weights**, so with the stack coarsening to 5 kg steps exactly at his 25 kg
working load, the only available step is **+20 %** on what was a 12–15 rep accessory — the same
jump that collapsed the leg curl to 8 reps on 2026-12-07, and with no finer option it cannot be
engineered away. Extending the range is the better trade on this lift: 15–20 reps on a lateral
raise is productive work, a 20 % jump buys broken-down sets. Climb to 20 at 25 kg, then take the
5 kg and expect ~12 back. Scoped to this machine's stack, not a general change.

**open question, deliberately unapplied — should effort reporting stop being a scale?** He raised
it: *"Ich kann es einfach noch so gar nicht einschätzen was noch drin ist. Vielleicht müssen wir da
anders ran gehen?"* The data supports him and sharpens it: **he reports failure accurately and
cannot estimate distance from it** — RPE 10 at 9 reps and 9.5–10 at 5 reps are coherent, while an
RPE 8 called at 5 reps against an AMRAP of 12 is off by seven. Two different skills, conflated by
one scale. A second fault is ours: the series holds 8.5, 8.75 and 9.75, the last a midpoint this
assistant computed from a span he gave, and the progression rule tests `RPE < 9.0` against those
invented decimals. Proposal written to the page in full (stop asking on working sets; keep the
AMRAP as the measurement; ask the **stop reason** on the last set instead of a score; binary
"two more reps?" where a reserve estimate is wanted; **drop the RPE condition from double
progression**). Not applied — point 5 changes the plan's progression rule and needs his word, and
the honest cost is stated beside it: RPE's drift over weeks was meant to be how the calibration
gets measured.

**defect fixed in `tools/dashboard.py`** (vault tooling, exempt from the code boundary). Setting two
slots' `increment_kg` to null crashed the HTML renderer with
`TypeError: unsupported format string passed to NoneType.__format__` — **and the Health page is
rendered per request, so `/vault/health` was returning 500.** Two format sites guarded (the slot
card and the plan table now print "step not yet measured" / "not measured"), plus the latent third:
`prescribe()` did `top + slot["increment_kg"]`, which would have crashed the moment either new
machine satisfied double progression. It now returns an honest hold — *"measure the machine's
smallest step first"* — rather than inventing or inheriting a step. Verified by exercising the
guard with a synthetic satisfied-progression slot, re-rendering the HTML, and re-running the live
page's own code path (`vaultdash.health.page` → `DASH.render_fragment`). No restart needed: the
server re-imports on mtime change, which the runbook documents and `vault_server.py:310` confirms.

## [2026-12-15] decision | RPE is retired as the deciding input; the AMRAP and a stop reason replace it

His instruction after the recap: *"Passe die Planregel entsprechend an."* The redesign proposed
earlier the same evening is now applied across `plan.json`, `tools/dashboard.py`, `tools/training.py`
and [[Training plan]].

**The new rule.** Double progression still moves load when every set reaches the top of the rep
range, but the `at <=2 RIR` condition is gone. The **last set of each exercise is a true AMRAP**,
and its **stop reason** is what gives the rep count meaning:

- `failure` — no further rep was possible; a real limit, so the count is a measurement
- `form` — form broke down first; also a real limit, and the expected AMRAP stop on a compound
- `choice` — stopped deliberately with reps left; **no limit found**, so the count is a FLOOR and
  the next step is a guess that is probably too small

**Why.** Eleven sessions separate two skills that one scale conflates. He reports effort AT failure
accurately and coherently — RPE 10 at 9 reps, 9.5–10 at 5 reps, and on 2026-12-15 a seated row read
10/10 @ RPE 9 then 9 @ RPE 10, effort up and reps down. He cannot estimate DISTANCE from failure: an
RPE 8 called at 5 reps against an AMRAP that then gave 12 is out by seven. Working sets were being
scored on an unanswerable question. A second fault was the assistant's: the series holds 8.5, 8.75
and 9.75 — the last a midpoint computed from a span he gave — and the rule tested a 9.0 cut against
those invented decimals. `choice` is what earns the change: it is the leg press's whole three-session
history, where set 3 was stopped at the range top every time and 5 kg was added to an uncalibrated
load until a real AMRAP returned 23 reps.

**What is lost, recorded rather than glossed:** RPE's drift over weeks was meant to be how the
calibration itself got measured, and that measurement ends here. It was never readable anyway —
collected unevenly, with invented precision, against ranges he was not stopping at. RPE is still
accepted and stored when he volunteers one; it simply no longer decides anything, and the historical
column is untouched so pre-2026-12-15 rows stay readable under the rule they were decided by.

**Tooling.** `sessions.csv` gained a `stop_reason` column (final set only). `training.py log --stop`
and `amend --stop` write it; `amend` refuses `--stop` without `--index` on a multi-set day, because
writing it across a session would claim every working set was taken to a limit. The 91-row migration
was verified field-by-field against the pre-write snapshot: zero mismatches, row count equal, new
column empty throughout. `log` now prints a reminder when a batch carries no stop reason.

**A live reporting bug surfaced while verifying the change.** `prescribe()` detected an overshoot
with `mean reps >= top of range` and gated the message on `over_range and not all_at_top_range`.
Today's leg press (**8/8/23** in a 5–8 range) satisfies that guard in the wrong direction — every
set cleared the top — so the tool printed *"all sets hit 8 reps"* and the 23-rep AMRAP never
appeared at all. Overshoot is now measured on the **maximum** rep count, and past three reps over
the top the tool refuses a one-step figure, saying *"size the step from the AMRAP, not the table"*.
A mean can equally be dragged over the top by one long set while the others fall short.

**Verification, because a rule change can quietly become a policy change.** All fourteen slots were
prescribed under the old and the new rule and compared: **zero action changes**. The three stop
reasons plus the absent case were exercised synthetically, as were a clean 8/8/8, a +1 overshoot, a
+3 overshoot and the historical 8/12/14 ramp. All four read paths were re-run (`next`, `overview`,
`html`, and the served page's own `vaultdash.health` → `render_fragment` path); "RIR" no longer
appears in the rendered page.

**Deliberately not done: backfilling stop reasons.** All 91 historical rows keep an empty column.
Deriving one from an RPE (RPE 10 ⇒ `failure`) would be filling a column from a different column and
would be indistinguishable from a reported value afterwards.

### The `AGENTS.md` write — APPROVED AND APPLIED later the same evening

He approved it on a second ask ("Passe die agents.MD jetzt an") and the directory map now documents
all nine columns, with the text quoted below. Verified mechanically rather than by eye: the writer's
`SESSION_FIELDS`, the live CSV header and the column list parsed back out of the schema are all
three identical.

One addition beyond the quoted text, because it became true after the entry was written: the
*Corrections go through `training.py amend`* bullet now names a stop reason alongside an RPE as a
late-arriving field, and records that `amend --stop` refuses to run without `--index` on a
multi-set day. The *per-set exercise/weight/reps/RPE row* phrasing in the Yuvomi single-source
section was checked and left alone — it is still an accurate description of why this series cannot
move to Yuvomi.

The text that was pending, now in place:

```
data/training/sessions.csv     one row per SET:
                               date,workout,exercise,set,weight_kg,reps,rpe,
                               stop_reason,note
                               `workout` is the session's A/B rotation label.
                               `stop_reason` (added 2026-12-15) is set on the LAST
                               set of an exercise only and is what the progression
                               rule reads: failure | form | choice. `choice` means
                               he stopped with reps left, so that rep count is a
                               FLOOR, not a measurement of capacity — the leg press
                               sat at an uncalibrated load for three sessions
                               because every set 3 ended that way unmarked.
                               `rpe` is still accepted and stored when he volunteers
                               one, but NO LONGER DECIDES ANYTHING: he reports effort
                               at failure accurately and cannot estimate distance
                               from it (an RPE 8 called at 5 reps against an AMRAP of
                               12). Empty on working sets by design, and on every row
                               before 2026-12-15.
```

## [2026-12-16] capture | Weigh-in, breakfast, and the porridge recipe amended at source

Morning report: 82 kg, banana porridge "with the recipe adjusted a bit", the second half of the
banana, and a coffee with vly Barista. Day file `journal/2026-12-16.md` created with his entry.

**Bodyweight 82 kg** (Yuvomi `/health/vitals`). Within the series' own spread (80.7–84.4 kg since
2026-12-05), −0.7 kg on yesterday; 2026-W51 average now 82.6 kg, which is the figure today's
protein band is derived from (132–165 g at 1.6–2.0 g/kg).

**The recipe change was verified at the source before anything was computed.** He said he had
already updated it in Yuvomi, and a read of recipe 5 confirms it: `updated_at`
2026-12-16T05:23:54Z, `Rosinen 12,5 g`, oats, vly and the half banana unchanged. So
`data/nutrition/foods.json` → `recipes["bananen porridge"]` was **amended in place** from 25 g to
12.5 g of raisins rather than forked into a second entry: the change is permanent and swaps no
ingredient class, which is what separates it from the LikeMeat and the Patros cases that did earn
their own registry entries. Rows before today keep the 25 g figure and were left as written — the
difference is 0.4 g protein and 37 kcal, inside their stated error.

**Breakfast logged at 11.5 g protein / 387 kcal, `estimated`** — the registry derivation, not an
estimate made in conversation: 50 g ja! Zarte Haferflocken 6.8 g, 12.5 g raisins 0.4 g, 125 ml vly
Barista 2.5 g, 100 g banana 1.0 g, 40 ml vly Barista in the coffee 0.8 g. Confidence is capped at
`estimated` by the recipe's two reference-class foods; nothing was weighed.

Two components are reported rather than inherited, and that is the whole difference from the
identically-worded 2026-12-14 and 2026-12-15 rows:

- **The second half of the banana is new.** The recipe's half goes in the pot and until today the
  other half was never logged, so this row carries 100 g of banana flesh where 12-07..12-15 carried
  50 g (+0.5 g protein, +45 kcal).
- **He named the vly in the coffee again**, so the ~40 ml splash is his report, not the habit
  (contrast 2026-12-11, where he did not name it and the row deliberately omitted it).

Amend candidates, all mine: the 40 ml splash (20–60 ml spans 0.4–1.2 g protein) and both banana
halves read as 50 g of flesh each — a whole medium banana is 100–130 g peeled.

**Coffee 250 ml, `guessed`** (`data/nutrition/hydration.csv`). The mug-size question opened
2026-12-07 is still open, so the row carries the same standing ~250 ml assumption as every coffee
row since, rather than forking the series on an unverified number; it is ~100 ml wide. The clock
time is the report time. The vly is nutrients on the meal row and fluid here — one intake, two
measurements.

## [2026-12-16] capture | Morning shake, 45 g of powder by accident

Reported at 07:28. Logged as a meal row (Yuvomi `/health/nutrition/entries`) and a fluid row
(`data/nutrition/hydration.csv`): **46.0 g protein / 408 kcal, `tracked`**, 500 ml water
equivalent.

**The 45 g is the whole point of the row and it is his observation, not an inherited scoop.** Every
earlier shake row carried the standard 30 g scoop he confirmed on 2026-12-14; today he over-poured
by accident and said so, which makes the amount a report. At 1.5 scoops the row is +12 g protein
and +122 kcal above a 30 g shake — large enough that inheriting the scoop would have mis-stated
the day by nearly a tenth of the protein band.

`tracked` is honest here: both components are label declarations (Rocka Pro Protein Vanilla 80 g
protein/100 g; vly Barista) and both amounts are his. The 500 ml base matches 2026-12-14; the
12-11, 12-13 and 12-15 shakes used 600 ml. Standing assumption, unchanged: vly **Barista**, not
vly High Protein. The fluid row is `estimated` rather than measured — a carton measure, not a jug
reading — and counts 1:1 on the conservative unmeasured plant-drink factor.

Day so far: 58 g of 132–165 g, breakfast flagged thin at 11.5 g.

## [2026-12-16] capture | KoRo Crispy Protein Bar Salted Caramel

Reported at 07:50. Logged as a snack row: **18.0 g protein / 222 kcal, `tracked`** — a sealed 60 g
bar, so the amount is a package declaration and 18 g is exact arithmetic on the label rather than
a portion estimate. No hydration row; a bar is food.

**Third bar from this line and the third time the same vegetarian problem applies.** The
korodrogerie.de page for this product (PBAR_002, EAN 4255582819953) lists Kollagenhydrolysat in
the ingredients, and KoRo's own spec sheets for the sibling Crispy bars footnote that ingredient
as *nicht vegetarisch*. Collagen is a slaughter by-product, so the bar is not vegetarian; the
earlier rows of 2026-12-07 (Vanilla Cookie Dough) and 2026-12-11 carry the same finding. The row
records what he ate — the flag belongs beside it, not instead of it.

Day so far: 76 g of 132–165 g across three occasions, two of them flagged thin (breakfast 11.5 g,
this bar 18.0 g).

## [2026-12-16] capture | Barebells Milkshake Vanilla after grocery shopping

Reported at 16:43. Logged as meal row `snack 2` (Yuvomi `/health/nutrition/entries`) and a fluid
row (`data/nutrition/hydration.csv`): **24.1 g protein / 191 kcal, `tracked`**, 330 ml at 16:40,
`measured`.

Third row for this product (2026-12-07, 2026-12-12, today) and every judgement is carried over
unchanged rather than re-derived: sealed 330 ml bottle, so the volume is a package declaration;
`tracked` because both the figure and the amount come from the label. The meal label is `snack 2`
because the KoRo bar already held `snack` today — the tool refuses a duplicate label by design.

**The hydration factor is still the open question and is still left at the registry default 1.0**,
exactly as on 2026-12-07 and 2026-12-12. The `shake` entry's factor is justified by his usual
shakes being pea-protein based; Barebells is real dairy, and milk carries a measured 1.50 from
Maughan 2016. Forking this row would split one product's series across two factors for no new
evidence, so the question stays logged against the registry entry, not against the row.

Day so far: 100 g of 132–165 g; fluid 1080 ml of 2000–2500 ml, with a ~9 h gap between 07:28 and
16:40.

## [2026-12-16] capture | Dr. Oetker High Protein Pudding Grieß

Reported at 17:40. Logged as meal row `snack 3`: **30.0 g protein / 324 kcal, `tracked`** — a
sealed 400 g tub, so the amount is a package declaration.

**The product had to be asked for, and that is the finding worth keeping.** The vault's food
registry holds two High-Protein Grieß puddings — the Dr. Oetker 400 g tub at 7.5 g/100 g (30 g per
tub) and the EDEKA / GUT&GÜNSTIG 200 g cup logged on 2026-12-08 (14 g per cup). The Yuvomi pantry
line is named `High Protein Grießpudding` with unit `pcs` and names neither brand nor size, so the
stock record cannot settle which one he ate. The two differ by 16 g, about a tenth of his daily
band, so a guess was not acceptable. He confirmed the Dr. Oetker tub.

Day so far: 130 g of 132–165 g — 3 g short of the band, with the day not over.

## [2026-12-16] decision | Consumption adjusts the Yuvomi pantry, as a standing instruction

**His instruction, verbatim in effect:** when he uses something up, check the stock in Yuvomi and
adjust it. Applied for the first time the same message: `High Protein Grießpudding` 3 → 2 pcs
(`PATCH /api/v1/pantry/17`, `{"quantity": 2}`).

This is a **second routine write loop**, alongside the task-completion loop of 2026-12-07, and it
sits inside the existing rule rather than widening it: the trigger is a standing instruction from
him, the direction is still vault-downstream, and nothing walks the vault to reconcile Yuvomi.

What the first application established, and what the rule therefore has to say:

- **The module is Pantry (`/api/v1/pantry`), not Inventory.** `/api/v1/inventory/*` is durable
  goods — service logs, odometers, tracked dates. Food stock is Pantry, and the two are separate
  trees with separate location and category registries.
- **A pantry line does not identify a product.** `High Protein Grießpudding`, `pcs`, no brand, no
  size — while the food registry holds two products of that name 16 g apart. So the pantry may be
  decremented on the generic name, but a nutrition row may **not** be derived from it: ask which
  product. Decrementing and deriving are different acts with different evidence requirements.
- **Decrement in the line's own unit.** Most lines are `pcs`, but `Ingwer` is tracked in grams, so
  a consumption there is a gram amount, not minus one.
- **An absent item is not created.** If what he consumed has no pantry line, do nothing there and
  say so — writing a line in order to decrement it puts a stock record in the system of record
  that the household never entered.
- **Zero is set, not deleted, and is reported.** Deleting removes the product line and its history;
  a zero line is the thing a shopping list is built from. Whether it then goes on the shopping list
  is his call, offered rather than performed.

**Where the rule now lives, and the one place it does not.** `second-brain`'s SKILL.md gained the
consumption loop beside the completion loop, and `references/household-planner-api.md` gained the
verified Pantry calls. **`AGENTS.md` was NOT written**: the protected-file approval prompt timed
out without an answer, and silence is not consent. The pending edits, to be applied when he
approves, are exactly:

1. Under *Writing to Yuvomi*, the bullet `- **Write when he asks** …` ends `…or the task-completion
   loop below.` → `…or the two routine loops below.`
2. A new subsection between *The task-completion loop* and *When Yuvomi is unreachable*:

   > ### The pantry-consumption loop (Keven's instruction, 2026-12-16)
   >
   > The second place writing happens routinely. **When he reports consuming something, check the
   > Yuvomi pantry and adjust the stock.** Same trigger class as a completion — a standing
   > instruction from him, never a background reconciliation — and the vault stays downstream.
   >
   > - The module is **Pantry** (`/api/v1/pantry`), not Inventory; the latter is durable goods.
   > - Decrement in the line's **own unit**: `pcs` for most, grams for a line tracked in grams.
   > - **An absent item is not created** — say so instead.
   > - **Zero is set, not deleted**, and is reported; the shopping list is offered, not written.
   > - **A pantry line names a thing, not a product.** It may be decremented on the generic name,
   >   but a nutrition row may not be derived from it — ask which product first.

Until that lands, the schema is silent on a loop the agent is already running; this entry is the
record.

## [2026-12-16] capture | Dinner, and two new registry entries (Bürger mini Maultaschen, instant broth)

Reported at 18:45 as 14 vegan Bürger mini Maultaschen in vegetable broth. Logged at **32.1 g
protein / 404 kcal, `estimated`**, labelled `dinner` (the row was first written as `lunch` and
amended through `nutrition.py amend --meal-label` — it is an evening meal).

**The piece weight is not published, and that is the whole story of this row.** The maker's retail
page, the Profiküche foodservice range and Open Food Facts all declare no serving size and no
count per pack, so a reported piece count has nothing to resolve against. Rather than assume one,
he was asked what fraction of the 250 g pack the 14 pieces were and answered *about three
quarters* with the pack in front of him — so ~187 g, ~13.4 g per piece. The question was worth one
round trip: at 10 to 18 g per piece the row would have spanned 24 to 43 g of protein, and the
Maultaschen carry 99 % of it. Read it now as 28–36 g, i.e. two thirds to a whole pack.

**Two registry entries were added to `data/nutrition/foods.json`:**

- `buerger vegane mini maultaschen` — **label** class, buerger.de's own table read today
  (212 kcal, 17 g protein, 1.2 g salt per 100 g), confirmed column for column by OFF EAN
  4075600112466. Protein is high for a Maultasche because the dough is fortified with 7 %
  Weizenprotein and 5 % Erbsenprotein; the plain Bürger line runs about half that, so the entry
  must not be reused across the range. Costed on its **as-sold** weight: simmering adds water,
  not nutrients. Vegan with the V-label on the pack.
- `vegetable broth instant prepared` — **reference** class, the median of eight German brands'
  own *prepared* per-100-ml declarations read today (3 kcal, 0.83 g salt; the category spans
  2–7 kcal and 0.6–1.1 g salt). Energy and protein are irrelevant at this scale; **salt is the
  only column that matters**, which is why the entry carries an explicit amount convention: the
  figures are per 100 ml *at the recommended dose*, so a weaker brew is logged as its
  dose-equivalent volume.

He made 1500 ml at 50 % of the recommended powder, and said so when the first reading took the
1500 ml for his portion — it was the pot. So the broth went in as 200 ml dose-equivalent for a
~400 ml bowl. **That bowl volume is the one assumption left in the row** and the only amend
candidate: 300–500 ml spans 1.25–2.08 g of salt and moves nothing else.

Salt 3.91 g in this one meal against WHO's 5 g/day, and the Maultaschen carry more of it (2.25 g)
than the half-strength broth (1.66 g). Fibre is null for the whole row although the Maultaschen
declare 2.5 g/100 g, because the broth class declares none. No hydration row: soup is not in the
beverage registry, the same treatment as the 2026-12-09 miso soup.

**Two rows in today's log were written by a parallel session this afternoon** — the Barebells
milkshake (16:44) and the Dr. Oetker pudding (17:40), with their journal bullets. They were read
back from Yuvomi before this row was reported on, not assumed. The day closes **in target** at
162 g against a 132–165 g band (1.96 g/kg), across six occasions.

## [2026-12-16] capture | Late bread with Billie Green salami, and a DNS outage on this VM

Reported at 19:05: two slices of bread with a little margarine and 8 slices of Billie Green salami
each. Logged at **24.1 g protein / 440 kcal, `estimated`**, labelled `snack` with `--force` (the
dinner slot holds the Maultaschen and three snack rows already exist today).

**The salami resolves exactly and carries the row.** 16 slices at the declared 3.2 g per slice
(OFF, matching EAN 4099498000025) = 51.2 g and 16.4 g of protein, two thirds of the total — his
count meets a label, the same basis as the 2026-12-12 and 2026-12-13 breakfasts.

**He said the salami is not in the pantry, so nothing was deducted.** Flagged and left alone: the
pantry *does* carry an item `Salami`, 2 pcs, Fleisch & Fisch (item 3). If that is this product the
count is now wrong; if it is a different salami the near-duplicate is worth knowing about. Either
way it is his record and his call. Separately, `Mini-Maultaschen` already stands at 0 pcs in the
fridge, consistent with tonight's pack.

Assumptions left in the row, both mine: the bread read as **Mischbrot at 45 g a slice** (as on
12-12, 12-13 and 12-15 — but the pantry holds both a `Brot` and a `Dinkel Toast`, and a spelt
toast slice at ~30 g would take ~1.3 g protein and ~55 kcal off), and **10 g of margarine** for
the two slices, "etwas" being his word. A `margarine` registry entry was added today as a class
figure at the 70 % fat grade; the category spans 59-79 % fat, but any plausible amount contributes
under 0.1 g of protein, so it moves energy and saturated fat only.

Day closes at **186 g, above the band** (2.25 g/kg against 1.6-2.0) across seven occasions.

### The write was blocked for several minutes: `*.iwansky.dev` stopped resolving on this VM

Worth recording because the symptom pointed at the wrong layer. `yuvomi_health.py` failed with
`Name or service not known`, which reads as Yuvomi being down — it was not.

- `192.168.10.15` (the lab resolver) was up, answered ping, and resolved `yuvomi.iwansky.dev` to
  `192.168.10.17` correctly when queried directly.
- `systemd-resolved` on this VM had failed over to `192.168.10.1` (the Fritz!Box), which forwards
  to public DNS and so returns **NXDOMAIN** for the internal-only names. The public zone answers
  NODATA for `iwansky.dev` itself, which is consistent and not a fault.
- **NXDOMAIN is a successful answer, so resolved never rotated back.** `flush-caches` and
  `reset-server-features` both left `Current DNS Server: 192.168.10.1` in place. Only
  `systemctl restart systemd-resolved` restored it; the name resolved immediately afterwards.

Nothing in the lab's configuration was touched — the restart is runtime state on this VM, not a
config change, and the resolver list itself (`192.168.10.15 192.168.10.1 fd9c:bcf1:429a::15`) is
Ansible-provisioned and was left exactly as it is. **The standing lesson for the tooling:** a
`Name or service not known` from a Yuvomi tool is a DNS failure on *this host* until proven
otherwise, and the check that separates it from a real outage is one direct query against
`192.168.10.15`. Worth noting that the fallback ordering makes this recur: as long as the
Fritz!Box is second in the list, any blip on `.15` parks resolution on a server that answers
authoritatively-wrong for the lab's own names.

## [2026-12-17] session | Workout B, third full B session

**session** — Workout B logged live, all seven slots plus the week's easy cardio. 1 h 30 min
lifting (chores.py, `reported`), the longest on file; the overhead was a new machine identified
and ramped from zero, two stacks re-measured mid-session, and two machines occupied at their
rotation point. He pulled the three cable-tower slots to the front, his choice.

Results: Hip Thrust Machine ramp 25/40/55/70 then 5/8/**12** @ 75 kg (`form`); Shoulder Press
8/8/**7** @ 20 kg (`failure`); MTS Latzug 10/10/**12** @ 30 kg per side (`failure`); Leg Curl
15/15/**16** @ 20 kg per leg (`form`); Cable Curl 15/**14** @ 16.25 kg (`failure`); Face Pull
15/**21** @ 12.5 kg (`failure`); Pallof Press 15/15/15 @ 12.5 kg per side. Cardio: 25 min
treadmill, five 5-min segments, mean HR 116, every segment under the 129 ceiling — W51 at 1 of 2.

**First full rotation under the AMRAP rule adopted 2026-12-15, and it worked.** Six of seven final
sets carried a stop reason and five were real limits; the rep counts alone read *too light*
(face pull, hip thrust), *exactly spent* (leg curl, shoulder press) and *closed and slightly light*
(latzug). No RPE was asked for or needed. The open item's stated failure mode — stop reasons going
uncollected the way RPE did — did not materialise on its first full test.

**decision** — **The hinge slot is filled and measured.** The hip thrust machine is a **Gym 80
"Booty Optimizer"**, **selectorised with 5 kg steps over 5–105 kg** — he reported it as
plate-loaded and a stack photo corrected that within the minute. `increment_kg` 5.0 from
measurement, not inherited. The make arrived after the rows were logged, so the series key stays
`Hip Thrust Machine (Booty Optimizer)`. Baseline 75 kg, but **the ramp found no limit** — every
step was stopped at the prescribed five reps by choice — so 75 kg is a floor, and set 3's 12 reps
at a form limit is the slot's only measurement. Next B **90 kg**, sized from the AMRAP.

**decision** — **The vertical pull moves off the MTS latzug from the next B session**, his call,
on availability: the gym has one MTS and four fixed stations, and it was occupied at its rotation
point in two of three B sessions. Same argument as the 2026-12-11 pushdown switch — a machine he
can only sometimes get forks the series repeatedly. Its own advantage, independent stacks exposing
asymmetry, has never been used because he reports one aggregate figure per set. Ramps a new
baseline; 30 kg per side does not carry across and rows to 2026-12-17 are a closed segment.

**correction** — **The cable towers' increment was wrong in the registry and in `plan.json`, and
had never been measured.** Recorded as 1.25 kg since 2026-12-05; actually **2.5 kg pin steps off a
1.25 kg first plate, plus two 0.625 kg add-ons**, so the smallest real step is **0.625 kg**. Found
only because a prescribed 12.5 kg landed between pins. It survived six weeks because every load
ever logged on these slots sits on the pin grid, so a finer assumed step produced reachable
numbers every time. Two general lessons recorded on the page: a stack photo answers the *pin*
steps and says nothing about *add-ons*, which hang on the selector rod out of frame — ask for both,
or a "measured" increment is half an assumption; and an increment is confirmed only once a load
*between* two pins has actually been set. Corrected for the curl, face pull and Pallof slots; the
pushdown tower is still unidentified and keeps its assumed figure.

**resolved** — **The Gym 80 standing leg curl has no add-on weights.** Open since 2026-12-07,
asked three times, unanswerable from the 2026-12-14 photo (mesh guard); he checked the machine.
Consequence: the slot closed its range at 15/15/16 and the only available step is 20 → 25 kg
(+25 %), the jump that collapsed to 8 reps on 2026-12-07. Recommended, **not applied, his
decision**: extend the range to 10–20 at 20 kg, exactly as the lateral raise was handled on
2026-12-15 under an identical constraint.

**resolved** — **The 2026-12-13 MTS Latzug contradiction is settled by evidence, not
reinterpretation.** That session logged 10 reps at RPE 9 and then 8 reps at RPE 8 — a shorter set
reported as easier — and the page left both readings standing. Today, same load and identical sets
1–2, the final set went to **12 at genuine failure**. So 2026-12-13's 8 was a form stop with real
capacity left; the load was never the obstacle. The 32.5 kg per side, proposed and withdrawn twice
before, is now earned on a found limit. Understated if anything: this slot ran last of seven, on
biceps already worked by the curl.

**open** — **Does the Pallof press train the trunk or the arms?** He reported feeling it largely
in the shoulders, which is the signature of the arms pressing rather than the trunk resisting
rotation — the same failure mode that retired the captain's chair on 2026-12-15, in a different
movement. A four-point cue was given between sets 2 and 3; whether it was applied on set 3 is
unreported, as is set 3's stop reason. The progression call is **deferred** rather than taken:
three sessions of identical 15s may measure the arm-driven version. His follow-up question —
whether a guided machine would suit the slot better — has a flat answer: **no machine in this gym
trains anti-rotation**; a rotary torso machine trains loaded rotation, the opposite movement, and
the ab crunch machine is anti-extension and forbidden here since 2026-12-07.

**correction** — **A duplicate JSON key in `plan.json` was silently discarding a plan edit.** The
hinge slot carried two `increment_kg` keys, left from the 2026-12-15 edit that inserted its
`pending` block. JSON takes the last one, so setting the first to 5.0 parsed cleanly, showed the
intended change in the diff, and read back as `null` — the tool would have kept prescribing
*"hold and measure the increment first"* for a machine just measured. Caught by parsing the file
rather than reading the diff, which is the only check that distinguishes the two.

**Two reporting corrections worth keeping.** A latzug set reported at 20 kg against a slot standing
at 30 since 2026-12-07 was **queried rather than logged** — he confirmed a typo, and written as
given the row would have read as a deliberate deload forever. And the cardio arrived as
"5 / 10 / 15 / 20 / 25 min", which is a **cumulative treadmill clock, not five durations**:
25 minutes total, not 75, read as cumulative and flagged in the same turn.

Files: `areas/Training plan.md` (new session section, registry rows, granularity table, open
items), `data/training/plan.json` (hinge slot exercise + increment, three cable increments, four
equipment settings entries), `data/training/sessions.csv` (18 rows), `data/chores/durations.csv`
(1 row), Yuvomi `/health/activities` (5 cardio segments), `raw/assets/` (3 photos).

## [2026-12-17] decision | Recap decisions: leg curl range, hip thrust limiter, rotary torso machine

**decision** — **The standing leg curl's rep range is extended to 10–20 at 20 kg per leg**, his
agreement at the recap, and applied to `plan.json`. The slot closed its old range at 15/15/16 with
the AMRAP at a form limit, so the rule prescribed a step — but the machine has no add-ons and the
only one available is 20 → 25 kg, +25 %, the jump that collapsed to 8 reps on 2026-12-07. Same
constraint and same answer as the lateral raise on 2026-12-15. Climb all three sets to 20, then
take the 5 kg and expect a fall to ~10–12. A property of this machine's stack, not a general
change. The dashboard now prescribes "aim for 17" instead of a +25 % step.

**resolved, and it changes a reading rather than confirming one** — **The hip thrust AMRAP ended
because the lower back took over**, he reported at the recap when asked what gave way at rep 12.
The row's own note had flagged this as the one answer that would change its interpretation, so the
caveat is now confirmed instead of hypothetical. 12 reps therefore measures **position control
under fatigue, not glute capacity**, and the rep-to-load extrapolation does not hold on it. The
row stands — a lumbar takeover at the end of a long AMRAP is the expected form stop on a hip
thrust, and 12 against a 5–8 target still says the load is light.

**open** — **Is the hip thrust slot position-limited the way the pull-through was?** The 90 kg
prescription becomes a **test with a prediction written before the load is lifted**: ~12 reps again
means the limiter is position (the pull-through's exact signature — two AMRAPs at 26.25 and
31.25 kg both returning 12), while 6–8 with the position holding means it is force and the baseline
was simply low. Two setup faults are the likelier cause and are applied first, being cheaper than
any load change: feet too close to the hips (shins must be vertical **at lockout**, so the feet sit
further forward than feels natural) and chasing height at the top, which produces lumbar
hyperextension rather than hip extension — the lockout is a neutral pelvis with ribs down. The
AMRAP stop criterion is tightened: **end at the first compensated rep**, not after several, because
a count containing three compensated reps measures neither capacity nor position.

**open** — **He asked whether a seated rotary torso machine would suit the Pallof slot.** It does
not, and it is the sharper version of the ab-crunch error because it looks like a direct fit: it
loads the obliques and it is guided, but it **produces** rotation under load where the slot exists
to **resist** it, so adopting it would leave anti-rotation trained nowhere in the plan. A second
argument — that the lumbar spine has little available rotation, most trunk rotation being thoracic,
so a pelvis-fixed rotation machine concentrates load where least of it is designed to happen — is
recorded as a **caveat, not a finding**: this page has not researched it, and it would be
researched properly before he adopted the machine. It would be an addition at most, never a
replacement for this slot.

**The Pallof decision order is: test the cue first.** One session with it deliberately applied says
whether the shoulder dominance survives, and that experiment has not been run — the cue arrived
between sets 2 and 3 of 2026-12-17 and whether he used it on set 3 is unreported. If it survives,
the fallback is the **suitcase carry**, already listed as this slot's substitute, genuinely
anti-rotation, and structurally immune to the failure mode because the arms only hold a dumbbell
and cannot press. Price: metres per side, a separate series sharing no loads with the Pallof press.

Files: `areas/Training plan.md`, `data/training/plan.json` (leg curl reps 10–20),
`data/training/sessions.csv` (hip thrust set 3 note amended through `training.py amend`).

## [2026-12-17] query | If the training continues as it is, what results are to be expected?
Answer: roughly 2-4 kg of muscle over six months IF adherence reaches 3x/week - and the current
data cannot carry an extrapolation at all. Filed as
[[Expected results if the current training continues]], linked from [[index]], [[Training plan]]
and [[Fitness and health]].
Data basis stated rather than assumed: 6 sessions in 13 days (2026-12-05 -> 2026-12-17), 114 sets,
13 bodyweight readings, 13 protein days. The plan's own gate - no progress claims for the first
3-4 weeks, because genuine adaptation and improving effort calibration look identical in the data -
is NOT satisfied yet, so the page is an expectation with its reasoning attached, not a measurement.
Separated real adaptation from calibration catching up, which is the substance of the answer:
more reps at an unchanged load with the final set at a real limit is the honest signal, and three
slots show it (shoulder press 5/5/4 -> 8/8/7 at 20 kg, latzug 5/10/10 -> 10/10/12 at 30 kg per
side, leg curl -> 15/15/16 at 20 kg per leg). The shoulder press result is UNDERSTATED by the
ordering: it ran sixth of seven on 2026-12-17 where 2026-12-13 had it second. Against that, the
coming large jumps on leg press (100 kg), hip thrust (90 kg) and face pull (15 kg) are loads that
had never been tested against a limit - they will look like rapid progress and mean almost nothing
about him. Restated that e1RM must not be quoted here (141 kg on the leg press is Epley applied to
a 23-rep set).
Expected rate from [[Resistance training evidence for beginners]]: ~0.5-1 kg muscle/month decaying,
lower half of the novice range for his mid-thirties, qualified by [[Bouldering]] - this is a change
of modality, so visible change should arrive first in legs, shoulders and chest.
THE THREE DECIDING VARIABLES, all currently below target: adherence 2.0 sessions/week (W49 1,
W50 3, W51 2 with the week still open) - the dominant lever, and a sustained 2x/week lands at
roughly two thirds of the band; protein at the band floor (W50 131 g/day against 132-164, W51
140 against 132-165) with 41 of 59 meals guessed or estimated, so the real figure is probably
lower rather than higher; and bodyweight, which is still noise.
CORRECTION WORTH KEEPING, checked in code rather than asserted: the report's `trend ~+0.77 kg/week`
must not be extrapolated. Mean day-to-day swing is 0.81 kg (max 2.40). An OLS fit over all 13 daily
readings gives +0.86 kg/week; over the last 7 days alone, -1.90 kg/week. Those annualise to +20 kg
and -50 kg over six months, which is the proof that neither is a trend. What the data supports:
first-five-days mean 81.3 kg, last-five mean 82.3 kg. At two weeks, glycogen, water and the
2026-11-14 cessation are likelier than tissue. Flagged that this becomes the KEY figure in 4-6
weeks: a settled rate above ~+0.3-0.4 kg/week means the surplus is outrunning muscle accrual and
the remainder is fat.
The page's purpose is the prediction itself: dated checkpoints (2027-01-30 at 8 weeks, the 8-12
week template reassessment to 2027-02-27, 2027-06-05 at six months) and an explicit list of what
would falsify it, so a later session checks the expectation against the series instead of
re-deriving it. Same device as the hip thrust limiter prediction on [[Training plan]].
Open: no body-composition measurement exists in this vault, so "2-4 kg of muscle" can never be
directly verified here - only inferred from bodyweight trend plus strength progression. Whether to
close that is his call and is NOT recorded as a gap in the plan.
Files: `queries/Expected results if the current training continues.md` (new), `index.md`,
`areas/Training plan.md`, `areas/Fitness and health.md`. No data or tooling changed.

## [2026-12-17] decision | Protein tracking continues with no end date
His call, reversing the time-box that this vault had been carrying since 2026-12-05 and that would
have expired on 2026-12-19/26: "Ich wuerde das tracking einfach wie gehabt fortsetzen ohne
Enddatum. Das kostet mich nicht all zu viel, und es hilft mir bei der Ernaehrung."
WHAT CHANGED AND WHY THE PREMISE DIED, so nobody re-imposes the window: the original rule read
"time-boxed by intent - two to three weeks should answer the question", and its reasoning was that
a long series of guessed numbers mostly measures his estimating error. That reasoning assumed the
series existed to ANSWER A BOUNDED QUESTION (roughly: does he land near 130 g or near 80 g). He
states a different purpose - it steers his eating day to day - and that purpose does not expire.
A soft-provenance series is also an argument for improving row provenance, not for stopping
collection. The surviving half of the old caveat is kept in place on the page: read the weekly
average, and `guessed` rows stay labelled so a soft series cannot read as precise.
Revised IN PLACE on `areas/Fitness and health.md` rather than appended under the superseded rule,
per the schema's rule on changed standing decisions. No cron prompt encoded the time-box (checked),
and memory did not carry it, so those two legs needed no change.
Files: `areas/Fitness and health.md`.

## [2026-12-17] decision | Waist, resting HR and monthly progress photos are now tracked
His request, following the two questions he asked about optimising the plan after three months and
what else is worth measuring. All three close a gap NAMED THE SAME DAY on
[[Expected results if the current training continues]]: bodyweight alone cannot separate muscle
from fat, so that page's own 2-4 kg six-month claim had no way of being checked. The open question
is now closed on that page, and its bodyweight falsifier upgraded from inferred to measurable.
WAIST, weekly - the other half of the bodyweight reading. Weight up with the waist flat is the
intended outcome; both rising means the surplus outran what can be built.
RESTING HR, weekly - the cheapest objective evidence that training is working, and the only new
metric with a comparison point ALREADY ON FILE: 78 bpm from [[Leistungsdiagnostik KIT IfSS 2025]]
(2025-09-09). Also tracks post-cessation recovery and bridges to a lab retest no earlier than
2027-05-15. Read off the watch and reported in chat - no pipeline, which is exactly the honest
alternative [[Local wearable data capture]] already recommended, and that project stays parked.
PHOTOS, MONTHLY - frequency derived, not preferred: at ~0.25-0.5 kg of muscle per month a week's
change is smaller than the difference between two camera angles, so weekly photos would repeat the
error of reading a slope off thirteen daily bodyweight readings. The protocol IS the measurement
(morning before eating, same place and light and distance, front/side/back, relaxed not braced,
compared across months). This reverses the 2026-12-04 exclusion of photo tracking, which was taken
to keep the habit cheap.
NOT ADOPTED, each for a stated reason: wearable energy expenditure (>30 % error across brands) and
sleep stages (~60-75 % agreement with polysomnography) - both already rejected per metric on
[[Local wearable data capture]]; and soreness, which the plan has never treated as a progress
signal.
Files: `areas/Fitness and health.md` (new section + reversal + new open question),
`areas/Training plan.md` (What to watch),
`queries/Expected results if the current training continues.md` (open question closed), `AGENTS.md`.

## [2026-12-17] tooling | training.py gains `waist` and `rhr`; a self-test caught a contradicting trend
Both series live in Yuvomi `/health/vitals` under a free-text `type`. PREMISE VERIFIED BEFORE
BUILDING rather than assumed: the POST body schema was read off the live OpenAPI document and
`type` is a plain string with maxLength 50 and no enum, so neither series needed a Yuvomi schema
change. `visibility` was checked too - the server defaults to "private", which is what all 13
bodyweight rows already carry, so a body measurement is not published to the household; the writer
deliberately does not send the field.
NO `confidence` COLUMN, deliberately and unlike protein: each row is one instrument reading, the
same choice bodyweight already makes. What varies is HOW it was taken, so that rides as a note tag
-`[site: navel|narrowest]` and `[source: watch|manual]`. A waist at the navel and at the narrowest
point differ by centimetres; a watch's overnight minimum is not a hand-counted pulse.
DEFECT FOUND BY THE TOOL'S OWN TEST, before a single real row existed: the first version warned
that a series mixed `site` values AND PRINTED THE TREND UNDERNEATH ANYWAY. That is the worse of
the two failures, because a reader takes the number over the caveat beside it. Now a mixed series
gets NO direction at all, on both surfaces (the logging command and `report`). A trend also needs
4 readings - these are weekly, so charts.py's 5-observations-over-6-days gate does not transfer.
TESTED AGAINST THROWAWAY TYPES (`_t_waist`, `_t_rhr`), never the real series: range refusal,
duplicate refusal, baseline message, the 4-reading gate, the outlier flag, the mixed-tag
suppression, amend of both value and tag with read-back from the store, and --dry-run writing
nothing. All 16 test rows deleted afterwards and the store verified back to 13 weight rows.
OUTAGE BEHAVIOUR verified on EVERY surface by pointing YUVOMI_BASE at a dead port, not just one:
`waist`, `rhr`, `report` and `amend` all exit 4 and say the series are UNKNOWN. The shared message
said "Weight/cardio live in Yuvomi" and was now incomplete, so it names all four series and states
that strength sets are a local CSV and unaffected.
Regression-checked: `report`, `amend --series weight --dry-run`, and dashboard `next`/`overview`/
`html` all still exit 0. No existing row shape changed, so no renderer could meet a value it was
not written for.
Files: `/workspace/tools/training.py`, `/workspace/tools/yuvomi_health.py` (not a git repo).

## [2026-12-18] decision | Progress photos live in Immich, not in the vault repo

Keven's answer to the storage question opened 2026-12-17 when he decided to take monthly progress
photos. His phone already syncs its camera roll to Immich on the media VM, so the photo series
needs no new habit, no new directory and no per-month decision.

THE RULE: the vault records the date, the protocol actually used, and the ORIGINAL FILENAMES
(Immich searches on those). No image bytes, no thumbnails, no copies. Same split the vault already
runs with Yuvomi - the external system owns the artefact, the vault owns the reasoning about it.

WHY NOT raw/assets/: `raw/` is immutable by rule and git history cannot be pruned after a push, so
committing a recurring, permanent body series would have been irreversible and would land on every
clone (phones, laptops). This was never a privacy question - the repo is private and the schema
allows sensitive content - it was a permanence question, and Immich removes it entirely.

FIRST SET LOGGED 2026-12-18, 08:23-08:24 (EXIF checked, not assumed - all eight within 65 s),
bodyweight 81.2 kg the same morning. Files IMG_20261218_082300190.jpg .. IMG_20261218_082405444.jpg.

THE EXECUTED PROTOCOL IS WIDER THAN THE WRITTEN ONE AND THE WIDER ONE IS NOW THE STANDARD: four
angles (front, both sides, back) in two states (relaxed and braced), i.e. eight shots, against the
three relaxed shots specified 2026-12-17. Braced shots do not measure body composition - a flexed
photo measures the flex - but they are reproducible, so they are kept as a SECOND, SEPARATE
series. Compare relaxed to relaxed and braced to braced, never across the two.

NEW OPEN QUESTION, stated rather than left to be discovered: this agent CANNOT SEE the photos.
Immich answers from the Hermes VM (https://immich.iwansky.dev, v3.4.2, /api/server/version
verified 2026-12-18) but every data endpoint is authenticated and no API key exists. So the
month-to-month comparison - the entire point of the series - and even confirming a set synced are
his to do by eye until a read-scoped key lands in $HERMES_HOME/.env. No key goes in the vault.

Files: `areas/Fitness and health.md`.

## [2026-12-18] decision | Immich read access provisioned and verified; album is a convention, not a boundary

Keven created an Immich API key the same day the storage question was answered. Held as
`IMMICH_API_KEY` in `$HERMES_HOME/.env`, never in the vault. Album: `Body Progression`,
id `9ae84ed3-bf8c-4a8c-ae94-ea96eadf21ab`.

VERIFIED END TO END, not assumed: `POST /search/metadata` with `albumIds` (7 items), the same
search by `originalFileName` (9 items), `GET /assets/:id/thumbnail?size=thumbnail` (6.7 KB),
`?size=preview` (161 KB) and `GET /assets/:id/original` (1.3 MB) all answer 200 - and the fetched
preview was looked at and identified as the correct frame (front, relaxed). A 200 on a metadata
call would not have proven the pixels were reachable, which is why the image was actually opened.

THE KEY'S REACH IS THE WHOLE LIBRARY, NOT THE ALBUM. Immich permissions are user-scoped and none
of them restricts to an album, so a bare `/search/metadata` returns his entire account - the probe
saw two assets from that day that are not in the album. The album is therefore a CONVENTION this
agent follows, not a boundary the server enforces: ALWAYS pass `albumIds`, never a bare search.
A shared link (`x-immich-share-key`) is the only mechanism that would enforce it; it was offered
as the alternative and not taken. Stated here so a later session does not read the album id as a
security property.

FINDING, LEFT AS FOUND: the 2026-12-18 set is in the album SEVEN of EIGHT -
`IMG_20261218_082341003.jpg` (08:23:42, fifth by timestamp = front braced) is in the library but
not in the album. It synced; it was not added. Adding it is a write on his record, so it is an
open question rather than a fix. The transferable point: "it synced" and "it is in the album" are
different facts, and only the second is what a comparison reads - so a set's count is checked
against the ALBUM, never the library.

Files: `areas/Fitness and health.md`.

## [2026-12-18] note | First photo set complete in the album: 8 of 8

Keven added `IMG_20261218_082341003.jpg` (front braced) to `Body Progression` after it was
reported missing. Verified by reading the album back, not from his report: `assetCount` 8 and all
eight ids returned by `POST /search/metadata` with `albumIds`. The baseline set is complete and
the open question raised a few hours earlier is closed.

The rule it produced stays: a set's count is checked against the ALBUM, never the library,
because "it synced" and "it is in the album" are different facts and only the second is what a
comparison reads.

Files: `areas/Fitness and health.md`.

## [2026-12-18] ingest | Home lab repository refreshed: 7464bed -> 00203f6
Pulled `/workspace/homelab` on request (`git pull --ff-only`, fast-forward, read-only clone
unchanged). **26 new commits, PRs #5-#30** — the repository roughly doubled: 87 files / 8,548 lines
/ 77 commits at `7464bed`, now **114 files / 16,451 lines / 103 commits**. Two deliberate sequences
plus two smaller changes.

**Secret scan at `00203f6`: clean, tree and full history** — and this was the one worth running. 575
added lines match the credential keyword pattern because the diff *is* a secrets feature; every
match is a key name, a `pass://` reference, a `${VAR}`, a grep pattern, README prose, a doc
placeholder (`pst_...::...`) or a test sentinel (`sample-not-a-key`, `from-a-new-build`). No
credential value. `backup-recipients.txt` is tracked on purpose and holds a *public* key; the
Proton Pass Share/Item IDs in `secret_refs` are addresses, not credentials.

**The two sequences, each now its own concept page:**

- **[[Home lab secret management]]** (#7-#16) — nine secrets moved from interactive prompts to
  Proton Pass, one per release. The control machine reads with `pass-cli`; nodes never get the tool
  or the token. A build **compares and never rewrites**: missing -> written, equal -> `changed=0`,
  different -> stop with nothing changed. Each secret was *adopted in place*, so the switching
  release changed no file on a live node. The instructive commit is `24820c9`, which noticed its own
  error message was dangerous — "delete the `KEY=` line to take the value from Proton Pass" destroys
  data for a key that *decrypts* rather than authenticates, so `secret_state_bound` now inverts the
  message to "the node is right, correct the item" for the three such keys.
- **[[Home lab backup encryption]]** (#17-#30) — every archive now encrypted with age to public keys
  only, rolled out `plain` -> `dual` -> `enc` one archive per release, **with a restore drill
  required to pass while the folder sat in `dual`**. All 14 media archives, orga's
  decklotus/stack/traefik and the hermes VM image are `enc`; orga's `yuvomi` stays plaintext because
  the app encrypts its own database. Five new drills, 1,734 lines of secret scenarios alone.

**A recorded finding closed — with exactly the fix this vault recommended.**
[[Home lab open questions]] 23 (the Jellyfin Webhook plugin's config in no backup) named the fix as
widening the backup to the whole `plugins/configurations` directory; `df6ee9c` does exactly that as
a new `jellyfin-plugins` step. Raised 2026-12-11, closed within a week. The inferred half of that
finding — the exact `Jellyfin.Plugin.Webhook.xml` filename — is confirmed by the repo's own test
fixture. First time a review finding from these pages has been independently fixed upstream.

**New findings 25-29.** 25 is the highest-consequence item on the page alongside the single-NAS
finding: **Proton Pass is now the keystone of every recovery path.** The single age identity is "in
Proton Pass, and nowhere else" (the repo's words), the nine must-not-lose secrets come from the same
account, and orga's `stack` archive — which holds the second copy of Yuvomi's database key — is
itself encrypted to that identity. The README names the remedy (a second identity kept offline, one
`age-keygen` run plus one line in `backup-recipients.txt`) and **it has not been done**. Also: 26
plaintext archives linger until retention clears them; 27 a broken recipients file stops the night's
backup for every `enc` folder; 28 the release-tag step is documented but **zero tags exist on the
remote** across 103 commits (harmless — the deploy guard compares the commit, not a tag — so it
costs traceability only); 29 restore drills now have real household side effects, and the orga
rebuild drill handles its own by dropping the throwaway VM's container egress with nftables before
Docker is installed, so a restored family planner cannot push reminders or sync calendars.

**Bearing on this agent:** the [[Hermes VM]]'s nightly image is now `enc`, so the documented
`qmrestore` straight off the NAS no longer works — an encrypted image must first come back to pve's
disk via `image-fetch.sh`, which needs the identity. Only the **two plaintext days on pve's own
disk** are restorable without Proton Pass. The vault's own git remote remains the reason this
agent's knowledge does not depend on the image.

**Deployed on the repo's testimony, not a probe.** Every rung's commit body states its drill passed
and that live nodes already held the store's values. None of it is checkable from this VM — the
archives, the hook and the identity live on pve, the nodes and the control machine, and this clone
has no SSH key to any of them. Recorded as attested-in-git, explicitly weaker than the live ntfy
health probe of 2026-12-11.

Pages touched: [[Home lab secret management]] (new), [[Home lab backup encryption]] (new),
[[Home lab repository]] (new SHA, counts, changes-since table, secret-scan note, the tag drift),
[[Home lab]] (secrets section rewritten, encryption added to backups, the NAS finding's new
sibling), [[Home lab decisions]] (two new decisions), [[Home lab open questions]] (23 closed, 25-29
added, finding 1 cross-referenced, two new questions for Keven), [[Hermes VM]] (image encryption and
what it does to recovery), [[Media VM]] (jellyfin-plugins, all 14 archives enc, checklist shortened),
[[Yuvomi]] (the database key's move, the compare-only handling), [[ntfy]] (PVE config converged,
`lab-updates`, storage fill check, finding 23 struck through), `index.md`.

## [2026-12-18] query | Self-hosted YouTube frontends for the home lab
Filed [[Self-hosted YouTube frontends for the home lab]]; linked from index.md and [[Media VM]].
Keven asked for the options and their trade-offs so he can decide; nothing is decided. Findings:
Invidious + its now-mandatory `invidious-companion` is the only maintained live frontend (dated
SHA tags on quay, so pinnable), at the cost of a documented hourly restart and a companion that
ships as rolling master. Piped is ruled out — Piped-Backend's last commit is 2026-05-29 and the
NewPipeExtractor fix PR #895 has been open since October. ViewTube has had no release since
2024-08-27; Hyperpipe is archived. The archiver class (Pinchflat-NGX, Tube Archivist, TubeSync)
fits the existing Jellyfin stack better and survives extraction breaking, because the files remain.
Measured the gate rather than assuming it: an anonymous watch-page request from the hermes VM over
the household's residential line returned playabilityStatus OK with direct googlevideo URLs, so the
IP is not blacklisted today — one request, not proof of a loaded instance. Three open questions
carried on the page, the first being which of the three wants is actually his.

## [2026-12-19] correction | The Hauchgenuss Kräuter slice weight was measured by emptying the pack

Keven reported six more slices of the Rügenwalder *Veganer Hauchgenuss Mediterrane Kräuter* at
breakfast and added that the pack was now empty. With the six slices of 2026-12-18 that is **12
slices out of a declared 70 g**, so one slice is **5.83 g**, not the 7 g the registry carried.

The 7 g came from his own count of *10 slices in the pack* on 2026-12-18, which at the time settled
which of Fddb's three contributor readings (6, 6.2, 7 g) applied. The consumption audit supersedes
it: it rests on the pack's declared net weight plus two portion counts of his, where the count
rested on counting stacked thin slices. The 12-18 reasoning is left standing in that row's note —
it records what was known that day.

Consequences, all applied today: `data/nutrition/foods.json` → `typical_serving` rewritten with the
audit and its caveat; the **2026-12-18 breakfast row amended 58.2 g → 56.1 g protein** (salami
42 g → 35 g), which leaves that day at 153 g, still inside its 131–164 g band; today's breakfast
logged with 35 g of salami from the start.

**Caveat kept on the entry:** 5.83 g sits just *below* all three Fddb readings, so thickness
probably varies within a pack. The arithmetic is to be re-run when the next pack empties rather
than treating 5.83 g as exact.

## [2026-12-19] correction | The generic 'Salami' pantry line IS his vegan cold cut

Keven corrected a standing assumption at 11:33: the 70 g Hauchgenuss pack he emptied today **came
off the pantry**. On 2026-12-16 he had said his vegan cold cuts are not in there, which is why the
2026-12-16 and 2026-12-19 breakfast rows both recorded *no pantry decrement* and why the
`Salami` line was flagged to him as a possible near-duplicate instead.

**The rule that follows is broader than the one row:** the generic `Salami` (batch 3) and
`Geflügelaufschnitt` (batch 4) lines sit under **Fleisch & Fisch**, which is how they were filed,
not what they are — he is vegetarian and those lines are his Rügenwalder vegan cold cuts. A future
report of either therefore *does* call for a decrement, and the meat category must not be read as
evidence against it.

Applied: batch 3 decremented **2 → 1**, read back by GET; the 2026-12-19 breakfast note's
`NO PANTRY DECREMENT` paragraph replaced in place with the correction and the standing rule. The
2026-12-16 rows are left as written — they record what was known then.

## [2026-12-19] journal | Breakfast, two coffees and the last Grießpudding

Logged to Yuvomi today, all on his report: bodyweight 81.2 kg; breakfast 48.2 g protein / 884 kcal
(`guessed` — the hummus is his own recipe and its quantities are **still** not supplied, open since
2026-12-12); a `snack` of the Dr. Oetker 400 g High Protein Grießpudding at 30 g `tracked`; and two
coffees at 250 ml each on the hydration series.

**The pudding's identity is carried, not restated.** He named only "High Protein Griespudding", and
it is read as the Dr. Oetker tub he confirmed on 2026-12-16 because it comes off the same pantry
line (batch 17) whose quantity has only gone **down** since — 3 → 2 → 1 → 0 with this row. No
replenishment broke the chain. Set to **zero rather than deleted**: a zero line is what a shopping
list is built from. If it was in fact the EDEKA 200 g cup, the row is 14 g rather than 30 g.

**The second coffee carries no plant drink.** He named the vly in the breakfast coffee and said
nothing about this one, so it is deliberately absent rather than inherited from the habit — a
~40 ml splash would be 0.8 g protein and 18 kcal. Its clock (11:33) is the report time, not an hour
he gave, so the day's distribution statistics inherit that assumption.

Day stands at 78 g against a 131–164 g band, 500 ml of 2000–2500 ml. Day is not over.

## [2026-12-19] correction | The second coffee did contain vly, and it needed its own row

He confirmed at 11:40 that the 11:33 coffee had vly in it after all. The row had been logged
without it on the standing rule that a habitual component he does not mention is absent — correct
procedure, and the correction is what the rule is designed to make cheap.

**It became its own `coffee` meal row rather than an addition to breakfast**, which is new in this
series: every earlier vly-in-coffee (12-17, 12-18, today's breakfast, and the porridge rows before
them) rode on the meal row of the meal it accompanied, but this coffee accompanied nothing. Folding
it into the breakfast row would have recorded a component of a meal already finished and misdated
the intake by 19 minutes. 0.8 g protein, 18 kcal.

**Logged `estimated`, not `tracked`, although vly Barista is label-class:** he confirmed the
*component*, not the *pour*. The 40 ml is the registry's splash figure and therefore mine — 20–60 ml
spans 0.4–1.2 g protein — and an inherited amount costs a confidence class.

**Still pending:** the matching hydration row's note still says no vly was assumed. The amend was
composed but the approval prompt timed out, so it was not written and was not routed around. Two
rows of one intake therefore disagree about whether the component existed until that lands.

## [2026-12-19] note | Grießpudding on the shopping list

Pantry batch 17 hit zero with today's tub, so on his word the item went to the **Haushalt** list
(item 24, `Milchprodukte`, quantity 1), read back by GET. Deliberately generic, matching the pantry
line's own wording: the line names a thing rather than a product, and the Dr. Oetker identity that
today's nutrition row rests on came from his explicit confirmation on 2026-12-16, not from the
record. The next tub is a fresh batch, so that identity chain is broken and the brand is an open
question again when it is restocked.

## [2026-12-19] fix | The pending hydration-note amend landed

He authorised it, so the 11:33 coffee's hydration note no longer says that no vly was assumed: it
now records his 11:40 confirmation, points at the `coffee` meal row carrying the nutrients, and
states that the component was his and the 40 ml pour is still mine. The two rows of that one intake
agree again.

**No figure moved, and the note says so explicitly** — the vly is inside the 250 ml rather than on
top of it, so volume, factor and the `guessed` confidence all stand as first written. `amend`
printed an unchanged before/after diff for exactly that reason; `git diff --numstat` shows 1/1 on
`hydration.csv` and the file still holds 46 rows.

## [2026-12-19] journal | Third coffee, and the five-hour gap is an artefact

Reported at 16:40 as *Nochmal einen Kaffee mit Vly Barista* — both halves logged in one turn this
time: the nutrients as a `coffee 2` meal row (0.8 g protein, 18 kcal, `estimated`) and the 250 ml on
the hydration series. **He named the vly himself**, so unlike the 11:33 coffee the component was on
the row from the start rather than being corrected onto it afterwards. The amount is still mine —
40 ml is the registry's splash figure, 20–60 ml spans 0.4–1.2 g protein — which is what caps the row
at `estimated` despite vly Barista being label-class.

Labelled `coffee 2` because `coffee` already holds the 11:33 one. A separate occasion gets its own
label rather than forcing the duplicate guard, so the two stay distinguishable in the day view.

**The hydration report now prints "longest gap between drinks: ~5 h", and that is not an
observation.** Both clocks are report times he never gave, so the gap measures when he messaged, not
when he drank. Worth naming before a later session reads it as an afternoon without fluid: the
distribution statistics on this day describe the reporting.

Day stands at 80 g against 131–164 g, and 750 ml against 2000–2500 ml.

## [2026-12-19] journal | Kitchen tidied and cleaned; cooking moved to tomorrow

Created `journal/2026-12-19.md` — the day had no file yet. Two tasks ticked in Yuvomi on his word:
`Küche aufräumen` (61) and `Küche putzen` (62), completion ids 49 and 50, both 15:47 UTC. **Two
tasks rather than one** because the chore registry and the board both treat tidying and cleaning the
kitchen as separate jobs, and `data/chores/activities.json` exists precisely so those two are not
merged by their near-identical titles.

**No duration row was written.** He reported both as done with no times, and `Tidy the kitchen` and
`Clean the kitchen` still stand at **zero observations**, so the planner cannot price a Saturday
from them. An invented figure would be worse than the gap; one rough number from him would be the
first data point for each.

**Nothing in Yuvomi recorded cooking today, so nothing was re-dated.** The board holds no open
`Kochen` task (the last are 43 on 12-12 and 55 on 12-17, both done) and the meal plan's entries stop
at 2026-12-18 — the weeks of 12-21 onward are empty. So the postponement he reported is a statement
about his plans, not a record that moved. No task or meal-plan entry was created for tomorrow: the
dish is unknown, and creating one would put a record in the system of record the household never
entered.

**Pizza is a plan, not an intake** — Fabi's suggestion is recorded in his entry and nothing was
logged. It becomes a nutrition row only once he reports eating it, and then the operator's own
current menu is the record to resolve it against, not an aggregator's copy.

**Id space probed, not just listed:** 54 ids answer the archived listing and the 13 gaps (18–27,
65–67) are genuinely absent on a direct `GET /tasks/<id>`, so "no cooking task exists" rests on the
whole id space rather than on a filtered view.

**The completion dedup state file does not exist** — no pass has ever run, and absent is not empty.
Ids 49–50 reached the journal by hand today; a future pass resumes after 50 and must not bulk-import
41–48 into days already written.

## [2026-12-19] note | The week's meals planned in Yuvomi on his instruction

He named the dishes, so the plan written off as "nothing to re-date" an hour earlier was carried
forward instead. Three meal-plan entries, all `lunch`, all cooked by him, every one read back by
`GET`:

| id | date | title | recipe |
|---|---|---|---|
| 12 | 2026-12-20 | Veganes Cordon Bleu mit Spätzle in Champignon-Rahmsauce | — |
| 13 | 2026-12-22 | Indisches Butter Chicken | 8 |
| 14 | 2026-12-23 | Indisches Butter Chicken | 8 |

Plus two `Kochen` tasks: **65** due 12-20 and **66** due 12-21, the latter carrying
*"Butter Chicken (Rezept 8) vorkochen — wird ab Dienstag mittags gegessen"* in its description.
That field was re-read on the record rather than trusted from the creation response, since a
description is exactly the kind of field this API has silently dropped before.

**Three questions were put to him instead of inferred, because each one decides a record.** The
span of "ab Dienstag" (he chose two days, matching the 12-17/12-18 cook); the meal type (`lunch`,
as every earlier entry — the postponed cook is an *evening* job but the eating is midday); and
whether Monday's precooking earns its own task. Recipe 8's four servings are consistent with two
lunches but do not fix the span on their own, which is why guessing it would have been a record the
household never entered.

**The Cordon Bleu entry deliberately carries no `recipe_id`** — Yuvomi holds seven recipes and none
is a Cordon Bleu, so the entry is title-only. `data/nutrition/foods.json` has no entry for it or for
Spätzle in a cream sauce either, so tomorrow's lunch will need a registry entry or a stated portion
before it can be a row.

**Pizza was written nowhere.** Fabi's suggestion is a plan, not an intake. If he eats it, the
operator's own current menu is the record to resolve it against — not an aggregator's copy, which
goes stale by years and omits whole dishes.

## [2026-12-19] note | Cordon Bleu written up as recipe 9, brand-free on his instruction

He asked for a recipe with ingredients and instructions, scaled to 2 portions, naming the products
he intends to use. **Mid-research he said to leave the brands out** so the recipe works with
whatever vegan Cordon Bleu and chilled Spätzle are on the shelf — so the product lookup was dropped
from the recipe and the ingredients read generically.

Recipe **9**, 2 servings, `meal_types: [lunch, dinner]`, 10 ingredients, method in `notes` (7 steps,
1753 of 5000 characters). **Yuvomi's recipe schema has no instructions field** — `title`, `notes`,
`recipe_url`, `meal_types`, `image_data`, `servings`, `ingredients` and nothing else — so steps go
in `notes`, which is the only place they can live. Every existing recipe carries `notes: null` and
links a source URL instead, so this is the first recipe in the household's store with its method
written out.

The Cordon Bleu ingredient is filed under **Fleisch & Fisch**, following the household's own habit:
this morning established that their generic `Salami` and `Geflügelaufschnitt` pantry lines under
that category *are* vegan products.

**Plan reshaped in the same turn:** entry 12 moved 12-20 `lunch` → `dinner` and linked to recipe 9,
and a new entry **15** added for 12-21 `lunch`, noted as leftovers. That note is an inference with a
record behind it — no second `Kochen` task exists for the dish, so Monday lunch is not a cook.

**Two assumptions left in the recipe, both flagged to him** because he said he would correct it
later. The *2 Stück (ca. 200 g)*: the 200 g pack size is confirmed by a retailer listing and the
barcode record, but **no manufacturer page states the piece count**, and the barcode record's
`serving_size` is exactly `100 g`, which is the labelling reference portion rather than a piece — so
"2 pieces" is a plausible division, not a reading. And the sauce quantities are a household
proportion, not something he gave.

**The portion arithmetic does not close.** Two servings cover one meal for two people, while the
plan has two occasions and one cook. Either Sunday runs at double, or an occasion feeds one. Not
scaled, because he did not say.

**Worth noting for tomorrow:** `foods.json` has no entry for either product, and a registry entry
*needs* the brand the recipe deliberately drops, since composition is per SKU. The two artefacts
pull in opposite directions by design — the recipe is about repeatability, the registry about
identity.

## [2026-12-19] decision | Batch size lives on the meal entry, the recipe keeps its own serving unit

He cooks the Cordon Bleu **once at 4 portions for both occasions**, and asked explicitly that the
**recipe itself stay written for 2**. That resolves the open portion arithmetic from the note above,
and it settles a general question worth keeping:

**A recipe's `servings` is its unit of measure; the batch size is a property of the day it is
cooked.** So the multiplier goes on the meal-plan entries — entry 12 now reads *"Einmal 4 Portionen
gekocht, also doppeltes Rezept — die Hälfte davon ist Montag Mittag"*, entry 15 *"Reste vom
Sonntagabend — aus dem 4-Portionen-Ansatz (doppeltes Rezept)"* — and **recipe 9 was not touched**
(verified: `updated_at` still 16:01:12, `servings` 2, 10 ingredients). Scaling the recipe to 4 would
have destroyed the unit that every later cook and every nutrition row is expressed in, and it would
have made the planner's own portion count disagree with the next time he cooks it for two.

This matches how `data/nutrition/foods.json` already treats recipes: entries are per recipe with a
serving count, and a portion is a multiplier applied at read time. The Winter-Grain-Bowl is the
precedent — a 2-serving recipe cooked as a double batch on 2026-12-15, where each portion is x0.5.

**Consequence recorded now so Sunday is arithmetic rather than a fresh derivation:** the pot is
**x2 of recipe 9**, one portion is **x0.5** of it, and Monday's row carries Sunday's figures over
unchanged because it is the same batch. The portions logged then audit the stated yield of 4 as they
accumulate.

## [2026-12-19] session | Workout A (fourth full A), and a retired machine still being prescribed

**Workout A logged live, all seven slots, plus an extra easy cardio session.** First A session run
under the AMRAP rule adopted 2026-12-15: every one of the seven final sets carried a stop reason and
all seven were `failure`, where 2026-12-15's A rows carry none at all. Details and per-slot reasoning
on [[Training plan]].

What the session established, rather than what it logged:

- **Leg press 8/8/18 at 100 kg** — a second consecutive overshoot. +20 kg bought five fewer reps, the
  first usable load-to-reps slope this slot has produced. Staged again to 120 kg rather than
  extrapolating to the 130-150 kg the slope implies off two points. The e1RM the tool flagged as a PR
  (~160 kg) is arithmetic, not a measurement: Epley holds to roughly 12 reps.
- **Chest press 8/8/7 at failure, identical to 2026-12-15.** He chose to hold 47 kg over the offered
  per-set drop, which converted a reading into a test — rest was no longer available as a lever, and
  the shape recurred. 47 kg is at its three-set ceiling, and today's stop reason makes the 7 a
  measurement where 2026-12-15's could have been a floor. The set-3 drop to 44.5 kg is his call.
- **Seated row 10/10/10 at failure** — the cleanest progression close in the series: every set at the
  range top with the final set stopped at a real limit exactly there. 45 kg next A.
- **Calf raise 15/17 at failure.** Set 2 exceeding set 1 proves set 1 found no limit, which reads
  backwards: 2026-12-11's 15/15 and 2026-12-15's 15/14 are floors, so the 65 -> 70 kg step bought reps
  off an already-unlimiting load. Third instance of this blind spot after the leg press and the face
  pull, and all three were invisible until a real AMRAP ran.
- **Ab crunch machine identified, measured and baselined at 30 kg** — the slot's open question since
  2026-12-15. Stack 5-70 kg in 5 kg steps with no add-ons, confirmed at the machine; the photo
  answered the plates and only his answer closed the add-ons, which is the cable-tower lesson applied
  in advance. The ramp's first two steps were stopped at the prescribed reps and measured nothing;
  only 35 kg found a limit.

**decision — two cardio-only days per week, on days without lifting (his proposal).** Agreed, and the
reason is structural rather than preference: every lifting day in this plan is a leg day, so the
standing rule that the hard session belongs on a day without leg work is unsatisfiable inside the
current structure. That is why it was stretched on 2026-12-07 and why the hard session was owed again
all of W51. The easy session does not need its own day — under 129 bpm after lifting is active
recovery and has worked three times. Cost stated: five training days a week against a plan that names
adherence as the dominant variable, set against 3/3 in two consecutive weeks.

**correction accepted from him, recorded because the reply was wrong as stated.** The first answer
warned against putting the hard run on the day *before* a lifting day. He pointed out the rule governs
ordering within one day, and two separate days satisfy it either way. What survives is a watch item,
not a constraint: a threshold run the day before leaves calves and hamstrings fatigued, usually
recovered at ~24 h, and the leg numbers will show it if not.

**defect — `plan.json` was prescribing a machine he retired two days earlier.** His 2026-12-17
decision to leave the MTS latzug was written into the row notes and onto [[Training plan]], and the
mirror's `exercise` field still named it, so `next`, `overview` and the HTML all offered
"MTS Latzug -> 32.5 kg x 6-10 (up from 30 kg)" with B as the next session. Nothing was lifted on it,
as in the 2026-12-15 instance in the hinge slot. **Twice-confirmed now, so it is a pattern rather than
an incident: a retirement decided mid-session gets recorded faithfully in prose and dropped from the
mirror, because nothing fails when it is**, and the decision is days old before the slot comes round.
Fixed: `exercise` is `null`, the name moved to `exercise_retired`, `increment_kg` is `null` rather
than inheriting 2.5 kg, and the pending block carries the availability argument and the
closed-segment rule. All three read paths re-run and verified to render "pick the machine first".

**LT1 evidence, third consecutive observation.** Segment 4 ran at 6.5 km/h — above his measured LT1
pace of 6.3 — at HR 120 against an LT1 heart rate of 130. The 2025-09-09 test predates his cessation
by 14 months and reads as a floor; three observations is the point at which a retest is worth more
than a fourth note.

Files: `data/training/sessions.csv` (+19 rows), `data/training/plan.json` (B3 retired, A7 increment
measured, ab crunch registry entry), `areas/Training plan.md`, `raw/assets/2026-12-19-ab-crunch-machine.jpg`.
Cardio written to Yuvomi as five segments.

## [2026-12-19] note | Domino's dinner modelled; two registry entries, and a finding about vegan cheese

He ordered a **Cheesy-O Pasta** and a **Las Vega (Classic)**, both finished, nothing alongside.
Logged as one `dinner` row: 56.3 g protein, 1556 kcal, 8.55 g salt, `guessed`.

**Domino's Germany publishes allergens only** — their own Pflichtinformationen page carries a
per-dish PDF for every item and a nutrition table for none of the pizzas or pastas (only for
bought-in packaged desserts). So both dishes were modelled from components and registered under the
operator's name: `dominos las vega` and `dominos cheesyo pasta`, both `reference` class.

**The row is permanently guessed and no amend is offered.** Nothing was weighed and he confirmed the
boxes are already discarded, so unlike an open portion question this one can never be settled — the
figures stand as final rather than as improvable.

**His own wording settled the two terms that usually dominate a restaurant row.** *Las Vega* is the
**vegan** pizza and `las-vega.pdf` lists gluten, wheat, barley and soy but **no milk**, so the vegan
cheese is Domino's declaration rather than an inference — and *Las VegaS*, one letter away on the
menu, is the dairy-and-salami sibling. And **"Classic" is the SIZE at Domino's Germany**, ~25 cm
(Medium 28, Large 32), not a crust type, so the pizza's area was fixed by his report.

**The finding worth carrying: vegan pizza cheese has almost no protein.** Median **0.5 g/100 g**
across the German vegan-cheese category (range 0–3.2, n=9 after rejecting two internally
inconsistent records — one at 82 kcal against 22.5 g of fat, one at 0.004 g salt), against ~19–25 g
for mozzarella. On this pizza 90 g of cheese contributes 0.5 g of protein while the crust alone
carries 17 g. A vegan cheese pizza is not the protein source a dairy one is, and that is the kind of
thing that silently mis-reads a takeaway evening.

**The one unresolved term is the vegan salami's own protein, and the class refused to resolve it:**
OFF holds two German vegan salamis, at 5.7 and 36 g/100 g. Per the do-not-average rule that is not a
class, so no median was taken; the entry uses 29 g/100 g, where the two label-class vegan salamis
already in the registry sit (29 and 32). The whole Classic therefore spans **21–35 g** of protein
and is stored at 31.6.

**The pasta's `vegetarian` field is `null`, not `true`** — milk is declared, no coagulant is named
anywhere, and pizzeria cheese is made both ways. Conservative default, labelled as a default. It is
the one question here worth putting to the store, since it recurs.

Cross-check kept in the entry's source field: Fddb's contributor entry for the dairy sibling gives
204 kcal and 5.8 g protein/100 g against this model's 236 and 7.8 — same order, and unconfirmed, so
it corroborates rather than corrects.

**Also logged, and read back rather than assumed:** the Workout A session, 900 ml Holy Energy and
900 ml of water were written by a parallel session this evening. The shake (36 g) carries an
**inherited 30 g scoop** — he named the product and the 600 ml base but no powder amount — so it is
`estimated` rather than `tracked`. Day closes at **172 g, 2.10 g/kg**: above the 1.6–2.0 band but
inside its CI.

## [2026-12-20] decision | Material Design 3 is the vault dashboard's design system

Keven asked for a UX and design pass on the dashboard **following Material Design as the
guideline**. M3 (Material You) now governs it, dark scheme only, replacing the ad-hoc styling
rather than sitting beside it. Full account on [[Vault dashboard]]; the parts worth having here:

**The duplication is gone, which is the structural half.** `vaultdash/static/app.css` and
`dashboard.py` both defined `body`, `.card`, `.stat` and the table rules, under a comment asking
whoever edited one to keep the other in step. The stylesheet is now `tokens.css` (every M3
token), `base.css` (the components both surfaces share) and `shell.css` (app bar, navigation,
overview, journal); `assets.py` serves the three concatenated as `/static/app.css`, and
`dashboard.py` reads the first two off disk for its inlined and standalone output. One definition
of a colour, and no instruction to remember. `charts.py` lost its own palette too.

**Two token decisions.** M3 has no success or warning role, and this dashboard uses colour as a
*verdict* where that is load-bearing (the four nutrient states, the progression prescription, the
owed/met banners), so those are `--md-ext-*` with M3's own container/on-container structure — what
the spec prescribes for custom colours. And no icon font: the CSP has no `font-src` and the
service takes no dependencies, so icons are Material Symbols paths, inline SVG or `data:` URLs
used as CSS masks.

**The changes that were UX rather than paint**: a navigation bar at the bottom of a compact
window (the destinations are navigation items, *not* tabs — the Health page has its own tab row);
the overview's fixed 128px label column replaced by stacked list items, which is what was wrapping
"Strength this week" onto two lines beside its own value; sentence case throughout, since the M3
typescale has no all-caps style; 40dp calendar cells and navigation items, 48dp tabs and
expanders; M3 switches in place of 13px checkboxes; meaning carried by surface rather than by a
coloured left stripe; a skip link, one focus-ring treatment and `prefers-reduced-motion`.

**Verified, not assumed:** all three pages at 1280 and 390px, the standalone file from
`dashboard.py html`, the CSS-only tabs **with JavaScript disabled**, the charts (the risk there
was whether `var()` resolves in SVG presentation attributes — it does), the journal filters, and
23 colour pairs against WCAG, all passing AA with the lowest at 5.41:1. **The auth gate table on
the project page was re-run and is unchanged.** Not verified: anything on his actual phone, only
a 390px viewport.

**Found in passing, not fixed:** `mdlite.py` renders no Markdown tables, so the training tables
inside the 2026-12-07 journal entry show as raw pipes. Filed as an open question on the project
page.

## [2026-12-20] note | The training recaps are on the dashboard, summarised, at /sessions

Keven asked for his session recaps to be reachable on `vault.iwansky.dev` **in summarised
form**. New section `/sessions`, with one card per session and the full prose at
`/sessions/<date>`. Detail on [[Vault dashboard]]; the two decisions worth keeping:

**It selects from the prose, it does not rewrite it.** Each recap is a hand-written
`### Workout <A|B>, YYYY-MM-DD` section of [[Training plan]], and the card shows the parts that
already carry a summary: the heading's subtitle, the lead paragraph, the lift table, and the
`#### …` finding headings - which the recaps write as statements rather than labels, so the
list of them reads as the session's conclusions. A generated paraphrase would be a second
account of each session on a second surface, free to drift from the vault's. Selecting cannot
drift, and a recap with no findings (2026-12-13) simply shows none.

**The list of sessions comes from `data/training/sessions.csv`, never from the page.** Built
from the headings it would have shown four sessions and looked complete, when seven are logged:
the per-session write-ups start at 2026-12-13. The three earlier sessions render as outlined
cards with their set counts and "no write-up for this session", and the overview card carries
the same note. Set counts, lift counts and durations come from `data/`; the prose is never
parsed for a number.

**Three defects the second surface surfaced**, all pre-existing: `.badge.a` / `.badge.b` lived
in the Health-only stylesheet, so the workout badge rendered grey on the page whose whole
subject is which workout it was (moved to the shared layer - exactly the bug the three-layer
split exists to prevent, found by adding a consumer); headings inside rendered prose were
*smaller* than the body text they introduce, and were being out-shouted by the `**bold**` runs
in it, which is now fixed for the journal too; and `mdlite.render`'s `shift` had no lower clamp.
The lift table also reflows into one block per lift below 600px rather than scrolling sideways.

**A correction to yesterday's entry.** It recorded "`mdlite.py` does not render Markdown tables"
as a finding from the redesign pass. **That was wrong** - `mdlite` has had pipe-table support all
along, and the journal's three tables were verified rendering as real `<table>` elements in the
served HTML. The open question has been removed from the project page. A defect reported against
working code, which is the expensive direction to be wrong in.

Verified: all four pages at 1280 and 390px, the parser against the real page (7 sessions,
4 recaps, and the non-session heading *The hinge slot is being re-based* correctly not matched),
the Health badges after the stylesheet move, the CLI, the page **without JavaScript**, and the
gate - `/sessions` and `/sessions/<date>` 303 to `/login` unauthenticated, 404 for a date with
no session or a path-traversal attempt.

## [2026-12-20] decision | The session table closes every turn of a live training session

Keven's standing instruction, given today: **show the table of the day's training at the start of
the session and after every exchange, stating what is done and what is not.** He approved the
format off a worked example before it was fixed.

Why it is worth a rule rather than a habit: he is in a gym with a phone, and the state of the
session is the one thing the conversation has to keep re-stating - scrolling back through fifteen
turns to find which slots are done is exactly what the terse lifting register (2026-12-13) was
meant to spare him.

The shape, as agreed: a status column (done / in progress / open / **blocked on a decision**),
the slot, `Soll` quoted from `plan.json` including its non-numeric cases ("more than 80 kg - size
the step from the AMRAP"), and `Ist` listing every set with the AMRAP in bold and the stop reason
after it. Table **last** in the message, with the next action in one line above it; a counter
beneath. No "why" column - the one clause of reasoning belongs in the prose answer for that slot,
not repeated twenty times.

Two parts that are decisions rather than formatting. A slot whose mirror identifier is `null`
gets its own **blocked** marker instead of an empty checkbox, because an unassigned slot stops the
session there and needs an answer from him - workout B's vertical pull is in that state now. And
the `Ist` column is built by **reading the day's rows back out of `sessions.csv`**, never from the
conversation: a parallel session may have logged a slot, an amend may have changed a figure, and a
write can land on a turn whose reply did not, so the table is precisely where remembered state
would become a false claim about what he has already done.

Fixed in the `second-brain` skill (`references/coaching-a-live-session.md`), which is what loads
for a live session; the vault records the decision rather than the procedure.

## [2026-12-20] decision | The second-brain skill was split into five, along the lines its own content already had

Keven asked whether training deserved its own Hermes **profile**. It did not — a profile is a
hard boundary (own memory, skills, sessions, cron, config) and would have cut exactly the
cross-domain questions that make this useful, while not separating the vault at all, since
`/workspace/brain` is a filesystem path both profiles would see. He then asked where else the
work could be split for sharper focus, and told this session to carry it out and decide freely.

**What was actually wrong.** `second-brain/SKILL.md` sat at **99,999 of 100,000 characters** and
`references/tracked-data-and-dashboards.md` at 99,536 — the session that added the live-session
table rule had to shorten three sentences to make it fit, and failed twice before that. A
measurement found **76 % of the body was health and training material**, in a skill named for the
vault. The size limit was the symptom; the subject boundary was the cause.

**The split, by cluster rather than by taste.** Every reference file's cross-citations pointed
almost exclusively at others in its own cluster, so the boundaries already existed in the content:

| Skill | Holds | Tree |
|---|---|---|
| `second-brain` | the vault: capture, ingest, query, lint, journal, the planner API, the schema | 154k |
| `strength-training` | live coaching, progression, photo evidence, retired scales | 89k |
| `nutrition-logging` | resolving a reported quantity, writing the row | 114k |
| `tracked-series` | series design, charts, targets, forecasts, the rendered surface | 148k |
| `careful-file-edits` | patch seams, the truncating append, duplicate JSON keys | 7k |

Body sizes fell from one file at 99,999 to **67,521 / 3,969 / 3,684 / 3,636 / 7,320** — each now a
router to its own references rather than a container.

**Three findings the work turned up, which are the reason it was worth doing:**

- **Live-session logging existed twice**, 13,718 characters in `tracked-data-and-dashboards.md`
  and the whole of `coaching-a-live-session.md`. Intended as "building the tool" versus "using
  it"; grown into two accounts of one job that would drift. A per-bullet probe found **three
  lessons the coaching file did not carry** — the ramp budget, scoping an instrument claim to the
  instruments checked, and rewriting a rotation's status section in place — so those were moved
  before the duplicate was deleted.
- **`File tools, not shell` (14,591 chars) was never vault-specific.** Patch seams and the
  truncating-append trap apply to any file, and sat in a skill that loads for vault work only —
  so during code and tooling work the rules were absent. **This very session walked into the
  anchor trap again** while editing the dashboard project page. It is now its own skill.
- **One section was lost by a bad slice and recovered**: `Editing a machine-readable plan the
  tooling computes from`. A heading-level diff of the backup against the result is what caught
  it — the char count alone would not have, since the refactor was meant to shrink.

**Verification, because a dead cross-reference only fails mid-task.** A new checker
(`hermes-agent` skill, `scripts/check_skill_links.py`) validates every `references/` citation
across all 54 installed skills, flags orphan references, and warns at 90 % of the char limit. It
took two passes to stop reporting correct cross-skill pointers as dead. The five skills touched
here now report **0 problems, 0 warnings**; a heading-level diff reports **0 unexplained
disappearances**. It also surfaced 9 pre-existing faults in unrelated skills, left alone.

Net −7,337 characters, all of it the deleted duplication. `.hermes.md` and the user profile were
updated to route to the new skills; the full decision log with alternatives is in the session.

## [2026-12-20] decision | tracked-series split three ways, after its hub file turned out to be three concerns fused

A follow-up to this morning's five-way split, which left `tracked-series` as the largest tree
(148k) and flagged it as the next candidate. Keven said to carry it out.

**The hub looked indivisible and was not.** `tracked-data-and-dashboards.md` (58,819 chars) was
cited by **7 of the skill's 10 reference files**, which normally means infrastructure that must
not be broken up. Reading the citations changed the picture: every one of them sits in a header
("Pairs with…") and names a *different* aspect — "where a series lives", "writing rows", "the
writer/viewer split", "building the tracker itself". The citations scatter because the file was
three things at once. Grouping its 18 sections by concern gave a clean partition with no section
needing to be in two places:

| New reference | Chars | Holds |
|---|---|---|
| `series-store.md` | 30,694 | where a series lives, what a row is, identity, comparability |
| `plan-mirror.md` | 17,320 | the machine-readable plan the tooling computes prescriptions from |
| `series-writer.md` | 11,604 | the one tool allowed to write, and what it owes its caller |

**Then the skill itself, along the activity rather than the subject.** Storing a metric, drawing
it and judging it are three kinds of work with three different triggers, and the old single
description — "designing, charting or judging a metric" — was trigger-matching for all three at
once:

- **`tracked-series`** — the store, the writer, the plan mirror, plus choosing a new metric,
  acquiring a data source, auditing the tooling. 7 references.
- **`series-visualisation`** — charting, the surface it is served on, adopting a design system.
- **`series-analysis`** — targets, verdicts, forecasts.

**Where the lines were argued.** `wearables-and-device-data-sources` went to `tracked-series`
rather than to analysis: it answers "should this metric exist and can we get it", which is
acquisition, not judgement. `auditing-tooling-and-data` (the only file citing nothing and cited by
nothing) went there too, since it audits the tooling for consistency. `design-system-adoption`
stayed with visualisation even though it generalises beyond series — its trigger is "I am building
or restyling a page", which is where it will be needed.

**A four-way split was considered and rejected**: separating the store from the writer and plan
would have cut the one group that genuinely co-occurs — a new series, its writer and its mirror
are designed in a single pass.

**Verification.** The cross-reference checker found 8 broken citations immediately after the move
and, after re-routing each by the words of the citation itself, a further 13 across unrelated
skills that had pointed at the old locations — all repaired; the five health/vault skills now
report **0 problems**. A heading-level diff against the pre-split backup reports **0
disappearances** (73 headings before, 76 after, the three new ones being routing headers). The 9
remaining checker findings are pre-existing faults in unrelated skills, untouched.

## [2026-12-20] decision | Journal bullets may carry a time, but only one he stated

**His request (German):** "Ich möchte das ab sofort im Journal optional die Uhrzeiten mit notiert
werden wenn ich eine für etwas explizit angebe." — times noted in the journal, optionally, when he
explicitly gives one for something.

Practice had already drifted there without a rule: the 2026-12-19 entry carries "starting 17:57"
and "between 14:00 and the start of the cardio", while neither this file nor the `second-brain`
skill said whether a time was allowed, required or forbidden.

**The rule, as it now reads in the skill and in its `references/journaling.md`** — and as it is
*pending* in this vault's own schema, see below:

> **A time he states explicitly is kept in the bullet; a time he did not state is never added**
> (Keven's request, 2026-12-20). Optional by design: when he says when something happened —
> "started at 17:57", "between 14:00 and the cardio", "got up around eight" — the bullet carries it
> inline, in his voice, written as a 24-hour `HH:MM` in local time. Nothing else may produce one:
> not the minute he messaged, not a plausible hour, not a series row's clock. An approximation
> keeps its hedge ("around 08:00"), because a bare `08:00` is indistinguishable from a reading he
> never gave. Detail — ranges, UTC timestamps, the series-row case — in the `second-brain` skill's
> `references/journaling.md`.

Why inline rather than a `17:57 —` prefix: the prefix parses better, but it costs his voice and
imposes a shape that every timeless bullet then visibly lacks. Day files are read, not mined for
times, and the series that need machine-readable clocks already carry their own columns.

Why the "never added" half is stated as hard as the permission: a licence to write times makes one
specific error cheap, and it has already been made once. On 2026-12-19 the three coffees were
clocked at their *report* times, and the hydration report's "longest gap ~5 h" then described when
he messaged rather than when he drank — labelled an artefact in that day's assistant notes. In his
voice a report clock would have been indistinguishable from an observation.

**The `AGENTS.md` write was initially blocked, then approved and applied.** The approval prompt
timed out on the first attempt, so the bullet was not written and was not routed around; he
approved it the same day and it now sits in *Journaling*, directly after the bullet-lists bullet —
but in the **prefix** form of the entry below, not the inline text quoted here. The block above
records what the rule said for the hour the inline form was in force.

## [2026-12-20] decision | The journal time is a prefix, with `~` for approximations — superseding the inline form agreed an hour earlier

**His instruction (German):** "Nutze ein Prefix Format: ~ für ungefähre Zeiten, ~ x - y für
spannen."

**This supersedes the format half of the entry above, and only that half.** The permission itself
is unchanged: a time appears when he states one, never otherwise, and the report-clock prohibition
stands — it matters *more* under a prefix, because a prefixed clock reads as an observation rather
than as a remark inside a sentence.

**What was decided before, and why it was wrong.** The earlier entry chose an inline form
(`Trained Workout A, starting 17:57`) on the reasoning that a prefix "costs his voice and imposes a
shape that every timeless bullet then visibly lacks". He overruled it immediately. The reasoning
was mine, not a preference he had expressed, and it was weighing a stylistic cost against a
legibility gain that is his to judge — he scans the day file himself, so how it reads to him is the
only measure that counts. Recorded here rather than dropped because the inline argument is
plausible enough to be reinvented by a later session.

**The grammar now in force**, written into the skill and `references/journaling.md`:

| Prefix | Means |
|---|---|
| `17:57 — ` | he gave that clock |
| `~08:00 — ` | he gave it approximately |
| `14:00 - 19:05 — ` | a span |
| `~14:00 - 19:05 — ` | an approximate span |

His two tokens were specified for approximations and spans; the composition — `~` binding to
whichever figure it precedes, so a front `~` qualifies a whole span and `14:00 - ~19:00` qualifies
one bound — is the reading that accepts his own `~ x - y` example without inventing a second rule.
An em dash separates prefix from text and the span uses a spaced hyphen, so the two separators
never read as one range. Consequences the format forces: the text after the prefix no longer
restates the time, one prefix per bullet (two clocked events are two bullets), and "kurz vor acht"
now becomes `~08:00` because the hedge lives in the marker instead of in his phrasing.

**An open-ended span gets no span prefix.** Where one bound is an event rather than a clock, the
prefix carries only the clock that exists and the event stays in the text —
`14:00 — Drank 900 ml Holy Energy, until the cardio started`. A dangling `14:00 - ` would assert a
second bound, and resolving one out of the logs asserts a precision he did not report. That is the
2026-12-19 Holy Energy row exactly: its end bound was inferred from the 19:04 set and the 19:05
cardio announcement, not given.

**Nothing is retrofitted.** Days already written, including yesterday's inline "starting 17:57",
stand as they are.

**Checked, not assumed:** the vault dashboard counts bullets with a line-level regex
(`tools/vaultdash/journal.py`, `_make_section`) and never inspects bullet content, so the prefix
touches no parser and the day-file contract is unaffected.

**The `AGENTS.md` write is done.** He approved it after this format change, so the schema carries
the prefix rule and not the superseded inline one. As written into *Journaling*, after the
bullet-lists bullet:

> - **A time he states explicitly is kept in the bullet; a time he did not state is never added**
>   (Keven's request, 2026-12-20). Optional by design, and written as a **prefix**: `17:57 — `,
>   `~08:00 — ` for an approximation, `14:00 - 19:05 — ` for a span, `~` marking whatever figure it
>   precedes as approximate. 24-hour, zero-padded, local time; a bullet without a stated time
>   carries no prefix. Nothing else may produce one: not the minute he messaged, not a plausible
>   hour, not a series row's clock — a prefixed report clock reads as an observation and turns the
>   day's distribution statistics into a description of his messaging. Full grammar, open-ended
>   bounds and UTC timestamps in the `second-brain` skill's `references/journaling.md`.

The schema states the rule and the grammar; the composition of `~`, the open-ended-bound case and
the UTC conversion stay in the skill's reference, which is where a session writing a bullet is
already reading.

---

## [2026-12-20] fix | Cardio session type was classified by the session MEAN heart rate

**Kind:** defect in assistant tooling (`/workspace/tools/dashboard.py`), found by its own output
disagreeing with the session that had just been logged.

`cardio_due` decided whether a week's **hard** cardio session was done by comparing each session's
**duration-weighted mean** heart rate to the easy ceiling of 129 bpm. Today's cardio-only session
ran 45 minutes with 10 of them at 155–164 bpm and a mean of **127.6** — so it classified as `easy`,
and `next`, `overview`, the HTML export and the vault dashboard all reported **"owed: hard"** on
the very day the hard session, outstanding since W50, was finally run.

**This is the failure the series exists in segmented form to prevent.** `AGENTS.md` states it
directly — *"a mean heart rate over 30 minutes cannot distinguish an easy run from 20 minutes near
max with a walk either side"* — and cardio is stored one row per SEGMENT for that reason. The store
was right, the grain was right, and the consumer collapsed it back to a mean.

**The spec was right and the code was wrong.** `data/training/plan.json` defines the hard session
as `hr_floor_bpm: 155` with `duration_min: [10, 15]`; a floor plus a duration window can only be
evaluated per segment. Classification is now **minutes at or above the floor**, via a new
`minutes_at_or_above(session, floor)`. The old mean test survives only as a fallback for a plan
that declares no floor.

**Verified, not asserted:**

- Re-classified all seven cardio sessions on file: **only 2026-12-20 changes** (easy → hard); the
  other six are identical under both rules, so the fix corrects the case the mean could not see and
  disturbs nothing else.
- All four read paths re-run and agreeing at 2 easy / 1 hard / nothing owed: `dashboard.py next`,
  `dashboard.py overview`, the HTML export, and `vaultdash.health.collect()`.
- The vault dashboard binds `dashboard.py` once at module import (`DASH = _load_dashboard()`), so
  the running user unit kept serving the old classifier after the edit and was restarted. Runtime
  state on this VM, not a change to Keven's provisioned configuration.

**The general lesson, recorded because it will recur:** a series deliberately stored at a fine
grain is only as good as its narrowest consumer. Whenever a store is segmented to preserve a
distinction, every read path that reduces it to one number is a candidate for silently destroying
that distinction — and the output looks plausible either way.

## [2026-12-20] lint | Weekly review
Scheduled weekly pass over the vault, week of 2026-12-14 → 2026-12-20.

`vault_lint.py`: 80 pages, 14 raw sources, **one finding** — `wiki/concepts/Memex.md` is still
`confidence: low` with its primary source un-ingested. No broken links, no orphans, no frontmatter
or title/filename problems. `inbox.md` is empty, so no stale capture.

**Fixed in this pass (mechanical):**

- [[Wedding]] — its open question still routed an anniversary reminder through "a recurring Proton
  Calendar event", which contradicts the 2026-12-07 single-source decision (Proton out of scope)
  and the 2026-12-11 reminder path ([[Yuvomi]] → [[ntfy]] topic `lab-family`). Reworded, with the
  correction dated in place.
- [[Yuvomi]] — two open questions the page itself had already answered were closed with the
  `~~…~~ **Answered**` convention: the MCP-versus-REST and write-scope question (settled
  2026-12-07 in *The MCP endpoint* and *The three decisions*, i.e. the page has been contradicting
  its own open-questions list for a fortnight), and whether the Proton calendars are subscribed
  (verified 2026-12-07; `last_sync` read as `2026-12-20T16:00:30Z` today, so the mirror is live).
  The adoption half — is the household actually using the planner — stays open. `updated:` bumped.
- `index.md` — the [[Vault dashboard]] entry predated the 2026-12-20 Sessions section and the
  Material Design 3 change; both added, `updated:` bumped to 2026-12-20. No page was missing from
  the index.

**Surfaced, not touched** (needs his call): the waist and resting-HR series decided on 2026-12-17
still hold zero rows; `Wäsche falten` (task 57) was ticked on 2026-12-20 with no account of when
the folding happened, while `Wäsche einräumen` (task 58, due 2026-12-16) is still open; `Masken`
remains an unchecked shopping item with no task behind it; `Küchen Sockelleiste montieren` (task
11) and the two Rocky tasks (39, 48) carry no due date; and the adherence assumption in
[[Expected results if the current training continues]] (2.0 sessions/week) is now two full weeks of
3.0, which moves its own stated checkpoint earlier. No contradiction was resolved and nothing was
deleted.

## [2026-12-20] update | The Wandanker is bought and the lock fits it
Keven reported testing the anchor's diameter against his bike lock — "passt". The page said
nothing had been bought, so the test had no object; asked what he tested it against, he answered
that he **has bought an anchor**. [[Cargo bike wall anchor]] therefore moves past procurement
entirely: the 2026-12-06 "nothing bought and nothing mounted yet" is marked superseded in place
rather than deleted, a dated section records the purchase and the fit test, and the lock-pairing
open question is closed by trial.

Two things deliberately **not** inferred from "bought and it fits": which anchor it is, and whether
it satisfies the keyed-alike requirement that the 2026-12-08 section records as the real blocker.
An off-the-shelf anchor normally arrives with its own keys, so the purchase is equally consistent
with the requirement having been met another way and with it having been dropped — both are open
questions on the page instead of a guess in either direction. The Bauhaus feasibility question and
the locksmith fallback are moot unless the keyed question reopens them.

Mounting is all that is left, and arranging a time with the caretaker went onto the [[Yuvomi]]
board as task 68, due 2026-12-21, on his instruction — read back off the board rather than trusted
from the create response. Its title is German like every other title on a board [[Fabiola Papke]]
also reads, including the two Wandanker tasks this agent created on 2026-12-07; the vault stays
English.

Also logged today, a **second protein shake** (34 g `tracked`, 30 g Rocka scoop in 500 ml vly
Barista) as its own row rather than a correction of the 11:09 one, which was 600 ml. The scoop is
carried from the standing 2026-12-11 figure, not restated; the day closes the fluid band at
2850 ml and stands 24 g short of the protein band.

## [2026-12-20] resolved | The Wandanker has no lock, so the keyed-alike blocker never existed
One sentence from Keven retired the question [[Cargo bike wall anchor]] had been built around for
twelve days: *"Der Anker hat kein Schloss, das Fahrrad Schloss wird lediglich dort eingefädelt."*
A Wandanker is a passive eyelet. There is no cylinder in it, so there was never a key system for it
to match, and the custom-manufacture requirement recorded on 2026-12-08 was attached to the wrong
part. **The keying constraint is real and belongs to the lock** — the chain or U-lock threaded
through the anchor is what carries the rating, the key and whatever the insurer wants.

Handled as a contradiction rather than an edit: the 2026-12-08 section was **replaced in place with
a dated `Resolved:` block** holding what was recorded, what contradicted it, what settled it and why
the two disagreed — not a third layer appended beneath the first two. Two open questions built on
the dead premise are closed with the same date; the Bauhaus chase and the locksmith fallback are
dead rather than pending, because they existed to arrange an order nobody needs. What is left is
mounting (task 68 with the caretaker) and deciding which lock stays on the bike.

The correction is this agent's rather than his: the page asserted the requirement, he only ever
reported what he was told.

## [2026-12-20] ingest | Four registry entries and a recipe for the Cordon-Bleu dinner
He reported eating one portion of the evening meal. Resolving it needed no question about grams —
Yuvomi recipe 9 states 2 servings and meal 12's note records a **double recipe cooked for 4
portions**, half earmarked for Monday lunch (confirmed from the other side by meal 15, *Reste vom
Sonntagabend*), so one portion is x0.5 of the recipe: a structural denominator, not a yield
estimated off leftovers. Row: **33.3 g protein, 967 kcal, `estimated`**, putting the day at 141 g,
inside the 131-164 g band at 1.71 g/kg.

Two questions *were* worth asking, and were asked **before** the write because the packs were still
in the kitchen — one form, both answers, no amend. The recipe is deliberately brand-free, and the
German vegan cordon bleu class spans threefold on protein (Vemondo 7 g/100 g, Rügenwalder 12,
Garden Gourmet 15), which is an 8 g swing and the largest single term in the row; the cream choice
rode along in the same form because it moves energy by ~100 kcal and protein by under 1 g. He
confirmed Rügenwalder Mühle and pflanzliche Kochcreme.

Added to `data/nutrition/foods.json` (73 → 77 foods, 8 → 9 recipes, verified structurally against
`HEAD` — nothing lost or changed, every component resolving, no duplicate keys):

- **Rügenwalder Mühle Veganes Mühlen Cordon Bleu** — `label`, off the brand's own page, with the
  full ingredient list (no animal-derived ingredient) and a do-not-substitute line naming the two
  rival SKUs and what each would do to a row.
- **Spätzle, fresh egg (chilled)** — `reference`, median of 44 German labels. The entry's whole
  point is the warning: **the word Spätzle covers two populations that differ by 2.4x on protein**,
  dried at ~370 kcal / ~15 g per 100 g against fresh chilled at ~164 / ~6.3. The recipe's *frisch
  aus dem Kühlregal* settles that half; egg-vs-egg-free is the remaining inference, worth ~4.5 g
  over a 250 g portion, and it was resolved from the record — the recipe marks its other components
  vegan explicitly and leaves the Spätzle unmarked.
- **Champignons, white, fresh (raw)** — `reference`, from three fresh German punnet labels. Carries
  an explicit gap: **USDA FoodData Central refused every request from this host today** (HTTP 400 on
  search, 404 on a known SR Legacy id), so no composition-authority cross-check exists and the
  protein column may run ~0.8 g/100 g low. Recorded on the entry rather than left looking verified.
  Also warns off the canned entries that dominate that category by count.
- **Plant cooking cream** — `reference`, median of 212 German labels inside a 120-230 kcal band,
  with the caveat that its **saturated-fat column is the least transferable one**: the class median
  of 16.3 g out of 18 g total fat says coconut, while oat and soy cuisine creams reach the same
  energy with a fraction of it.

Two findings for him rather than for the file. The portion carries **~5.5 g of salt**, close to a
whole day's guideline on its own, from the Spätzle, the cordon bleu and the stock powder — an
observation, not a verdict, since the series holds no salt target. And the row's **energy is an
upper bound**: the 2 EL of frying oil is what went in the pan, not what reached the plate.

## [2026-12-20] correction | The keyed-alike requirement was real; a product change retired it
The entry above this one ("The Wandanker has no lock, so the keyed-alike blocker never existed") got
the *fact* right and the *reason* wrong, and Keven corrected it within the hour. There was no
mis-attachment of the requirement to the wrong part:

**A lock-carrying Wandanker was the original plan.** For that model the 2026-12-08 keyed-alike
requirement was exactly correct — an anchor with its own cylinder would have had to take the
household's key. He then compared the variants, found **that model sits in a lower security class**,
and switched to the lock-free one, where the security lives in the bike lock instead. So the
requirement was satisfied by *abandoning the product it applied to*: neither met, nor dropped, nor
imaginary.

Three things follow, and the first is the one worth keeping:

- **The mistake was repeated twice in one evening, which makes it a pattern rather than a slip.**
  "Bought and it fits" was handed the invented reading that the keying requirement might have been
  set aside; "the anchor has no lock" was handed the invented reading that the part had been
  misunderstood. Both times the real cause was a decision he had taken and not narrated, and both
  times asking would have cost one sentence. A reported fact deserves a question about its cause,
  not a reconstruction of it — and the reconstruction is especially tempting when it also explains
  away earlier work.
- **The security class is vindicated, not retired.** This page has now carried three readings of it:
  the 2026-12-06 concern, "not a problem" on 2026-12-08 (true of the model he was heading for), and
  finally the criterion that actually decided the purchase. The earliest reading was closest.
- **The project is closed but for mounting**, on his word, and the bike lock is already owned.
  `Cargo bike wall anchor`'s open questions were resolved or retired accordingly — Bauhaus, the key
  system and the lock choice resolved; insurance and the neighbours' comparison retired as his call,
  with insurance noted as never having been an anchor question; the anchor's make and model recorded
  as a documentation gap that explicitly needs no answer from him. The superseded block stays on the
  page with its own correction attached rather than being rewritten into a clean story.

## [2026-12-20] journal | Evening entry: dog, game, Fabi's health, and one ambiguous training decision
Day entry extended with his own account of the evening, the three recap prompts ticked, and the
findings filed where they belong.

- **Logged:** a third `Dog walk` duration, 15 min `reported` (his own volunteered figure, unlike the
  morning's `guessed` 30 min). The activity now prices for the first time: **15–35 min, median 30**,
  n=3, weakest confidence `guessed`.
- **Not logged, deliberately:** brushing [[Sam]] and cleaning his ears. No activity in
  `data/chores/activities.json`, no duration given, one observation — the same call as the sauna
  earlier today. Recorded as events on the day file and on [[Sam]], in no series.
- **The training decision was NOT written into [[Training plan]] or `plan.json`.** *"Ich denke wir
  können die harten Cardio Einheiten langsam strecken"* has two readings that need opposite edits —
  spacing the hard sessions further apart (`cardio.sessions_per_week`) or lengthening the hard block
  from 10 toward 15 min (the hard kind's `duration_min`). He was asked rather than having one
  reading silently written in; the quote is kept in German because the wording is the thing in
  question. Until he answers, the prescription stands unchanged. **This is the third time in two
  days that asking beat reconstructing** — see the two invented explanations corrected on this same
  page today.
- **Completion 52 is explained and it was not his act:** `Wäsche falten` was done by
  [[Fabiola Papke]]. Nothing needed writing in [[Yuvomi]] — the record was already correct; only
  whose work it recorded was open. **Who pressed the box is still unknown**, and
  [[Household]] now says so explicitly so it is not mistaken for evidence that she uses the board.
- **`Wäsche einräumen` stays open on the board**, overdue since 2026-12-16: partly put away is not
  done, and the task schema has no partial state.
- **[[Fabiola Papke]] gained a `## Health` section and a sharper picture of the Wiedereingliederung.**
  Influenza A, clearing, is why they are in separate bedrooms; the morning work panic is back
  (*"immer noch"*); an interruption restarts the procedure from the beginning and she fears losing
  her job, so she intended to go in ill. The incentive runs the wrong way: what protects the return
  is attendance, and attendance is what the anxiety attacks. **The link to the "längere Krankheit"
  behind the procedure is recorded as an open question, not inferred** — he has never named it, and
  two facts arriving in one message is not evidence that one causes the other.
- **[[Household]]'s chore-split question has its first data point**: the laundry chain ran across
  both of them in one day (she folded, he put part of it away, it is unfinished).

## [2026-12-20] decision | Hard cardio: lengthen the block, and split prescription from classification
He was asked which reading of *"die harten Cardio Einheiten langsam strecken"* he meant and answered
**longer**, not less often. `Training plan` and `data/training/plan.json` updated together.

- **New prescription:** 12-17 min at >=155 bpm, up from 10-15 (held since 2026-12-05). +2 min per
  qualifying session, ceiling 25 min, **speed pinned at 8.0 km/h**. Advances only when the window's
  TOP is reached with every segment <=168 bpm and no mid-block step-down in speed.
- **Pace is not the lever, and the session is the evidence.** 8.5 km/h gave 164 bpm and he stepped
  back to 8.0, where 158 held. 8.0 is the measured LT2 pace, so the pace is already at its sustainable
  limit and minutes are the only dimension with headroom.
- **The floor is 12 because the series cannot grade the alternative.** The two hard sessions on file
  disagree (15 min at 162 bpm on 2026-12-07, 10 min today), and the cardio series has **no
  `stop_reason` column** - so a block ended at a limit is indistinguishable from one he chose to end.
  That is the same hole `stop_reason` was added to the strength series to close on 2026-12-15, in the
  series that did not get the column. The floor is read off what he DELIVERED; one word from him
  moves it to 17-19. **Whether to add the column at all is now a real question**, not a style point:
  the progression rule above has an input the store cannot supply.
- **A moving window would have broken `cardio_due`, and it was caught before it ran.** The classifier
  took its "was this a hard session" threshold from `duration_min[0]`, so raising the prescription
  would have un-classified the 2026-12-20 session the moment the floor passed 10 - reporting the hard
  session owed on the day it was run, which is the identical failure fixed four hours earlier the same
  day, approached from the opposite direction. **A field that both prescribes and classifies is one
  field too few; the second a prescription starts moving, the classifier needs its own constant.**
  `qualifies_min: 10` is now fixed and separate from the moving `duration_min`.
- **Verified rather than asserted:** re-running the old rule against the new over all seven cardio
  sessions reclassifies **none**, while the naive edit (just raise `duration_min`) flips 2026-12-20 to
  easy. All four read paths render "12-17 min, 155+ bpm"; the two HTML surfaces (`render_html` and the
  served page's `render_fragment`) were exercised with a **synthetically owed** state, because nothing
  is owed this week and the branch would otherwise never have run. The `vault-dashboard` user unit was
  restarted - `vaultdash/health.py` binds `dashboard.py` at module import, the same trap as this
  morning.

## [2026-12-21] session | Workout B, the vertical pull re-based, and a prescription defect that would have been loaded

Fourth full B session, all seven slots, 21 sets, plus a 15-minute easy cardio block. Run in **plan
order for the first time** (compounds first, cable tower last), prescribed deliberately so slot 3's
new baseline would not sit on biceps pre-fatigued by the cable curl.

**Six of seven AMRAPs ended at a real limit** — the first session on file where that holds for every
slot that could produce one. Two progressions closed (shoulder press → 24 kg, face pull →
15.625 kg), three loads hold, and one slot was re-based.

- **The vertical pull has a station: Latzug (Gym 80).** One shared stack, so the logged load is a
  **TOTAL** — the MTS's per-side 30 kg converts to nothing, in either direction. 5 kg steps from
  5 kg, no add-ons, both halves asked separately. Grip fixed as the series standard: overhand, hands
  just outside shoulder width. **Baseline 60 kg**, resting on three genuine failure stops (65×8
  fresh, 60×9, 60×6) rather than on a ramp. Mirror, registry, prose page and open items all updated
  in the same pass.
- **At a 60 kg working load its 5 kg step is +8.3 %**, against +25 % on the standing leg curl and
  +20 % on the lateral raise — same make, same grid, same absence of add-ons. The coarse-step
  problem is a **ratio**, not a step size, and nothing from those two decisions transfers here.
- **Two open questions closed by measurement, both against their own written predictions.** The hip
  thrust is **force-limited**, not position-limited (8/8/6 failing at 7, no lumbar takeover), so the
  hinge does not need re-basing a second time. The Pallof press trains the **trunk**, not the arms —
  he reported the lateral trunk on the tower-away side, reversing 2026-12-17's "largely in the
  shoulders", and the difference was issuing the cue *before* the slot rather than between sets.
- **The Pallof's 12.5 kg holds for a third session, now for a measured reason.** Double progression
  closed formally on 2026-12-17 and the tool still prescribes 13.125 kg; the position fails *inside*
  the range, so the load is limiting by the criterion this slot actually uses.
- **A prescription error found mid-slot, and it generalises.** The stop-at-first-compensation
  instruction was given for set 3 only, so set 2 ran to the prescribed 15 having lost the position at
  13. **On a position-limited lift that criterion belongs on every set** — reps past the position are
  not lower-quality reps, they are a different exercise. Written into the slot note.

### fix: the tool fused max(weight) with every rep count in the session

`prescribe()` took `top = max(weights)` from the last session and paired it with **all** of that
session's reps. Correct on a single-load session, and wrong the moment a session contains a ramp or
a mid-exercise drop — it fuses a load he could not hold with reps earned at a lighter one and prints
a target that was never performed.

- **Ab Crunch Machine**, standing since 2026-12-19 and live for the *next* A session: "35 kg, aim
  for 12 reps". 35 kg was the ramp step that **failed at 5**; the session's own note set the
  baseline at 30. He would have loaded it.
- **Latzug (Gym 80)**, today: "65 kg, aim for 10 reps", where the session had deliberately dropped
  to 60 after 65 failed at 8.
- **Worse than the retired-machine defect of 2026-12-15 and -19**, because that one printed an
  obviously stale name while this prints a plausible number on a live slot.

**Fixed:** the prescription reads the **trailing run** — the sets at the load the final set was
performed at — and names the excluded loads in its `why` line, so a window over three of five logged
sets cannot look like silently lost rows. The trailing run beats `min()` or the mode because the
final set is the AMRAP, `stop_reason` is already read off that row alone, and a drop mid-exercise is
a decision the following sets carry out. Single-load sessions are unaffected. **Same cause one layer
up:** the session summary rendered "65 kg × 6/6/8/9/6" — nine reps attributed to a load they were not
performed at — and now renders per load in both the terminal overview and the HTML.

### The clock misread survived being asked about

Cardio came as a cumulative treadmill clock for the **fourth consecutive session**, and this time the
prescription had **explicitly asked for per-block durations**. So the ask is not the control; the
arithmetic check is. `coaching-a-live-session.md` claims asking up front is "the only thing that
prevents the misread" — falsified, and the skill needs correcting.

### Cardio: LT1 evidence for the fourth time, and it is past the point of another note

15 min treadmill after the lifting, 5.0/6.0/6.5 km/h at 105/115/120 bpm, mean 113.3, every segment
under the 129 bpm ceiling. **6.5 km/h at 120 bpm for the fourth straight easy session** (122, 122,
120, 120) — above the lab's 6.3 km/h LT1 pace, ten beats below its 130 bpm LT1 heart rate. The
threshold end of the same test held exactly on 2026-12-20, so the aerobic end has moved and LT2 has
not. **The retest is cheap and must now be prescribed rather than offered:** inside an easy session,
raise the speed in 0.5 km/h steps until the watch reads 130 and record it.

He went to the sauna afterwards — uncounted fluid loss, so today's hydration verdict is a floor.

### Declined: a Sygnum machine for the anti-rotation slot

Third time asked, third time no, and the answer does not depend on which machine the frame is: a
rotary torso station **produces** rotation under load where the slot exists to **resist** it, and the
trunk-flexion reading would be anti-extension, which workout A already covers three times a week.
Either adoption leaves anti-rotation trained nowhere. As an *addition* it is a separate and
legitimate question, with the lumbar-rotation caveat still needing research rather than assertion.

## [2026-12-21] decision | A relative time statement is a stated time, written with `~`

**His instruction, 2026-12-21:** when he gives a time relatively or verbally — "now", "just now",
"half an hour ago", "five minutes ago" — the journal bullet carries a `~`-prefixed clock resolved
against the clock at the moment he said it, rounded to five minutes. First application: "came home
from training five minutes ago", said at 14:49, logged as `~14:45 — Got home from the gym.`

This **refines** the 2026-12-20 time-prefix convention rather than reversing it. That convention
also carried a trap — *the minute he messaged is never the minute it happened*, written after
2026-12-19's coffees took their report times and made a hydration gap statistic describe his
messaging. The two now separate cleanly on one test: **did he refer to a time at all?** A relative
phrase is his own statement about when the event happened and earns a prefix; a bare report with no
time reference still gets none, however recent it obviously is. Rounding to five minutes is
deliberate — `~14:44` would claim an arithmetic precision his phrasing never had, and the hedge
belongs in the marker.

Recorded in the `second-brain` skill: `references/journaling.md` (*Times, when he gave one*, as a
sibling bullet to the messaged-minute rule, plus the case of a phrase anchored to an earlier
message rather than to now) and one clause in SKILL.md's journaling section. No change to
`AGENTS.md` — the prefix grammar has always lived in the skill, not the schema.


## [2026-12-21] journal | Evening prompts answered: Latzug, Pallof, GTA 6 — and the missing walk explained

All three prompts of the 2026-12-21 scaffold ticked, answered five minutes after it was written
(00:05 on the 22nd, filed under the 21st — same evening's recap, and every event it describes
belongs to the 21st). His section: `## Looking back on the day`.

**The walk gap closed itself.** The assistant note had recorded that the day's second dog walk
had no row — he numbered the evening one third while only the 09:00-09:30 morning round was
written. It was the **midday round, walked with [[Fabiola Papke]], with the Apotheke errand folded
into it**. No duration row: he gave no length, so `Dog walk` stays at n=4. `Apotheke` (Yuvomi task
64, due 2026-12-21, high) ticked on his report.

**Latzug: "felt better" than the MTS.** Propagated to [[Training plan]] beside the move decision.
The switch was made purely on availability, so this is an independent second reason to keep it —
but recorded as the bare preference it is: he named no mechanism, and none was asked for.

**Pallof: the hold was sustainable, the execution is still hard.** Two findings, and the second is
the live one. Sustainable retires the failure mode the suitcase-carry fallback existed for — the
cue does not decay across the slot. Still hard means the difficulty **moved** rather than went:
holding the position is now the work, which is what an anti-rotation slot should feel like and
matches the hip giving out before the arms did. So difficulty here is explicitly **not** a reason
to drop the load, change the cue or substitute the exercise. The thing to watch is only a return
of the arms taking over.

**GTA 6 finale finished — "war es definitiv wert", and he expects to keep playing for a while.**
Added to [[About Keven]] under his interests, as a standing claim on his evenings rather than a
completed one. No page of its own: one sentence does not carry a page, and the gaming interest
already has a home.


## [2026-12-22] schema | Games become their own section: `wiki/games/`, `type: game`, [[Gaming]] hub

**Keven's instruction, and it reverses yesterday's call directly.** The 2026-12-21 entry above
closed with *"No page of its own: one sentence does not carry a page, and the gaming interest
already has a home"* — judged against a hobby line on [[About Keven]]. He says the premise was
wrong: *"Spiele sollen eine eigene Sektion im second brain bekommen, da dies ein vollwertiges
Hobby von mir ist."* Gaming is not an interest that fits on a bullet, and he intends to report
his experience of every game he plays from here on. So the reversal is about the size of the
hobby, not about whether one sentence carries a page — that reasoning was sound and simply applied
to the wrong unit.

**What was created.** `areas/Gaming.md` as the hub (platforms, Retro Games e.V., the rules) and
`wiki/games/Grand Theft Auto VI.md` as the first game page, backfilled from the day files of
2026-12-20 and 2026-12-21. The Retro Games e.V. material and the GTA 6 sentences moved off
[[About Keven]], which now carries one line pointing at [[Gaming]]. `index.md` gained a `## Games`
section.

**Schema changes, all applied to `AGENTS.md`:** `games/` in the directory map, `game` added to the
frontmatter `type` enum, and a new `### wiki/games/` subsection holding the rules below.
`vault_lint.py` gained `game` in `VALID_TYPES` — without it every game page would have reported
`FM BAD TYPE`. Lint after the change: 84 pages, one pre-existing finding ([[Memex]], low
confidence).

**The four decisions he was asked for, with his answers:**

- **Own directory, not `concepts/`** — a specific game is an entity, not an idea. The cost was a
  protected schema write plus a linter change; he took it rather than mislabel the pages.
- **Rating is an optional 1–10 integer.** Recorded with the explicit rule that its absence is *not*
  an open question, because a lint pass and the morning brief both read an open question as
  something to put to him, and a rating he never wanted to give would be re-requested forever.
- **A page per game PLAYED, collection uncatalogued.** He owns many games and did not ask for an
  inventory, so an absent game page is never a gap. This also keeps the section from becoming a
  data-entry chore that kills it.
- **Platform: PlayStation 3** is the only console he named.

**The platform answer contradicts the game and is left unresolved.** GTA 6 shipped on 2026-11-19
for PlayStation 5 and Xbox Series X/S only (Rockstar Games; English Wikipedia infobox and
Rockstar's own release note, both read 2026-12-22) — there is no PS3 and no PC release, so the
console he named cannot be the one he played it on. Either he owns a current console he did not
list or the answer was a slip. Recorded as an open question on both pages and asked in the reply;
**not** inferred, because "he has a gaming PC, so it must be the PC" is exactly the plausible wrong
answer the hard rules exist to stop.

**Yuvomi was checked before the vault was chosen as the home, not after.** Its inventory module is
reachable, empty, and built for durable goods: five categories (electronics, vehicles, household,
sports, other), service logs, odometers, purchase prices, tracked maintenance dates. It has no
field for publisher, release date, genre or a rating, so a games collection there would be free
text, and the *Single source of truth* rule does not reach these pages. Written into the schema so
a later session does not re-litigate it.

**The one deliberate duplication in the vault, named as such in the schema:** a play report lands
both as a bullet in that day's file (it is part of his day) and as a dated entry on the game page
(the per-game thread is the whole point). The day file stays the primary record and the game-page
entry cites it.


## [2026-12-22] decision | Gaming platforms: ten of them, and the GTA 6 platform question closes

**The platform question of an hour ago was answered with one console because he hit Enter early**
(*"Habe zu frueh Enter gedrueckt"*). The full list: PlayStation 2, PlayStation 2 Slim,
PlayStation 3, PlayStation 5, Super Nintendo, Nintendo Switch, Nintendo Switch 2, Game Boy Advance,
"Game Boy 3 DS XL - Majoras Mask Edition", and a gaming PC. Written as a table on [[Gaming]].

**[[Grand Theft Auto VI]]'s platform is now settled by elimination, and the page says so in those
words.** The game runs on PlayStation 5 and Xbox Series X/S only; he owns no Xbox and no other
machine of his can run it, so the PlayStation 5 is forced rather than guessed. That is still an
inference and not his statement, so the facts table reads `PlayStation 5 — inference, see below`,
a section explains the elimination, and an open question invites one sentence from him to make it a
fact. The distinction matters because the *reason* is what a later session needs: "he said PS5" and
"nothing else he owns can run it" survive differently if he turns out to own an Xbox after all.

**Two entries were normalised against their actual hardware rather than copied verbatim:**

- *"Game Boy 3 DS XL - Majoras Mask Edition"* conflates two product lines. The Majora's Mask system
  exists **only** as a New Nintendo 3DS XL, launched 2015-02-13 alongside *The Legend of Zelda:
  Majora's Mask 3D* (Nintendo UK; in Europe the bundle shipped the game pre-installed on a 4 GB
  microSDHC card). No Game Boy ever carried that edition, so the identification is unambiguous and
  the page records the canonical name with his wording quoted beside it — flagged, not silently
  corrected, since the name is his and the correction is mine.
- **PlayStation 2 and PlayStation 2 Slim are one platform in two units**, the Slim being the
  SCPH-70000 revision of November 2004. Recorded as such, because a reader counting platforms off
  the list would otherwise count a hardware revision as a separate machine.

**The "Gaming PC" is left as an open question rather than resolved to `kyi-ws`.** Checking
[[Dotfiles]] rather than assuming turned up the opposite of the expected answer: the `gaming` module
is enabled on **both** machines, and on the laptop it even carries the comment *"remove this line if
you don't want Steam on kyi-nb"* — so the repo does not designate a gaming machine at all. The
desktop remains the likelier candidate on hardware grounds, and that is all the page claims. Noted
alongside: the module installs Steam with Proton GE and loads `hid-playstation`
(`modules/gaming.py`), which is consistent with a PlayStation household.

**Resolved the same day: the gaming PC is `kyi-ws`**, on his word. The config genuinely could not
have answered it — the module is on both machines — so this is one of the cases where asking was
the only path, and the question existed for a real reason rather than for want of looking.


## [2026-12-22] correction | GTA 6 was never "a standing claim on his evenings" — that was an invented inference

**He rejected it on 2026-12-22:** *"GTA 6 ist kein laufender Anspruch meiner Abende. Das war eine
Fehlinterpretation deinerseits zu meiner Aussage dass ich das Spiel noch länger spielen werde."*

**What he actually said** (2026-12-21 recap): the game was definitely worth it, and he will go on
playing it for a while. **What was written instead**: that it is therefore a standing claim on his
*evenings* — a claim about frequency and about when he plays, neither of which he mentioned. The
tell is the familiar one: he reported an intention, and the assistant converted it into a habit
with a time of day attached. An intent to keep playing says nothing about how often.

**Where it had already propagated in under a day**, which is why this is a log entry and not a
one-line fix: the `[2026-12-21] journal` entry above (left standing, append-only, and the wrong
phrasing is visible there on purpose), `areas/About Keven.md` — since superseded when gaming was
promoted to its own section — `wiki/games/Grand Theft Auto VI.md`'s play journal, and
`areas/Gaming.md`'s own promotion rationale, which described the retired hub bullet as having
carried "a standing evening habit" it never carried.

Both live pages corrected. The game page keeps the error visible as a dated correction beneath his
actual words rather than being quietly rewritten; `areas/Gaming.md` simply drops the invented
third item.

**The rule this is an instance of:** a verdict or an intention he states is recorded as what it is.
Frequency, time of day and habit are separate facts that need separate reports, and in this vault
an unrecorded frequency stays unrecorded — see the `game-journaling` skill, where the same trap
already governs ratings ("war es definitiv wert" is a quote, not an 8/10).


## [2026-12-22] data | The coffee series' 250 ml stand-in becomes his own figure: 17 rows lifted to estimated

**His answer, 2026-12-22:** asked whether the long-standing 250 ml assumption matches his actual
vessel, he said *"Bleibt bei ~250 ml, das passt."*

**What changed and what did not.** All 17 `guessed` coffee rows in
`data/nutrition/hydration.csv`, 2026-12-07 to 2026-12-22, were amended to `estimated`. **Not one
millilitre moved.** The volume stops being an assistant stand-in and becomes his own approximate
measure of his own cup — a provenance change. It is deliberately NOT `measured`: he endorsed the
estimate rather than measuring the vessel, so the scaling unknown is narrowed and owned, not
removed.

**The prompt was his wording, and it was deliberately not taken literally.** He wrote *"eine
Tasse"* where the series has always assumed a mug, and a cup and a mug differ by roughly 100 ml.
Switching the figure mid-series on an incidental word would have forked the series into two
populations whose averages cannot be compared — and his phrasing is not a measurement either. The
prior figure was carried and the question put to him instead, which is what a single answer then
repaired across the whole back-series.

**It repaired a real defect, not just a cautious label.** He had already confirmed ~250 ml from
options once before, on **2026-12-18** — that row was logged `estimated` for exactly that reason,
and then every later row fell back to `guessed`. A question answered once was being treated as
open, so the series was inconsistent on provenance rather than uniformly conservative.

**Consequence.** Six days whose fluid confidence floor was set by their coffee row alone — 12-07,
12-14, 12-16, 12-19, 12-20, 12-22 — now read `estimated` rather than `guessed`. Nine days stay at
`guessed` on *other* rows (recalled day totals, modelled clocks), which is correct and untouched:
the confidence column records how the VOLUME was obtained, never when the drink was placed, so
every other soft term named in those notes still stands.

**Verification, because an amend pass can silently destroy what it edits.** The pre-edit file was
compared field by field in code: 64 rows before and after, zero changes to any column other than
`confidence` and `note`, all 20 coffee volumes still 250 ml, the three already-`estimated` rows
untouched. Each row's original note was preserved and the lift appended, so the reasoning recorded
on the day it was written survives.

**Method note.** An earlier attempt batched all 17 amends into one script; its approval timed out
and nothing ran. Independent rows fail independently, so this pass ran in three blocks (4/6/7) and
a refusal could have cost at most one block.


## [2026-12-22] ingest | The heating defect becomes a project page; Bob contacted, nothing ticked

Two reports from him this afternoon, routed differently.

**[[Heating defect]] — new page.** The defect was noticed 2026-12-09 and reported 2026-12-10, and
had been living as day-file bullets plus two closed tasks. It crossed the promotion test on
2026-12-17 (getting into the heating manifold cabinet needed a bought tool — a slotted quarter-turn
catch, hence the Knipex TwinKey) and today it gained findings, a counterparty and a pending reply.
Timeline reconstructed from `journal/2026-12-09.md`, `2026-12-10.md` and `2026-12-17.md`.

**Today's findings, as he reported them:** the tests the Bauträger required were carried out, there
is **no signal at the actuators**, and he opened the corresponding levers by hand to check the flow.
A reply e-mail is **drafted and, as reported, unsent**.

**What was deliberately not written.** He did not say what the flow check showed, and that one fact
is what separates a control-side fault from a hydraulic one — so it is the page's first open
question rather than a guess. The number of affected actuators is likewise unstated; the page's
reading says "several" is an assumption, not a report. The draft e-mail's contents were not read
and are not in the vault: Proton is out of scope as a source, so only its existence is recorded.

**The levers are a diagnostic state, not a fix** — those circuits now heat unregulated — and the
page says so, because a later reader would otherwise take the manual opening for a repair.

**"Bauträger" against "the landlords".** The 2026-12-09/10 record routes both defects to *the
landlords*; today he says *Bauträger*. Kept as an open question rather than silently merged: a
Bauträger implies a Gewährleistung claim on a new build with its own deadlines, a landlord a
Mietmangel. They may be one party in his case, but nobody has stated it.

**Bob contacted about the anchor mounting; task 68 NOT ticked.** Recorded on
[[Cargo bike wall anchor]] as contact made and a reply awaited, with the chase left on the board
rather than duplicated onto the page — the same split that page already applies to the Bauhaus
callback. **A report of contact is not a report of completion:** "Termin ausmachen" closes when
there is a time, not when the message goes out. The heating's own task (34) closed on 2026-12-10,
so today's work belongs to no open board item and none was created to tidy the record.


## [2026-12-22] update | The heating's counterparty chain: landlord first, forwarded, now direct with the Bauträger

**Answered by him the same afternoon**, hours after [[Heating defect]] raised it as an open
question: the **first request went to the landlord, who passed it to the Bauträger**, and the
exchange is now **direct with the Bauträger**.

**Neither earlier record was wrong.** The 2026-12-09/10 day files route the defect "to the
landlords"; today's report says Bauträger. Those are the same thread at two stages, so the page
records a counterparty that *changed mid-case* rather than a contradiction to resolve. Worth noting
because the raising of the question was itself correct — the two words genuinely could have meant
two parties, and asking cost nothing.

**The legal frame is still NOT inferred, and the question was reframed instead.** A landlord
forwarding a defect to the builder is routine in both readings: a tenancy defect (Mietmangel, where
the landlord remains Keven's counterparty and merely delegates the work) and a warranty claim
(Gewährleistung against the Bauträger, with its own deadlines). Talking to the Bauträger directly
does not establish which. So the page now asks the question that actually has consequences: **who
owes the fix, as opposed to who holds the correspondence.**

Also updated: the page's opening paragraph, its timeline (a handover entry between 12-10 and 12-22,
with **no date** — he gave none and none was invented), and the `index.md` line.

## [2026-12-22] lint | Weekly review
Test run fired manually, two days after the scheduled 2026-12-20 pass. New window is 2026-12-21 to
2026-12-22 only; the real work was the backlog that the three earlier reviews wrote into `log.md`
prose, where nothing re-read it. `vault_lint.py`: 85 pages, 14 raw sources, finding set unchanged
from 2026-12-20. `inbox.md` holds one line, from today.

Changed in the vault:

- [[Training plan]] — the "MTS Latzug leg pad has no scale, find a reference mark next session" item
  had been asserting an action on a machine retired 2026-12-17 and last used that day. Closed as
  retired-with-the-machine, with the live successor question (the Gym 80 Latzug's thigh pad) written
  beside it. LT1 retest and pushdown tower stamped.
- [[Yuvomi]] — recorded the verified state of the completion loop. The dedup state file **does**
  exist and holds completions 2–5, 24 and 28–31; `journal/2026-12-19.md`, `journal/2026-12-20.md`
  and the 2026-12-20 review entry all assert that it does not, which is wrong and was never true.
  Those are append-only and stay as written; the correction is on the page, with the real gap
  (completions 32–59 absent, ≥10 of them already journalled by hand).
- [[Expected results if the current training continues]] — the 2026-12-20 review reported a
  contradiction between its 2.0 sessions/week input and "two weeks at 3.0". There is none:
  `training.py report` still prints 2.0. Corrected on the page and reframed as a question settled by
  W52 and W01 closing.
- `[since:]` stamps and decide-or-drop framing written into the `## Open questions` of
  [[Home lab open questions]], [[ntfy]], [[Yuvomi]], [[Gudrun]], [[Bouldering]], [[Work]],
  [[Fitness and health]] and [[Activity duration tracking]], each dated to the review or decision
  that first raised the item. Two items retired by reclassification: Gudrun's make and model is now
  a documentation gap rather than a question for him, and both [[Work]] items are parked until
  January and dropped from weekly tracking.

Also corrected: the 2026-12-06 review called `data/training/dashboard.html` a stale artefact whose
deletion was his call. It was regenerated 2026-12-19 and is in active use; no vault page ever
carried the claim, so nothing needed rewriting.

Yuvomi board state (undated tasks, an unchecked shopping item with no task behind it) was raised by
the 2026-12-20 review and is **dropped from this review's tracking**: `AGENTS.md` is explicit that
an absent or untidy record in the system of record is not a vault gap and must not be reported as a
finding. Nothing was created or ticked there. No contradiction was resolved and nothing deleted.

## [2026-12-23] journal | Morning of the 23rd: 82 kg, the porridge breakfast, and two new board tasks

Day file `journal/2026-12-23.md` created — nothing writes one unprompted since the morning brief
was retired on 2026-12-08, so his first report of a day has to create it.

Written from his report: got up 06:00 and weighed 82 kg, made breakfast and ate it with
[[Fabiola Papke]] (banana porridge, coffee with vly Barista), 08:00 dog walk of about 20 minutes,
planned the Christmas dinner and a second meal with the ingredients onto the shopping list, laundry
running, dishwasher loaded and started.

Rows written:

- Bodyweight 82 kg. W52 average 82.1 kg, flat against W50 (82.2) and W51 (82.1).
- Breakfast 11.0 g protein / 342 kcal, `estimated` — recomputed from the `bananen porridge` recipe
  plus the ~40 ml vly splash, reproducing 2026-12-21 exactly. The recipe identity is carried: he
  named the dish and gave no quantities.
- Coffee 250 ml, `estimated`, 06:30.
- `Dog walk` 20 min, `reported`, no start/end bound. Series now n=7, 15–35 min, median 30.

**The 06:30 on both breakfast rows was picked from options I offered, not volunteered.** He stated
06:00 for getting up and 08:00 for the walk, which bounds the meal without placing it. It lands on
the same 06:30 as the 2026-12-21 breakfast coffee, and that agreement is recorded as *not*
corroboration — one anchored value, not two observations converging.

**Error recorded on the day file:** the breakfast row was written by a call issued as a syntax
probe, in the belief that `nutrition.py meal` has a dry-run mode. It does not; only `amend` does.
The nutrient figures were correct and unmoved; the placeholder note was replaced through `amend`.

Yuvomi, on his instruction to create tasks for the jobs that had none and assign them to him:

- **73 `Wäsche waschen`**, due 2026-12-23, assigned Keven, **open** — one load in the dryer and one
  running is work reported as beginning, so ticking it would write a completion the system never
  observed.
- **74 `Spülmaschine einräumen`**, due 2026-12-23, assigned Keven, **done** (completion 60).
- **69 `Essen planen`** (due 2026-12-22) ticked (completion 61) — the planning and the shopping list
  are the task.
- `Einkaufen` (70) left open: the list was written, nothing was bought.

**No task was created for breakfast or the dog walk, on his explicit answer.** Both were put to him
because neither has ever appeared on the board or in the completion log; he answered "neither — only
laundry and the dishwasher". Recorded as a decision so no later pass offers to add them.

Two API facts worth keeping:

- The dishwasher job **has** board precedent the task listing does not show: the completion log
  carries task 13 `Spülmaschine aus- und einräumen` and task 33 `Geschirrspülmaschine Ein und
  Ausräumen` — one job under two titles, which is why `data/chores/activities.json` exists.
- `GET /tasks` with `archived: true` and `include_future: true` returned 41 rows while
  `GET /tasks/completions` references at least 15 task ids absent from it. An absence read off the
  listing alone is not an absence from the store.

**Correction to this session's own first claim:** it asserted that no completion-loop dedup state
file exists. It does, at `~/.hermes/state/yuvomi-journalled.json` — the `find` searched the inferred
names `*completion*` and `*journal_state*`, which the real filename matches neither, the same
false claim the 2026-12-22 review already corrected in three earlier day files. Completions 60 and
61 were appended to it; the 32–59 backlog is untouched and remains his decision.

No duration row for the laundry or the dishwasher — he gave no times, and both activities still sit
at 0 observations in the registry.

## [2026-12-23] journal | Midday: Butter Chicken cooked, and `Cooking` gets its first observation

Appended to `journal/2026-12-23.md` as a new sub-section of the day's assistant notes, plus two
bullets in his section.

- **Cooked the planned Indisches Butter Chicken** (Yuvomi recipe 8, 4 servings, vegan — tofu,
  coconut milk, tomato paste, basmati rice), started 11:00.
- **Third laundry load running, second in the dryer.** 60 °C through, coloureds running, sports kit
  and whites still to go.

**`Cooking` has its first observation since the activity was registered: 55 min, 11:00–11:55,
`reported`.** The tool prints the floor honestly — three observations before it yields a planning
figure. **The two bounds are deliberately unequal and the row note says so:** 11:00 is his own
stated clock, 11:55 is resolved from his "gerade" against the 11:58 report time and rounded to five
minutes per the 2026-12-21 convention. Start observed, end inferred, hence `reported` and not
`clocked`.

**No meal row.** He reported cooking, not eating. Two things are recorded for when he does eat it,
so neither gets guessed then: **four of the recipe's components are absent from
`data/nutrition/foods.json`** — tofu, coconut milk, coconut oil, tomato paste, which carry most of
the energy and protein — and **the pot's divisor is unknown**, because whether he cooked single or
double batch was not reported.

**Task 66 `Kochen` (due 2026-12-22) ticked, completion id 62.** It was put to him rather than
inferred: the task was yesterday's and today carried no cooking task, so whether this closed 66 or
needed a new row was his decision. He chose to tick 66. **The id was written into the dedup file
from the task id before being read back** — it happened to be right, but a dedup key asserted from
plausibility is the one field that must always be read; corrected by querying
`GET /tasks/completions` and noted in the day file.

**`Wäsche waschen` (73) stays open** — two loads short of the day's washing. No duration row for any
load; he has given no times, and the series takes one row per performance.

**Not written, deliberately:**

- **The meal-plan entries for 22-12 and 23-12 both carry the note "Am Montagabend vorgekocht", which
  did not happen** — yesterday's Butter Chicken was never eaten (dinner was the last Spätzle
  portion) and today's was cooked fresh this morning. Left as written and offered to him in the
  reply: correcting a note in his own records is a write he has not asked for.
- **No pantry decrement.** He reported no stock running out, so decrementing the tofu, coconut milk
  and tomato paste would be a background reconciliation rather than an action on his report.

## [2026-12-23] data | Lunch logged, and the food registry gains nine components plus the Butter Chicken recipe

Keven ate one of four portions of the Butter Chicken at 12:30 (his clock); Fabiola Papke ate a
second. Logged to Yuvomi: **805 kcal, 23.8 g protein, 40.2 g fat, 29.6 g saturated, 84.6 g carbs,
7.3 g sugar, 5.7 g fibre, 2.45 g salt, `estimated`.**

**Three questions were put to him in one form before the write, and each was a factor rather than a
refinement:** plain Naturtofu versus Raeuchertofu (~6 g protein per portion), a single versus a
double batch (the divisor), and whether rice was included. The third answer was the surprise — he
cooked **350 g of dry basmati where Yuvomi recipe 8 states 250 g**, worth +1.78 g protein and
+91 kcal on this portion. Recorded as a one-off deviation on the row; the registry recipe keeps the
recipe's own 250 g so it still mirrors Yuvomi.

### `data/nutrition/foods.json`: 81 -> 90 foods, 9 -> 10 recipes

Nine entries were needed because the dish could not be computed from the registry at all this
morning: `tofu natur`, `coconut milk`, `coconut oil`, `tomato paste`, `cornstarch`, `curry powder`,
`garam masala`, `cayenne pepper`, `ginger ground`. Plus the recipe `indisches butter chicken`
(Yuvomi recipe 8, 4 servings, vegan — tofu and coconut milk, no dairy and no poultry).

Verified with `check_json_entries.py` against `HEAD`: **LOST none, CHANGED none**, duplicate keys
none, counts up by exactly what was added. Key and alias collisions were checked against all 81
existing entries before patching.

**The class medians needed the class cut first, and that is the transferable part.** Open Food
Facts' `tofu` category is not a class — it holds silken/soft at 46–90 kcal, European firm block at
107–161, marinated filets at 170–256, smoked at 188 and minced at 267–279, so a median across it
describes none of them. Cut on a 100 kcal energy window plus a name filter: n=33. Coconut milk the
same, against coconut *drinks* (14–35 kcal), light cans (120–146) and coconut cream (201–252):
n=56. Tomatenmark n=38, Speisestaerke n=10. Every median set was then reconstructed at 4/4/9 plus
2 kcal/g fibre and had to land within a few per cent of its own declared median energy — tofu
-0.3 %, coconut milk +0.1 %, Tomatenmark +1.1 %, starch +0.3 %.

**Four members were rejected as physically impossible rather than merely outlying:** Grace 'Lait de
coco' at 18 g fat of which 2 g saturated (coconut fat is ~90 % saturated), ja! Tomatenmark at
54 kcal with 17.8 g carbohydrate, and two tofus whose declared energy missed their own macros by
15–20 %. Each rejection is named in the entry's `source`.

**A convention trap worth recording: this registry stores USDA carbohydrate BY DIFFERENCE, which
includes fibre.** Harmless on rice and onions; extreme on spices, where curry powder is 53.2 g
fibre out of 55.8 g carbohydrate, so an EU label for the same powder would declare ~2.6 g. The
cayenne row does not reconcile the EU way at all (376 kcal computed against USDA's 318, because
USDA applies spice-specific Atwater factors). Both entries carry the discrepancy in their notes
rather than having it silently resolved.

`garam masala` is a **declared proxy** on USDA curry powder — no composition authority lists it, and
third-party figures (333–389 kcal) bracket the curry-powder row rather than contradicting it. Same
footing as the existing ginger-root-for-fresh-turmeric stand-in.

### What the row says

- **Saturated fat 29.6 g in one portion, ~1.5x the EFSA/DGE ~20 g day reference** — 16.8 g coconut
  milk, 11.2 g frying oil. A property of the recipe, not of the portion.
- **Energy is an upper bound twice over:** the 4 EL of coconut oil went in the pan to fry the tofu
  rather than onto the plate (up to 121 kcal of this portion), and the coconut-milk class spans
  604–908 kcal per 400 g can (+-38 kcal per portion). Naming the can collapses the largest term left.
- **Protein is the tofu and the rice:** 14.0 g and 6.2 g of 23.8 g; the coconut milk gives 1.6 g.
- Salt 2.45 g, of which 2.25 g is the recipe's own 1.5 TL.
- **Batch audit open: 2 of 4 portions accounted for.**

Yuvomi: nothing written for this meal beyond the nutrition entry. **No pantry decrement** — checked
`GET /api/v1/pantry` (21 batches) and tofu, coconut milk and tomato paste have no stock line at
all, so creating one in order to decrement it would enter a holding the household never recorded.
No fluid row: he named the food only.

## [2026-12-23] journal | Afternoon: 900 ml Holy Energy as a period, a second dog walk, shopping announced

Appended to `journal/2026-12-23.md` — three bullets in his section, one assistant sub-section.

- **Holy Energy 900 ml, PERIOD 06:30-14:45, `measured`.** His "noch 900 ml" is in addition to the
  breakfast coffee. `measured` is CARRIED rather than restated: 900 ml is the bottle he mixes one
  scoop into, confirmed 2026-12-21 as one bottle in one go, and the confirmed-stand-in rule says that
  answer travels forward instead of being re-asked. The window is partly mine and the row says which
  half - "seit heute morgen" is his start bound but not a clock, so 06:30 comes from the day's first
  logged drink and 14:45 from "bis jetzt" against the 14:47 report time. The even spread is a MODEL,
  so no spread, gap or late-share figure for today is an observation while 1 of 2 timed drinks is a
  period.
- **Second `Dog walk`: 30 min, `reported`, `--allow-duplicate`, scope "early afternoon round".** Two
  outings six hours apart; the scope column is the only thing keeping them apart, as on 2026-12-22.
  No start/end stored - "gerade" places it near 14:15-14:45 but storing that would turn his round 30
  into arithmetic off a clock he never read.
- **Series caution recorded on the row:** `Dog walk` is now 15-35 min at n=8, median 30 - but 30 is
  largely ONE figure reported repeatedly (twice on 12-22, again today) beside this morning's 20. Self
  reports accumulating, not independent measurements converging.

**Nothing was ticked.** The shopping is announced, not done, so `Einkaufen` (70, due today) stays
open - an errand he is about to run is not a completion.

**The errand-versus-board cross produced exactly one useful pairing, and it is a negative one:** the
shopping list is not a supermarket list. Antikal, Bildschirmreiniger fuer TV and Masken need a
drugstore, so one supermarket trip cannot close task 70 by itself.

**`Seidentofu 400 g` is on the list beside `Raeuchertofu 400 g`,** which makes three tofu types in
the house and is worth a flag precisely because of this morning's registry work: silken 46-90 kcal
and 4.7-9.7 g protein per 100 g, plain firm block 130 and 14.0, smoked ~188 and 20.7. The next tofu
meal cannot be computed until the type is named; the `tofu natur` entry carries that warning.

Observed, not his report and not attributed: the shopping list went from 23 unchecked items at 09:40
to 31 now (eleven added, three gone), and three tasks appeared for tomorrow - 75 `Saugen`,
76 `Bad putzen`, 77 `Kochen`, all due 2026-12-24. Recorded because the item count is cited above.

## [2026-12-23] data | Barebells Chocolate registered, and a generic alias that would have resolved to the wrong flavour

He drank a Barebells Milkshake Chocolate at ~16:20 (his "gerade" against the 16:24 report clock).
Two rows: snack **188 kcal / 24.1 g protein, `tracked`** and its 330 ml fluid row, `measured`. A
sealed single-serve bottle, so the volume is a package declaration and there is no portion question
at all - that is what earns `tracked` with nothing weighed.

### The flavour was a real question with a near-null answer

New entry `barebells milkshake chocolate`: 57 kcal / 1.3 g fat / 0.8 g saturated / 3.6 g carbs /
3.5 g sugar / 7.3 g protein / 0.20 g salt per 100 ml. Against the vanilla sibling that is **3.3 kcal
lower over a 330 ml bottle and IDENTICAL in the tracked column** (24.09 g protein both ways). The
per-flavour rule still earned its keep: that equivalence is only knowable by reading both labels,
and the figures could as easily have diverged.

**A crowd record was rejected, and the signature is the transferable part.** Open Food Facts
7340001800944 - the *German-market chocolate* EAN - declares 58 / 1.4 / 0.9 / 3.8, which is the
**vanilla table in every column except sugar**. A contributor copied the sibling flavour onto the
chocolate barcode. It loses to barebells.de's own page, whose per-100 g and per-330 ml columns
cross-check each other exactly at 3.3x on all seven columns, plus the Swedish (7340001804195) and
French (3339955220629) records, which both agree with the manufacturer. The computed bottle
reproduces the maker's per-bottle column exactly. Do not re-adopt the German crowd record.

### The alias trap, which is the finding worth keeping

The vanilla entry carried the generic aliases `barebells` and `barebells milkshake`, and
`canon_food` returns the **FIRST** match by dict order. With a second flavour registered, a bare
"barebells" would have silently resolved to vanilla - forever, and with a full set of plausible
figures attached. **A generic alias is safe only while a line has one member.**

Both generic aliases were removed from the vanilla entry. `canon_food("barebells")` now raises and
offers both flavours as near-matches, which is the correct behaviour for an ambiguous term; verified
by driving the real function rather than by reading the diff. The cross-reference was written into
**both** entries, each naming the other and the columns that differ.

Registry 90 -> 91 foods. `check_json_entries.py`: duplicate keys none, `LOST: none`,
`CHANGED: barebells milkshake vanilla` (the aliases and the note, intended).

### Left alone, deliberately

- **The hydration factor stays at the registry default for the fourth time.** `shake` carries 1.0,
  justified in its own source note by his shakes being PEA-PROTEIN based; this product is real dairy
  (low-fat milk 64 %, milk protein concentrate 31 %) and the registry's `milk` entry carries a
  MEASURED 1.50 from Maughan 2016. At 1.5 the row would count 495 ml rather than 330 ml. Logged at
  the default to stay comparable with the 2026-12-07, 12-12 and 12-16 rows instead of forking the
  series. The open question belongs to the `shake` ENTRY, not to any row: splitting it into a
  plant-base and a dairy-base factor retroactively moves every Barebells row, and that is Keven's
  decision.
- **Size assumed, and named as this row's only soft term:** 330 ml from the German chocolate SKU and
  his own three previous Barebells rows. A 165 ml bottle exists in the line (not found for chocolate)
  and would halve every figure.

### Shopping

**Round 1 done, `Einkaufen` (70) left OPEN** - he said outright he has to go out again, so his own
half is unfinished. Not the counterparty case; simply an incomplete errand.

The list corroborates the report and shows what the second trip is for: **26 of 31 items cleared, 5
remain** - Rotwein, Antikal, Bildschirmreiniger fuer TV, Masken, Aufbackbroetchen. Four of the five
are exactly the non-supermarket items flagged at 14:47, so the drugstore split predicted before he
left is what is left over. He checked the items off himself; nothing was ticked from here.

## [2026-12-23] journal | Laundry closes, and a third dog walk graded a class lower than its siblings

- **`Waesche waschen` (73) ticked, completion id 63** (17:55 CET), read back from the API rather
  than inferred. The task was created OPEN this morning while two machines were still running - work
  reported as beginning is not a completion - and closes now on his own report. Three loads: 60
  degrees, coloureds, and the sports kit and whites still owed at 11:58.
- **He scoped it himself ("durch (waschen)"), so `Waesche einraeumen` (58) stays open.** Putting the
  laundry away is a different job, open since 2026-12-22; sweeping it along would write a completion
  the system never observed.
- **Still no duration row for the laundry** - no times given for any of the three loads, so
  `Laundry: wash` sits at zero observations after a day it ran three times. Stated rather than fixed
  by guessing.
- **Third `Dog walk`: 15 min, `guessed`, scope "short evening round", `--allow-duplicate`.** Three
  outings today, three scopes, three rows.

**The confidence grading is the entry worth keeping.** He volunteered only the word "kurz"; the 15
minutes came out of a list of options I offered (5/10/15/20), so the figure carries MY anchoring and
is graded `guessed` - while this morning's 20 and this afternoon's 30 were unprompted and are
`reported`. **Three rows of one activity on one day legitimately holding two confidence classes is
information, not an inconsistency**, and the next session should not tidy it into uniformity.

The options were a plain spread with no recommendation, and none was labelled with what an earlier
row held - a carry-over wearing an observation's clothes is exactly what that rule prevents. The
~17:50 clock (his "gerade" against the 17:53 report time) is NOT stored as a bound, because
start/end would make the writer compute the duration and dress a picked value as a clocked span.

**This is the first sub-20-minute walk since 2026-12-19 and the series needed one** - the band had
been filling with repeated 30s. But it widens the spread (15-35 min, n=9) on weaker evidence than
the figures beside it, which is the caveat the row carries.

His "nochmal" is an ordinal and it reconciles: three walks reported, three rows on file.


## [2026-12-25] ingest | Ski trip March 2027: priced options against a 600 EUR per-person ceiling

Keven asked for research into a ski-and-wellness week with [[Fabiola Papke]] and their friends
Jonas and Kaedy, using last winter's Designhotel Walliserhof (Brand im Brandnertal) as the
reference. Filed as [[Ski trip March 2027]] with the harvest at
[[Ski trip price harvest March 2027]]; raw table at
`raw/clippings/2026-12-25-ski-trip-2027-price-harvest.md`.

**The brief moved three times in one afternoon, and that is the lesson worth keeping.** The same
phrase - "600 Euro fuer 4 Naechte" - was successively read as per couple for lodging only, per
couple including the lift pass, and finally **per person including half board and the lift pass**.
The first two readings make the trip arithmetically impossible and a full research pass was
dispatched under each of them before the correction arrived; the third makes it comfortable. Two
fan-outs (6 children, then 5) were discarded as a result, and a third was run once the basis was
fixed. **A budget is a number AND a denominator AND an inclusion list**, and all three belong in
one clarify call before any research is dispatched - this is now the opening gate of the
`priced-options-research` skill.

He also stopped all research mid-pass and asked for the vault to be reverted; one raw clipping
written at that point was deleted and the tree returned to a clean `git status`. The later writes
above were made only after the parameters settled on early March, 600 EUR per person, max 6 h.

**The finding.** The budget buys a far bigger and more snow-sure ski area than Brandnertal's
51-64 km, but not a Walliserhof-class spa. Inside 600 EUR per person the lift pass can reach
**541 km** (Zillertaler Superskipass) or **275 km** (SkiWelt Wilder Kaiser-Brixental), but the
houses are Gasthoefe with a sauna at best. Four-star hotels with an indoor pool start at about
**630-720 EUR**, so the spa requirement costs roughly **30-120 EUR per person** over the ceiling -
a bridgeable gap, and the decision now sits with the group.

**Two methodological points that changed the answer, both from checking rather than assuming:**

- **Teaser "ab" prices did not survive a date query.** SnowTrex advertises Hotel Soulsisters
  Kaprun at "4 Naechte ab 599 EUR"; asked for real dates it returned 649 EUR on 17.01.27 and no
  availability at all in early March, while REVIER Boutique Kaprun quoted 849 EUR for 07.03.27
  against the same 599 EUR teaser. Early March is high season. Every figure on the pages is a
  dated quote for that reason.
- **Three candidate regions failed the 6 h drive limit, and only measurement showed it.** Bad
  Kleinkirchheim 6.36 h, Nassfeld 6.46 h, Bad Gastein 6.54 h (OSRM, Karlsruhe). A delegated pass
  had ranked a Bad Gastein hotel third overall on price and spa before any drive time was checked.

**Checked rather than asserted:** the Walliserhof's own current list (131-401 EUR per room per
night, three spa areas, 55 EUR vegan/classic evening menu) was read first and used as the scoring
rubric, per the price-the-reference-first rule.

Open and deliberately unresolved: which way the group trades spa against price; whether 600 EUR
is a ceiling or a target; and **vegetarian provision, which is "auf Anfrage" at every shortlisted
house and never a printed menu** - that needs a phone call per candidate, not another search.
Nothing is booked and no enquiry has been sent.


## [2026-12-25] ingest | Ski trip: Tiroler Zugspitz Arena added, and a case where the components beat the bundle

Four more researchers from the superseded 300-EUR-per-person brief reported after
[[Ski trip March 2027]] was already written and committed. Most of their work was aimed at the
wrong ceiling and is not carried over - but one finding is new, verified at source, and is now on
the page.

**Tiroler Zugspitz Arena** (Ehrwald, Lermoos, Berwang, Bichlbach, Biberwier + Garmisch and
Mittenwald on one card): **213 piste km, 87 lift installations, incl. the Zugspitzbahn and the
Zugspitzplatt glacier**, measured **3.3-3.4 h** from Karlsruhe - the second-shortest drive of any
candidate. The 4-day Top Snow Card is 268 EUR normally but **241 EUR on the Superskiwochentarif**,
and the printed discount windows are season start-18.12.2026, 09.01.-29.01.2027 and
**06.03.-19.03.2027** - the last one lands exactly on his window. Read from the operator's own
tariff, <https://www.bergbahnen-langes.at/tarife/winter/>.

**The structural point, and the reason the bundle search missed it entirely: here the components
beat the package.** 600 - 241 = 359 EUR for four nights half board, about 90 EUR pp/night, which
buys a four-star spa house in that valley. Bought as a bundle the same region prices WORSE - Hotel
Thaneller **** Berwang ("Wellnessbereich mit Schwimmbad") 689 EUR for 06.03.27 with the pass valued
at 502 EUR, Rotlechhof **** 709 EUR. The Superskiwochen rate is a direct-sale discount conditional
on a local guest card, so an operator cannot pass it on. **The standing advice to check the bundle
market before declaring a budget impossible still holds - but it has a mirror: where a region's own
discount is conditional on buying direct, the bundle is the expensive route.** Both checks belong
in `priced-options-research`.

The lead is **not closed**: no four-star spa hotel in Ehrwald or Lermoos could be priced, because
those houses load rates by JavaScript and publish nothing retrievable (Alpenhof Ehrwald with a
Zugspitz-facing panorama pool, Laerchenhof Lermoos with a 2.500 m2 spa). The 90 EUR/night figure is
therefore an affordability headroom, not a quote, and it is written on the page as such plus a new
open question. One enquiry each would settle whether a 213 km glacier area, a 3.3 h drive and a
Walliserhof-class spa fit inside 600 EUR - the best unexplored combination in the whole search.

Also filed as a footnote: **Jungholz runs no lifts at all in 2026/27** (bergfex). It is three hours
away and appears on cheap-ski-area lists, so it will come up again.

Not carried over, for the record: the Czech, Vosges/Black Forest and cheap-Austrian-valley passes
were researched against the 300 EUR ceiling and are irrelevant at 600 EUR - their areas are small
and low, and price stopped being the binding constraint. One figure from that work is worth keeping
as calibration: the cheapest fully-sourced combination anywhere within 6 h was Laterns at 404 EUR
pp (27 km, no spa), which is what the floor of this market actually looks like.

## [2026-12-25] session | Workout B: a prescribed load that cannot be set, and a stale open item that cost a prescription

Fifth full B session, all seven slots, 19 sets, 65 min, plus 25 min of easy cardio. **Every slot
holds its load** — not one closed its range, which reads flat and is not: four slots measured their
load rather than assuming it, and two defects were found that each would have put a wrong number on
a machine.

- **`dashboard.py` prescribed 15.625 kg for the face pull, and that load does not exist.** 15.0 kg
  was pin 13.75 plus **both** 0.625 kg add-ons, so the add-ons were spent; the next settable load is
  the next pin, 16.25 kg. He loaded 16.25 at the machine, so nothing wrong was lifted. **This is
  worse than the 2026-12-19 retired-machine and 2026-12-21 fused-ramp defects, because an unsettable
  load does not fail** — it reads as an ordinary small step, he loads the nearest thing to it, and
  the series records a load nobody chose.
- **The identical defect was sitting in the Pallof slot, in the prose as well as the code.** *"Then
  take 13.125 kg"* has stood on [[Training plan]], in the slot note and in the row notes since
  2026-12-17. 12.5 kg per side is likewise pin 11.25 plus both add-ons, and 12.5 is not itself a pin,
  so **13.125 cannot be loaded at all** — the real step is a whole pin at **13.75 kg, +10 % rather
  than +5 %**. It would have been loaded the session the slot finally closed its range.
- **Fixed structurally rather than per figure.** `increment_kg` is the smallest step a machine
  *offers*; it does not say that step is available from every position. The three cable slots now
  carry a `load_grid` (pin start, pin step, add-on weights) and `next_settable_load()` returns the
  smallest settable load above the current one, naming the percentage when the step is a whole pin.
  Verified before writing: candidate JSON built in memory and asserted to add exactly three keys and
  change nothing else, every load ever logged on these towers checked to sit on the declared grid,
  and no-grid machines confirmed unchanged against the Latzug and hip thrust.
- **A figure published in the session recap was wrong and the tool caught it — 17.5 kg, where the
  answer is 16.875.** The reasoning that had just found the defect then over-applied it: 16.25 *is* a
  bare pin, so the add-ons are not spent there and the next load is pin plus one add-on. Running the
  tool is what separated the two.

**A stale open item cost a wrong prescription, and that is the process lesson.** The session guide
prescribed an LT1 step test **that had already run on 2026-12-23**; Keven caught it mid-session. The
answer (130 bpm at 7.0 km/h, an 11 % pace improvement at the aerobic threshold) had been on the plan
page since the 23rd, twenty sections above an open item still reading *"OPEN, and it is now the
oldest unanswered measurement question in the plan"*. **An item is not closed until its own entry
says so** — the open-items list sits at the end of a 2700-line page, so a stale entry there is the
most authoritative-looking wrong thing in the file. Close items in the write-up that answers them,
in the same pass, exactly as a mirror edit must follow a retirement.

Results and decisions:

- **The Latzug's written prediction came true and changed the protocol.** 11 reps at 60 kg on fresh
  lats against the pre-session *"clearing 10 means the fade was the opener"* — so 2026-12-21's steep
  9 → 6 was the failed 65 kg opener and no ceiling question arises. First session giving three
  measurements at one load on this slot (11/8/6, all at failure). **But taking set 1 to failure makes
  double progression unclosable**, since sets 2-3 can then never reach the 10 top. Put to him as a
  real choice; **his call: sets 1-2 stop at the range top, set 3 is the AMRAP, like every other
  slot.** Cost stated and accepted — sets 1-2 become floors again. Side finding: **65 kg is a
  legitimate future load**, since 8 reps to failure on fresh muscles sits inside the 6-10 range.
- **The face pull's rep count is now the suspect part, not its load.** A second step (+8.3 %) was
  absorbed with **zero** rep cost: 15 at failure, exactly as at 15.0 kg. That is the control-limit
  signature, but the likelier reading is that **15 is the top of the prescribed range** — two
  different loads failing at precisely rep 16 is a coincidence where a count anchored to the
  instructed target is not. So that 15 is probably a floor wearing a `failure` stop, the slot's old
  blind spot recurring after it was thought fixed. **Fix is the instruction: next session the AMRAP
  set is issued without naming 15 at all.**
- **Hip thrust (8/8/6) and cable curl (12/10) reproduced their previous session exactly, and neither
  is called a ceiling.** Two identical sessions are consistent with a ceiling *and* with a load that
  has not moved yet. That is the inference made about the chest press on 2026-12-15, reproduced
  2026-12-19 and upgraded to "tested", then falsified 2026-12-23 at an unchanged 47 kg. **A
  recurrence confirms the measurement, not the explanation of it.** Both hold; holding runs the test.
- **The shoulder press went up 25 % instead of 20 %, and it landed correctly.** He could not find the
  2 kg plates and used 2.5 kg per side, so 25 kg rather than the prescribed 24. An availability fact
  about loose plates, **not** a correction to the machine — `increment_kg` stays 4.0. The step cost
  three reps on the AMRAP (8/6/6 against 8/8/9 at 20 kg), which is an increment landing where one
  should. Set 2's failure at 6 is the session's real measurement on this slot.
- **The Pallof's numbers are identical to 2026-12-21 and the session is better.** On the 21st set 2
  lost the position at rep 13 and ran to the prescribed 15 anyway, because the criterion had been
  issued for set 3 only; today it was live from set 1, so a 15 is 15 clean reps. Twelve clean plus
  three compensated against fifteen clean — the 2026-12-21 prescription error corrected, and the case
  for pre-set criteria over post-hoc questions.
- **Leg curl 20/20/16 against 20/20/14**, two reps better on the only measuring set. Four short of
  closing, after which the only move is the +25 % jump — the range extension is a one-time lever and
  is spent.

Closed: the LT1 retest (answered 2026-12-23), the Latzug's fresh-muscle question, the Latzug set-1
protocol, and **the Gym 80 Latzug's thigh-pad scale — there is none.** That last one was asked once
at the machine and recorded as a property of the station rather than carried as a gap, unlike the
MTS's stepless leg pad, which was asked three times and then retired unanswered with its machine.
The consequence stands: the pad setting is not reproducible, so the 60 kg baseline rests on grip and
load alone.

**Session length 65 min, `reported`** (16:27-17:32, message-bounded, not clocked). Start is his own
*"legen los mit der shoulder press"*, **not** the session's first message at 16:13, which asked for
the guide while he was still travelling. The 25 min of cardio is **deliberately excluded** — it is a
Yuvomi record and would put the same minutes in two series. `Strength training` now has a planning
band for the first time: **54-90 min, median 66, n=4**, with the two B sessions at the extremes;
2026-12-17's 90 min carried one-off orientation cost (new machine from photographs, ramped from zero,
two stacks re-measured, two machines occupied), so today's 65 is the better B reference.

No Yuvomi write: no training task exists on the board and none was due. No food or drink rows — he
reported none and was asked.


---

## [2026-12-25] query | Open-questions sweep, five answered

**Kind:** gap sweep across the vault's own `## Open questions` sections, plus the write-back.

46 pages carried open questions, 363 lines in total. Grouped by cost to answer and put to him as
five: the four cheap-but-consequential ones and the two standing decisions only he could make.
All five came back answered. What changed, page by page:

- **Bouldering was climbing only, no weight room** (closing the 2026-12-08 question with the live
  consequence). So the chest press and leg press baselines of 2026-12-05/07 are a **true untrained
  starting point, not a detrained one** — the faster of the two for novice adaptation. Written to
  [[Bouldering]] (*What is actually known*, and the push/pull inference now rests on a stated fact
  rather than an absence of mention) and propagated to
  [[Expected results if the current training continues]], whose modality qualifier moves the
  favourable way. Three bouldering questions remain open: why he stopped, stopped-or-paused, and
  the grades.
- **The waist and resting-HR series are deferred, not dropped** — *"aktuell nicht, fangen wir
  später an"*, so neither of the two options offered (fixed weekly slot, or drop) was taken and
  there is no start date. Recorded as a status note on [[Fitness and health]] with the question
  retired, and the heading corrected from "started 2026-12-17" to "decided". The cost is written
  on [[Expected results if the current training continues]]: the weight-up/waist-flat
  falsification test **cannot be evaluated at all** until the waist series exists, so verification
  currently rests on bodyweight plus the monthly photos, which show where shape changed but yield
  no number. Not to be re-raised until he says to start.
- **The paper-recycling contradiction is closed undecided** — *"Weiß ich nicht mehr"*. The vault's
  only contested block now carries a dated closure in `journal/2026-12-11.md`: the bullet stays
  under the 11th because a first-hand account beats a tick timestamp as a record of when the bin
  went out, with the board's 10th kept beside it, and no later pass is to "fix" the date in either
  direction. [[Activity duration tracking]] retires the question; the series gap survives it, since
  no minutes were ever reported for either candidate day.
- **Fabiola is not using [[Yuvomi]] yet — she needs time to adjust.** A third reading neither
  branch of the question covered: not a refusal, not adoption, a pending change of habit. The
  eighteen days of single-user traffic are explained rather than damning. Closed on [[Household]],
  [[Yuvomi]] and [[Yuvomi for shared calendar, tasks and meals]] with the same instruction —
  **re-check by looking for a record carrying a `user_name` other than Keven, do not ask again** —
  and it narrows (does not answer) the who-would-use-it question on
  [[Self-hosted YouTube frontends for the home lab]].
- **Decision: the completion-loop import half is retired.** Offered the three ways out of a backlog
  of 28 unimported completions — backfill the dedup state and run a pass, write a cut-off date into
  it, or drop the import direction — he chose to drop it. *He reports, the agent journals and ticks
  off.* A completion he never mentions is now **invisible to the journal by design**, which is the
  accepted cost rather than a gap for a later review to re-find, and
  `~/.hermes/state/yuvomi-journalled.json` has no consumer (inert, not wrong; deleting it is his
  call). Written to [[Yuvomi]] *Open questions*, with the 2026-12-07 design kept in its original
  wording and marked superseded in half; to `AGENTS.md` *The task-completion loop*, whose
  scheduled-pass paragraph is replaced and whose deduplication bullet is removed; and to the
  `second-brain` skill. The weekly-review prompt was checked and encodes none of this, so it
  needed no change.

Two stale questions closed in passing, both answers that had been sitting on a sibling page:
**MCP versus REST** (answered 2026-12-07 on [[Yuvomi]], still being asked by its own query page
eighteen days later), and **the body-composition gap** on the projection page, which needed the
deferral above rather than a fresh answer.

**Not asked, deliberately:** the two [[Work]] questions and the two on [[Schwarz Digits]], parked
until January by their own terms; the 2.0 sessions/week input, which is decided by looking when
W52 and 2027-W01 close; and [[Gudrun]]'s make and model, a documentation gap rather than a
question. Left open for a later round: the band roster's three identical "how long have you played
together" questions, the bekanntenkreis "how do you know them", his mug and glass volumes, the
gym "Fit In", the four live [[Heating defect]] items and the [[Ski trip March 2027]] group
decisions.


---

## [2026-12-25] query | Heating defect, four open questions answered and one reversal

**Kind:** gap sweep, second round — the four live items on [[Heating defect]] plus the status of
the reply, put to him as five questions. All five answered. Two change the page's reasoning rather
than merely filling it in.

- **The reply to the Bauträger was sent between 12-22 and 12-25; no answer yet.** The case is
  blocked on the counterparty, and **nothing on the board holds it** — Yuvomi task 34 was scoped to
  *reporting* the defect and closed 2026-12-10, so the matter has been live and unowned for fifteen
  days. That is the closed-reporting-task failure the skill names, observed in the wild; recorded in
  the page's timeline and under *Not recorded here* so a brief's silence on it is explained.
- **REVERSAL: exactly two actuators show no signal, the bedroom's and the bathroom's.** *Reading it,
  carefully* had reasoned that "several actuators failing at once makes a common upstream cause more
  likely", explicitly flagging "several" as an unverified assumption. It was wrong, and in the
  informative direction: a blown fuse or an unpowered wiring centre would silence every circuit, not
  two. The suspects move to what those two circuits do **not** share with the rest — their own
  thermostats and wiring, or their two channels on the wiring centre. Corrected in place with the
  superseded weighting named, per the don't-overwrite-contradictions rule.
- **The bathroom's lever was confirmed open and it stayed cold.** The page had carefully kept two
  readings alive ("he said the bathroom stayed cold, not that he opened its lever and it stayed
  cold"); the first is now established, so the bathroom has **two stacked faults** rather than one
  unexplained room. The towel-radiator-on-another-circuit candidate survives as the only one that
  would still make the test misleading, and is now the first thing worth checking.
- **Tenancy, landlord remains obligated.** The Bauträger carries out the work; the duty does not
  travel with the correspondence. Consequence recorded: the landlord is who to hold to it if the
  Bauträger goes silent, and he is currently outside a thread he has not left.
- **No deadline from anyone.** Written as the finding it is rather than as reassurance — nothing
  obliges a reply by any date, so a silent counterparty can run indefinitely while the flat is cold.

**Opened in the same pass:** how long the bathroom has been unheated and whether a Mietminderung is
being considered — raised by the four answers together (defect noticed 2026-12-09, landlord
obligated, no deadline anywhere), and nothing in the vault speaks to it. **Retired as moot:**
whether the draft carried the bedroom/bathroom differential, since the mail has gone.

Still unrecorded, and lower value now: what exactly the Bauträger asked to be tested. It lives in
his mail client and would only matter in a dispute about completeness.

## [2026-12-26] query | Question round: five vault items, four answered, and a band researched from its own site

Asked as one form rather than serially, after he said "bereite mir eine weitere Fragerunde vor um
offene Fragen aus dem Vault zu beantworten". Candidates were the `[since:]` items across the vault;
**one was excluded because the system can read it** — whether the 2.0 sessions/week input on
[[Expected results if the current training continues]] is stale is answerable from
`data/training/sessions.csv`, so asking him would have spent his attention on a lookup — three
complete weeks sit at 3/week (W50, W51, W52), not 2.0. Also deliberately not re-asked: the mug and
glass volumes, which the 12-25 session concluded will not arrive by prompting.

**Closed outright:**

- **Rauchstopp milestones — left alone, no marks at all.** Chosen over monthly and over round marks.
  Recorded on [[Fitness and health]] as a **standing instruction binding future sessions**, not as a
  closed data gap: the cessation date stays as a health fact and keeps feeding the threshold caveat,
  but nothing may surface a dated milestone from it, and it must not be re-asked as the dates come
  round. Open since 12-04, the oldest item in the vault.
- **Bouldering is PAUSED, not ended.** Closed on [[Bouldering]], open since 12-08. The planning
  consequence is live rather than historical: a return would have to displace lifting sessions, not
  stack on them. It also sharpens the sibling question — the cause is something reversible, so what
  would bring him back is the useful form now.
- **He is privately friends with all three bandmates.** Opened 12-25 as a group property with the
  attribution deliberately unassigned across [[Benjamin Ashbrooks]], [[Rupert Benda]] and
  [[Christian Zander]]; asked which, he answered all three, so each page now carries it as a fact
  about that person. Closed one day after it was opened.

**Answered by research, at his instruction** ("die Bandgeschichte kannst du auf reaching62f.com
recherchieren"), read 2026-12-26 — note the site answers over **http only**, https does not resolve:

- **[[Reaching 62 F]] rewritten.** It is a **GbR**, active **since 2014** (earliest gig 29.03.2014),
  with **three releases** — *Inner Ocean* (2014), *Chronicles of a Dying Sun* (2018, a concept
  album), *Exposure* (2019) — and roughly **40 shows to 2024**, peaking 2015–2019 and topping out at
  **Das Fest's main stage, 21.07.2017**. Press in Die Rheinpfalz and musicinform. That closes "any
  releases to date" with a number.
- **The name is the exoplanet Kepler-62f**, stated on the band's own About page. The page had read
  it as a temperature while explicitly flagging that as unconfirmed — the flag was right and the
  guess was wrong.
- **It does NOT close "how long the four have played together", and the page says so.** The site
  gives the band's age, not the line-up's; the Impressum naming these four was last edited
  2024-04-15, which is a floor. Narrowed on four pages, closed on none.
- **The site is frozen at 2024-04-15** and still shows the April 2024 gig as upcoming, so it cannot
  corroborate the 12-25 recording status and must not be read as contradicting it. Recorded as a
  property of the source.
- **Opened by the research:** the five-year gap between the 2019 and 2024 shows, which the site
  records and explains nothing about.
- Not ingested to `raw/` and given no `wiki/sources/` page — ingest is discuss-first, and this was
  research feeding a project page with citations rather than a source capture. Offered to him.

**Answered, and it made things worse rather than better:** the young-Gouda slice weight. He said
"~2" slices are left where the audit predicted zero, which is a **hedged estimate, not a count**, so
it settles nothing and was not treated as a measurement. Two readings now survive and they differ by
a quarter on every Gouda figure — one pack of ~8 slices at ~22 g, or a second pack opened in the
period leaving the declared 29 g intact. Recorded in the registry entry with the settling answer
named: **one slice on the scale**, not another count.

## [2026-12-26] correction | The projection corrected: adherence closed, bodyweight flat, limiter moved

He asked for [[Expected results if the current training continues]] to be corrected after this
session reported its 2.0 sessions/week input as stale. **The correction is two-sided and is not the
upgrade the stale input implied.**

**First, my own figure from earlier in the session was sloppy and is superseded here.** I had said
"2,0 vs 3,0"; `training.py report` prints **2.5** (W49=1, then W50/W51/W52 each at 3). The mean is
dragged by the ramp-up week, so the number that matters for a projection is the **run** — three
consecutive complete weeks at target — not the four-week average.

**The page's own test was honoured rather than pre-empted.** It set the condition as *"if W52 and
2027-W01 both close at 3"* with an explicit *"no silent edit to the assumption in the meantime"*.
W52 holds three sessions with only 12-27 left to run, so that half can no longer fail; **2027-W01
has not happened**, so the judgement stays open until 2027-01-03 and the page says so in the section
itself. The edit is on his explicit request, which is what makes it not silent. The superseded
2026-12-22 reasoning is kept **as a block quote with its false present-tense claims named**, rather
than deleted.

**The real finding was not adherence at all: bodyweight has gone flat.** Weekly averages over 21
readings are 80.90 (W49), **82.20 / 82.07 / 82.22** — the three post-ramp weeks span **0.15 kg**.
The entire printed `+0.44 kg/week` is the W49→W50 step of +1.30 kg, the water-and-glycogen jump the
page itself predicted at two weeks. Strip it and nothing has moved. This is four weeks in, which is
exactly the window the page nominated for bodyweight becoming readable, and **the answer is the
opposite of the risk it flagged**: it warned about a settled rate above +0.3–0.4 kg/week meaning fat
gain, and the settled rate is ~0.0.

**Consequence for the projection, stated on the page: flat weight is maintenance, so there is no
energy surplus**, and the 0.5–1 kg/month figure the 2–4 kg band rests on comes from novice studies
that assume one. What survives is **recomposition**, better supported here than usual because
2026-12-25 established his legs and pressing start untrained rather than detrained — but it is the
slower route, so the band's **lower half (~2 kg)** is now the live reading. The band's endpoints were
not moved; what moved is which variable decides where inside it he lands.

**So the limiter has moved from adherence to intake**, and the two intake measures now disagree with
each other less than they used to: protein closed **below, in, below** across W50–W52 (131 / 149 /
125 g/day) rather than sitting at the floor, with the W52 dip driven by the holiday (106 g on 12-24,
93 g on 12-25). The page's protein row for W51 had been written mid-week at n=4 and closed at n=7,
which is why it read "at the low edge" and is in fact comfortably in band.

**Three stale claims on the same page were corrected while in there**, since leaving them would have
left it self-contradicting: the data-basis paragraph (6 sessions/114 sets/13 readings → 10/192/21),
the "all three live measures sit below target" framing, and a falsification condition asserting the
waist series makes fat gain "directly measurable" when that instrument has been deferred since
12-25 and has never taken a reading. **Added one falsification condition**: bodyweight staying flat
for another four to six weeks with protein in band and strength still climbing would make the band
wrong at its top end — now the most likely way this page proves optimistic.

**Promoted to the page's highest-value open question:** whether the protein shortfall is intake or
reporting. 67 of 101 meals are soft. With adherence closed and weight flat, intake is what the
projection turns on and it is the worst-measured of the three.

**Also today:** he agreed to **weigh one Gouda slice** next time rather than count the pack, which is
the settling answer for the declaration this session wrongly claimed to have corroborated. Recorded
in the registry entry as a **pending measurement, not an open question** — not to be re-asked — with
the two outcomes written out: near 29 g vindicates the declaration, near 22 g means every Gouda row
since 12-17 overstates the cheese by about a quarter and they are worth amending as a batch.


---

## [2026-12-26] query | Bekanntenkreis round, four people pages and a retracted inference

**Kind:** gap sweep, third round — the "cheap bundle" of people questions Keven picked after
skipping the ski trip. Five put to him, all answered, and the cheap ones turned out not to be the
harmless ones.

- **[[Walther Hophan]]: works for the Zoll; Keven does not see him independently of
  [[Daniela Hophan]].** The page had inferred from the 2026-12-09 birthday dinner that he is
  "included in family evenings rather than merely attached to Daniela" — **retracted**, because the
  direct answer is no. Presence at a family occasion is not evidence of contact on Keven's own
  account. The observation is kept and the conclusion withdrawn in place, per the
  don't-overwrite-contradictions rule. *Since when he and Daniela have been together* he does not
  know; recorded as needing his mother rather than another prompt.
- **[[Johannes Reus]]: a former neighbour, from the Kriegsstraße.** One sentence produced two
  discoveries the round was not looking for — **Emma**, a person the vault had never recorded, and
  **a former flat** it did not know about. The friendship outlasted the address (Trauzeuge, and the
  route to [[Linus Biffar]]), which is the part "we were neighbours" could easily have meant
  otherwise.
- **The Kriegsstraße is corroborated by [[Reaching 62 F]]'s Impressum**, which registers the GbR on
  that street — an independent attestation found while researching the band the day before. Held
  deliberately short of the obvious over-read: **a registered address is not proof of which flat he
  lived in**, and the Impressum's single-s "Kriegstraße" is a typo — 76133 is *Kriegsstraße*
  (Innenstadt-West), while the single-s spelling resolves to Rheinstetten (OSM, checked today).
  [[Household]] now records that Knielingen is not their first flat, dates unknown.
- **[[Myriam Leyser]] and [[Julia Proest]] both come from the Karlsruhe circle of friends**, in
  identical words on the same day, so Fabiola's two Trauzeuginnen are one group. Myri's contact is
  **still regular**, which closes both halves of her question; Julia's has no date and he said so
  outright. Her short form **"Myri"** is recorded because calendar matching is by name and would
  have missed it. The circle's own start date is absent from the vault entirely and is now the
  question standing behind three pages.
- **Julia's authority was not re-asked**, deliberately: he could not name it offhand on 2026-12-06
  and a repeat prompt for an unremembered fact is not a route to it.
- **The band line-up question is retired as unanswerable by asking.** Put to him a second time, he
  again pointed at reaching62f.com — the source that dates the band, not the line-up. Standing
  figure: band since 2014, these four at least since the 2024 Impressum.

**Method note worth keeping:** the two questions expected to be cheapest (a job, a "how do you know
them") were the two that changed the vault's structure — one retracted an inference, the other added
a person and an address. The expensive-looking ones returned redirects. Cost to answer is not a
predictor of what an answer moves.

## [2026-12-27] lint | Weekly review

**Twenty log headings normalised to the schema's `## [YYYY-MM-DD] type | Title` grammar** (lines
4223–7125, 2026-12-15 to 2026-12-26). They had been written as `## 2026-12-26 — query: …`, which the
documented `grep '^## \['` cannot see, so a schema decision (RPE retired), three coached sessions and
three gap sweeps were absent from every orienting read of the vault's history. Bodies untouched:
`git diff --numstat` shows 20/20. The grammar is now stated in the `second-brain` skill, which is
where the omission came from — the skill said "append to `log.md`" and never gave the shape.

Four pages corrected, each dated in place: **[[Yuvomi]]** (the dedup state file was read against the
page — it was last written 2026-12-23 with thirteen ids, not 2026-12-13 with nine, and "inert" is
wrong: the surviving tick-off direction still appends to it, so it is a write-only ledger with no
reader); **[[Heating defect]]** (three open questions existed twice, once answered by the 2026-12-25
pass and once still open from 2026-12-22 — the originals struck, not deleted); **[[Training plan]]**
(an open item carried the literal "17 days", which had silently become 22); and
**[[Activity duration tracking]]** (status line refreshed from 12 to 18 observations, previous
reading kept).

Filed for his call, in the page's own `## Open questions`: **whether the heating case gets a dated
board item** ([[Heating defect]], `[since: 2026-12-25]`) — the absence was only recorded under *Not
recorded here*, where no brief reads it.

Linter unchanged: 93 pages, 15 raw sources, one known-and-accepted finding.

## 2026-12-28 — Workout A logged, and two unsettable loads caught before either was lifted

Sixth full workout A, coached live from the chat: all seven slots, **18 sets**, plus 25 min of easy
cardio and a 56 min session-duration row. **Eleven of the eighteen sets ended at a genuine limit,
all `failure`**; the other seven were stopped at a range top by instruction. A mid-session reply
claimed "17 of 18" — it counted the instructed stops as limits, and the correction is recorded in
both the write-up and `journal/2026-12-28.md` rather than quietly fixed.

Written: 18 rows to `data/training/sessions.csv` via `training.py log` (three `amend` calls for stop
reasons the writer only sets on a batch's last set), 7 cardio segments to Yuvomi, one row to
`data/chores/durations.csv`, a dated session section and five open-item updates on
**[[Training plan]]**, four `load_grid` blocks in `data/training/plan.json`, and the day's bullets.

**The session's finding is that a step size is judged per slot and never from the table.** One
session, two steps, opposite results: the chest press took **+5.3 %** and lost five reps on its
AMRAP (8/8/10 at 47 kg → 8/7/5 at 49.5 kg, all inside its range); the calf raise took **+20 %** and
lost nothing (18 → 19 reps). Nothing about the percentages predicts that.

**The calf raise's staged-approach prediction is refuted by its own standard**, and that is the
plan's new leading open question. Three load steps have returned 17 → 18 → 19 reps across
70 → 90 kg: the reps *rise* with the load across a 29 % increase. The working version of the same
argument is the leg press, whose AMRAP fell 23 → 18 → 9 as the load climbed. The local-endurance
reading — recorded in advance on 2026-12-19 and 2026-12-23, so not fitted after the fact — is now
the leading explanation, and whether the slot stays load-progressed at all is **his decision**: a
lower rep range is unreachable by load, so the honest alternatives are changing what a set costs
(slower eccentric, pause) or judging the slot on reps.

**This plan's first downward load step, and it was too small.** The pushdown came 18.75 → 17.5 kg on
the 2026-12-23 finding that the load sat *above* its 10–15 range; set 2 still failed below the range
bottom, so 17.5 kg is also above it. The tower's **grid question, open since 2026-12-05, now blocks
the next step** rather than merely costing comparability — 17.5 kg was only quotable because it sits
on both candidate rasters, and nothing finer does until the printed steps and the add-ons are read
off that machine. Both were asked at the machine today, as two separate questions, since two photos
and three asks failed on the other towers.

**Two unsettable prescriptions were caught before either was lifted — the first time proactively.**
The seated row is one rep from closing and its "obvious" next load of 47.5 kg does not exist: 45 kg
is pin 40 plus **both** 2.5 kg add-ons, so the add-ons are spent and the next reachable figure is
pin 47 (**47 kg, +4.4 %**). The calf raise's grid step is likewise 92.5, not 95. Four Hammer
Strength slots now carry a `load_grid`, the same fix the cable slots received on 2026-12-25 after
the face pull's 15.625 kg — except that one was found *after* the figure had been published to him.
`pin_start` is **inferred** from the residue of every load ever logged on those machines, not
measured, and is recorded as such; only its value modulo the pin step affects a prescription. The
candidate was built in memory and parsed before any write, and `check_json_entries.py` reports no
lost or changed entries and no duplicate keys.

**A tool gap is named rather than patched.** `dashboard.py` still prints *"17.5 kg, aim for 11 reps
on every set"* for the pushdown, because double progression as implemented only climbs: it has no
way to represent a load sitting *above* its range and forbidding the reps it asks for. Today's
prescription was the assistant's, against the tool — the first time the two have disagreed about
**direction** rather than size. Left unfixed deliberately: the rule it would implement changes
prescriptions and is his call.

**Two open items closed.** *Session length* ("the next A session makes it three", since 2026-12-15)
— workout A now reads 68 / 54 / 56 min, and the 54 and 56 are both clean runs agreeing to within two
minutes, so ~55 min is the honest A figure; the 54–90 min band `chores.py` prints pools two rotations
plus one-off orientation cost and must not be quoted as one figure. And *does the lateral raise take
the +20 % jump* — **not due**: set 2 came back 16 against 18 at the same load, four short of closing,
and the ordering cuts against a fatigue explanation because the slot ran fourth today against sixth
on the 23rd, on fresher delts. Either the 18 was an outlier or today was a down day; a third session
at 25 kg decides it, which is what the hold already prescribes.

**Cardio: 6.7 km/h is newly established inside the easy band** — three segments, 12 min, 126 / 127 /
126 bpm under the 129 ceiling, and reproducing three times in one session is a steadier reading than
any single segment. It ran on legs that had just done 18 sets, so the figure is conservative. One
1-min segment at 7.0 km/h reached 134 bpm and **breached the ceiling**; logged as performed, and it
is a floor on the steady state there (a 1-min rung cannot plateau), so it sharpens the 2026-12-23
step test in the direction that test was already known to lean rather than moving LT1. Eighth
consecutive cumulative treadmill clock, converted by the assistant and named in the row note.

## 2026-12-28 — a pack label refuted by its own contents, and six rows corrected

Dinner emptied two packs at once, and each one turned a slice weight from an assumption into a
measurement. The two corrections run in **opposite** directions, which is why neither could be
guessed from the other.

| Product | Was | Now | Evidence |
|---|---|---|---|
| Billie Green Chorizo-Style | 7.0 g/slice (hedged count) | **10.0 g** | 70 g / 7 slices, pack empty |
| EDEKA Herzstücke Gouda 48 % | 29 g/slice (**pack declaration**) | **15.9 g** | 175 g / 11 slices, one pack |

**The Gouda pack's own label is wrong by a factor of 1.8.** It declares *"175 g: 6 Scheiben à ca.
29 g"* and eleven slices came out of it. He confirmed it was ONE pack throughout — the answer the
audit needed and could never supply itself. An **overrun** resolves the divisor because he cannot
eat slices the pack never held; a shortfall would have admitted the household-ate-some reading and
settled nothing. That asymmetry is the whole reason this is a measurement rather than a question.

**The 2026-12-26 audit of this same pack was wrong in its arithmetic as well as its premise, and
only the premise was caught at the time.** It summed six slices (12-18, -19, -25, -26), read that as
the pack closing exactly, and offered it as corroboration of the 29 g declaration; when he said the
pack was not empty, the one-pack assumption was withdrawn and the arithmetic was not re-checked. It
had **missed the 12-17 row's two slices entirely** — the true count that day was already eight,
i.e. an overrun past the declared six that would have exposed the label two days earlier. The missed
row sat outside the recent-rows window that was checked. **An audit summing a subset of the rows
looks identical to one summing all of them**, which is why the rule is now explicit in the registry
entry: enumerate by reading every day's component list, never from a `show --limit` window.

**Six rows amended as a batch** — 12-17, -18, -19, -25, -26, -27 — each losing 25–96 kcal and
0.3–6.0 g of protein; the 12-27 row moved on both products at once. Written with
`nutrition.py amend --from`, one call per row, each narrowed by `--date` and `--meal` so the
writer's own "would write one meal's nutrients to N rows" guard stayed meaningful.

**Struck from those six notes in the same pass, because the amend made them false rather than
merely long:** every sentence asserting the 29 g declaration as fact, and each row's old
BAND / SALT / SATURATED-FAT / PROTEIN recitations, whose figures no longer describe the row. A
stale table row reads as an inconsistency and gets fixed; **a stale band reads as live reasoning
and gets cited.** The SKU identification from the 12-17 pack photo was kept — it is still true and
still useful; only the inference drawn from the declaration went.

**A tooling defect of my own, found while building the amends and worth more than the amends.** The
script rebuilding each note's component block matched `<n> g  <name>` with two spaces after the
unit, which `foods --compute` emits for grams and **not** for millilitres — so every `ml` component
was silently dropped from the rendered note while the TOTALS stayed correct, because those come from
the tool rather than from the parse. The 12-17 row lost its `40 ml vly Barista` line to exactly
this. It would have left six notes quietly contradicting their own columns, in a file nobody
re-reads. Caught by comparing the parsed component count against the spec, which is now an assertion
in the script; the figure-level check (recomputing every row's OLD amounts and matching the stored
totals to the decimal) had already passed and could never have caught it.

**Neither new slice weight is exact, and both say so in the registry.** Each rests on ONE emptied
pack: 15.9 g is thin for a sliced Gouda and sits below every published per-slice figure for the
product, and 10.0 g is the heaviest calibre in Billie Green's cold-cut line by some way — that
line's calibres now span a factor of three (3.2 / 5.83 / 10.0 g). Re-run the arithmetic when the
next pack empties; one pack is one observation. The slice weighing he agreed to on 2026-12-26 can
**never** happen for this Gouda pack — it is gone — so it is offered for the next one instead,
before eleven rows again rest on a declaration. Both packs being gone also reopens each product's
**identity** for its next report.

**Tonight's dinner: 880 kcal, 45.1 g protein**, and its one open term was settled before the write.
The toast FORMAT, not the brand, is what decides such a row: German Dinkel toast splits into a
sandwich format at 37.5 g a slice and a small format at 23–25 g, and three slices therefore span
75–112.5 g — 7.6 to 11.4 g of protein. He chose the sandwich format. New registry entry
`dinkel sandwich toast`, a class median **deduped by nutrition signature before the median was
taken**: the 15 matching barcodes collapse to **9 distinct recipes**, because one private-label
formulation ships under at least seven labels (Harry, REWE, REWE Beste Wahl, Penny, Grafschafter,
Brotland, Gutes aus der Mühle), so a raw median over barcodes would have been that single recipe
seven times over and reported as a class. Atwater reconstructs 246.04 against a declared 246. The
class is tight (±4 % energy, ±7 % protein) where the format question is ±50 %, so the entry says
explicitly: spend a question on the slice weight, never on the brand.

**The shake is the largest single row this series has held: 54.0 g of protein**, which is what took
the day from 45 g short of the band to inside it (140 g, 1.71 g/kg). He **named** vly High Protein
rather than Barista, and that is the load-bearing fact rather than a detail — over 600 ml the fork
is 30.0 g against 12.0 g of protein, more than a third of the row. Both amounts are his and both
components are label declarations, so `tracked`; 600 ml of the drink carries more protein (30.0 g)
than the 30 g scoop does (24.0 g), which is the opposite of how a shake is usually read.

**Fluid 850 ml against a 2500–3000 ml band is a logging gap, not a dry day, and is reported as
such.** Two drinks with a ~15 h gap between them, on a day carrying 18 sets and 25 min of cardio, is
implausible as behaviour. Separately and independently of the reporting: the session's uncounted
sweat loss means any verdict against that band is a **floor** rather than a figure, since the plan's
training-day allowance is a rough 500 ml rather than a measured sweat rate.

## [2026-12-29] decision | The dashboard logs the session; the recap is on request

Keven asked for the vault dashboard to become the surface he trains against: start the next
strength or cardio session on it, see the prescribed exercises and heart-rate zones, and enter
reps, times and pulse there. **The recap is written only when he asks for it** — finishing a
session commits the data and summons nothing.

New section at `/train` (`tools/vaultdash/train.py`). It replaces nothing: chat coaching still
works and is still the right surface when he wants a second opinion mid-set.

**The service was read-only by design and is not any more**, which is the part worth recording
because it is the property every future change to it has to preserve deliberately:

- **It is still not a writer.** Every row goes out through `training.py` / `chores.py` as a
  subprocess, so there is exactly one writer per series — the rule this file's schema states, and
  the thing a web form appending CSV itself would quietly break. The web layer cannot invent a row
  shape.
- **A POST needs a token derived from the stored password hash.** Basic auth proves the browser
  HAS the password, not that he asked for the write; the browser attaches it to a cross-site form
  post just as willingly. The token survives a restart (so a form open on his phone mid-session is
  not invalidated by a deploy) and rotates when the password changes.
- **Progress is derived, never stored.** What is already logged is re-read from `sessions.csv` and
  Yuvomi on every request, so the gym view and a chat session cannot disagree and a closed tab
  loses nothing. The only thing on disk is which session is open, and it lives outside the vault —
  ephemeral UI state has no business in a repo that gets cloned onto phones.

**Two defects found by testing rather than by reading, both of which would have failed in the
gym.** `--root` is a top-level option on both writers, before the subcommand; passing it after one
is an `unrecognized arguments` refusal, so the first set would have silently not logged. And the
set-entry grid overflowed a 390 px phone — grid items default to `min-width:auto` and an `<input>`
carries an intrinsic minimum wider than half the screen, so the reps field sat off the right edge
and the session could not be typed at all. Regression suites kept at `tools/tests/`; the sandbox
probe must be run under `systemd-run --user` with the unit's own directives, since a shell is not
sandboxed and passes regardless.

**Two design decisions were his, not derived:**

- **Cardio is not prescribed here.** The page shows the owed type, its duration window, the HR
  bound and the lab zone table; the block structure — warm-up, bridge, the owed block at its
  prescribed length, easy remainder, cool-down — stays judgement in the `strength-training` skill.
  Encoding it would put a second, drifting prescriber in the system.
- **One commit per finished session**, over the data paths only, and nothing is pushed: a network
  timeout has no business sitting between him and a logged set.

One thing the dashboard can measure that a chat session cannot: it knows when Start was pressed,
so the session's duration is written as **clocked** rather than reconstructed from message
timestamps, which was only ever `reported`.

## [2026-12-29] schema | Cardio moved back from Yuvomi into the vault
Keven is retiring Yuvomi — the household modules went unused — so the health series have to come
home. Cardio went first: `data/training/cardio.csv` is the store again, in the exact pre-2026-12-09
shape (`date,modality,segment,duration_min,distance_km,avg_hr,note`). Written by `training.py
cardio`, amended by `training.py amend --series cardio`; no API in the path.

**This migration runs the opposite way to the one on 2026-12-09, and that changes what verification
means.** The documented procedure assumes the source survives, so "is it all really in the new
store?" can be re-answered later from version control. Here the SOURCE disappears. The audit was
therefore run while Yuvomi was still reachable, and its result is recorded here because it can
never be reproduced:

- **60 segment rows over 12 sessions, 2026-12-05 → 2026-12-28. Every field of every row matches
  Yuvomi exactly — 0 mismatches.** No duplicate `(date, modality, segment)` keys.
- The 4 rows that predate Yuvomi were additionally compared against the pre-migration CSV read out
  of git (`1a9a146~1`). Clean — which also means the 2026-12-09 move round-tripped losslessly, a
  thing nobody had checked in the twenty days since.
- **Consumer parity, not just row parity:** `cardio_sessions`, `cardio_due`, `time_in_zone`,
  `cardio_weekly`, `minutes_at_or_above` and `collect` were each computed from both stores and
  compared. Identical, including the per-segment hard/easy verdict that a session mean once got
  wrong (hard sessions: 2026-12-05, -07, -20, -22).

Scripts kept: `tools/tests/migrate_cardio_to_vault.py`, `tools/tests/verify_cardio_consumers.py`
(only runnable until Yuvomi goes off), `tools/tests/test_cardio_writer.py` (duplicate guard,
`--force` numbering, derived-distance round trip, per-row `amend --pace`, range refusals).

**A consequence worth naming:** cardio no longer has an "unknown" state. While the store was a
remote API, an outage meant the week's count could not be read, and the code said so rather than
printing a confident `0/2 owed`. That branch is now gone from `dashboard.py` and the `/train` page
— a local file either exists or the series is empty. Keeping it would have been the mirror of the
original bug: reporting a series as unknown while the file on disk answers the question.

**Still in Yuvomi, and the actual blockers on switching it off:** bodyweight (23 rows, 23 days) and
protein (112 meal records, 25 days). Waist and resting HR are registered but empty, so they cost
nothing. Until those two move, `training.py report`, `dashboard.py next|overview|html` and
`nutrition.py report` still exit non-zero without Yuvomi — verified: `report` stops at the
bodyweight section, so the migrated cardio block never prints. Cardio itself is unaffected.

## [2026-12-29] schema | The rest of Yuvomi comes home; it can now be switched off
Cardio came back this morning (entry above). Keven then decided the remainder should follow so
Yuvomi can be retired, and cleared the scope first. What the inventory actually held — 728 API
operations, but only ten modules with any data at all:

| | rows | decision |
|---|---|---|
| protein | 112 | migrated to `data/nutrition/protein.csv` |
| cardio | 60 | migrated earlier today |
| task completions | 50 | **discarded** — his call: `durations.csv` is the honester record |
| tasks | 46 | only **4 actually open**; those four went to `inbox.md` |
| bodyweight | 23 | migrated to `data/training/bodyweight.csv` |
| pantry | 22 | **discarded** — stock, not a record; stale the moment it stops |
| calendar | 18 | **discarded** — synced bookings, auto-birthdays, and a duplicate of `sessions.csv` |
| recipes | 8 | household-facing half to `wiki/recipes/` |
| contacts / birthdays / family | 4 / 2 / 2 | **discarded** — he knows them |
| shopping | 1 | **discarded** |

Waist and resting HR were registered but empty; they got header-only CSVs so the tools work.
Documents, budget, waste, inventory, notes, medications, labs, fasting, rewards and split-expenses
were all empty.

**I got a number wrong and he should know which.** The scoping question said "46 offene Tasks".
42 of those are `status: done` — `GET /tasks` returns the lot. Only four were open, one of them
("Termin mit Bob ausmachen", the Wandanker fitting) a week overdue. Had he answered "discard" on
the strength of 46 being open, the wrong thing would have been thrown away for the wrong reason.

**Verification, same shape as cardio and for the same reason — the source disappears:**

- **135 rows (23 bodyweight + 112 protein), every field identical to Yuvomi, 0 mismatches.**
- The 26 rows predating Yuvomi were also checked against the pre-migration CSVs in git
  (`1a9a146~1`). Two protein rows legitimately differ and the script **classifies rather than
  reports** them: both were amended after the move and each documents its own cause and date
  (2026-12-08 confidence lifted after the yield was confirmed; 2026-12-09 corrected 23 g → 32 g
  after Keven counted the platter). Five `items` fields differ only by the English translation
  the 2026-12-09 move applied.
- **Consumer parity**: `cardio_sessions`, `cardio_due`, `time_in_zone`, `day_macros`,
  `protein_state`, the weekly bodyweight averages, the per-day totals and the weakest-confidence
  rule all computed from both stores and diffed. Identical — including the 161 undeclared
  nutrient cells staying `None` against 15 cells that are a real zero.

**Protein came back with nine columns MORE than it left with**: the clock time, that time's
provenance (`reported` / `logged` / `nominal` — the tag the old loader wrote but never read back),
and the seven other nutrients. Coverage is honestly partial: 69 rows carry all seven, 20 some, 23
protein only (2026-12-05..11, which predate the nutrient work). Waist's `site` and rhr's `source`
became real columns for the same reason.

**What this removed, deliberately:** the whole "UNKNOWN" apparatus. A remote store has three
states (a figure, zero, unreachable) and the code had grown banners, an exit code 4 and a
`yuvomi_error` key for the third. A local file has two. Keeping those branches would invert the
bug they were built for — reporting a series as unreadable while the file on disk answers the
question. Gone from `dashboard.py`, `vaultdash/health.py` and the `/train` page.

**One real bug found while testing, not a migration artefact:** `training.py amend --series
weight` rejected `--index`, but a day can hold two weigh-ins via `--force`. An amend on such a day
silently rewrote BOTH rows and reported success — two independent measurements collapsed into one
repeated figure. `--index` now means the 1-based position within the day for the series with no
index column, and an index-less amend on a multi-row day is refused outright.

`chores.py board` lost its input (it priced Yuvomi's open tasks). The pricing logic was the
valuable half, so it now takes activity names as arguments.

Scripts kept: `tools/tests/migrate_health_to_vault.py`, `verify_health_consumers.py`,
`test_health_writers.py`, `migrate_recipes_to_vault.py`. The two verify scripts only run while
Yuvomi still answers.

**Yuvomi is now unused by every tool** — no module imports `yuvomi_health.py`, and all of
`training.py report|show`, `dashboard.py next|overview|html`, `nutrition.py report|day` and
`chores.py` exit 0 with `YUVOMI_BASE` pointed at a dead address. `yuvomi_health.py` itself is kept
for now: it is the only thing that can still read the records, which matters until he confirms the
instance is gone for good.

**Still open:** the household modules (tasks, appointments, birthdays, shopping) were his to
decide and he chose to drop them, but Yuvomi currently pushes family reminders to the `lab-family`
ntfy topic. Switching it off ends those, and Hermes has no push channel to replace them.

## [2026-12-29] schema | The schema and every live page stop describing Yuvomi as a store
Follow-up to the two migrations above, on his instruction. `AGENTS.md` still said bodyweight and
protein "live in Yuvomi", still carried *Single source of truth: Yuvomi owns the records*, and
still told sessions to tick off tasks on a board that is going away. Ten files changed; `log.md`
and `journal/` were deliberately left alone — they are append-only records of what was true then.

**The rule that had to be withdrawn rather than edited.** `AGENTS.md` said: *"Fields that live in
Yuvomi are never to be asked for in a brief, a scaffold or a lint finding, and 'unknown birthday'
is not an open question any more — it is a lookup."* Correct while the lookup existed. Without it,
that rule forbids asking for something nothing can answer, and combined with the standing
prohibition on recording those fields it would mean the information exists nowhere and never gets
mentioned. Replaced by the narrower rule that survives: never ask Keven for something this system
can read — the test is whether a source exists, not which class the field belongs to.

**The honest gap, written into the schema rather than papered over.** The prohibition on vault
copies of birthdays, appointments and contacts existed *because* a readable store held them. That
store is gone and those records were discarded, so the record classes now have **no owner at all**.
The schema says so and calls it an open question, not a settled policy. Live state — stock levels,
task status, an appointment as a standing record — stays out of the vault on its own merits, which
is a separate argument that still holds.

**Capabilities that disappear with the instance, named so they are not discovered later:**

- **Task and appointment reminders to his phone stop.** They went through Yuvomi's `lab-family`
  ntfy channel since 2026-12-11; Hermes has no push channel and, more to the point, no record to
  fire from. [[Hermes VM]] and [[Email, calendar and tasks]] now say this.
- **The calendar chain Proton → Yuvomi → Hermes is cut at the middle link.** Verified that
  `agenda.py` never stopped reading Proton's published `.ics` feed directly and still works
  (`Calendar (Tue 29 Dec 2026) — no events`, exit 0), so the *reading* survives; what is gone is
  the mirror and the household view.
- **`chores.py board` lost its automatic "what is on today"**, keeping the pricing half.

**Read out of Yuvomi while it still answers, NOT written to the vault** — he chose to discard
contacts and birthdays ("ich kenne sie ohnehin"), and that decision stands, but these are the
specifics so the choice is informed rather than abstract: Fabiola's birthday **1993-06-27** (the
vault holds only "June 1993", so the day becomes unresolvable — her page now says so), Dr.
Christoph Ziegler, ophthalmologist, Mathystraße 35, +49 721 816550, and Bob Bopp the Hausmeister —
who is the subject of the overdue open task now sitting in `inbox.md`. Reversing any of this is one
sentence from him; after the instance is gone it is not.

## [2026-12-29] decision | Contact fields go on the person's page; three contacts written
He answered the gap the entry above left open: **contact fields belong on the person's own wiki
page**, not in a household store. Written into `AGENTS.md` as a `## Contact` convention — a small
table near the top of the page — and applied to three pages that set the shape:

- **[[Fabiola Papke]]** — birthday `1993-06-27`, as he asked.
- **[[Christoph Ziegler]]** (new) — Dr. med., Facharzt für Augenheilkunde, Mathystraße 35,
  76133 Karlsruhe, +49 721 816550, info@augenheilkunde-karlsruhe.de. Name, phone and address came
  from the Yuvomi record and were **confirmed independently** against the practice's own site and
  two directories; the specialty and the opening hours come from there, because the Yuvomi record
  carried only the category `doctor`. Appointments are phone-only — the practice says so itself.
- **[[Bob Bopp]]** (new) — the Hausmeister. **No phone, e-mail or address exists anywhere**, which
  is the page's useful content rather than a gap: the overdue "Termin mit Bob ausmachen" item has
  no recorded channel to use.

**Bob's page was deliberately withheld for twenty-two days** because a person page is named with
its full canonical name on first write and his first name is unconfirmed — "Bob Bopp" might be
"Oliver Bopp" (Keven's own uncertain memory, 2026-12-07). He asked for it anyway, so the risk was
accepted rather than disproved: the page carries the uncertainty in its second paragraph and the
rename is one edit. [[Cargo bike wall anchor]], which held that reasoning, now says so.

**I was wrong this morning and the record needs to say which claim.** The previous entry states
that retiring Yuvomi left only "June 1993" for Fabiola and made the exact day unresolvable. False:
`index.md` has carried `Born 1993-06-27` since 2026-12-06 (commit `6e012e6`) and
`wiki/projects/Yuvomi.md` records both birthdays. The 2026-12-07 single-source rule was never
fully applied to them, so **the birthdays were never at risk at all** — I overstated the stakes of
his own decision to discard them. What genuinely existed only in Yuvomi, and would have been lost
without this morning's read-out: Fabiola's phone and e-mail, and Dr. Ziegler's contact details.

**Yuvomi went off between the two entries.** `yuvomi.iwansky.dev` stopped resolving while this work
was running (other lab hosts resolve fine, so it is the DNS entry, not the resolver). The contact
records are therefore no longer readable — reading them out this morning was what made this entry
possible, which is the whole argument for doing the audit before the source disappears.

### Calendar access — nothing to deposit, it was never gone
He offered to re-share the calendar link. It turns out `PROTON_CALENDAR_ICS_URL` was still in
`~/.hermes/.env` and still works: `agenda.py --days 14` fetched the live feed and returned a real
appointment for 2027-01-11. **What broke on 2026-12-29 was the Yuvomi mirror, not the feed** —
`agenda.py` always read Proton directly, which is why the earlier entry's claim that the chain is
"cut at the middle link" is correct about the mirror and irrelevant to reading.

Documented the location properly in `/workspace/native-deployment.md` (new *Secrets and tokens*
section), since nothing recorded it before and the question will recur: one `KEY=value` per line in
`~/.hermes/.env`, mode 0600, outside `/workspace` so it cannot be pushed to the vault remote.
Noted there that `agenda.py` reads **exactly one** feed — a second calendar is a code change, not
another line — and that `YUVOMI_API_TOKEN` is now dead.

## [2026-12-29] decision | Phone, e-mail and address onto the profile pages — and a claim I had to retract
He asked for the remaining contact fields to go on the profile pages too. Written:

- **[[Fabiola Papke]]** — phone `+49 1512 8879776`, e-mail `fabiolapapke@gmail.com`.
- **[[About Keven]]** — a `## Contact` section: birthday `1989-12-09`, phone `+49 170 4052506`,
  e-mail `keven@iwansky.dev`, address `Maxauer Str. 10 B, 76187 Karlsruhe`. **None of those four
  had ever been in the vault**, which I only noticed while looking for them.
- **[[Household]]** — the flat's address, which the page had carried only as "Knielingen". Same
  street as the Maxauer Straße stadtmobil station in the calendar bookings; noted so a later reader
  does not read them as two places.

**A claim on Fabiola's page was false and is retracted.** It said her number and e-mail "are in
`log.md` for 2026-12-29". They were not. The 2026-12-29 entry records her *birthday*, Dr. Ziegler's
details and Bob's name — I reported the phone and e-mail in chat and never wrote them down. By the
time I checked, `yuvomi.iwansky.dev` had stopped resolving, so the record could not be re-read: the
values written today come from the API read-out held in that session's transcript and **cannot be
re-verified against anything**. Both pages say so and mark them last-known-good.

Two rules into `AGENTS.md` from this, because the near-miss was avoidable:

- **A field whose source no longer exists says so in those words**, and is marked last-known-good
  rather than presented with the same confidence as a live figure. A bare number that looks as
  settled as a verified one is the quiet version of a fabricated fact.
- **Never claim a value is recorded somewhere without grepping for it first.** Writing "it's in
  log.md" cost nothing at the time and would have cost the data if the question had come a day
  later.

Also noted there: contact data on a page is in a git repo that clones onto phones. That was one of
the original arguments for keeping household records out of the vault and it still holds — it is
simply outweighed now, because the alternative is the information existing nowhere. Credentials
still never go in the vault.

## [2026-12-29] tooling | Progression charts on the exercise and cardio pages; a card-spacing bug
His request, while testing the dashboard: a graph on each exercise's detail page showing the last
sessions, and the same for cardio. Also "between the cards there is no gap, this looks bad."

**The gap was real and the cause was structural.** `.card` carries no margin; the 12px comes from
`.grid`, and the detail pages stack cards straight into `<main class='wrap'>`, which owns no gap.
Two cards therefore butted at exactly the same y and read as one mis-drawn box. Fixed in
`base.css` with `.wrap > .card { margin-bottom: 12px }` rather than per-page markup, so a card is
spaced the same wherever it is used; cards inside a grid are children of the grid and cannot
double-space. Measured after: 12px, horizontal overflow 0.

**The charts refuse more often than they draw, which is the design.** Five distinct days and six
days of span is the floor. Of 18 exercises on file, **5 draw and 13 state why they cannot** —
reported as the result, not as a shortfall.

**What each chart plots, and the two traps avoided:**

- **Lifts: estimated 1RM (Epley) per session**, with the heaviest load actually lifted dashed
  beneath it. Plotting kg alone would call a 90x5 → 90x8 week flat, which is exactly the kind of
  progress this plan is built to produce. Sets over 12 reps are excluded: Epley is a straight-line
  fit and stops estimating a 1RM up there.
- **Metres, seconds and bodyweight lifts get their own metric** rather than an empty chart — the
  reps column is the signal when there is no load, and an e1RM on a suitcase carry is arithmetic
  on the wrong unit.
- **Cardio: fastest pace held ≥3 min with the heart rate inside the easy band (≤129 bpm).**
  **A session mean heart rate must never be plotted here** — this series mixes easy and hard
  intents, so a mean moves when the workout changes rather than when fitness does. That is not
  hypothetical: this vault already shipped that bug once, classifying a 45-min session containing
  10 min at 155-164 bpm as easy off its mean. Holding bpm constant and letting speed move is the
  one cardio reading that can carry a trend.

**The chart reproduced a finding independently.** The cardio line ends at 6.7 km/h on 2026-12-28 —
the same "new pace for this series" the session note argues for in prose, arrived at from the rows
without reading the note.

**An honesty bug found while testing.** The gate counts the points that SURVIVED the metric's
exclusions, so Leg Curl (5 sessions, mostly 20-rep sets) refused with "2 days on record" directly
above a table showing five. The refusal now appends both counts and the reason, because "young
series" and "series whose sets are mostly outside the formula" are different facts about his
training. Lesson recorded in the `series-visualisation` skill.

**A near-miss worth recording.** While checking the sandbox copy I read `wc -l` on the migrated
CSVs and got 327 cardio rows against the 60 this log claims, and started writing up a discrepancy.
`wc -l` counts newlines inside quoted note fields, and these notes are long. Parsed properly:
cardio 60, bodyweight 23, protein 112 — **195, exactly as recorded.** Count CSV rows with a CSV
reader, never with `wc -l`.

Also fixed: three stale Yuvomi references in `vaultdash/train.py` (the `/train` footer still told
him the cardio count came from Yuvomi). The two parity verifiers in `tools/tests/` now fail with a
traceback because their comparison side is gone — expected, their own docstrings say the check
becomes impossible, but a clean "spent" message would read better than a stack trace. Left as is.

## [2026-12-29] decision | The dashboard gets one Training destination; Health keeps only health
His observation: "Aktuell sind die Trainings Themen sehr verteilt" - `/train` to log, `/health`
for the statistics, the next session and the plan, `/sessions` for the history. Reading the code
rather than the memory of it turned "spread out" into four concrete duplications: the next
session's prescription was on both `/train` and `/health`; cardio appeared on both; the plan was
on `/health` and in the prose page; adherence sat with the charts while the sessions it summarises
were a destination away. And "Health" was two subjects - four of its six tabs were training.

He chose the full restructure, with **four tabs per page as the cap** rather than a scrolling tab
row. The cut is by TIME, not by topic, which is the axis that actually separated cleanly:

| | |
|---|---|
| **Training** | Now (`/train`) · History · Progress · Plan |
| **Health** | Body · Nutrition |

Navigation is Overview · Training · Health · Journal. `/sessions` is no longer a destination.

**Real routes, not CSS tabs - and that was the deciding constraint.** The existing tab bar is
radio inputs with a `:checked` stylesheet: it cannot be bookmarked, deep-linked or REDIRECTED to,
and `/sessions` needed exactly that. The split also stopped sending the phone ~70 KB of HTML with
five panels hidden by CSS; a narrowed view is 1-15 KB. `/sessions` answers **302**, not 308: a
permanent redirect would sit in Firefox's cache until cleared by hand, and this encodes a layout
decision he may want back, not a fact about addressing.

**What I did NOT remove, having checked rather than assumed.** The per-exercise 1RM charts on
Progress look like a duplicate of the ones I put on `/train/x/<slot>` this morning - but that page
only exists while a session is open, so deleting them would have made them unreachable outside the
gym. Kept in both places, deliberately.

**Three bugs found by looking at the result on a 390 dp viewport**, none visible in the markup:

- **Wide tables pushed the whole page sideways** - 240 px of horizontal scroll on Progress, 382 on
  Plan, 584 on Health. Every `<table>` elsewhere in the app sits in a `.tablewrap`
  (`overflow-x:auto`); `dashboard.py`'s six were the exception. This predates the restructure and
  was live on `/health` the whole time. All six wrapped; overflow is now 0 on every view.
- **The cardio "owed" block was still duplicated** onto Progress, where it is prescription rather
  than progress. It renders only when the whole dashboard is assembled - the standalone HTML file
  has no Now view, the served pages do.
- **`/train/plan` printed "The plan" as both `<h1>` and `<h2>`**, which reads as a rendering fault
  rather than as structure. The section heading is now emitted only for the standalone file.

Also fixed: `/health` was shipping tokens and base CSS twice and the chart CSS three times, by
handing the page `page_css()` when `app.css` already carries all of it. New `embedded_css()` sends
only the dashboard's own rules - 16 KB instead of 36. `page_css()` stays correct for the
standalone file, which links no stylesheet at all.

Verified against a copy of the vault, never the real one: `test_nav_restructure.py` (new, 38
checks, renders every panel set without a server), `test_train_http.py` (extended with the three
new routes and the redirect), `test_train_write.py`, `test_cardio_writer.py` - all green. Every
view walked in a browser at 390 dp: overflow 0, 48 dp touch targets, the sub-nav on one row.
The real vault kept 0 rows for the date and an unchanged HEAD throughout.

## [2026-12-29] tooling | The next session becomes a table; retired exercises get their own section
Two requests after clicking through the restructured dashboard.

**The next session's cards became a table**, with the same columns as the Plan view so both are
read the same way. One column Plan does not carry is kept here - *why* a load moved - because
this is the view read in the gym.

**The naive version was worse than the cards on the device it is for.** Eight columns at 390 dp
put "Do next" - the one figure the page is opened for - behind a horizontal scroll, and the
prose in *why* pushed rows to 259 px. Fixed by dropping the REFERENCE columns on narrow
viewports (pattern, muscles trained, step size, last session, and the why-line): none of them
changes what to do with the next set. Four columns remain on a phone - slot, exercise, sets x
reps, do next - and all eight return at 700 px. Narrow-first, matching `.exr-sets` in shell.css,
so a new viewport is never wider than the rule assumed.

**Exercises that have left the plan now sit in their own section, last on the page.** Four of
them: Captain's Chair Leg Raise, MTS Latzug (Hammer Strength), Pull Through (Cable), Suitcase
Carry. They keep their table and their charts - deleting them would erase evidence of training
that happened - but interleaved alphabetically among the current work they read as current slots.
The split is computed from `plan.json`, so a slot swap moves an exercise between the sections on
its own and nothing in the renderer needs editing.

It is a panel of its own rather than a trailing block of the strength panel, ordered last in
`TABS`: otherwise it rendered before Cardio, which is the end of the strength section but not the
end of the page.

Verified on a copy of the vault: 4 test files green (`test_nav_restructure.py` extended with the
retired split and the table shape, now 56 checks), every view walked at 390 dp and 1100 px,
overflow 0 on both. Live on both addresses, 0 exceptions since the restart. The real vault kept
0 rows for the date and an unchanged HEAD throughout.

## [2026-12-29] tooling | Progress reworked: fewer columns, folded detail, and a sparkline that lied
He called the page crowded - "ein paar Informationen zu viel und die interessanten Infos nicht
schoen aufbereitet". It was carrying, all open: a 14-row six-column table, five full-width charts
with the same three-line caption under each, a zone bar, a twelve-row cardio log, a segment
breakdown of the last three sessions, a mean-HR chart and a dashed box of zone provenance.

**What was cut from the exercise table, and why each column did not earn its width:**

- **Sessions** - that is adherence, and the History view already owns the question.
- **Sets** - a lifetime tally. It grows whatever happens, so it cannot answer "is this going up",
  which is the only question the page exists for.
- **Best e1RM** - an *estimate*, printed as a headline achievement.

What is left is logged fact - the working load he last actually lifted, when, and the shape.

**A per-week "change" column was the obvious next move and would have been a lie.** Computing it
honestly first is what killed it: leg press returns +71.7 kg in 3.4 weeks (+21.8/wk) against chest
press at +1.6 kg. That is not two different rates of adaptation, it is load discovery against a
grind - the leg-press rows say so themselves, with a set of 80 kg x 23 on 2026-12-15 meaning the
weight was far too light. A column like that would make the honest exercise look like failure.
Replaced by one sentence of prose under the table, stated once.

**The sparkline was laundering the charts' own caveat.** It was computed from unfiltered Epley
values while the chart below filtered sets over 12 reps - so Calf Raise, whose every set is 15-19
reps and whose chart refuses to draw at all, showed a confident seven-bar climb in the table. The
table now draws from the same filtered series and prints an em-dash where the chart would refuse.
Three exercises change from a rising bar to "-": Calf Raise, Face Pull, Lateral Raise.

**Cardio: pace at a capped heart rate is now the primary reading**, as argued when it was built
this morning; the mean-HR chart moves into the fold. A third of its points were already drawn
hollow because their segments straddle a zone boundary - a chart whose own caption says the figure
"describes no part of that session well" should not be the one leading the section.

**Detail folds rather than being deleted.** The five 1RM charts, the cardio session log, the
segment breakdown and the zone provenance are all one tap away in `<details>`, reusing the
journal's existing `details.auto` styling. Folded the page is 2925 px on a 390 dp screen; fully
expanded it is 5595 px, which is what it used to be.

**Found while doing it, not fixed:** the History view calls itself "every logged session, newest
first" and lists **strength sessions only** - all 12 cardio sessions are missing from it. That is
why the cardio log is folded into Progress rather than moved to where a session log belongs. His
call whether History should show both.

Verified on a copy: 4 test files green (183 checks), both viewports, overflow 0, standalone HTML
still renders 8 panels and 9/9 wrapped tables. Live on both addresses, 0 exceptions.

## [2026-12-29] data | A lemon pasta that was never in Yuvomi, and 2026-12-28's missing 1.8 litres
Two reports in one message: a lunch eaten today, and two drinks from yesterday. The drinks were
settled in one pass; the meal took four questions and a URL.

**The drinks closed a gap 12-28's own notes had already called.** That day stood at 850 ml from two
drinks logged 15 h apart, and the entry read it as under-reporting rather than a dry day. Both rows
are now in: 900 ml of Holy Energy over 07:10–18:42 (`measured`, the standing one-scoop bottle) and
900 ml of water from 18:42 (`estimated`, same reasoning as 2026-12-22 — a round 900 ml of plain
water is not the vessel he mixes into). **2650 ml, inside the 2500–3000 ml training-day band.** The
*end* bound he gave is the better-evidenced one for once: "bis zum Beginn meines Cardio Trainings"
resolves against `durations.csv` (strength 17:46–18:42) plus that day's cardio note, while the
07:10 start is mine off the breakfast coffee row. The tool then flagged the water row at over
1000 ml/h, which is itself evidence the water ran past the treadmill rather than ending with it.

**The meal: he placed the dish as one I had migrated out of Yuvomi the day before, and that premise
was simply false.** `wiki/recipes/` held eight pages, none a pasta; `foods.json` had no such recipe
key; the whole vault contained no mention of a lemon pasta; and the migration (this morning, not
yesterday) read exactly 8 recipes and wrote all 8 — git confirms eight files ever created there. So
nothing was dropped; there was never a ninth.

**And the source can no longer be asked, which is the first real cost of the retirement.**
`YUVOMI_API_TOKEN` is gone from the env, so `yuvomi_health.py` refuses before it reaches the
network. The adapter was kept as the last reader of those records and it now reads nothing. Not
lost rows — a lookup that used to be free and is now a question to him.

**He sent the URL instead**, so the dish went from unloggable to computed:
<https://www.zuckerjagdwurst.com/de/rezepte/vegane-pasta-mit-zitronensosse> (Julia Justus, 2
Personen). New page `wiki/recipes/Vegane Pasta mit Zitronensoße.md`, new registry key `vegane pasta
mit zitronensosse`, and **four new reference foods the registry had never carried**: `nutritional
yeast`, `almond butter`, `panko`, `lemon juice raw`. 107 → 111 foods, 10 → 11 recipes, nothing lost,
no duplicate keys, every new alias driven through the resolver. `penne dry` gained `spaghetti`,
`spaghetti roh` and `fettuccine` — it was already the generic dry-durum entry by its aliases, just
not by its name.

**Sourcing, all read 2026-12-29:** Hefeflocken is a class median over the 6 German
`en:nutritional-yeast` records whose protein is consistent with the food, cross-checked against BLS
4.0 (K762400) and ANSES-CIQUAL 11009 — **the category is bimodal on protein** (three records at
26–27 g are a different formulation, one declares 0 g, one declares 49.3 g against 33 kcal) and
carbohydrate is the column that does not transfer, 9–35 g across the kept members against three
authorities giving 6.2, 14.5 and 21.8. Mandelmus is the median of the 145 German `de:mandelmus`
labels inside a 550–700 kcal band, agreeing with USDA 168588 column for column once USDA's
fibre-inclusive carbohydrate is restated on the EU basis. Panko is 9 of the 10 German records, with
the wider Paniermehl class (119 members) as the cross-check; **its fibre is null, not zero**, on 2
declarations out of 9. Lemon juice is USDA SR Legacy 167747, and **lemon zest has no entry anywhere**
— the recipe calls for both, so the row says the zest was omitted.

**The row: 1070 kcal, 29.2 g protein, `estimated`, band 988–1125 kcal and 26.7–32.2 g.** Four
questions settled it: the pasta and the yield ("spaghetti 500g", "4 Portionen"), whether the sauce
was doubled too ("alles verdoppelt"), and Mandelmus over Cashewmus (~1.2 g of protein on this
portion). **The divisor is unusually clean for a batch row** — 500 g dry is exactly twice the
recipe's 250 g, so the plate is his stated batch weight over his stated yield and the pasta, the
dominant 449 kcal, is not a soft term at all. The band comes from the plant-cream class
(121–225 kcal/100 ml) and the 4–6 g spread on an EL of Hefeflocken.

**Saturated fat, not energy, is the column to distrust: 20.4 g of the row's 24.2 g is the 125 ml of
plant cream, whose class median assumes a coconut-fat base.** An oat- or soy-based cuisine cream
reaches the same energy with a fraction of that, so naming the carton could halve the column while
barely moving the others. Fibre is empty with a **7.74 g floor** (the broth and the panko declare
none).

**The steak he left off is not a subtraction and the row says so.** The published recipe has no
steak, so the vegan one served with it on 12-28 was an addition to the plate rather than a
component — his portion is the dish as published and nothing is owed back to it. `juicy marbles
thick-cut filet` already carries the aliases `veganes steak` and `steak ersatz`, so a reported steak
would compute; he did not eat one.

**Two things left open, both named on the rows.** The pot held 4 portions, at least one was eaten on
12-28 and this is the second, so at most two remain — and no one else appears in this series, so an
absence of rows is not evidence of an untouched pot. More sharply: **if the 12-28 portion was HIS,
that day is missing a meal row** and its stored total is short by roughly 29 g. His 12-28 entry
records a toast dinner and no pasta, so it was presumably Fabi's, but the series cannot say.

**Also fixed, a gap from this morning's migration:** `index.md` had no Recipes section at all, so
all eight migrated pages were uncatalogued. Added with the ninth, each with its one-line summary
and Hummus flagged as unloggable.

## [2026-12-29] training | Hard cardio recap: intervals at 8.5 km/h, and the first cumulative clock to reach the series

Recap on request for the cardio session he logged on `/train` at 21:17. Built by reading the day's
rows back, not from conversation — there was none; the session was entered entirely on the dashboard.

**The rows were wrong on arrival, and the arithmetic is what caught it.** The thirteen segments
carried the treadmill's elapsed-time display as `duration_min` — 5/8/10/15/17/23/25/30/32/35/38/40/45
— which stored as durations read **323 min and 35.2 km**, seven times the longest session on file.
Converted to per-segment durations **5/3/2/5/2/6/2/5/2/3/3/2/5 = 45 min** and amended segment by
segment through `training.py amend --series cardio`, each pace passed in so `distance_km` was
rewritten from the corrected duration. The reading is certain rather than probable: the speeds
round-trip to clean half-steps (5.5/6.5/7.5/8.5/5.0/8.5/5.0/8.5/5.0/8.0/7.0/6.0/5.0), which an
arbitrary misreading would not produce. Corrected session: **45 min, 5.17 km, duration-weighted mean
143.8 bpm.**

**This is the ninth consecutive session reported on a cumulative clock and the first where the raw
figures landed in the series.** The other eight were converted in the chat path before the writer saw
them, so the guard has never existed in the tooling — `_log_segment` in `vaultdash/train.py` passes
the minutes field straight to `training.py cardio`, and neither end checks the arithmetic. The new
entry surface therefore bypasses the only control this failure mode has ever had. Raised as an open
item on [[Training plan]] rather than fixed, because what a save should *do* when such a check fires
is his call; silent conversion is the option argued against, since a stated reading can be corrected
and a silent one cannot.

**The progression window does not advance and stays 14–19 min.** 22 min sat at or above the 155 bpm
floor, past the window's top, but the rule is a conjunction and three clauses fail: segment 10 read
**171 bpm**, three over the 168 cap; the prescribed hold speed is 8.0 km/h and all three work blocks
ran at 8.5; and the session is built on mid-block step-downs by design. The 168 breach decides it on
its own, which matters — the verdict does not depend on how an interval session is read against a
clause written for a continuous block. No new entry in `progression.advanced`; the mirror is
untouched.

**The session's real finding is 8.5 km/h, and it answers an argument this plan page makes.** Three
blocks totalling 16 min at 8.5 returned **158 / 161 / 163 bpm**, all under the 168 cap and all cooler
than the single 12-20 block at 164 bpm that `why_not_faster` rests on. Reproduced three times in one
session, that is the steadier reading of the two. It does **not** establish 8.5 as a continuous
threshold pace — every block was entered off a 2 min walk recovery — so the rule is unchanged and
only the confidence moves: the *Why duration and not pace is the lever* paragraph was answered in
place, marking "the pace is at the top of what is sustainable" as unsettled rather than established,
with one continuous block at 8.5 named as the measurement that would settle it.

**Segment 10 is not a zone observation.** 8.0 km/h at 171 bpm against 153/158 on 12-20 and 155/163 on
12-22 — the session's highest heart rate at a lower speed than the blocks before it, entered directly
out of them. Cumulative drift, not the cost of 8.0 km/h, and not grounds to re-anchor LT2.

**The 2026-12-22 caveat stays unchecked, because today swapped one confounder for the other.** It
asked for a qualifying session without caffeine on board and inside the fluid band. Caffeine is clear
(one 250 ml coffee at 06:33, ~14.5 h before). Fluid is not: 750 ml logged all day and nothing at the
session. The gate failed anyway, so there was no advance for the check to gate.

**Week 2026-W53 closes 2/2** (easy 12-28, hard today), placement clean — no lifting on file today, so
the day-without-leg-work rule is satisfied without stretching. **Also raised:** the cardio series'
missing `stop_reason` column, now the fourth time its absence has decided something, as an open item
awaiting his word rather than a fifth row note.

## [2026-12-29] tooling | The cumulative treadmill clock is fixed in the code, not in a habit

His call after the recap: *"Der Fehler bzgl. der Zeiten ist systematisch und liegt im Code bzw. der
Integration mit der Oberfläche."* Correct, and sharper than what the recap had concluded. The recap
said the writer had "no arithmetic guard", which was only half of it.

**What the investigation actually found: the guard existed and the form removed it.** `cmd_cardio`
computes and prints a session total, and that printed figure is what caught the previous eight
cumulative clocks — in the chat path all segments arrive in one `--segments` string, so the total
covers the whole session and gets read. `_log_segment` calls the writer **once per segment**, so
every call's total is that single segment and the line degenerates to a restatement of the input.
The control was not missing; it was structurally defeated by the call pattern. Three further layers:

- `parse_segments` bounded each duration at 0-600 min **individually**, so 45 and 323 both passed and
  no code anywhere computed the sum across segments.
- The form asked for bare **"Minutes"** with no basis, next to a treadmill that displays elapsed
  time, and the *Segments today* list echoed back exactly what he typed with **no running total** —
  so nothing on screen ever contradicted a 323-minute session.
- `test_train_write.py` excluded cardio entirely: *"Cardio is NOT written at all - its store is
  Yuvomi, which no amount of root redirection isolates."* True when written, stale within the same
  day, and never revisited when cardio came home to a vault CSV — so the form shipped against an
  untested write path. An exclusion that outlived its reason.

**The fix, in three places rather than one guard:**

1. **The form asks what the minutes mean** — *this segment's own length* or *the clock reading at its
   end* — and the basis sticks for the session. The instrument's own output becomes a first-class
   input rather than something he converts in his head.
2. **`training.py cardio --clock` converts**, against the session's already-logged minutes, so it
   works one reading at a time from the form and batched from chat. It prints the conversion and
   refuses a reading that does not rise. The chat path stops doing the arithmetic by hand.
3. **Without `--clock`, the writer refuses clock-shaped figures**: strictly rising, three or more
   segments, total beyond twice the longest session on file. The refusal names the naive total, the
   longest on file, and the conversion it would have made. `--no-clock-check` is the override.

Plus the cheap half: `/train` now shows the **running clock per segment and the session total**, with
a line saying that a total the machine disagrees with means the basis was wrong.

**Deliberately not a silent conversion.** A stated reading he can correct beats a corrected one he
never sees. The detection is also session-scoped rather than call-scoped on purpose — a per-call
check fires on nothing when a call carries one figure, which is the exact shape of the original bug.

**Verified, not asserted.** Against the real 13-figure report: refused as durations (naming 323 min
against 45 on file, and printing the correct 5/3/2/5/2/6/2/5/2/3/3/2/5), converted correctly with
`--clock` on both the batch and the one-at-a-time path, speeds round-tripping to the same clean
half-steps, and refused at figure **7 of 13** when entered one at a time on the segment basis — in
the gym he would see it mid-session. Six real sessions from the series (12-28 easy, 12-20 hard,
12-11 easy, a short ascending three, a two-segment session and a flat 60 min) all still log
unchanged, which is the false-positive check that matters. `test_train_write.py` now exercises the
cardio write path for real, both bases, the non-rising refusal and the guard.

**One pre-existing test failure found and fixed in passing**, unrelated to this bug:
`test_nav_restructure.py` asserted `"Owed:" in render_fragment(d)` against the live week, so it began
failing the hour the week closed 2/2 while the code it tests was correct — a test reporting the
calendar as a regression. It now drives that check from a synthetic owed state and additionally
asserts the no-owed case renders without one. All five suites pass; `vault-dashboard` restarted,
since it binds `dashboard.py` at module import.

## [2026-12-29] decision | No stop_reason column for cardio - the proposal is withdrawn, not deferred

Asked him directly what was to be done about the open item, having laid out the three decisions it
contained (the values, which row carries it, where it gets asked). His answer: *"Lass den stop reason
für cardio einfach komplett weg, das ergibt keinen Sinn."*

**He is right, and the case against was already inside the case for.** The argument for the column
always rested on a count - "this ambiguity has now decided something four times" - and the thing it
counted was never a prescription changing. The progression step is a **fixed +2 min to a 25 min
ceiling**, his own decision of 2026-12-20, explicitly *not* "add what he had left". So whether a
block ended at a limit or at its prescribed top moves nothing the rule reads. The column would only
ever have adjusted the confidence in a figure, and confidence is what a row note already carries.

**The strength series was not the precedent it looked like.** There the stop reason decides the next
load: the rep count IS the measurement, and `choice` turns it into a floor. In cardio the prescribed
length is the instruction and the block ends when it is met, so the honest value would read
`prescription` on nearly every qualifying row. A column that is a constant is not evidence, and a
constant that looks like evidence is worse than no column at all - it would have made four sessions
of row-note reasoning look like data.

**The counter itself was the error, and that is the lesson worth keeping.** Tallying a recurrence
manufactured urgency the evidence did not carry. The rule it came from - three observations pointing
one way is a retest signal rather than a fourth note - is about *measurements that would move a
number*; applied to an ambiguity with no downstream consumer it just generates a louder note. Where
the question ever does bite, it bites as a RULE change (the fixed step ceasing to be fixed), and
that is the thing to raise instead.

**Swept everywhere the proposal was still stated as the fix**, because a stale argument reads as
live reasoning and gets cited - and five places said it:

- `areas/Training plan.md`: the open item now records the decision and its reasoning in full, plus
  an explicit *do not propose this column again*. The 12-22 write-up paragraph ("the fix is a
  stop_reason on the cardio series") and the *Lengthen the hard block* section's gap paragraph each
  got an answered-in-place note rather than being deleted - they are the reasoning that led to the
  question and are worth keeping as that.
- `data/training/plan.json`: `progression.evidence_gap` and `advanced[0].not_a_ceiling` both
  asserted a pending schema change. Rewritten to say the column was rejected and why. Patched as
  text with the candidate validated in memory first; `check_json_entries.py` reports clean, no
  duplicate keys, and the on-disk file is byte-identical to the validated candidate. The rule values
  (`step_min` 2, `ceiling_min` 25, window 14-19) were asserted untouched.
- The 2026-12-29 cardio row note, through `training.py amend` across all 13 rows: its closing
  paragraph read as a live request. Now records the ambiguity as a permanent property of the series.
  Verified afterwards that durations, distances and heart rates were untouched.
- The `strength-training` skill's cardio reference: the rule that said to *count the occurrences and
  propose the column* is replaced by one that says not to propose it, with the reason, so a future
  session cannot rediscover the idea and present it as new.

Nothing in the series, the writer or the dashboard changes - there was no column to remove. What
changes is that the question stops being carried.


## [2026-12-30] data | The vegan steak was never Juicy Marbles: a second filet enters the registry and a generic alias is removed

Keven photographed the pack in hand and said it is "das Hähnchen Filet / Steak der letzten 2 Tage".
It is **The Green Mountain Plant-based Filet (Hähnchen-Art)**, 240 g, 2 Stück, Hilcona, barcode
7610227954937 — **not** Juicy Marbles. That matters because of a landmine this log named on 12-29
and did not disarm: `juicy marbles thick-cut filet` carried the aliases `veganes steak` and
`steak ersatz`, and the 12-29 entry recorded that "a reported steak would compute; he did not eat
one". He had been calling a *different brand* by that word the whole time.

**The alias was the defect, not the missing entry.** `canon_food()` matches the key, then exact
aliases, then raises with near-matches — it never fuzzy-resolves — so the words were not ambiguous
to the resolver at all: they resolved, silently and confidently, to the wrong product. Had a steak
been reported against the lemon pasta, the row would have been **+4.7 g protein, −27 kcal and
−1.3 g salt** per piece, with nothing downstream able to detect it.

**Registry changes, both verified before they touched disk** (candidate built in memory, parsed,
key-set asserted against the sibling entry):

- **Added `green mountain filet haehnchen art`**, label-class, from the pack itself: per 100 g
  166 kcal, 13 g protein, 9,0 g fat, 0,8 g saturated, 5,0 g carbs, 0,8 g sugar, 5,4 g fibre,
  1,8 g salt. One piece = 120 g → 199 kcal and 15.6 g protein computed, against the label's own
  per-portion column of 203 kcal and 16 g; the ~2 % gap is the per-100 g column being rounded to
  two significant figures (every ratio in the table runs ~1.22, not 1.20), and the entry says which
  basis to cite for a piece-reported row.
- **Removed `veganes steak` and `steak ersatz` from `juicy marbles thick-cut filet`**, with the
  reasoning on both entries in both directions. Same precedent as the `vly` alias deletion of
  2026-12-23: an ambiguous name must fail rather than pick. Driven over the resolver afterwards —
  both words now raise, while `juicy marbles`, `filetsteak` and `thick-cut filet` still reach the
  Juicy Marbles entry and the new aliases reach the Green Mountain one.
- **Umlaut aliases added after the ASCII assumption turned out to be false.** The keys are all
  ASCII-folded, so `hähnchen filet` was initially left out — but the registry already carries
  `spätzle`, `rapsöl`, `jalapeño`, `brötchen` and `nährhefe` as aliases, and `canon_food()` does
  **not** fold umlauts. He writes German with umlauts, so the ASCII-only spelling would simply have
  failed. `hähnchen filet` and `hähnchenfilet` added.

**The label was read off a photograph, so the row-to-label alignment was proved rather than
eyeballed:** all seven RI percentages were recomputed against the EU reference intakes and all
seven reproduce, and the macro sum reproduces the declared energy to 2 kcal. That is what rules out
a misread row in a table whose labels and figures sit on slightly different baselines.

**Two findings worth carrying.** The product is **marinated** ("mariniert, zum Braten"), so unlike
Juicy Marbles — sold unseasoned — the salt is *inside* the figure: **2,2 g in one 120 g piece, 37 %
of the 6 g daily reference** before anything is salted in the pan. And it is **V-Label vegan**,
wheat- and soy-based; the 5,4 g of fibre is largely added inulin rather than intrinsic.

**No row was written, and one question is open.** The pack is empty and two pieces are gone, but
the series holds no filet row at all: 12-29 lunch says explicitly "without the vegan steak", and
12-28 has a toast dinner and no pasta. So this either changes nothing, or 12-28 is missing a meal —
which is the *same* question this log left open on 12-29 ("if the 12-28 portion was HIS, that day is
missing a meal row"). Asked; nothing logged until he answers, because a filet nobody can place is
not a row.

`check_json_entries.py`: 111 → 112 entries, LOST none, CHANGED only the Juicy Marbles entry, no
duplicate keys. `check_alias_collisions.py`: no collisions.

---

## 2026-12-30 — Workout B recap on request: four ranges close, and the dashboard published a load the page had ruled out

**The recap he asked for**, built by reading the day's rows back rather than from the conversation
— the session was logged entirely through `/train`, so there was no conversation to build it from.
19 sets across seven slots, 18:23–19:32 (69 min, clocked by the dashboard at Finish), plus 25 min
of easy treadmill work. **8 of the 19 sets ended at a genuine limit** — counted off the
`stop_reason` column after the amends landed, not from recall.

**Four slots closed their range at once** (hip thrust, standing leg curl, face pull, Pallof press),
the most this plan has produced in one session. Next B: hip thrust **95 kg**, leg curl **25 kg/leg**
(+25 %), face pull **17.5 kg**, Pallof **13.75 kg/side** (+10 %, a whole pin). Shoulder press,
Latzug and cable curl hold.

**The hip thrust answered a test written before the session.** The 12-25 note had named the
refutation condition — *a third session at 90 kg returning 7 or 8 on set 3* — and it returned 8. So
the three-set ceiling reading is retired: two identical sessions were **one observation of a stable
state repeated, not two of a cause**, the same error the chest press page made on 12-15 and had
falsified on 12-23. Written in advance, so this is its result rather than the same rows re-argued.
The slot also ran *third* today against *second* in both comparable sessions, so the gain is
under-read.

**The leg curl is the mirror image, and the confound flatters it.** 20/20/20 per leg closes the
extended range, but it ran *first* on fresh hamstrings where it ran third and fourth before. Logged
as a candidate, not a measurement; the +25 % step is taken because the rep-range lever is already
spent on that machine, with a fall to 10–12 reps named in advance.

**THE DASHBOARD PRESCRIBED THE LATZUG'S 65 kg AND HE DID NOT MISREAD IT — he said he had, and the
record does not carry his account.** Asked about the off-pattern load, he answered
*"Fehlinterpretation von mir des dashboards"*. Replaying the 12-25 state through
`dashboard.prescribe()` shows it genuinely returned `65 kg × 6-10 (up from 60 kg)`, reason *"the
best set went 1 past the top of the range (10), so the load is too light even though set 1 was
short"* — while this page's own 12-25 note had written the correct call, **hold 60**. The page and
the tool disagreed and **the tool is the surface he reads at the machine.**

**Root cause, fixed the same evening in `dashboard.py`.** `overshoot` was measured on `max(reps)`
across the session instead of on the AMRAP, so set 1's 11 — taken to failure *by prescription* as a
one-off, a protocol his own 12-25 decision had already retired — satisfied the progression
condition while the AMRAP ended at 6, *below* the range. The tell was that the message called set 1
short when 11 was the longest set. The max was chosen to catch a ramp leaving set 1 short while
later sets sail past the range, but **in both motivating cases the overshoot sat on the AMRAP**, so
it was always wider than its own stated purpose; what it also matched is the opposite shape, an
early set past the top with the AMRAP failing below the range, which is a monotonic fatigue curve
at a calibrated load. Now `reps[-1]`. Verified: the 11/8/6 state replays as *hold 60*, both
motivating cases (8/8/23, 8/12/14) still behave, and **all 14 live slots are unchanged** — the fix
changes no prescription today and would have prevented this one.

**The rows stand and 65 kg is now measured rather than assumed**: set 1 stopped at the 10 top by
instruction, sets 2–3 found genuine failure at 8 and 6, both inside the 6–10 range. **Not deloaded
to 60** — that would read as a deload against evidence.

**New open item raised, and it is his call:** a reasoned forward load written only in prose has no
path into the tool, which recomputes from the numbers every session. Either the mirror gains a
per-slot override the tool prefers, or the page is accepted as documenting reasoning only and every
forward decision must land in `plan.json` to count.

**Two process findings, both from a session logged with no chat turn between him and the writer.**
The `Seat: 4` on the shoulder press was a **typo** (confirmed in the recap), which is what keeps
five sessions comparable as one segment rather than splitting them at 25 kg. And the cable curl's
set 1 has **no stop reason and never will get one** — the dashboard writes the field onto the last
set of a batch only, and he could not recall it afterwards, so it stays blank rather than guessed.
Both are the chat path's judgement checks going missing on a second caller, as predicted; neither
changes a prescription, which is what keeps them non-blocking.

**Cardio: 25 min easy, extra rather than owed** — W53 was already 2/2 (easy 12-28, hard 12-29).
5 × 5 min at 6.0/6.5/6.5/6.0/5.0 km/h, 117/126/129/124/116 bpm, 2.50 km, weighted mean 122.4 bpm.
Segment 3 *is* the 129 bpm ceiling rather than over it. **The clock arithmetic was checked rather
than assumed** — flat 5-minute blocks, total inside the easy window, speeds recovering to clean
half-steps — because 12-29 was the first session where a cumulative clock reached the file through
that same form, which still carries no guard of its own. No progression consequence: only a hard
session moves the 14–19 min window.

**Also committed:** the easy session's five cardio rows, which the dashboard had left uncommitted
(found by `git status`, not by looking for it).

Written to: 19 row notes + 5 cardio row notes via `training.py amend`, the 2026-12-30 section and
three open items on [[Training plan]] (`updated:` bumped), the day file's `## The day` bullets and
an `### Evening: Workout B` block under *Assistant notes*, and `dashboard.py`.
`check_patch_seams.py`: clean.

---

## 2026-12-30 — the `hold` field, and a tooling audit that found the tool contradicting the plan

**The `hold` field, built from the open item the Latzug's 65 kg raised.** A `hold` on a slot
suppresses the progression rule's load figure and says why; it never publishes a number of its own.
The rejected alternative was a `next_load_override`, and it fails the way this system fails: a
stale override is a confident wrong load he lifts at the machine, a stale hold is no load at all
and is noticed on the spot. Same reasoning as emptying the mirror's `exercise` field on a
retirement. It also survives the case where the PAGE is the wrong half — the face pull's prose once
carried an unsettable 15.625 kg, and an override would have made that figure win. The suppressed
prescription rides on `would_have`, which is the only way a hold whose condition has resolved is
spottable.

**Live on two slots, both of which the tool had a confidently wrong opinion on**: the cable pushdown
(load measured ABOVE its rep range, and double progression only ever climbs, so it asked for reps
the weight does not permit) and the calf raise (reps rise with the load). Both open items already
said the tool had no usable opinion and that this had to be *said* rather than worked around each
session; the hold is the mechanism that says it. Verified end-to-end through a throwaway-credential
server against the real data: `/train` and `/train/plan` both render "held, do not step the load"
for both slots at HTTP 200, and all fourteen live prescriptions are otherwise byte-identical.

### The audit, and its largest finding

**`e1rm()` carried its rep cap in the DOCSTRING and not in the code, and three of five callers were
the headline surfaces.** `E1RM_MAX_REPS = 12` existed and was applied in the chart and the HTML
progress series only. Unguarded: `exercise_state()`'s `best_e1rm` (what `dashboard overview`
prints), `training.py log`'s PR / matched / below-best VERDICT, and `training.py report`'s per-lift
progress. Seven of eighteen exercises published a "best" driven by a set over twelve reps — the face
pull at 25.9 kg against a capped 15.7, a 65 % overstatement.

**The sharpest case is the one worth keeping.** `report` read the calf raise as
**"91.0 -> 147.0 kg e1RM [+]"** — a 62 % gain — on the ONE slot whose own open item says it is not
progressing by load at all, where rising reps at rising load is the evidence for that. The tool was
contradicting the plan's own analysis, as a headline, in the flattering direction, and had been
since the slot's third load step. The cap now lives INSIDE `e1rm()` and defaults on, in both
`dashboard.py` and `training.py`: "every caller remembers" has now failed twice here for two
different reasons, the `rep_units` bug being the same shape (one guard on the chart, three
unguarded read paths publishing a carry's "40 kg e1RM").

**Repairing it exposed three further defects, each invisible until the first was fixed.** A loaded
lift with no surviving estimate fell through to "bodyweight only" — a 90 kg calf raise reported as a
bodyweight lift. The report then drew a trend arrow from a SINGLE point ("(1 sessions) 91.0 -> 91.0
[=]" where six sessions exist and five were excluded), so a trend now needs two points and the
excluded count is printed. And a trend built from the surviving points can be entirely stale: the
standing leg curl trends off 2026-12-07 and -13 while its four most recent sessions are high-rep
and invisible there, so the last point is now dated whenever anything was excluded.

**Two smaller findings.** `protein_weekly()` falls back to an EARLIER week's bodyweight when a week
has no weigh-in and then publishes a full in/under/over verdict from it, contradicting AGENTS.md's
explicit "no bodyweight for a week means no target shown, not a guessed one". It has never fired —
every protein week on file carries a weigh-in — which is exactly why an unmarked stale verdict could
have sat there for weeks; the provenance is now marked and the rule conflict is his. And two test
fixtures hardcoded `DAY = "2026-12-30"` with the comment "a day the series does not hold", true when
written and false today: twenty-three assertions failed at once in tests whose own subject is the
duplicate guard. Both now derive the fixture date from the data they must avoid.

**Deliberately NOT changed, and raised as an open item instead:** `report`'s stall detector
classifies a slot by e1RM movement where the plan's rule reads the AMRAP's rep count and stop
reason. It currently calls the cable curl stalled while its AMRAP went 12 -> 13 at a held load,
which under the written rule is the currency moving as intended. Altering it changes what the tool
recommends, which is a plan decision rather than a repair.

**Verification:** six test suites green (including a new `tests/test_hold_field.py`, 23 checks
covering the suppression invariant, the `would_have` audit trail, the phone-length `why`, degenerate
holds, and a regression that no live slot moved); `next`, `overview`, `report`, `show` and `html`
all exit 0; `vault-dashboard` restarted and serving, since the running process held the pre-fix code
in memory. `check_json_entries.py` clean, no duplicate keys, on-disk `plan.json` identical to the
verified in-memory candidate.

A separate evidence review of the programme itself — volume and frequency, proximity to failure and
rest intervals, rep ranges and the coarse-increment problem, and the concurrent-training and deload
arrangement — was commissioned the same evening and is reported separately.

---

## 2026-12-30 — evidence review of the programme itself: the volume figure was overstated by a third

Four parallel searches, each reading the live `plan.json` and the per-set series rather than a
description, commissioned alongside the tooling audit. Filed as
[[Is the training programme sound against current evidence]] with the full citation ledger and
**five explicit non-findings**, so neither gets re-searched. Every citation was retrieved and read;
where nothing existed, that is recorded as a gap rather than filled in.

**The structure holds and the equipment is not a weakness** - ACSM's 2026 position stand (137
reviews, >30,000 participants) finds equipment type, set structure and periodisation do not
consistently affect hypertrophy, and frequency at equated volume is a non-effect, so the 1.5
sessions per muscle per week this rotation delivers costs nothing for his stated goal. Double
progression is the best-evidenced scheme for this equipment, and keeping RPE retired is correct.

**THE VOLUME CLAIM WAS WRONG AND I CHECKED IT LOCALLY BEFORE REPORTING IT.** The page claimed
"roughly 10-16 hard fractional sets per major muscle per week". A is 18 sets and B is 19, so a
rotation pair is 37; strict A-B-A / B-A-B at 3x/week runs each letter three times per fortnight,
i.e. 1.5x/week, giving 55.5 weekly sets and a structural per-muscle ceiling near 10. Not one muscle
reaches 16; only back/lats (10.5) enters the band at all, and the median sits at 6.75. The claim
assumed each workout runs TWICE weekly and was additionally optimistic by ~20 %. Corrected in the
Volume check section with the recomputed per-muscle table. "Back: 6-8 direct sets" was the same
conflation running the other way - it is 9.

**Two claims on the page turned out to be folklore.** The "~4 reps from failure do not count"
cutoff: Robinson 2024 finds hypertrophy rises CONTINUOUSLY toward failure with no threshold, so a
4-RIR set is worth less rather than nothing - retired, since it is a counting convention and a
factual matter. And "past ~20 reps a set stops being limited by the target muscle": the boundary in
the literature is a LOAD boundary (~30 % 1RM), not a rep count, and Lasevicius 2022 shows 30 % 1RM
taken to failure matching 80 % for CSA. The refusal to extend the range to 10-25 stays; its stated
reason is rewritten.

**The attribution was also off**: fractional counting was proposed by Schoenfeld 2019, not Pelland
2025, and both papers' authors explicitly disown the 0.5 weight as non-empirical. Pelland's own
efficiency tiers put 5-10 sets at highest efficiency and 11-18 at intermediate, so the old 10-16
target was never the band he endorses.

### The findings that are his to decide, and the one that is free

Seven decisions, filed as one open item because they arrived in one pass. **None was acted on** -
each changes what he does in the gym rather than repairing something, and that line has held all
month.

The **hamstring slot is the worst in the programme and two of the four searches found it
independently**, both landing on Maeo 2021: the standing leg curl is the hip-extended,
short-hamstring position (+9 % against seated +14 %, with the gap in exactly the biarticular heads
the slot exists for), and hamstrings sit at 4.5 fractional sets/week once the hip thrust is credited
honestly - Plotkin 2023 measured 0.1 +/- 0.6 cm2 of hamstring change from nine weeks of hip
thrusting. A seated curl would fix the position AND the +25 % grid problem in one move. Same shape,
smaller: the cable pushdown is Maeo 2023's losing neutral position, and the overhead version
inherits the already-measured 0.625 kg grid, so it would lift that slot's hold too.

**The free one is the hard cardio session's placement.** Its progression gate reads heart rate at a
fixed 8.0 km/h, and lifting 19 sets twenty minutes earlier inflates that (Doma 2017), so the gate
under-triggers on post-lift days and over-triggers on fresh ones - the window is advanced or held by
what happened in the gym. Three lifting days leave four free, so moving it costs nothing. The EASY
session after lifting is fine and should stay: at 46 % heart-rate reserve it is active recovery, and
lifting-first is independently the better order.

**Weekly cardio volume is the clearest gap**: ~44 min/week against a 150 min WHO floor, ~40 %, for a
goal that is explicitly half cardiovascular. Raising the easy volume is the cheap fix; the hard
block should not be stretched to achieve it.

**The mirror's `cardio.note` ("keep off leg-session days where practical") is unsatisfiable by
construction** in a full-body programme where every lifting day is a leg day - which is why it has
been ignored in practice. Flagged beside the rule rather than deleted, because its replacement is one
of the seven decisions and removing it now would pre-empt him.

### Where the reviewers over-reached, said plainly

One criticism does not land as stated. The review argues that reading "6.5 km/h at 120-129 bpm beats
the predicted aerobic threshold" as a threshold shift confuses HR-at-fixed-speed with a threshold
measurement. That is a fair general point, and **the page already handles it better than the critique
assumes**: it distinguishes the four easy-session observations that *pointed* that way from the step
test that *measured* it, and it already records both of that test's caveats (~2-min rungs, fatigued
legs) pulling in opposite directions. The part that does land is narrower - resting HR of 78 bpm was
measured as a smoker, so every %HRR figure derived from that test has shifted, and `plan.json`
already says the thresholds are a floor for exactly that reason.

Also recorded as a non-finding rather than reasoned around: **no study quantifies VO2max or threshold
change attributable to smoking cessation itself** in recreationally active adults, so the floor
assumption is justified by direction and not magnitude - and the dominant confounder is not cessation
at all but that he detrained and retrained across those 15 months. Retest at ~12-16 weeks of
uninterrupted training (late Feb / March 2027), aligned with the 10-week reassessment so one
collection serves both.

**And "muscle memory" does not license a different prescription:** Psilander 2019 found a previously
trained leg responded no better than a naive one, and Snijders 2022 (147 studies) found myonuclear
retention in rodents but not humans. He is a trainee in his first months.

Working material: the two long per-topic reports are at `/workspace/training-audit-2026-12-30.md`
and `/workspace/training-failure-rest-audit-2026-12-30.md`. They are NOT in the vault - the query
page carries the citations, and duplicating the figures would fork them.

## [2026-12-31] decision | Work may be recorded; the new job starts Monday, and the goal is Lead Engineer

Keven announced three things in one message: he **starts at [[Schwarz Digits]] on Monday
2027-01-04** as a **Software Engineer at career level Senior Professional** in the team
**[[Data & AI II]]**; during the interview it was said he is **seen rather in the position of a
Lead Engineer**, and he wants to lay the groundwork for that from day one; and **information about
his work may go into the vault from now on**, with active help expected on his work goals.

**Both open questions on [[Work]] closed with this, which is why they were parked rather than
dropped on 2026-12-22.** The 2026-12-06 decision not to document the *old* role stands untouched —
it was specific to a job he was leaving and expired with it, so nothing is backfilled. The new
permission is recorded on [[Work]] with its limits: no credentials, no internal source code, and
third-party confidences handled with care, because the repo is private but clones onto phones.

Pages touched: [[Work]] restructured around the incoming role (the outgoing one demoted to a
closing paragraph, per the role-change rule); **[[Data & AI II]]** created, holding what is
actually known, the publicly readable product portfolio of its area (STACKIT Dremio, Intake,
Workflows, AI Model Experiments, AI Model Serving — stackit.com/de/produkte/data-ai, read
2026-12-31) explicitly labelled as *not* evidence of the team's own remit, and five week-one
questions nothing outside the company can answer; **[[Path to Lead Engineer]]** created with the
interview signal, the three unknowns about the promotion mechanism, a phased first-weeks plan and
an empty impact log. Also updated: [[Schwarz Digits]], [[Michael Wolber]], [[About Keven]],
`index.md`.

Two things deliberately written as uncertainty rather than fact. **Who voiced the Lead Engineer
remark is not recorded** — a recruiter's framing and the hiring manager's judgement carry
different weight, and the pages say so instead of assuming Michael Wolber. And the start date is
**derived** from "Monday" plus the date of the message; he never gave 2027-01-04 himself, which is
stated on the page.

The one judgement put on the record against his framing: **"as quickly as possible" is usually not
bounded by performance**, but by whether a lead slot exists in that team and when the review cycle
opens. Both are week-one facts to establish, not things to out-work. Writing it down now so it is
not discovered in March.

## [2026-12-31] decision | The lead-role remark came from the hiring manager, and every support mode is in scope

Asked the two questions the pages above had left open, and both answers changed what the pages say.

**[[Michael Wolber]] himself voiced the Lead Engineer expectation** — the Engineering Manager, not
recruiting. That is the strongest source the remark could have had, because the person who formed
the impression is also the person who assesses the step and would put a case forward, so the first
one-to-one can quote it back rather than raising the ambition cold. The open question was written
on the page an hour earlier precisely because a recruiter's framing and a hiring manager's
judgement are not the same evidence; it resolved to the stronger reading, and
[[Path to Lead Engineer]], [[Michael Wolber]] and the day file were corrected rather than left
carrying the uncertainty.

**On how work should be supported he answered "everything that is necessary and helpful"**, so all
four proposed modes are active and none is to be re-proposed: architecture sparring, the dated
impact log, one-to-one preparation, and the working week in the journal. Written onto
[[Path to Lead Engineer]] together with the limit that bounds all of them — **no work system of his
employer is reachable from here**, so every one of those modes runs on what he reports, and
connecting anything would be a separate, deliberate decision.

Two one-shot jobs scheduled, both filed to the inbox: the week-one question list on 2027-01-03
19:00, and a first-week debrief on 2027-01-08 18:00 that reads the vault first so it only asks
about what is still open.

## [2026-12-31] decision | The induction programme is recorded on Work.md, and the unowned-appointment gap just bit

Keven forwarded the Schwarz Digits onboarding programme: **three fixed on-site dates** (2027-01-04
Welcome Day 1, 08:15–ca. 16:00, Mediensaal; 2027-01-05 Welcome Day 2, 09:15–11:00, Mediensaal;
2027-01-11 STACKIT onboarding, 09:00–10:00, Am Campus 1, Empfang D & E, EG, Seminarraum 51), the
requirement to bring his **Personalausweis** on day one for the badge and the hardware handover, the
badge's access and restaurant-payment functions, and his **Home Zone: building C, 3rd floor,
workstation `BT C 3.OG, AP 32`**.

**Why a schedule was written into the vault at all, since appointments are live state.** The schema
says appointments remain unowned, that the absence must not be treated as a gap to fill
unprompted, but equally that recording must not be refused "because that combination means the
information exists nowhere — raise it when it next bites". It bit here: these three dates existed
only in an e-mail this system cannot read, and two of them govern a 99 km journey. They are
recorded on [[Work]] **explicitly as a one-off induction programme, not a standing calendar
mirror**, with his own calendar named as the live source. A recurring meeting series would not have
been written; a closed, dated induction with a hard prerequisite is reference material.

Facts propagated: the campus address `Am Campus 1, 74177 Bad Friedrichshall` with the measured
**99.0 km / 63 min** door-to-door route (OSRM, 2026-12-31), superseding the vaguer 93 km / ~1 h
from "Karlsruhe" of 2026-12-06, onto [[Schwarz Digits]]; the desk allocation onto
[[Data & AI II]], which is the first concrete fact about the team's shape; and the entity question
onto [[Work]]. The desk also **partially answered** the on-site open question on [[Schwarz Digits]]
— a named seat is a fact about the arrangement, while the recurring cadence stays open; both halves
are labelled rather than the question being closed wholesale.

**The employing entity is now a flagged inference rather than an assumption.** The 2027-01-11 day
applies "exklusiv für Mitarbeiter der Schwarz Digits Cloud KG" and he is invited, which points at
STACKIT as the contracting entity rather than the Schwarz Digits KG umbrella — strong but indirect,
on a single piece of evidence, and the contract settles it. Worth resolving because it decides which
works council and which internal career framework reach him, i.e. the mechanism
[[Path to Lead Engineer]] depends on. The group's own records support the split: Schwarz Digits KG
and Schwarz Digits IT KG are registered at Am Campus 1, while STACKIT GmbH & Co. KG, Schwarz IT KG
and XM Cyber are listed at Stiftsbergstraße 1 in Neckarsulm (privacy notice, read 2026-12-31).

**Also found, and reported rather than acted on.** 2027-01-06 is **Heilige Drei Könige**, a
Baden-Württemberg public holiday falling on the Wednesday of his first week. The calendar feed
already carries **four** stadtmobil bookings for 04. and 05.01 across two vehicles — four distinct
UIDs, all `CONFIRMED`, checked against the cached feed so they are separate reservations and not
revisions of one — including a continuous 38-hour block on the Suzuki from 04.01 06:00 to 05.01
20:00 that overlaps a second booking of the same vehicle. Per the near-duplicate rule that is
**flagged, never fixed**: which of them is intentional is his knowledge, the feed is read-only, and
cancelling the wrong one costs a car on his first morning. Conversely **nothing is booked for
2027-01-11**, when he must be at the campus at 09:00 and has `Paartherapie` at 17:00–19:00.

## [2026-12-31] decision | "Mainly from the home office" replaces "fully remote", and the booking flag resolved

Three things came back from Keven, all of which changed pages rather than merely confirming them.

**The stadtmobil flag resolved in the good direction.** He deleted the cancelled bookings, and the
feed now holds exactly one event for those days: UID `8_8531378`, `SEQUENCE: 3`, running
2027-01-04 06:00 → 2027-01-05 20:00 CET. The 38-hour block was the deliberate booking and it
**covers both Welcome Days** — the car is held overnight instead of being booked twice. The
reason this is worth a log line rather than a shrug: `agenda.py` lists an event under its start
date only, so the day view for Tuesday shows no transport although Tuesday is covered. A future
session reading that view would re-raise a solved problem. Flagging rather than fixing was the
right call — the pair looked like a double booking and was a deliberate one.

**Two dated follow-ups to `inbox.md`.** Whether the 2027-01-11 STACKIT onboarding must be attended
on site is **unresolved and blocks the car booking** — he books once he knows; and the
`Paartherapie` of that evening (17:00–19:00) is to be moved. Both are his to action. They went to
the inbox rather than staying in the journal narrative because nothing ever scans journal prose for
commitments, and the induction table on [[Work]] now carries the on-site caveat beside that date.

**"I will mainly work from the home office" (2026-12-31) supersedes "fully remote, five days a week
from home" (2026-12-06) — as a refinement, not a contradiction.** Both are his own words, three
weeks apart, and the newer one is weaker; the January induction independently puts him on campus on
at least two dates. [[Work]] now states the softer claim in a dedicated section with both datings,
and the absolute the old wording licensed was **withdrawn**: *a calendar entry during work hours is
at home unless it says otherwise* is no longer a safe reading, which matters because briefs and
scheduling answers were entitled to assume it. Propagated to [[Schwarz Digits]] (where it also
sharpens the half-open on-site question — "mainly" is exactly why the cadence still needs asking),
[[Data & AI II]], [[About Keven]] and `index.md`.

**One page that reasons from the old wording was checked and deliberately not changed.**
[[Grundumsatz measurement KIT 2025]] derives its PAL band from "fully remote, five days a week,
with no commute". An occasional on-site day is a day spent sitting in a car, so if it moves
activity at all it moves it down, and the page's conclusion is already a band deliberately taken
across two DGE classes. Recorded here as examined-and-unchanged so a later lint does not read the
stale phrase as an oversight; `log.md` entries above that use the old wording stay untouched as
append-only history of what was true when written.

## [2026-12-31] correction | "Mainly" meant five days a week: the softening was mine, and it is withdrawn

Keven: *"Mit Hauptsächlich meinte ich 5 Tage die Woche. Es wird aber manchmal Termine geben bei
denen ich vor Ort bin."* So the 2026-12-06 record — **fully remote, five days a week from home** —
was accurate, and the entry above it, which read "mainly" as a deliberate retreat from it and
rewrote [[Work]] around the weaker claim, was an **overcorrection by this agent**. Both of his
statements always said the same thing.

Reverted across every page the softening reached: [[Work]] (the location row and the whole *How
remote it actually is* section), [[Schwarz Digits]], [[Data & AI II]], [[About Keven]] and
`index.md`. All now read **home office five days a week, with occasional appointments on site**, and
the inference that was withdrawn with it — **a calendar entry during working hours is at home unless
it says otherwise** — is reinstated, because the exceptions are named appointments that announce
themselves.

**What genuinely survives from the exchange** is a sharper shape than either wording: on-site
presence attaches to **specific appointments, not to a weekly quota**, so there is no standing
office day and the open question on [[Schwarz Digits]] is the *rate* at which such appointments
arise — not which days of the week he is in. The desk in building C sits beside that unchanged: a
named seat he will rarely occupy.

**The premise of [[Grundumsatz measurement KIT 2025]] is intact.** The previous entry recorded it as
examined-and-deliberately-unchanged under the softened reading; with the correction its "five days a
week, no commute" basis is simply correct again, and the PAL band needs no revisiting at all.

**The lesson, since this is the second premise-shift handled today and the only one that was
wrong:** a hedge in his phrasing is not evidence that a recorded fact has changed. "Mainly" was read
as new information about the arrangement when it was a loose restatement of it, and five pages were
rewritten before anyone asked whether the two versions actually disagreed. The schema's rule about
recording both sides of a contradiction assumes there *is* one; the cheaper move when his own words
appear to contradict his own earlier words is one question, because the usual answer — as here — is
that they do not.

## [2027-01-01] data | New Year's Eve raclette and an evening shake, backfilled to 2026-12-31

He reported both the next morning. Filed under the day they were eaten, per the schema: the day a
meal is mentioned is not the day it was eaten. Two protein rows and one hydration row, plus four
new `foods.json` entries, because not a single raclette component was registered.

**The shake computes to an exact repeat**, 54.0 g protein and 374 kcal from 30 g Rocka Pro Protein
Vanilla in 600 ml vly High Protein — identical to 2026-12-23 and 2026-12-28 because the stated
components are identical. A registry computation rather than a figure carried over, so the two rows
agree by construction. `tracked`, with its fluid half (600 ml) as its own row at `measured`. The
carton fork is named on the row: vly Barista would have made it 36 g, the vly BIO sibling 48 g.

**The raclette row is `guessed` and the cheese is the reason.** He described the Pfännchen by their
fillings and never mentioned the cheese at all — the single largest component of the meal, and the
difference between a cow's-milk slice (~25 g protein/100 g) and a vegan analogue (0.1–2 g) is more
than a factor of ten. Asked, he settled it as cow's-milk slices from a pack, one per Pfännchen,
~350 g, chosen from offered options. Varying that alone across the band he was shown (175–500 g)
moves the row between **1,727 and 2,851 kcal** and **83 and 164 g of protein**, where the baguette's
entire cut band moves energy by ±6 %. Priced at every soft term's extremes the row spans
1,427–3,244 kcal, i.e. ±39 % around the logged 2,332 — far outside what `estimated` claims.

**Five questions were asked and the ranking was the work.** The cheese identity and amount, the
baguette cut, what else was on the pans, and the Like Chicken amount each earned one because each
multiplies a component; the Kräuterbutter was taken at his own stated 80 g and the corn resolved
through a pack unit. His free-text answer ("etwa eine kleine Dose Mais und ~200 g Champignons")
overrode the option he clicked, and the free text is what was logged.

**Four new registry entries, all German retail class medians** with member counts, cleaning
criteria, spreads and 4/4/9 consistency tests recorded in `source`: `raclette cheese` (35 of 68
members, +0.5 %), `baguette white` (55 of 220, +0.1 %), `kraeuterbutter` (23 members, −0.4 %) and
`sweetcorn canned` (39 members, **−6.9 %, recorded as a discrepancy rather than used to override the
declared energy** — the class likely mixes drained and whole-tin bases, which no column in the pull
can settle). Sweetcorn has **no usable Open Food Facts category tag at all**: eleven candidate
strings returned 0 or 1 record for Germany, so the class was assembled from `en:canned-vegetables`
plus brand pulls and name-filtered. Registry 120 → 124, verified against `HEAD`, nothing lost or
changed.

**`baguette` was deliberately left resolving to nothing, and that is a decision, not an omission.**
The bare word names two registered products — the new plain entry at 249 kcal and 0.3 g saturated,
and `garlic baguette` at 309 and 8.3 — so per the registry's own ambiguous-alias rule the lookup
must fail rather than pick by file order. The resolver was driven over every word introduced
afterwards: `butter` still reaches plain butter rather than the new Kräuterbutter, `mais`,
`raclette` and the Kräuterbutter spellings reach the new entries, and `white`, `drained`, `corn`
and `maiskölbchen` all raise.

**Raclette cheese carries `vegetarian: false` as the conservative default, and the evidence runs the
other way for the packs he actually buys** — which is worth stating because the default alone reads
as a finding. Of the class members whose ingredient list is recorded, **seven of seven** declare a
microbial coagulant (Milbona/Chêne d'Argent, Le Rustique, Chêne d'Argent FR, Petit Paris/Sodiaal,
ja!, Milbona Classic, Deluxe Ofen Raclette). The exception runs the opposite way: Raclette du Valais
AOP is reported by two independent sources to permit calf rennet only, so the Swiss AOP has no
vegetarian version — the specification itself was not read, so that is a strong report rather than a
verified spec. He offered a photo of the pack; its back settles the coagulant and would replace the
class median with that product's own declaration, lifting the entry from reference to label class.
It would **not** lift the row, whose amount is still a stand-in.

**The columns worth reading on this meal are salt and saturated fat, not protein**: 12.1 g and 96 g
in one sitting, against a 5 g and 20 g daily reference, overwhelmingly from the cheese and the
Kräuterbutter. The day closes at 240 g protein and 3,827 kcal, with **no fibre total at all**
because the dinner row's cell is empty — Kräuterbutter declares none and a part-sum would read as a
measurement.

**Both evening clocks are nominal.** He said only "gestern abend", so the shake took the writer's
11:00 slot stand-in and the raclette 19:00, while both happened after dark; passing `--time` would
have tagged them `reported` and claimed an hour he never gave. The protein series has no
`amend --time`, so the ordering in that day's view is permanent and is not evidence.

**Concurrency, recorded because the commit shows it:** a parallel session was mid-write in
`data/training/sessions.csv` (today's workout A, 12 uncommitted rows) and was left untouched, and
`foods.json` already carried an uncommitted `gewuerzgurke` entry from 2026-12-31 — that entry rides
along in this commit because it lives in the same file and is not this session's work.

## [2027-01-01] data | The salami pack emptied, and the audit confirmed the stand-in to 0.6 %

He reported breakfast — 2 slices of bread with vegan Bresso and **14 slices of the Billie Green
Klassik, pack now empty** — plus a coffee with vly Barista and two 600 ml Holy Energy windows.
The empty pack is the finding.

**The pack-emptying audit made the slice weight a measurement.** He confirmed one pack, so 8 slices
(2026-12-31) + 14 = **22 out of a declared 70 g = 3.182 g a slice**. That *confirms* rather than
refutes the 3.2 g carried on 2026-12-31 from the Pfeffer formulation twin — 0.6 % apart. What makes
it evidence rather than coincidence is that **the prediction was published in advance**: the
registry entry written on 2026-12-31 stated that ~14 slices remaining would mean the thin calibre
and ~4 the thick one, and he reported exactly 14. The rivals are excluded by arithmetic — 12 slices
a pack at the Baguette-Style's 5.83 g, 8 at the 8.75 g ceiling.

**The enumeration was run over the whole series rather than a tailed listing**, because a partial
sum lands low and would have read as the pack closing neatly from the other end. Exactly one earlier
row mentions the product.

**The 2026-12-31 lunch row's figures were deliberately not recomputed; its confidence was.** The
delta is 0.05 g of protein, far inside the row's stated error, so recomputing would have printed a
before/after diff in which nothing meaningfully changed. What moved is the class: `guessed` →
`estimated`, because the extra demotion existed *solely* for the slice weight being a cross-product
inference. Its band — which ran entirely upward to +46 % on protein and described the row as a floor
— is superseded, and the row note says so above the original reasoning, which is kept. Reported as a
0.05 g edit this is pedantry; reported as the row ceasing to be a guess it is the point.

**That pack is gone, so the next report of this product is a question and not a lookup** — a new
pack may be a different calibre or a different variant of the brand's family. The registry's
`typical_serving` was rewritten accordingly, and records that one pack is one observation.

**Three hydration corrections did NOT land and the rows are known-wrong as they stand.** The
approval for the note-composing step timed out; it was not retried, and nothing was routed around
it. On file right now: the morning Holy window carries a **modelled 09:00 start** where he has since
answered ~11:00, and sits at `guessed` for exactly that reason; the 13:45 window sits at
`estimated`; the coffee carries 09:00. He also confirmed the two 600 ml were **bottle/shaker fills**,
which is this series' documented criterion for `measured`. Volumes and totals are unaffected — only
the clocks and the confidence column. The amends are composed and need re-issuing.

**A clocked fact arrived late and re-read one of those rows:** the dashboard recorded the training
session at 13:46–14:41, which is almost exactly the second Holy window (13:45 → the report clock).
That row is the training drink, not a second sitting.

## [2027-01-01] training | Workout A: two ranges close, and the calf raise moves without a load step

Seventh full A session, **18 sets, 55 min clocked**, logged entirely on `/train` — the rows were
already on file, so none were written again. Recap produced on his request.

**Chest press closes cleanly**: 8/8/9 against 8/7/5 at an identical 49.5 kg → **52 kg**, settable as
pin 47 plus both add-ons. **Seated row closes too, and the load grid earned its keep**: the rule
computes 47.5 kg, which *cannot be set* because the add-ons are spent at 45, so the next reachable
load is a whole pin at **47 kg** (+2.0, +4.4 %). The machine's raster was reconstructed
independently and compared against what the dashboard publishes — they agree, so there is no
code/spec drift, and the grid prevented sending him to the machine with a number that fails
silently rather than loudly.

**The calf raise is the real result, and it answers the plan's most consequential open question.**
Set 2 fell **19 → 15 reps at an unchanged 90 kg**. Asked at recap time, he confirmed he had
deliberately slowed the eccentric and paused at the bottom — the first of the two options the slot
had been held on since 2026-12-28. Three load steps across a 29 % increase could not move this slot
downward; one tempo change did, which **supports** the local-endurance reading recorded in advance
on 2026-12-19 and -23 rather than refuting it: the slot was never load-limited, it was limited by
how cheap each repetition was.

**Tempo is now load-bearing and the series has no column for it.** `sessions.csv` stores date,
workout, exercise, set, weight_kg, reps, rpe, stop_reason and note — nothing else — so the standing
instruction went into `plan.json` under the slot's hold as `tempo_is_now_load_bearing`, with the
per-session confirmation in the row note. Without it a future 19 reps at 90 kg reads as progress
when it is a return to the cheaper execution. The old-tempo rows are a **closed segment**.

**The hold stays on the load, for a narrower reason**: 15/15 formally closes the range and the rule
wants 95 kg, but that rests on one session under a brand-new execution standard, and stepping now
would confound tempo with load so that neither could be read afterwards. Next session repeats 90 kg
at the same tempo; if it reproduces, the step is **92.5 kg** (pin 90 + one add-on), not the 95 the
rule computes — `increment_kg` is 5.0 while the stack's finest step is 2.5.

**A second hold's stated reason has expired.** The cable pushdown was held because 17.5 kg sat
*above* the 10–15 range, evidenced by set 2 failing at 8. Today both sets reached 10 — the floor.
The hold stands anyway because its `blocked_on` is untouched: the tower's pin steps and add-on
inventory, asked at the machine on 2026-12-28 and still unread. One photo closes it, and on today's
evidence a further step down may no longer be wanted at all.

**Two negative e1RM deltas are artefacts and were reported as such rather than as regressions.** Leg
press −1.2 % is the *old* row flattering itself — 125 kg returned a 10-rep AMRAP, two past the
8-rep top, so the load was too light and 130 kg is the first honest reading. Ab crunch −2.4 % is
worse as a statistic: his best set today was 15 reps, which Epley excludes above 12, so the figure
fell *because* the slot improved enough to push its best set out of the estimator's range. That slot
went 12/12/9 → 15/13/11, the largest rep gain of the session. Tonnage fell 2 % while reps rose, so
it carries no signal here either.

## [2027-01-01] correction | The three hydration amends landed, and the cardio block got the recap it was missing

Two gaps from earlier today, both closed on his instruction (*"Passe die hydration punkte jetzt
an"*). The entry above that reports the amends as NOT landed stays as written — it was true when
written, and this file is the record of what was known when.

**The three amends applied, with no millilitre moving in any of them.** The morning Holy Energy
window went from a **modelled 09:00 to his own ~11:00** and from `guessed` to **`measured`** — two
classes at once, because both reasons for the demotion were removed in the same turn: the assumed
start and the unresolved volume provenance. The 13:45 window went `estimated` → **`measured`** on his
confirmation that the two 600 ml were bottle/shaker fills, which is this series' documented criterion
for the top class. The coffee's clock went 09:00 → 11:00 with volume and class **untouched**, because
he said nothing about the mug — which is still unmeasured and still the highest-leverage open item
here, and is a volume rather than a weight, so the absent kitchen scale is no obstacle. Each note
keeps its original text beneath an amendment block.

**The breakfast protein row's clock could not be corrected and the two rows now disagree on
purpose.** It is stamped at the write instant and `amend --time` is hydration-only, so it still
reads hours after the meal while the coffee row reads 11:00. Both notes say so.

**600 ml of water, as a period from the cardio onwards (14:45–15:56), with the start marked as
mine.** He anchored the window to an activity and `cardio.csv` has **no time column at all**, so
nothing in that series can place the block; what bounds it is the adjacent strength session the
dashboard clocked to 14:41 — a hard floor, plus a short transition that is my figure. Logged
`estimated`: 600 ml is almost certainly the bottle he had just confirmed, but deducing a vessel
capacity is not the same as being told one, and one clause lifts it.

**The sauna stays out of every series, which is the standing decision rather than an omission.**
Five minutes in the Finnish sauna after the cardio. `durations.csv` holds recurring household
activities, not this, and a fluid *loss* cannot go into an intake series — the same call as
2026-12-19, -20 and -21. **Its consequence is a direction, not a figure:** his sweat rate has never
been measured and the literature spans 0.5–2.0 L/h, so no allowance is computed and inventing one
would manufacture a deficit. The day closes at **2,050 ml against a 2,500–3,000 ml band**, at least
450 ml short — and with the sauna on top that shortfall is a **floor rather than a verdict**.

**The cardio block was absent from this morning's recap and has now been read back and annotated.**
25 min, 2.500 km, mean 6.00 km/h, duration-weighted mean HR 118.4 bpm, every segment at or under the
129 bpm easy ceiling, duration inside the 15–30 min window. Prescription met on every term. The
omission is worth recording rather than quietly fixing: he asked for *the training recap*, and a
session has two halves whenever cardio follows the lifting — the strength rows and the cardio rows
are different files and only one of them was read.

**The cumulative-treadmill-clock defect did not recur, which is the finding of that block.**
Durations stored as 5/5/5/5/5 rather than the 5/10/15/20/25 that eight consecutive earlier sessions
needed converting out of; the arithmetic check was run before anything was read off the rows. The
`/train` cardio form's basis select, added 2026-12-29 because the chat path's conversion habit was a
judgement check a second caller does not inherit, is working.

**The LT1 question repeats for a fifth time, and the wrinkle was deliberately not read as a
decline.** Segments 2 and 3 at 6.5 km/h — above his measured 6.3 km/h LT1 pace — came in at 125 and
127 bpm, 3–5 bpm below the lab's 130 bpm LT1 heart rate, where the four earlier observations all sat
at 120–122 bpm at the identical speed. That block followed a complete 18-set lifting session where
several of the earlier ones did not, and 5 bpm is inside the noise; it is recorded so the direction
can be checked if it repeats on a fresh day. **The step test still has not happened** — instructed
on 2026-12-21, and he stopped at 6.5 km/h then and again today. Five observations of "above the
pace, below the heart rate" cannot become a number by repetition, so the retest should be prescribed
outright rather than as a conditional.

## [2027-01-01] correction | "The step test has not happened" was too broad — half of it has, and it confirmed the lab

He challenged the closing line of the recap above (*"Hatten wir den Test nicht schonmal?"*) and was
right on both counts. The claim is corrected in the 2027-01-01 cardio row note and on
[[Training plan]]; the entry above stays as written, because this file records what was known when.

**A full lab test exists, and it is the source of every figure that recap reasoned from.** KIT/IfSS
treadmill test, 2025-09-09, 1.0 % incline, 2-minute steps — [[Leistungsdiagnostik KIT IfSS 2025]]
with the raw PDF in `raw/assets/`: LT1 6.3 km/h at 130 bpm (2.16 mmol/l), LT2/IAS 8.0 km/h at 155 bpm
(3.66 mmol/l), peak HR 190 (not a true max), resting 78, V̇O₂max 41.1. Calling the outstanding item
"the test" rather than "the retest" invited exactly the reply it got.

**The substantive half: the threshold end has already been revalidated post-cessation, and it agrees
with the lab.** 8.0 km/h gave 153 then 158 bpm on 2026-12-20 against a predicted 155; 8.5 km/h held
158 / 161 / 163 on 2026-12-29. LT2 needs nothing. **The vault had already reached this conclusion** —
the 2026-12-21 cardio note says it outright: *"the aerobic end has moved and the threshold has not —
that is one coherent picture, not a broken model, and it is why the easy ceiling and the hard floor
should be retested separately."* So the broad claim did not merely overstate; it ignored a finding
this series had already recorded, which is the worse of the two errors.

**What is actually outstanding is narrow: the aerobic half only** — a clean ascending approach to LT1
inside an easy session, from below, on a day with no prior hard work.

**Why five sessions of data still cannot answer it, which is the useful part.** Every ramp has jumped
straight over the band where LT1 sits: 2026-12-20 went 5.5 → 5.5 → **7.5** km/h, 2026-12-29 went
5.5 → 6.5 → **7.5**. And on easy days he stops at 6.5 km/h, where he reads 120–127 — below the 130 he
is meant to climb to. **The missing observation is one single step: 7.0 km/h on a fresh day with the
heart rate recorded.** That is a sharper instruction than "raise in 0.5 km/h steps until the watch
reads 130", which has now failed to produce the reading twice.

**The near-miss that looks like the answer and is not:** 2026-12-20 segment 7 ran 6.50 km/h at
exactly **130 bpm**, the lab's LT1 heart rate to the digit — but directly after the threshold block
(8.49 km/h / 164 bpm, then 8.0 / 158), so the heart rate was decaying *from above* rather than
settling from below. The 2026-12-21 note makes the same argument about a 6.5 km/h segment at 122 bpm.
A reading taken on the way down from a hard effort cannot establish a threshold approached from
underneath — worth recording explicitly, because it is the data point a future session is most likely
to mistake for the resolution.

**The lesson, and it is the second time today a too-broad sentence of mine needed withdrawing:**
before writing that something has not happened, grep the series for the conclusion it may already
have reached. Both of today's errors were claims about the vault's own contents made without reading
them — the first about the amends, this one about the retest.

## [2027-01-02] data | A second raclette, the entailed cheese asked for again, and Patros Kräuter enters the registry

Keven reported a 83.3 kg weigh-in and, as a `Nachtrag`, the previous evening's dinner: 12 raclette
Pfännchen with ~150 g corn, ~200 g champignons, ~60 g "Patros Feta Kräuter" and ~5 slices of
baguette with herb butter. Three writes: the bodyweight row, the dinner row backfilled to
2027-01-01, and one new `foods.json` entry. Day files for both dates updated.

**The melting cheese was absent from his report for the second raclette running, and asking for it
was effectively the whole row.** He named the fillings and the 60 g of Patros — which at ~5 g a pan
is a topping amount, not the cheese of the dish — exactly as on 2026-12-31. Logged as reported, the
row would have read **814 kcal / 25.7 g protein**; with one slice per pan it reads **1,852 kcal /
100.7 g protein**. A factor of 2.3 on energy and 3.9 on protein is the standing argument for
treating a component the dish's own NAME entails as a question rather than an omission.

**His answer matched the New Year's Eve answer in shape, and that is explicitly not corroboration.**
He was not shown the earlier figure and no option was labelled with it — but both option lists were
built to the same shape and priced off the same ~25 g class median, so what the two rows share is my
arithmetic, not two independent observations. **One unconfirmed slice weight now stands under both
rows**, which is a materially different thing from a figure confirmed twice, and both row notes say
so. This is the anchoring trap the series rules warn about arriving in its subtler form: the options
were clean, and the convergence is still not evidence.

**`patros kraeuter` registered** — 278 kcal, 15.0 g protein, 24 g fat (16 g saturated), 2.7 g salt
per 100 g, label-class, from Hochland's own page plus four retail listings in exact agreement on
every cell but energy. The energy cell was settled by two independent checks converging: Atwater
gives 15×4 + 0.6×4 + 24×9 = 278.4 kcal and 1165 kJ ÷ 4.184 = 278.4, so 1165 kJ / 278 kcal is the
coherent pair; the sources split the halves between them (patros.de prints the right kcal with a low
kJ, the retailers the right kJ with a high kcal). The spread across all five is ±1 %, immaterial to
any row — recorded because the *method* is what a later entry reuses, not the number.

**The variant was resolved rather than asked, and the resolution is load-bearing.** "Patros Feta
Kräuter" is the dairy Hirtenkäse, not the vegan block already in the registry: Hochland's
plant-based line exists only as "Pflanzlich Natur" and has no herb variant, so the word *Kräuter*
discriminates on its own. The fork was worth 5.8 g of protein on this row — small enough that it
would not have justified a question even had it stayed open. **A bare "Patros" still resolves to
neither entry and raises by design**, as do bare "feta" and bare "kräuter"; all three were driven
through `canon_food` to prove it rather than inferred from the collision checker's "no collisions",
which reports shared words without saying which entry a lookup would hit. Reciprocal warnings sit on
both entries.

**Vegetarian on a declared `mikrobielles Lab`, and the mechanism is recorded beside the clearance** —
Hirtenkäse and feta-style cheeses are precisely the class where a bare `Lab` appears, so the
clearance covers the Patros line as labelled and never the category.

**The onions are reported and deliberately absent from the row.** Asked what else was in the pans he
answered "Zwiebeln" as free text, with no amount, so the row is a floor by ~20–40 kcal, 0.6–1.1 g
protein and 0.8–1.7 g fibre — under 2 % of its energy, which is why it did not earn a second
question.

**Two figures worth carrying off this pair of days.** Salt and saturated fat, not protein, are the
columns these rows are about: 9.64 g and 82.5 g here, 12.08 g and 96.3 g on 12-31, i.e. roughly
1.9× and 4.1× the WHO and EU daily references in a single meal, twice in three days. And the
**pack audit is now the highest-leverage measurement on the series** — he says cheese is left over
and will count the slices, which fixes the slice weight by arithmetic and retro-lifts both rows at
once, covering ~650 g of cheese where no other refinement moves either by more than a few percent.

**A correction of my own, caught before it settled.** The weight row's first note quoted the
four-week trend as "+0.13 kg/week"; it is **+0.147**, and it was amended the same morning with no
stored figure moved. The related trap is worth writing down because the tool itself invites it:
`training.py weight` printed "~+0.43 kg/week over 4 week(s) of averages", which is an **endpoint
slope over a 28-day window** that from today reaches back to 2026-W49 — a week holding only the
first two readings ever taken — and anchors the whole slope on them. Over the four full weeks
W50–W53 both endpoint arithmetic and a least-squares fit give +0.147. The printed figure is not
wrong, it answers a different question, and a note that quotes it without saying which window it
spans will be read as the trend.

## [2027-01-02] ingest | Recipe page: Schnelle Cashew-Gemüse-Pfanne mit Reis

Keven sent the URL and asked for it to be added to the recipes:
<https://www.zuckerjagdwurst.com/de/rezepte/schnelle-cashew-gemuese-pfanne-mit-reis> (Isa Zucker,
Zucker&Jagdwurst, 4 Portionen, 30 Minuten). New page
`wiki/recipes/Schnelle Cashew-Gemüse-Pfanne mit Reis.md`, catalogued in `index.md` under Recipes.
**He has not cooked it** — nothing on the page is a record of how he makes it, and there is no meal
row.

**`web_extract` is still dead for recipe URLs on this backend** (`ddgs` is search-only), so the card
came out of the browser, and zuckerjagdwurst still serves no `.wprm-recipe-container` — the
`document.body.innerText` fallback carried the whole card contiguously, exactly as the recipe-sources
reference predicts. Second confirmation of that path on this site after 2026-12-29.

**No registry entry, so the dish is not loggable with `--from` — five components are missing from
`data/nutrition/foods.json`:** Brokkoli, Pak Choi, Cashewkerne, Sesam, Reisessig. The remaining
twelve resolve: Paprika, rote Zwiebel, Ingwer, Knoblauch, Sojasoße, Agavendicksaft, Apfelessig (the
published alternative to the rice vinegar), Speisestärke, Basmatireis, Frühlingszwiebel, plus the
frying oil and the water. **The gap is not cosmetic**: 200 g of cashews is the dominant energy and
protein term of the whole pan, so a row computed without it would be a floor, not an estimate. Also
worth noting as alias gaps rather than missing foods — `pflanzenoel`, `basmatireis` (one word) and
`chilischote` do not resolve, although `rapeseed oil`, `basmati rice raw` and `jalapeno raw` are the
entries they belong to.

Registration was offered, not performed: it needs five new reference-class entries sourced properly,
and he asked for the recipe, not for the arithmetic. Hummus is now not the only unloggable page.

## [2027-01-02] ingest | Recipe page: Couscous-Gemüse-Pfanne mit Kichererbsen

Second recipe URL of the day, same request shape as the cashew pan an hour earlier:
<https://biancazapatka.com/de/couscous-gemuese-pfanne/> (Bianca Zapatka, 4 Portionen, 20 Minuten).
New page `wiki/recipes/Couscous-Gemüse-Pfanne mit Kichererbsen.md`, catalogued in `index.md`.
**He has not cooked it** — the quantities are the published ones and there is no meal row.

**This site DOES run WP Recipe Maker**, unlike zuckerjagdwurst: `.wprm-recipe-container` returned the
whole card — times, serving count, the ingredient list with its optional-toppings group, the method
and the notes — in one element, which is the documented fast path. The `#recipe` fragment was
stripped from the URL first; it only scrolls.

**No registry entry, so not loggable with `--from`. Four material components are missing from
`data/nutrition/foods.json`:** Couscous, Kichererbsen, Zucchini, Kirschtomaten — 200 g of couscous
and a 240 g tin of chickpeas are the energy and the protein of the dish, so the row has no spine
without them. Four further misses are immaterial or optional and would not hold a row back:
Pfeffer, Petersilie, Hanfsamen, Minze. Nine components already resolve: Olivenöl, Knoblauch,
Zwiebel, Karotte, Paprika, Gemüsebrühe, Currypulver, Salz, Frühlingszwiebeln — `vegetable broth
instant prepared` and `curry powder` both came in with the Butter Chicken registration and pay off
here. Two alias gaps rather than missing foods: `rote paprika` and `kirschtomaten` do not resolve
although `bell pepper red raw` and `tomato raw` are the entries they point at — and cherry tomatoes
are a variety rather than a different food, so that one is an alias decision, not research.

**Her per-portion nutrition block was deliberately left off the page.** A blog's own calculation has
no basis statement and no audit trail, so it ranks below `reference` class and may not stand in for
the dense components of a main dish — and a figure on a recipe page would be a second, drifting
answer to a question `foods.json` already owns. Noted as existing, figures not transcribed.

**Two unloggable recipe pages were added today, so the registry gap is now the standing theme of
this directory**: Hummus, the cashew pan and this one. Registration was offered both times and not
performed — he asked for the recipes, not the arithmetic.

## [2027-01-02] ingest | Recipe page: Vegane Raita, and the couscous pan's dip link confirmed

Third recipe URL of the day: <https://biancazapatka.com/de/raita-rezept/> (Bianca Zapatka, 4
Portionen, 5 Minuten, no cooking). New page `wiki/recipes/Vegane Raita.md`, catalogued in
`index.md`. Not cooked; the quantities are the published ones.

**He called it "the referenced recipe", and that premise was CHECKED rather than accepted.** The
couscous pan's card lists its accompaniment as `Minz-Joghurt-Dip`, which is not the title of this
page, so the identity rested on a name rather than on a link. Reading the anchors out of that card
(`[...r.querySelectorAll('a')].map(a => a.innerText + ' -> ' + a.href)`) shows
`Minz-Joghurt-Dip -> https://biancazapatka.com/de/raita-rezept/`, twice — in the ingredient list and
again in the method. So the cross-reference on both pages is the site's own, not an inference from
two recipes happening to contain mint. The same read turned up `Ajvar -> /de/ajvar-paprika-dip/` and
`Salat -> /de/couscous-salat/` as further internal links of that recipe, neither requested.

**`wiki/recipes/Couscous-Gemüse-Pfanne mit Kichererbsen.md` now links here**, replacing the line
that described the dip as "a separate recipe" without naming it — the propagation half of this
ingest, and the only reason the pair is navigable.

**No registry entry, and the blocking component is a product rather than a food.** Missing from
`data/nutrition/foods.json`: the 350 g of dairy-free yoghurt and the half cucumber, plus Minze,
Kreuzkümmel, Petersilie and Pfeffer, which are immaterial at these amounts. **The yoghurt cannot be
resolved by a class median at all** — soy and coconut yoghurt differ by a factor on protein and on
saturated fat, and the author's own thickener suggestions (Sojaquark, Seidentofu, veganer Schmand,
Kokos-Creme, Cashewmus, Tahini) each move the row again. That is a pack photo when he buys one, not
research. Resolving already: Knoblauch, Ingwer, Koriander, Salz, Limetten- and Zitronensaft — and
`coriander leaves fresh`, `lime juice raw` and `lemon juice raw` all arrived with earlier
registrations.

**A patch seam was broken and repaired inside this pass, worth recording because it reported
success.** Anchoring an `index.md` insert on the Fajitas bullet plus the opening of the next one,
with the Pasta link left out of `new_string`, had `patch` fuzzy-match and splice the two bullets into
one — `[[Vegane Pasta mit Zitronensoße]]` vanished and its description grafted onto the Fajitas line.
The tool returned success and the diff read as an ordinary edit. Repaired in two further patches and
confirmed by the linter (115 -> 116 pages, no new findings); exactly the anchor-re-emission failure
the careful-file-edits skill names, hit with the rule already loaded.

## [2027-01-02] data | Fifteen registry entries for the three new recipes: 125 -> 140 foods

He asked for the nutrients of the unknown ingredients across the cashew pan, the couscous pan and
the raita. **`foods.json` 125 -> 140 foods, 11 recipes unchanged; four existing entries gained
aliases and nothing else.** Verified entry-by-entry against `HEAD` (`LOST: none`, `CHANGED` exactly
the four alias sets and nothing beyond their `aliases` arrays, `duplicate keys: none`,
`RESULT: clean`), and every new key's indentation asserted against a sibling before the write.

### Two sources, split by what each is good for

**USDA FoodData Central SR Legacy, 8 entries** (raw produce and spices): broccoli, pak choi,
zucchini, cucumber-with-peel, parsley, mint, black pepper, cumin. **The api.nal.usda.gov DEMO_KEY
rate-limits after nine queries**, which killed the first pass mid-run; `fdc.nal.usda.gov/portal-data/
external/<id>` serves the same full records with no key and no cap, and is the endpoint to use. Its
value field is `value`, NOT `amount` — reading the api.nal.usda.gov key returns a complete set of
`None`s that looks exactly like an empty record rather than a wrong path, which cost one run.

**Open Food Facts German retail class medians, 7 entries**: cashews raw (n=132), cashews roasted and
salted (n=28), hulled sesame (n=10), hulled hemp (n=18 German / 112 worldwide), couscous dry (n=91),
canned chickpeas drained (n=79), rice vinegar (n=37). Delegated as three parallel research passes;
each reported per-stage counts, what its filters excluded, and an energy reconstruction.

**Every USDA carbohydrate was restated to the EU basis** (by-difference minus fibre) because USDA
includes fibre and a German label does not; salt derived from sodium x 2.5 / 1000. The OFF figures
needed no restatement and **that was checked rather than assumed** — on the chickpea class the two
readings differ by 10 percentage points in the energy reconstruction and the fibre-exclusive one
wins decisively, which settles it for every class drawn from the same `carbohydrates_100g` field.

### What the research actually found, beyond the numbers

- **`world.openfoodfacts.net` is a DIFFERENT DATABASE, not a mirror** — count 77 against .org's 107
  for the same chickpea query, 36 against 72 for rice vinegar, 52 against 106 for hemp. One child
  caught itself having spliced page 1 from .net with page 2 from .org and re-pulled the whole class.
  Treat .net as a separate source, never as a retry target; the skill's host-fallback advice needs
  that qualification.
- **The German hemp class is not mis-tagged, the products are UNCATEGORISED.** `en:hemp-seeds` +
  Germany returns 7 and `de:hanfsamen` returns 1, while 18 German hulled-hemp packs demonstrably
  exist — KoRo, Rapunzel, dmBio, Clasen Bio, Alnatura and the rest all carry an empty
  `categories_tags`. No tag string recovers them; only brand pulls and free-text search do.
- **Two class medians had to be CORRECTED rather than quoted.** The cashew saturated-fat median
  carried a record declaring 46.7 g saturated against 47.1 g total fat (total typed into the
  saturated field); with it and four sugar typos removed the figure is 8.5 g, and that is what is
  stored. Rice vinegar's fibre median of 0.5 g rests on 11 of 37 members and is not credible for a
  clear liquid, so it is stored as NOT DECLARED.
- **Rice vinegar's energy cannot be reconstructed from its macros and that is correct** — the
  -85 % Atwater gap is acetic acid, which is not a counted macro. Written into the entry's note so
  no later session "fixes" a sound row.
- **Hulled sesame's fibre declarations do not show the hulling difference they should** (11.0 g
  hulled against 11.2 g unhulled, while USDA's decorticated row gives 16.9 g). They look like
  generic sesame tables copied onto hulled packs; stored as indicative, flagged as not evidence
  about hulling. Calcium — the nutrient hulling actually strips — is declared by 3 of 80 members
  and therefore cannot be carried at all.
- **Zucchini's sugar exceeds its available carbohydrate after the EU restatement** (2.5 g against
  2.11 g), which is impossible on a real label. Stored UNALTERED with the contradiction named: it is
  USDA's, arising because its sugar and fibre figures come from different sample sets, and at
  0.4 g/100 g it cannot move a row.

### Where the German retail class disagrees with USDA, the German pack wins

Three entries carry both figures deliberately, following the cornstarch precedent: cashews 599.5 vs
553 kcal, hemp 610 vs 553, sesame 635.5 vs 567 — USDA running 8-12 % low each time. The German class
is stored because the pack he cooks from is a German pack, and the USDA row sits in `source` so the
gap is visible rather than discovered later.

### The three dishes now compute, and the arithmetic said things the pages did not

All three were driven through `nutrition.py foods --compute` as a read-only check.

- **Cashew pan, ~2816 kcal / 89.3 g protein for 4** (pak choi and frying oil aside): the cashews and
  the rice are three quarters of it, and **75 ml of soy sauce makes it a salt-heavy dish** at roughly
  2.7 g a portion before the rice water.
- **Couscous pan, ~1487 kcal / 51.4 g protein for 4 = ~372 kcal / 12.9 g a portion.** Zapatka's own
  block says 340 kcal / 11.7 g, so an independent derivation lands **9 % apart** — recorded on the
  page as a mutual check, without transcribing her figures, since the rule against using a blog's
  arithmetic stands.
- **Raita minus the yoghurt is 55 kcal / 2.4 g protein for the whole bowl**, which is the argument
  the page now makes: the 350 g of yoghurt is ~3/4 of the energy and nearly all the protein, so a
  row without it would not describe the dish at all. **Soy against coconut differs by a factor on
  protein and saturated fat, so no class median is honest here** — it needs the carton.

### Propagation

All three recipe pages rewritten: components resolve, **but none has a `recipes` key yet and the
blocker is QUANTITIES, not figures** — pieces rather than grams, the pak choi head (USDA's 840 g is a
US head; German retail is 200-400 g), and the unsized frying oil. Said plainly on each page so
`--from` is not assumed to work. `index.md` lines corrected on all three.

**[[Hummus]] dropped from two blockers to one as a by-product**: Kreuzkümmel came in with the raita's
components, leaving only Tahin. Its page and index line now say so, and its 265 g of Kichererbsen is
recorded as resolving to the canned-drained entry — exactly the drained weight of a 425 g tin, and
a line that would nearly triple the dish if read as dry chickpeas.

**Kirschtomaten deliberately got NO entry**: USDA has no cherry row and the nearest (grape, Foundation
321360) declares neither energy nor sugar, so it is an alias on `tomato raw` at ~50 g a portion.
`pflanzenoel`, `basmatireis` and `chilischote` likewise became aliases. **`chilischote` resolves to
the jalapeño row, which is a green chile where the recipe says a red one** — immaterial at one pod,
named here because the entry's own name does not warn about it.

Alias collisions checked (`no collisions`) and the resolver driven over all 27 new words plus the
class words they could shadow: `cashewkerne` correctly reaches the RAW class and not the salted one,
`sesam` the hulled entry, `tahin` and `sesammus` still RAISE rather than resolving to sesame seeds.
