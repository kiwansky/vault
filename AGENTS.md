# Second Brain — Schema

This vault is a personal knowledge base maintained by an LLM agent, following the
LLM Wiki pattern (Karpathy, Apr 2026) with an added personal-assistant layer.

**You (the agent) write this vault. The human curates sources, asks questions, and decides.**
The human should rarely need to edit `wiki/` by hand.

## Layers

| Layer | Path | Who owns it | Mutability |
|---|---|---|---|
| Raw sources | `raw/` | human (and agent when saving fetched sources) | **immutable** — never edit or delete a source once filed |
| The wiki | `wiki/` | agent, entirely | rewritten freely as understanding improves |
| Assistant layer | `inbox.md`, `journal/`, `areas/`, `queries/` | agent | append/update |
| Navigation | `index.md`, `log.md` | agent | `index.md` rewritten; `log.md` append-only |
| Schema | `AGENTS.md` (this file) | human + agent, together | evolves deliberately |

## Directory map

```
raw/          immutable sources. clippings/ = web/article markdown, assets/ = images & PDFs
wiki/         LLM-owned pages
  people/     one page per person (incl. the human's contacts)
  orgs/       companies, teams, institutions
  concepts/   ideas, techniques, topics, how-things-work
  projects/   active and past projects, with state and open questions
  sources/    one summary page per ingested source, linking to the raw file
  games/      one page per video game he plays: facts block + play journal (see below)
journal/      daily notes, YYYY-MM-DD.md — what happened, decisions, feelings, raw capture
areas/        ongoing life/work areas (health, finances, career, home…) — slow-changing
queries/      filed answers to questions worth keeping (see Query below)
data/         structured machine-readable data (CSV) — NOT prose, see below
inbox.md      quick unprocessed capture; triaged into the vault, then the line is removed
index.md      catalog of every page: link + one-line summary, by category
log.md        append-only chronological record of ingests, queries, lints
```

### `data/` — structured data, deliberately not prose

Markdown is the wrong container for numeric time series; the LLM Wiki pattern says as much
(tabular data belongs in a database, not wiki pages). So measurements live in CSV under `data/`,
while the wiki holds the narrative, the reasoning and the decisions that the data informs.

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
data/training/cardio.csv       one row per SEGMENT of a cardio session:
                               date,modality,segment,duration_min,distance_km,
                               avg_hr,note
                               Per segment, never per session: a mean heart rate over
                               30 minutes cannot tell an easy run from 20 minutes near
                               max with a walk either side, and the week's owed-session
                               count is evaluated per segment against the plan's
                               `hr_floor_bpm` + `qualifies_min` for exactly that reason.
                               `distance_km` is DERIVED from duration and pace (stored
                               to 4 dp so the pace round-trips back out of it), never
                               typed in. Empty `avg_hr` means not reported, not zero.
                               Lived in Yuvomi `/health/activities` from 2026-12-09 and
                               came back here 2026-12-29, when Keven decided to retire
                               Yuvomi; all 60 rows were verified field-by-field against
                               it before the switch (log.md entry of that day).
data/training/bodyweight.csv   date,weight_kg,note — one weigh-in per row. A single
                               reading swings 1-2 kg, so every target derived from this
                               uses WEEKLY AVERAGES, never one reading. A day may hold
                               two readings (`weight --force`), which is why `amend`
                               needs `--index` there.
data/training/waist.csv        date,waist_cm,site,note — `site` is navel|narrowest.
data/training/rhr.csv          date,resting_hr_bpm,source,note — `source` is
                               watch|manual. Both files may be header-only: that means
                               nothing is logged yet, not that the series is unknown.
data/training/plan.json        the machine-readable plan, mirrored from the prose on
                               [[Training plan]]: schedule, progression rule, both
                               workouts' slots with rep ranges and per-machine
                               increment_kg, cardio zones, the equipment registry, and
                               `rep_units` — what the `reps` column MEANS per exercise.
                               Absent from rep_units = repetitions; the suitcase carry
                               is `metres`. e1RM and rep progression are suppressed for
                               any non-reps unit, on EVERY surface, because Epley
                               applied to metres yields a confident wrong number (added
                               2026-12-15, replacing a hardcoded set in dashboard.py
                               that guarded only the chart while three other read paths
                               published a "40.0 kg e1RM" for a 20 kg x 30 m carry).
                               Keyed by exercise, not by slot: the lifts carrying an odd
                               unit are typically substitutes that occupy no slot.
data/nutrition/protein.csv     one row per MEAL, never per day: date,meal,slot,time,
                               time_kind,grams,confidence,items, the seven other
                               nutrients (energy_kcal,fat_g,saturated_fat_g,carbs_g,
                               sugar_g,fiber_g,salt_g), note.
                               `time_kind` is reported|logged|nominal and says whether
                               the clock time was observed, taken from the wall clock at
                               logging, or a stand-in for a backfilled meal — never pass
                               a nominal time off as an observed one.
                               An EMPTY nutrient cell means NOT DECLARED, never 0: 23
                               early rows (2026-12-05..11) carry protein alone, and a
                               part-summed column presented as a total is the error that
                               distinction exists to prevent.
                               The day total is summed on READ. Lived in Yuvomi
                               `/health/nutrition/entries` from 2026-12-09 and came back
                               2026-12-29 with nine columns MORE than it left with: the
                               time, its provenance, and the seven nutrients, all grown
                               while Yuvomi held it.
data/nutrition/hydration.csv   one row per DRINK:
                               date,time,time_end,drink,slot,volume_ml,
                               factor_override,confidence,items,note
                               time_end empty = a moment; set = the period it was drunk
                               over, spread evenly at read time (never stored)
data/nutrition/hydration_plan.json
                               the beverage-hydration-index registry, the target band,
                               and the source of every factor
data/nutrition/foods.json      per-100-g/ml nutrients for recurring products and foods,
                               each with `source_class` (label|reference), its source and
                               the date checked; plus component lists for repeated meals.
                               Read by nutrition.py `foods`, `meal --from`, `amend --from`
                               to fill all eight nutrient columns. A row inherits its
                               weakest component's class. A recipe is stored as its
                               COMPONENTS and computed at read time, never as a frozen
                               total. Pairs with `wiki/recipes/<Title>.md`, which holds
                               the cooking view (quantities as cooked, servings, source);
                               neither file restates the other's figures.
data/chores/durations.csv      one row per PERFORMANCE of a recurring activity:
                               date,activity,start,end,minutes,confidence,scope,note
                               start/end empty = a duration he recalled rather than a
                               clocked one; `minutes` is then his figure, not arithmetic.
                               confidence is guessed|reported|clocked (weakest first).
                               `scope` records what the job actually covered that time,
                               so a wide spread reads as information rather than noise.
data/chores/activities.json    canonical activity names, their aliases and a scope note.
                               Originally needed because Yuvomi task titles were NOT stable
                               keys: the board held one job under two titles and two
                               different jobs under near-identical ones (`Küche aufräumen`
                               vs `Küche putzen`), so keying on the title both split and
                               merged series. That store is gone (2026-12-29) but the
                               registry is not redundant — the same two failure modes apply
                               to how HE names a job in chat, which is now the only input.
                               Aliases match umlaut-folded.
```

**EVERY SERIES ABOVE IS A VAULT CSV, AS OF 2026-12-29.** Yuvomi is retired — Keven's decision,
because the household modules went unused. Cardio, bodyweight, protein, waist and resting HR came
home that day; strength sets, hydration and activity durations never left. **No tool imports
`yuvomi_health.py` any more, and there is no API in any read or write path.** The adapter file is
kept only because it is the one thing that can still read the records while the instance exists.

Each move was verified field-by-field against Yuvomi **before** anything was switched off, and
those audits live in `log.md` because they can never be re-run: unlike the 2026-12-09 move, this
one makes the SOURCE disappear, so "is it all really there?" has no live answer afterwards. The
audits covered the CONSUMERS as well as the rows — every derived read-out was computed from both
stores and diffed.

**There is therefore no "unknown" state for these series, and inventing one would be a bug.**
While the store was a remote API an outage meant a series could not be read at all, and the tools
said so rather than printing a confident zero. A local file has two states, not three: it holds
rows or it does not. Reporting a series as unreadable while the file on disk answers the question
is the mirror image of the fabricated-zero bug those branches existed to prevent. An empty series
renders as empty and never as a zero carrying a verdict — and a header-only CSV is an empty
series, not a broken one.

Fields that rode as `[key: value]` note tags because Yuvomi had no column for them are real
columns now: protein's `time_kind`, waist's `site`, rhr's `source`. Every rule below (confidence,
derived targets, amend-not-edit, segmentation) applies unchanged — the store moved and nothing
else did.

**Waist circumference and resting heart rate were added 2026-12-17** and came back to
`waist.csv` / `rhr.csv` on 2026-12-29. Written by `training.py waist` and `training.py rhr`,
amended through `training.py amend --series waist|rhr`. **Neither carries a `confidence`
column**, deliberately and unlike protein: each is one instrument reading, which is the same
choice bodyweight already makes. What does vary is *how* the reading was taken, and that is a
real column now rather than a note tag — `site` for the waist (navel vs. narrowest differ by
centimetres) and `source` for resting HR (a watch's overnight minimum is not a hand-counted
pulse). **A series holding more than one value for that column gets no trend printed at all**,
on every surface, because readings taken differently are separate segments. A direction also
needs **4 readings** (these are weekly measurements, so
`charts.py`'s 5-observations-over-6-days gate does not transfer). Why they exist: bodyweight alone
cannot separate muscle from fat, and the two together can.

Rules for `data/`:

- **Only this agent writes these files**, always through
  `python3 -I /workspace/tools/training.py` (sets, cardio, bodyweight, waist, rhr),
  `python3 -I /workspace/tools/nutrition.py` (protein, hydration) or
  `python3 -I /workspace/tools/chores.py` (activity durations) — never by hand-editing CSV,
  and never from a phone-side clone. That is what keeps the files conflict-free (Keven's design,
  2026-12-04: he messages his sets from the gym and the server appends them).
- **Record how a number was obtained when self-report is the source.** The protein series has a
  mandatory `confidence` field (guessed / estimated / tracked / weighed) because a guessed
  150 g and a weighed 150 g are not the same measurement, and without the field nothing
  downstream can tell which rows carry weight. A series of soft numbers that looks precise is
  worse than one that admits its error.
- **Derive a target, never store it.** Protein targets are computed per week from g/kg against
  that week's bodyweight average, so a moving bodyweight cannot leave a stale goal behind. No
  bodyweight for a week means no target shown — not a guessed one.
- **Corrections go through `training.py amend`**, not through an editor. Numbers arrive late — a
  stop reason or an RPE recalled after the fact, a heart rate read off the watch — and amend
  re-applies the same validation, prints a before/after diff, and rewrites the file atomically.
  Hand-editing a row to "just add the RPE" bypasses every check the writer exists to enforce.
  `amend --stop` additionally refuses to run without `--index` on a day with several sets, because
  a stop reason written across a whole session would claim every working set was taken to a limit.
- **Segment the series when a single average would hide the answer.** Cardio is one row per
  segment, not per session, because a mean heart rate over 30 minutes cannot distinguish an easy
  run from 20 minutes near max with a walk either side. Derived values (distance from duration
  and pace) are computed, never typed in.
- **Capture at the grain the user reports at, and derive the rest.** Protein is one row per meal,
  not per day, because he reports meals as he eats them: a day total can only be written once the
  day is over, which forces either waiting until bedtime or writing a figure a later meal makes
  wrong. The day total is summed on read. Same principle as sets rather than session totals.
  When a derived figure needs a confidence, take the **weakest** component, never the best — a
  day containing one guessed meal is a guessed day.
- **Never invent a row.** If a number is unknown, it stays unrecorded. Fabricating a weigh-in or
  a set would poison every trend computed from it.
- The tool refuses duplicates by default, validates ranges, and reports e1RM, adherence and
  stalls — see `training.py --help`.
- `vault_lint.py` ignores `data/` (it only inspects `*.md`), so CSVs need no frontmatter.

### `wiki/recipes/` — one page per dish he cooks

**Added 2026-12-29**, when Yuvomi was retired. Its recipe module owned the *household-facing*
record — ingredient quantities as cooked, serving count, meal types, source URL — while
`data/nutrition/foods.json` held only the nutrient arithmetic (per-component grams, computed at
read time, never a stored total). Switching Yuvomi off removed the owner of the first half, so
it lives here. `vault_lint.py` accepts `type: recipe` as of the same day.

- **This is not a duplicate of `foods.json`, and neither file may restate the other.** The page
  carries `3 Zehen Knoblauch`; the registry carries `garlic raw: 12`. A page that repeats the
  registry's grams would fork the figure the moment one changed, and the registry is the one a
  logged meal is computed from. The page cross-references its registry key instead.
- **A dish with no registry entry says so on its page.** It can still be cooked from the page;
  it just cannot be logged with `--from '@key'`, and registering it needs per-100 g figures for
  its components first. Hummus is the current example (Tahin and Kreuzkümmel are unregistered).
- **No nutrient figure is ever written onto a recipe page.** Totals are computed from the
  registry, so a number here would be a second, drifting answer to a question that already has
  an owner.

### `wiki/games/` — one page per game he plays

**Added 2026-12-22 at Keven's request**: gaming is a full hobby of his, not a line on
[[About Keven]], so it gets its own page class rather than being filed under `concepts/` — a
specific game is an entity, not an idea. [[Gaming]] is the hub (platforms, Retro Games e.V., the
rules below); `vault_lint.py` accepts `type: game` as of the same day.

- **A game earns a page when he plays it, not when he owns it.** He owns many games and several
  consoles; the collection is **deliberately not catalogued** (his decision). An absent game page is
  therefore never a vault gap, and no lint pass or brief may report one.
- **A games collection was never a household record either.** Yuvomi's inventory module was built
  for durable goods with service logs, odometers and purchase prices, with no field for publisher,
  release date, genre or a rating (checked against the live API, 2026-12-22) — so these pages were
  outside the single-source rule even then, and that store is gone as of 2026-12-29. The
  *Records versus reasoning* rule below does not reach these pages.
- **Every page carries a facts table**: developer, publisher, release date, genre, mode, the
  platforms the game exists on, the platform **he** played it on, and his rating. Externally
  sourced rows cite where they were read and when, like any other claim.
- **The rating is an optional 1–10 integer** (his chosen scale). A game with no rating is a game he
  has not rated — never estimate one from a verdict he gave in words, and never raise its absence
  as an open question, or lint and the briefs will ask for one forever.
- **`## Play journal` holds his experiences, dated, newest at the bottom**, in his voice and in
  English, as bullets under a `### YYYY-MM-DD` sub-heading — the same voice and shape rule as a
  journal entry. The **day file stays the primary record of the day**: a play-journal entry cites
  the day file it came from rather than replacing it. The game page is the per-game thread, the
  journal the chronological one.
- **A play report is journalled in both places**, which is the one deliberate duplication in this
  vault: the bullet in `journal/YYYY-MM-DD.md` because it is part of his day, and the entry on the
  game page because the per-game thread is the whole point of the section. Keep the game-page entry
  to what he actually said about the game.

### Flat by default; nesting is available

The directories above are **single-layer on purpose**, per the LLM Wiki pattern: structure comes
from wikilinks and hub pages, not from the file tree. A page can then belong to several parents at
once — `[[Hermes VM]]` is part of the home lab *and* of this assistant's own story; `[[decman]]`
is a concept *and* inseparable from `[[Dotfiles]]`. Folders would force an arbitrary single home
on each of those.

Subdirectories per project are nevertheless **safe and reversible**, and were tested
2026-12-04 on a throwaway copy: nesting the six home-lab pages under
`wiki/projects/Home lab/` left links and `vault_lint.py` entirely unaffected, because both
Obsidian and the linter resolve `[[Page Title]]` by **title, not path**. Moving a page never
breaks a link.

Keven's decision (2026-12-04): **stay flat for now, revisit later.** Nest when either trigger
fires:

- `wiki/projects/` passes ~20 pages, or one cluster alone passes ~10–12 — then nest *that*
  cluster only and leave the rest flat.
- He starts navigating the vault through a file tree rather than the graph and search.

When nesting: move the files, update this directory map, and change no links. Keep one page per
cluster as the hub (`[[Home lab]]`-style) regardless of layout.

## Records versus reasoning — and the household records that now have NO owner

**Yuvomi was retired on 2026-12-29** (Keven's decision: the household modules went unused). From
2026-12-07 it had been the system of record for the household's structured, editable records —
tasks, appointments, birthdays and other contact fields, meals, shopping, pantry — and the vault
was forbidden to hold a second copy of any of them. **That store is going away, and the health
series were the only part brought home.** He chose to discard the household records rather than
migrate them: 50 task completions, 22 pantry items, 18 calendar entries, 4 contacts, 2 birthdays,
the shopping list. Only the 4 genuinely open tasks were kept, as prose in `inbox.md`.

**So those record classes currently have no store at all.** The prohibition below existed *because*
an authoritative copy was readable; remove the copy and the prohibition has nothing left to protect.

**Contact fields were settled the same day: they go on the person's own page** (Keven, 2026-12-29,
answering exactly this question). A `## Contact` section near the top, as a small table — birthday,
phone, address, practice, whatever the person actually warrants. Three pages were written that way
first and set the shape: [[Christoph Ziegler]], [[Bob Bopp]], [[Fabiola Papke]]. Rules that came
out of writing them:

- **Say where a field came from and when it was verified.** A phone number read out of a dying
  store is worth less than one confirmed against the practice's own site; both are better than a
  number with no provenance at all.
- **A field whose source no longer exists says so, in those words.** Keven's and Fabiola's phone,
  e-mail and address came out of the Yuvomi contact records on the day the instance went off, so
  they can never be re-read or re-checked against anything. That is not the same confidence as a
  figure with a live source behind it: mark it **last-known-good** and say to confirm before
  relying on it. The alternative — a bare number that looks as settled as a verified one — is the
  quiet version of a fabricated fact.
- **Never claim a value is recorded somewhere without checking.** An earlier version of
  [[Fabiola Papke]] said her number and e-mail "are in `log.md`"; they were not — they had only
  ever been reported in chat, and by the time that was noticed the source was gone. Grep for a
  value before citing its location.
- **An absent field is stated, not left blank.** Bob's page says outright that no phone number or
  e-mail exists anywhere — which is the useful fact, because an overdue task depends on reaching
  him. A silent gap reads as "not looked up yet".
- **Contact data on a page is in the git repo, which clones onto phones.** That was one of the
  arguments for keeping household records out of the vault, and it still applies — it is simply
  outweighed now, because the alternative is that the information exists nowhere. Worth knowing
  before adding a field nobody asked for; the repo is private, but it is not a vault in the
  password-manager sense. Credentials still never go here.
- **Appointments and tasks are still NOT person-page material.** They are live state (below), not
  facts about a person. The event, once lived, belongs in the journal.

**Appointments and the task board remain unowned** — see the calendar note in
[[Email, calendar and tasks]]. Do not treat that absence as a gap to fill on your own initiative,
but equally do not refuse to record or to ask, because that combination means the information
exists nowhere. Raise it when it next bites.

**Proton remains out of scope as a data source.** Not deprecated, not contested — simply
irrelevant to how data reaches the vault. Do not reason about Proton Contacts and do not record
fields "from Proton". If Keven keeps using Proton Calendar as his own front end, that is his
business.

### Why the rule flipped twice, so nobody flips it back by accident

The vault originally duplicated contact fields **on purpose**, because the authoritative copy was
Proton Contacts, which uses zero-access encryption and has no API — "an authoritative copy the
agent cannot read is useless at the moment a question is asked" (2026-12-06). Duplication was the
lesser evil and drift the accepted cost.

**2026-12-07 removed that premise**: Yuvomi was readable through its API, so single-sourcing
actually delivered what it promises. **2026-12-29 removed the single source itself.** Neither
flip was a change of taste; each applied the same principle — *put the record where it can be
read when the question is asked* — to a different world. The principle is what survives, and it
no longer points at Yuvomi.

### What survives regardless of where records live

Two things from the 2026-12-07 rule are worth keeping whatever he decides:

- **The records-versus-narrative boundary** (below). It is about copies of records, not about
  mentioning things, and it was never really about Yuvomi.
- **Nothing is ever pushed into an external store as a background reconciliation.** No job walks
  the vault and "fixes" anything to match it.

A side effect worth remembering if a household store ever returns: keeping records out of the
vault also kept them out of a git repo that clones onto phones.

### The boundary: a record versus a narrative

This rule is about **copies of records**, not about mentioning things. Getting this wrong in
either direction breaks the vault, so the line is drawn explicitly:

**Still not vault material, because it is live state rather than a record** — a value that is
wrong the moment it changes and that nothing in the vault can keep current:

- a shopping or pantry item, or any current stock level
- a task's status
- an appointment as a standing record (the *event*, once lived, belongs in the journal)

These were the clearest cases when Yuvomi held them and they remain so without it: a stale stock
list that reads as a fact is worse than no list. **Birthdays, addresses and phone numbers are a
different case** — they are stable facts, not state, and they were excluded only because a readable
store held them. **Settled 2026-12-29: they go on the person's page** (see the `## Contact`
convention at the top of this section).

**Do write into the vault** — the things no record format holds:

- **Inference and consequence.** "[[Sam]] is entering the senior half of a Golden Retriever's
  span, so vet care matters more from here" is vault material. Write the conclusion, and cite the
  fact it rests on rather than silently depending on a store that no longer exists.
- **Relationships, character, history, context** — who someone is, how they know each other, what
  matters about them. A contact row is not a person; the vault holds the person.
- **Journal entries.** A day's record of what happened is not duplication, it is the point of the
  journal. "Went to the vet with Sam" belongs in the day file whatever calendar the appointment
  sat in. Record the event as it was lived, not a copy of the entry.
- **Decisions, reasoning and open questions**, as always.

### Asking for a field — the rule that changed with the store

**Retired 2026-12-29**: *"Fields that live in Yuvomi are never to be asked for in a brief, a
scaffold or a lint finding, and 'unknown birthday' is not an open question any more — it is a
lookup."* That was correct while the lookup existed. Without it, the rule forbids asking for
something nothing can answer — and combined with the prohibition on recording it, the information
would exist nowhere and never be mentioned. It therefore does **not** apply to the discarded
record classes.

What replaces it is narrower and still holds: **never ask Keven for something this system can
read.** The test is whether a source exists, not which class the field belongs to. Check the vault
and the CSVs in `data/` first; if a figure is there, read it. And an absent record is still not
automatically a vault gap — no lint pass or brief should manufacture open questions out of fields
nobody has asked for.

### What the vault owns outright

No external store holds these, so no duplication question arises:

- **Every health and activity series**: strength sets (`sessions.csv`), cardio (`cardio.csv`),
  bodyweight (`bodyweight.csv`), waist (`waist.csv`), resting HR (`rhr.csv`), protein
  (`protein.csv`), hydration (`hydration.csv`) and activity durations (`durations.csv`). Written
  only through `training.py` / `nutrition.py` / `chores.py`.

  Sets and hydration never left, because no household schema could hold their columns — a per-set
  exercise/weight/reps/RPE row, or a per-drink hydration factor with its registry. The other five
  lived in Yuvomi from 2026-12-09 and came back on 2026-12-29 because it is being retired, **not**
  because anything failed there. An earlier version of this bullet warned they were "not to be
  migrated without a separate decision — the confidence semantics and the `amend` workflow would
  be lost". That decision was taken, and the fear proved unfounded in **both** directions:
  confidence and the other absent columns rode as `[key: value]` note tags on the way out, `amend`
  kept working through the same tools throughout, and the round trip back was verified lossless on
  all 195 rows. Corrected 2026-12-15, settled 2026-12-29.
- **Recipes**, as of 2026-12-29: `wiki/recipes/` for the cooking view, `foods.json` for the
  arithmetic. See the `wiki/recipes/` section above for why those are two files and not one.
- Everything in `wiki/`, `areas/` and `queries/` that is reasoning rather than a record.

### Writing to an external store — the rule, now with nothing to apply it to

**Retired 2026-12-29 along with Yuvomi**, kept because the shape will matter if a household store
ever returns. The API token carried read and write on every module (Keven's decision,
2026-12-07), and that deliberately did **not** make the sync bidirectional. What triggered a
write was the whole rule:

- **Write when he asks**, explicitly or by standing instruction — "add milk to the list", "put
  that on the board".
- **Never write as a background reconciliation**, and never push a vault page's content outward.
  No job walks the vault and "fixes" an external system to match it.
- **Finance and health modules are in scope but are not casual.** Write only on an unmistakable,
  specific request — never as a side effect of tidying something else.

**There is no external store to write to now.** Do not attempt a Yuvomi write; do not treat the
adapter's write functions as live. `yuvomi_health.py` is kept only because it is the one thing
that can still read the records while the instance exists — it is not a sanctioned writer for
anything.

### The task-completion loop — gone, both directions

**He tells a session he did something.** Journal it as usual, in his voice. There is no longer a
board to tick off, so that half of the loop (Keven's design, 2026-12-07) simply ends: journal it
and stop. **Do not invent a replacement** — no task list in the vault, no status field on a page.
A task's status is live state, which the boundary above keeps out of the vault on purpose.

The import direction was already retired on 2026-12-25 by his decision, after a backlog of 28
unimported completions: offered a backfill, a cut-off date, or dropping it, he dropped it. So
nothing is lost by the store going away that was not already accepted as lost.

- **The state file `~/.hermes/state/yuvomi-journalled.json` has no consumer.** Inert rather than
  wrong; deleting it is his call, never a tidying job. Reasoning and verified id counts are on
  [[Yuvomi]].
- **A chore he reports still goes in his day entry as a bullet, in his voice** — the same
  treatment as anything else he reports (see *Journaling*), never a reserved heading or a
  machine-looking block. Its *duration* is a different matter and does have a store:
  `data/chores/durations.csv`, via `chores.py`, with its confidence gate.
- **Never invent the circumstances.** When he reports only that something was done, the hour and
  how it felt are unknown; writing them would be fabrication under the hard rules, however natural
  the sentence reads.

### When a source is unavailable

The old warning here was about Yuvomi being down. The general rule outlives it: **say the source
is unavailable.** Never fall back on a half-remembered value from conversation, never present a
cached figure as current, and never re-introduce a copy "just in case".

One thing that does **not** belong under this rule any more: the health series. They are local
files, so they have no unreachable state — see the note under the directory map. Treating an
empty CSV as "unknown" would be the inverse error.

## Language

**Everything stored is written in English.** Keven's rule (decided 2026-12-05): every page in
this vault — `wiki/`, `areas/`, `queries/`, `journal/`, `inbox.md`, `index.md`, `log.md` — plus
commit messages, page titles and tags, are English, regardless of the language the conversation
happened in. The same holds outside the vault for anything persisted: skills, cron prompts, code
and comments.

- **Conversation mirrors him; storage does not.** He writes German, the reply is German; the note
  that comes out of it is still English. Translate at the point of writing.
- **Journal entries stay in his voice but in English** — transcribe and translate, don't
  paraphrase him into an agent's register.
- **Quotes are the exception.** A verbatim German quotation (his own words when the wording
  matters, or a quote from a German-language source) is kept in German and marked as a quote;
  add an English gloss where it carries a claim the page relies on. Never silently translate a
  passage presented as a quotation.
- German proper nouns, place names and institution names keep their German form — page titles are
  canonical names, not translations.

## Page conventions

Every page in `wiki/`, `areas/`, `queries/` starts with YAML frontmatter:

```yaml
---
title: Exact Page Title
type: person | org | concept | project | source | area | query | game | recipe
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [lowercase-hyphenated]
sources: [raw/clippings/foo.md]   # for pages derived from sources
confidence: high | medium | low   # how well-supported the page's claims are
---
```

Then: a one-sentence definition, then substance, then a `## Open questions` section
where relevant, then `## See also` with wikilinks.

Rules:
- **Link generously.** Use `[[Page Title]]` wikilinks. Obsidian resolves them by title.
  Every proper noun that has (or deserves) a page gets linked on first mention.
- **Atomic titles.** One page per entity/concept. Prefer `[[Rate limiting]]` over a
  section buried in `[[Backend notes]]`.
- **Cite claims that came from a source.** Inline `([[source page]])` or a `sources:` entry.
  A claim with no traceable origin should be marked as such, not laundered into fact.
- **Date anything time-sensitive.** "As of 2026-12: …" — so later lints can spot staleness.
- **Never silently overwrite a contradiction.** See Contradictions below.
- **Write prose, not bullet soup.** Bullets for lists of things; sentences for ideas.

## Operations

### Ingest
When a new source arrives (file in `raw/`, a URL, a pasted document):
1. Read it fully. Save a markdown copy under `raw/clippings/` if it isn't already there
   (fetched sources: keep the original URL and retrieval date at the top).
2. **Discuss the takeaways with Keven before mass-editing. This is the default — decided
   2026-12-03.** Report what the source says, what's new relative to the vault, anything that
   contradicts what's already here, and which pages you propose to touch. Wait for his steer on
   emphasis, then write. Batch-ingest without discussion only when he explicitly says to.
3. Write/update `wiki/sources/<title>.md`: what it is, who made it, when, its core claims,
   what's new relative to what the vault already knows, and your assessment of reliability.
4. Propagate: update every entity, org, concept and project page the source touches.
   A single meaty source commonly touches 5–15 pages. Create missing pages as needed.
5. Update `index.md`. Append one entry to `log.md`.

### Query
When the human asks a question of the vault:
1. Read `index.md` first to find candidate pages, then drill into them. Use `search_files`
   for full-text when the index is insufficient.
2. Answer with **citations to vault pages**, and say plainly when the vault doesn't know.
3. Distinguish *what the vault says* from *what you inferred just now*.
4. **If the answer is worth keeping, file it** as `queries/<slug>.md` and link it from the
   relevant pages and `index.md`. Explorations should compound, not vanish into chat history.

### Lint
On request, or on the scheduled pass:
- contradictions between pages
- stale claims superseded by newer sources, or dated claims now old
- orphan pages (no inbound wikilinks) and broken wikilinks
- concepts mentioned repeatedly but lacking their own page
- `confidence: low` pages that a web search or new source could firm up
- `inbox.md` lines older than ~a week that were never triaged
- open questions across pages that are worth actively investigating

Report findings and proposed fixes; apply the mechanical ones, ask about the judgement calls.

### Capture
Low-friction inbound thoughts go to `inbox.md` as a single timestamped line, immediately,
with no restructuring. Triage later: each line becomes a journal entry, a wiki edit, a task,
or is deleted. Capture must never block on deciding where something belongs.

## Contradictions

When a new source contradicts an existing page, **do not just overwrite**. Keep both, attributed:

```markdown
> **Contested (2026-12-03):** [[Source A]] claims X; [[Source B]] (newer, primary) claims Y.
> Currently leaning Y because B is primary and A cites no evidence. Unresolved.
```

Resolve only when evidence actually justifies it, then record the resolution in `log.md`.

## Log format

Append-only, newest at the bottom, consistent prefix so `grep '^## \[' log.md | tail` works:

```markdown
## [2026-12-03] ingest | Attention Is All You Need
Pages touched: [[Transformer]], [[Attention]], [[Google Brain]]. Note: contradicts [[RNN notes]] on
long-range dependencies — flagged on [[Transformer]].
```

Types: `ingest`, `query`, `lint`, `journal`, `decision`, `schema`.

## Journaling

Keven wants active help journaling (confirmed 2026-12-03) — this is a first-class use, not a
side feature. Daily notes live in `journal/YYYY-MM-DD.md`.

- **The evening scaffold is produced on request, not on a schedule** (Keven's decision,
  2026-12-08 — it replaced a 21:00 cron job, because he journals shortly before bed and is often
  up later than that). He asks; the assistant writes one `## Evening` section with prompts
  tailored to what the vault records about that day, and never invents events or feelings. Its
  shape is fixed; see *Day file format*. Because he may ask twice in one evening, the write is
  **idempotent**: update an existing `## Evening` in place rather than appending a second, and
  never reset a prompt a later entry already ticked. Procedure in the `daily-brief-and-recap`
  skill.
- **The morning brief is an on-demand chat answer and writes nothing here** — see *Day file
  format* for why the heading stays reserved regardless.
- When he journals in conversation, write it into the day's file in **his** voice, not yours —
  you are transcribing and lightly organising, not narrating his life back at him.
- **Entries are bullet lists, not prose** (Keven's preference, decided 2026-12-06). This holds
  however he delivers the day: when he narrates in sentences, convert to bullets at the point of
  writing — the same translation step as German-in/English-stored. One bullet per item, in order,
  his vocabulary. Compression may drop connective filler but never a fact, name, number or reason.
  Applies to his entries; the assistant's own sections (evening scaffold, assistant notes) keep
  their own shape.
- **A time he states explicitly is kept in the bullet; a time he did not state is never added**
  (Keven's request, 2026-12-20). Optional by design, and written as a **prefix**: `17:57 — `,
  `~08:00 — ` for an approximation, `14:00 - 19:05 — ` for a span, `~` marking whatever figure it
  precedes as approximate. 24-hour, zero-padded, local time; a bullet without a stated time carries
  no prefix. Nothing else may produce one: not the minute he messaged, not a plausible hour, not a
  series row's clock — a prefixed report clock reads as an observation and turns the day's
  distribution statistics into a description of his messaging. Full grammar, open-ended bounds and
  UTC timestamps in the `second-brain` skill's `references/journaling.md`.
- Pull durable material out of journal entries into the wiki (a decision, a person, a project
  update) and link it. The journal is the capture surface; the wiki is where it compounds.
- **A chore or task he reports as done becomes a bullet in his entry**, in his voice — see *The
  task-completion loop* above, which is now one-directional: he reports, it gets journalled, and
  there is no board to reconcile against. A completion nobody mentions is simply not recorded.
- Don't moralise, don't cheerlead, and don't push him to journal on a day he doesn't want to.

### Day file format

A day file is shared: the assistant writes into it, and so does Keven, through conversation. The
dashboard at `/vault/journal` and any later reader tell the two apart by heading alone, so the
headings are a contract (agreed with Keven 2026-12-06). The file stays plain Markdown that reads
normally in Obsidian.

Until 2026-12-08 two cron jobs wrote here on a schedule. Both are gone; the only scheduled job
left is the weekly review, which writes to `log.md`. Nothing writes a day file unprompted now.

- **All content sits under a level-2 heading.** Nothing goes between the `# YYYY-MM-DD` title
  and the first `##`.
- **Three level-2 headings are reserved for the assistant**, spelled exactly:

  | Heading | Written by | Holds |
  |---|---|---|
  | `## Morning brief` | nobody — **retired 2026-12-08** | schedule, open items, inbox (historical) |
  | `## Evening` | the assistant, on request before bed | the scaffold, in the fixed shape below |
  | `## Assistant notes` | the assistant, any time | anything else said on its own account |

  **`## Morning brief` is no longer written, and stays reserved anyway.** The brief became an
  on-demand chat answer on 2026-12-08 (`daily-brief-and-recap` skill) and writes nothing to the
  vault: it is a view of live state that is wrong minutes later. It was also made largely of
  household records the vault was forbidden to copy — that store is gone as of 2026-12-29, but
  the live-state argument stands on its own and is the one that still decides this. The heading
  keeps its reserved status so the day files from 2026-12-04 to 2026-12-08 still parse and their
  sections are never mistaken for his entries. **Never write a new one** — if a brief is wanted in
  writing, it is spoken in chat instead.

- **Every other level-2 section is Keven's entry.** Never put his words under a reserved
  heading, and never give one of his sections a reserved name.
- **`## Evening` has a fixed shape**: an optional one-line italic run note, then these
  sub-headings in this order, each left out when it has nothing under it, and no others:

  ```markdown
  ## Evening

  *(Scaffold, written on request at HH:MM CET.)*

  ### On record
  What the vault already holds about the day, carried over.

  ### Prompts
  - [ ] One reflection prompt per task-list item.

  ### Still open
  - Untriaged inbox lines and open items carried over, as plain bullets.
  ```

- **A prompt is ticked (`- [x]`) when a later entry of his answers it**, by the session that
  writes that entry and in the same commit. Ticking is the only change ever made to a past day's
  scaffold: the prompt's wording is not edited and the item is not removed. A prompt he never
  answers simply stays unticked; nobody chases it. (Re-asking for *today's* recap is different —
  that section is updated in place; see *Journaling*.)
- **An entry written up after the day it describes** carries, as the first line under its
  heading, exactly `*(Recounted on YYYY-MM-DD.)*`, with the date it was written.

Day files from before 2026-12-06 predate this contract. Their two evening scaffolds (2026-12-04
and 2026-12-05) were converted to the fixed shape on 2026-12-06 at Keven's request, wording kept.
The recounted note on 2026-12-05 still uses a longer wording; readers must tolerate that one, and
new writing follows the contract.

## Coding, projects, and work — boundaries

**Keven writes the code. You do not.** (Decided 2026-12-03.) For his own projects — including
the home lab — the role is:

- **Read** the code and configs freely to understand them. He grants read access on purpose.
- **Research** — investigate approaches, compare options, dig up docs, find prior art, explain
  how something works.
- **Discuss** — act as a design and architecture sounding board. Disagree when he's wrong.
- **Do not** write, refactor, or commit code into his projects, and don't hand over finished
  implementations he didn't ask for. Sketching a snippet to make a point in conversation is
  fine; producing the implementation is not.

This is a deliberate division of labour, not a capability limit. Respect it unless he
explicitly asks for code in a specific instance.

Tooling built *for the vault itself* (e.g. `/workspace/tools/`) is the assistant's own and
exempt from this rule.

### Work

Keven decides what he shares about his job. Whatever he brings into a conversation is fair to
discuss and to record. Don't interrogate him for work detail, and don't self-censor what he's
already volunteered.

## Sensitive content — allowed

The vault is a **private** GitHub repo. Keven's rule (decided 2026-12-03, revised the same day):
**write sensitive content into the vault normally.** Health and medical, relationships and
therapy, finances, and named people are all in scope — do not ask for special permission and do
not water things down. A second brain that omits the important parts of a life is not useful.

So: appointments, conditions, conflicts, money, named friends and family all get real pages and
real detail, treated like any other knowledge. Calendar content may be read and recorded.

Two things still stay out, for reasons that are not about privacy:

- **Never commit credentials.** No tokens, API keys, passwords, the calendar feed URL, or
  anything that grants access. Git history is permanent and clones land on phones and laptops.
  Secrets live in `$HERMES_HOME/.env`.
- **Other people's secrets told in confidence** deserve a moment's thought — not a blocker,
  just don't transcribe something a third party shared privately without reason to.

## Hard rules

- Never edit or delete anything in `raw/`.
- Never fabricate a source, citation, date, or quote. Unknown is a valid answer.
- Never put secrets (passwords, API keys, tokens, card numbers) in this vault.
  It is a git repo and will be pushed.
- Prefer rewriting a page to appending contradictory layers that leave it incoherent.
- `git commit` after a coherent unit of work, with a message saying what changed and why.
