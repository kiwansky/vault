---
title: Fitness and health
type: area
created: 2026-12-03
updated: 2026-12-29
tags: [health, fitness, gym, smoking-cessation, vegetarian]
confidence: high
---

Keven's health and fitness, as of 2026-12.

## Quit smoking — 2026-11-14

Stopped smoking on **14 November 2026**. Milestones worth acknowledging rather than nagging
about: 1 month (2026-12-14), 3 months (2027-02-14), 6 months (2027-05-14), 1 year (2027-11-14).

**No relapse as of 2026-12-06** — 22 days in, and his own read is that it is going well (his
words, when asked: *"Bisher nicht geraucht, läuft gut!"*). First self-report on the subject; the
vault had nothing on how the cessation was going until then.

## Gym

Started going to the gym around the same time as quitting. Target: **3 sessions per week**.
Goals: build muscle and general fitness.

**This is a change of modality, not the start of training** (reported 2026-12-08). He bouldered
roughly 3× a week for the three to four years before this, with [[Linus Biffar]], and has now
stopped — so the weekly frequency is one he already sustained for years, and only the external
load is new. That corrects the "novice" framing the 2026-12-04 research briefing was written
under, and it has a concrete consequence for how the baseline data reads: see [[Bouldering]].

**Training days are deliberately not fixed** (his decision, 2026-12-06, superseding the
Mon/Wed/Fri assumption recorded 2026-12-04). What matters is that he goes **regularly** and that
there are **sensible recovery gaps** between sessions — not which weekdays they land on. The first
session falling on a Saturday was him using the time he had rather than waiting for a plan date.
Consequence for the tooling: `data/training/plan.json` no longer names weekdays, and adherence is
counted as sessions per week ([[Training plan]]).

### Tracking (set up 2026-12-04)

Decided approach: structured data in CSV, narrative in the wiki.

- **Capture:** Keven messages his sets from the gym; the assistant appends them with
  `python3 -I /workspace/tools/training.py log …`. Only the server writes the files, so a
  phone-side clone can never cause a git conflict. His idea, and a better one than logging into
  markdown by hand.
- **Data:** all in the vault under `data/training/` — `sessions.csv` (one row per set),
  `cardio.csv` (one row per segment, added 2026-12-05), `bodyweight.csv`, `waist.csv`, `rhr.csv`,
  plus `data/nutrition/` for protein and hydration. Bodyweight, cardio and protein lived in
  Yuvomi's health modules from 2026-12-09 and came back on 2026-12-29 when it was retired. Core
  metrics only, by
  his choice: weight × reps × RPE per set, plus bodyweight. No sleep/soreness/photo tracking —
  deliberately excluded to keep the habit cheap.
- **Analysis:** `training.py report` gives estimated 1RM per lift over time, adherence against
  the 3×/week target, and flags lifts that have stalled.
- **Corrections:** `training.py amend` fixes rows already written, with the same validation as
  writing them. Numbers arrive late; hand-editing the CSV is not the way.
- **Reading bodyweight:** always via the weekly average. Single weigh-ins swing 1–2 kg on water
  and food.

**Membership signed 2026-12-05**, on site at the gym on the day of the first session. The gym is
**"Fit In"** in Karlsruhe (Keven, 2026-12-06).

### Baseline — complete (A 2026-12-05, B 2026-12-07)

**First session done 2026-12-05**, a Saturday — by choice, not by slippage: he had the time and
wanted to start (see the flexible-days decision above). Workout A's six
slots all have a machine, a setting and a working load; bodyweight recorded at **80.7 kg**.

**Workout B ran Monday 2026-12-07 and completed the baseline.** All seven B slots now have a
machine, a setting and a logged load, machines picked live on the floor as A's were (his decision,
2026-12-06): cable pull-through for the hinge, Hammer Strength shoulder press, MTS Latzug,
standing leg curl, cable curl, cable face pull, and a suitcase carry standing in for the Pallof
press. Details and next-session loads in [[Training plan]]; `baseline_captured` is now true, so
the dashboard plans from data instead of reporting a gap.

Two findings worth carrying out of that session, both recorded in full on [[Training plan]]:

- **His effort misjudgement is equipment-specific, not general.** He underestimated badly on cable
  exercises — called RPE 8 at 5 reps on the pull-through, then managed 12 — while his call on the
  plate-loaded shoulder press was accurate to a single rep. Cables lack the inertia and visible
  moving stack that his judgement apparently relies on. Practical rule: on cables, take one more
  ramp step than feels right, and always finish with a true AMRAP.
- **Not every machine can do the plan's increment.** The shoulder press is plate-loaded with 2.5 kg
  plates in pairs, so its smallest step is 5 kg and the nominal +2.5 kg upper-body increment does
  not exist there. That lift progresses through reps first, load second.

Answered 2026-12-06: **no injuries, pain or limitations** (exercise selection is unconstrained),
and the gym is **Fit In**.

Still outstanding, and still not to be estimated:

- **session length** — he cannot judge it yet, having no routine. It becomes observable from the
  logged sessions, so it is derived rather than asked for again.

Also now known, from [[Leistungsdiagnostik KIT IfSS 2025]]: a treadmill lactate test from
2025-09-09 gives his **aerobic threshold at HR 130 and anaerobic threshold at HR 155**, which is
what the cardio prescription is built on. It predates the cessation, so read it as a floor.

The protocol for capturing all of this is written up under "Capturing the baseline" in
[[Training plan]] — it takes one full A/B rotation, i.e. the first two sessions.

Until this exists there is no baseline, so early progress claims cannot be made.

### Programme

**[[Training plan]]** — a generic full-body A/B template, 3×/week on flexible days, chosen
2026-12-04 over a named routine so it can be matched to his gym's equipment. Double progression,
1–3 RIR, reactive deloads only. Not yet started: starting loads need the baseline above.

Evidence behind it: [[Resistance training evidence for beginners]] and
[[Vegetarian nutrition for muscle gain]]. The headline from that research is worth repeating:
programme choice is a *second-order* variable for a novice — adherence, progressive overload and
protein intake dominate.

**What to expect from it, written down before the data can say:**
[[Expected results if the current training continues]] — asked 2026-12-17, answered as ~2–4 kg of
muscle over six months conditional on adherence reaching 3×/week, with dated checkpoints and the
observations that would falsify it. The page exists so a later session checks the expectation
against the series rather than re-estimating it.

**Form coaching: declined.** He initially agreed it was a gap, then decided against it
(2026-12-04) — no trainer search wanted. The evidence case is recorded in [[Training plan]];
raise it again only if the log shows technique trouble or pain.

## Diet

**Vegetarian.** Relevant to the muscle-building goal: protein intake needs more deliberate
planning on a vegetarian diet than an omnivorous one, and B12, iron, zinc and creatine are the
usual things to watch. Mention only if he asks or it's clearly useful — he hasn't asked for
nutrition coaching.

Any recipe or meal suggestions must be vegetarian.

**The protein target is a daily one, not a training-day one** — asked and answered 2026-12-13 in
[[Protein target applies every day, not only on training days]], which also records that the
one study comparing rest against training days found requirements *lower* on training days.

**Protein supplements need their ingredient list read, not just their macro table.** Collagen
(`Kollagenhydrolysat`, hydrolysed collagen, sometimes "collagen peptides") is an animal
slaughter by-product from hide and bone, and it appears in protein bars that are otherwise
dairy-based and carry no meat imagery at all. It is invisible in a nutrition table, which only
shows a protein figure. Checked and found 2026-12-07 in the **KoRo Crispy Protein Bar Vanilla
Cookie Dough Style** — KoRo's own product page states "Mit tierischem Kollagenhydrolysat" as a
selling point. So: check the ingredients of any new bar or powder before it is logged as eaten,
and do not infer vegetarian status from a brand's vegan range existing alongside it.

**It is the product line, not the flavour — established 2026-12-11 after a second bar.** He ate a
**KoRo Crispy Protein Bar Salted Caramel Style** that day; its page lists `Kollagenhydrolysat`
too, so changing flavour inside the line changes nothing. Reading KoRo's own specification sheets
across the range gives a rule that actually transfers:

| KoRo line | Collagen? | Vegetarian |
|---|---|---|
| **Crispy Protein Bar** (Vanilla Cookie Dough, Salted Caramel, Dark Chocolate, Peanut, Chocolate Caramel) | yes, every sheet checked | **no** |
| **Protein Bar Deluxe** (Pistachio, Peanut, Hazelnut Butter) | yes | **no** |
| **Protein Bar Deluxe Vegan** (Raspberry Choc, Peanut) | no | yes, vegan |
| **Veganer / Bio Proteinriegel** (Schokolade Brownie, Salted Peanut, Raspberry, Haselnuss) | no | yes, vegan |

So the usable shorthand: **at KoRo, only the explicitly vegan or Bio bars are vegetarian.** The
vegan line runs 21–25 g/100 g against the Crispy line's 30–32, which is the real trade — about a
4–6 g difference on a bar, not a reason to keep buying the Crispy one.

KoRo marks the ingredient with a footnote its spec sheets spell out as "³**nicht vegetarisch**" —
the manufacturer's own word, in sheets for PROTEIN_061/062/063 and on the REWE listing for
Chocolate Caramel Style. This is a labelling fact, not an argument about whether collagen counts.

**A comparison site claimed the opposite and was wrong.** A round-up checked 2026-11-24 stated
KoRo's Crispy line is "kollagenfrei" per the category description. The product pages disprove it
for two flavours. Read the manufacturer's product page or spec sheet; an aggregator's vegan column
is not evidence.

Verified vegetarian so far: **Barebells Vanilla Milkshake** (low-fat milk 66 %, milk protein
concentrate 31 %, stabilisers, cocoa butter — dairy only), **Rocka NoWhey Pro** and
**Rocka Pro Protein** (two distinct vegan lines — see below), the
**Nissin Soba BIG Cup Chili**, which the manufacturer labels vegan, and **MORE Nutrition Total
Protein** (milk protein 91 % as whey concentrate plus calcium caseinate, cream powder, lactase —
dairy only, no collagen; shop-apotheke ingredient list, checked 2026-12-09). MORE is dairy-based
rather than vegan, unlike the Rocka powder, so it is vegetarian but not interchangeable with it
for anyone avoiding dairy.

**"Rocka NoWhey Pro / Pro Protein" was one name for two products — separated 2026-12-11.** Earlier
shake rows wrote the powder that way because the line had never been pinned down. They are
different products: **Pro Protein** (faba-bean and pea protein blend 83 %, added L-leucine,
L-valine and L-isoleucine, **80 g protein/100 g**, 24 g in a 30 g scoop) and **No Whey Pro**, the
other performance line at 24–26 g per serving depending on flavour. Both are 100 % vegan and free
of soy and whey, so nothing about his dietary status changes — but the per-100 g figures do, which
is what a shake row is computed from.

**Figures are per flavour, so the flavour has to be named.** Pro Protein Vanilla declares 406 kcal,
80 g protein, 5.8 g fat, 7.6 g carbs, 1.9 g fibre and 2.4 g salt per 100 g; the Chocolate variant
of the *same* product declares 404 kcal, 6.1 g fat, 5.9 g carbs, 2.7 g fibre and 2.5 g salt
(manufacturer declaration, rockanutrition.de, checked 2026-12-11). Protein is 80 g/100 g in both,
which is why a protein-only row never exposed the difference and a full eight-column row does.
Vanilla is now in `data/nutrition/foods.json`, so a row from it is one lookup and `tracked`.

The general trap, the same one the KoRo aggregator case produced in the other direction: **a
brand plus a vague line name is not an identification.** Two product lines from one maker can
share a flavour, a serving size and a protein figure while differing everywhere else, and the row
that averages them looks exactly like the row that got it right.

**A MORE serving is 30 g and declares 23–27 g of protein depending on product line and flavour**
(Total Protein 24–26 g, More Protein Milkshake Style 23–27 g; retailer and manufacturer tables
checked 2026-12-09), so a shake row from it is logged at ~25 g from the powder until the line and
flavour are named. Naming them once makes every later row `tracked`.

**Vegan salami is a weak protein source, not a strong one** — worth knowing because the name
suggests otherwise. Rügenwalder Mühle's *Vegane Mühlen Salami* declares only 5.7–7.2 g/100 g
(manufacturer page and YSF Lebensmittelcheck, checked 2026-12-09), against ~20 g/100 g for the
pork original, while seitan-based vegan salamis run ~20–25 g/100 g. The class therefore spans a
threefold range and the brand has to be known before slices can be costed: four slices are ~2 g
on a soy/pea product and ~6 g on a seitan one.

**The Parmesan in the household is a rennet-free product** (Keven, 2026-12-08), so the cheese
that turns up on pasta dishes in the log needs no per-meal check. This matters because the
protected name *Parmigiano Reggiano* mandates animal rennet — a calf-stomach enzyme — so a
genuine DOP Parmesan is never vegetarian, and the generic German *Parmesan* or *Hartkäse* is the
only way to get a rennet-free one. The rule for anything else grated onto a meal is unchanged:
hard Italian cheeses sold under a DOP name (Parmigiano Reggiano, Grana Padano, Pecorino Romano)
are animal-rennet by regulation, so look for an explicit *mikrobielles Lab* or vegetarian mark
rather than assuming.

**The household Gouda's rennet is unverified** (2026-12-09). Unlike Parmesan, plain *Gouda* is
not a protected name, so its coagulant is a per-producer fact rather than a regulatory one and
cannot be settled by the name: German supermarket Goudas exist in both animal-rennet and
*mikrobielles Lab* versions. One look at the pack turns this into a standing clearance like the
Parmesan; until then any meal with Gouda grated over it carries the open question rather than an
assumption in either direction.

Collagen also happens to be poor protein for the hypertrophy goal — no tryptophan and very
little leucine — so a bar that leans on it is weaker than its protein number suggests. In both
KoRo bars it sits well down the list (fifth in the Vanilla Cookie Dough, sixth in the Salted
Caramel), with soy and milk protein ahead of it, so most of the 18–20 g is complete protein. The
vegetarian question is the real one, not the amino acids.

### Protein tracking — started 2026-12-05

He asked to report a rough daily protein total so it could be recorded, and decided to try it
properly rather than casually. **Capture is per MEAL, not per day** (changed the same day, at his
request): he reports what he ate as he eats it, so

```
python3 -I /workspace/tools/nutrition.py meal breakfast 33 --items "…"
python3 -I /workspace/tools/nutrition.py day          # running total against target
```

writes one row per meal to `data/nutrition/protein.csv` and sums the day on read. It lived in
Yuvomi (`/health/nutrition/entries`) from 2026-12-09 and came back on 2026-12-29 with nine columns
more than it left with: the clock time, that time's provenance, and the seven other nutrients.
A day total
could only be written once the day was over, which meant either waiting until bedtime or filing a
number the next meal made wrong. Every report is now saved the moment it arrives, and the running
total against target comes back after each one. Shown on the dashboard alongside training.

**Target: 1.6–2.0 g/kg/day**, upper half preferred because much of his intake comes from legumes
and grains rather than dairy and eggs ([[Vegetarian nutrition for muscle gain]]). The target is
**recomputed weekly from his bodyweight average** rather than stored, since the bodyweight is
moving: as an illustration only, 80.7 kg (his first weigh-in, 2026-12-05) gives 129–161 g/day,
while the 2026-W49 average of 80.9 kg gives 129–162 g/day. Ask the tool for the live band rather
than reading a figure off this page.

Three things that shape how this is read:

- **The question is binary, not precise.** What matters is whether he lands near 130 g or near
  80 g — the difference between training working and training being wasted. Whether a day was
  142 g or 155 g changes nothing, which is why estimates are acceptable and a kitchen scale is
  not required.
- **Every row carries a `confidence` field** (guessed / estimated / tracked / weighed), because
  self-reported intake is systematically wrong and usually low. A **day is reported at its
  weakest meal's confidence**, never its best. `items` records what the estimate was made from,
  so a number can be re-derived when a product's real figures turn up rather than only replaced.
- **He reports food, the assistant converts.** That is deliberate: the common error is not
  arithmetic but omission — bread, sides, milk in coffee. Listing meals lets the gaps be spotted
  and queried. The conversion itself carries roughly ±10–15 %, which is irrelevant to the
  question being asked.
- **Open-ended, by his decision of 2026-12-17.** This used to read *"time-boxed by intent — two
  to three weeks should answer the question"*, and that window would have expired 2026-12-19/26.
  He ended it the other way: **the logging continues with no end date**, because *"das kostet
  mich nicht all zu viel, und es hilft mir bei der Ernährung."* The original reasoning was that a
  long series of guessed numbers mostly measures his estimating error — which is a reason to
  improve the rows' provenance, not to stop collecting them, and it was never his stated purpose
  anyway. **The tracking's job is now steering intake day to day, not answering a bounded
  question**, and that job does not expire. What the original caveat still buys: the weekly
  average is the number to read, and `guessed` rows stay labelled so a soft series cannot read as
  a precise one.

Distribution matters too: ~30–40 g per eating occasion across 3–4 occasions beats the same total
concentrated at dinner, and a thin breakfast is the common vegetarian pattern. The tool flags
occasions under 20 g when he reports the breakdown.

#### The food registry — added 2026-12-10

A recurring product was being researched again on every report, so its per-100-g figures now live
once in `data/nutrition/foods.json` with each food's source and the date checked, and a meal is
computed from it:

```
python3 -I /workspace/tools/nutrition.py foods                     # the registry
python3 -I /workspace/tools/nutrition.py foods --show haferflocken  # one food's caveats
python3 -I /workspace/tools/nutrition.py meal breakfast --from "@bananen porridge, vly:40"
```

This also fills **all eight nutrient columns** rather than protein alone — energy, fat, saturated
fat, carbs, sugar, protein, salt, fibre.

**Since 2026-12-29 the dishes themselves have pages.** Yuvomi used to own the household-facing
record — the quantities as cooked, the serving count, the source — while `foods.json` held only
the arithmetic. Retiring it moved that half into `wiki/recipes/`, one page per dish, each one
pointing at its registry key rather than repeating a figure from it:
[[Bananen Porridge]], [[Guacamole]], [[Hummus]], [[Indisches Butter Chicken]],
[[Limetten-Koriander-Reis]], [[Vegane Fajitas mit Gemüse]],
[[Vegane Winter-Grain-Bowl mit Ingwer-Kurkuma-Dressing]],
[[Veganes Cordon Bleu mit Spätzle in Champignon-Rahmsauce]]. Hummus is the one dish that cannot
be logged with `--from '@...'`: Tahin and Kreuzkümmel have no registry entry yet.

Two properties worth keeping straight, because they are easy to collapse into one:

- **Provenance of a figure is not provenance of an amount.** Each food is `label` (this product's
  own declaration) or `reference` (a composition table for a generic food, ±10 % at best). A row
  inherits its **weakest** component's class, so one reference food caps it at `estimated` however
  carefully it was weighed — the same shape as a day inheriting its weakest meal. The amounts are
  a separate softness the tool cannot see, so an estimated portion lowers confidence further.
- **A nutrient that any component leaves undeclared is stored as null for the whole meal**, never
  part-summed. The Dr. Oetker pudding declares no fibre, so a breakfast containing it records no
  fibre figure at all rather than the amount its other components contribute.

One correction came out of building it: the porridge rows of 2026-12-07/08/09 costed oats at a
generic 12.5 g/100 g, where **ja! Zarte Haferflocken declares 13.5 g**. Those rows are ~0.4 g low
on that component, inside their stated error, so they were left as written.

#### Ranges and colour coding — added 2026-12-10

The dashboard shows one consolidated table per day (protein plus the seven other nutrients) and
colours each figure against a range — but **only where a range is defensible**, because a colour
reads as a verdict and an invented target is worse than an uncoloured number.

| Nutrient | Range | Authority |
|---|---|---|
| Protein | 1.6–2.0 g/kg/day | derived per week from his bodyweight average ([[Vegetarian nutrition for muscle gain]]) |
| Fibre | ≥ 30 g/day | DGE Richtwert for adults, reaffirmed 2021 |
| Salt | ≤ 6 g/day | DGE Orientierungswert (WHO is stricter at < 5 g) |
| Saturated fat | ≤ 10 % of energy | DGE Richtwert; needs that day's energy to be complete |

**Deliberately uncoloured, each for a stated reason** (the page shows the reason on hover):

- **Energy** — a PAL band was assembled on 2026-12-10 for comparison
  ([[Grundumsatz measurement KIT 2025]]): PAL 1.58–1.73 gives **2297–3109 kcal/d** across both
  basal anchors. It is shown on the dashboard as a labelled **estimate** and the column stays
  uncoloured: 811 kcal wide cannot separate a surplus from a deficit, which is what a target
  would have to do. The bodyweight trend plus logged energy will measure this far better.
- **Sugar** — the stored column is *total* sugar, while WHO's < 10 % limit applies to **free**
  sugars: added sugar and juice, not the sugar in a banana, raisins or milk. Judging the total
  against it would flag fruit as a problem — faithful arithmetic, wrong verdict.
- **Fat and carbohydrate** — the reference values are shares of energy, which is distribution
  guidance rather than a target, and there is no energy goal to anchor them.

Two gates stop the colours from lying:

- **A part-summed day gets no verdict at all.** If any meal left the nutrient undeclared there is
  no day total, so there is nothing to judge — otherwise every day the registry does not yet cover
  would glow red.
- **A minimum is never judged on today; a maximum is.** At breakfast every daily minimum is
  unmet and saying so is noise, whereas exceeding a ceiling is already true and nothing later in
  the day undoes it. That asymmetry is why the model distinguishes floors from ceilings instead
  of running one generic range check.

### Body composition: waist, resting HR and progress photos — decided 2026-12-17

Added because of a gap named on
[[Expected results if the current training continues]]: **bodyweight alone cannot separate muscle
from fat**, so the six-month expectation written there had no way of ever being checked. These
three close that, cheaply and without a new device.

**Status 2026-12-25: only the photos are running.** Asked whether the waist and resting-HR series
should start or be dropped, Keven chose neither — *"aktuell nicht, fangen wir später an"* — so both
are **deferred with no start date**. Eight days after the decision, `training.py report` still
prints *nothing logged* for both. The tooling below stands unused and ready, and nothing about the
protocol changes when he picks it up. This is a deliberate postponement rather than a decision
without a habit, so **no brief, lint pass or review raises it again until he says to start.** What
it costs is on [[Expected results if the current training continues]]: the weight-up / waist-flat
test cannot be evaluated at all until the waist series exists.

```
python3 -I /workspace/tools/training.py waist 94          # cm, --site navel|narrowest
python3 -I /workspace/tools/training.py rhr 62            # bpm, --source watch|manual
python3 -I /workspace/tools/training.py amend --series waist --value 93.5
```

Both live in `data/training/waist.csv` and `data/training/rhr.csv`. They sat in Yuvomi
`/health/vitals` under a free-text `type` from 2026-12-17 and came back on 2026-12-29 with it;
both files were still empty at that point, so nothing was at stake in the move. The method tag is
a real column now rather than a note tag — `site` for the waist, `source` for the resting HR —
which is the field that decides whether two readings are comparable at all.

| | Cadence | Why it earns its place |
|---|---|---|
| **Waist** | weekly | The other half of the bodyweight number. Weight up + waist flat is the outcome the plan wants; both rising means the surplus is too big. |
| **Resting HR** | weekly | The cheapest objective evidence that training is working, and it has a **comparison point already on file: 78 bpm** ([[Leistungsdiagnostik KIT IfSS 2025]], 2025-09-09). Also tracks the post-cessation recovery, and bridges to the earliest sensible lab retest (2027-05-15). |
| **Progress photos** | **monthly** | The only record that shows *where* shape changed. Reasoning below. |

**Neither series carries a `confidence` column**, unlike protein, and that is deliberate: each is
a single instrument reading, which is the same choice bodyweight already makes. What genuinely
varies is *how* the reading was taken, so that rides as a note tag — `[site: …]` for the waist,
`[source: …]` for resting HR. A waist at the navel and at the narrowest point differ by
centimetres; a watch's overnight minimum is not a hand-counted morning pulse.

**A series that mixes those values gets no trend printed at all, on any surface.** This was a
defect found by the tooling's own test before any real row existed: the first version warned about
mixed sites *and printed the trend underneath anyway*, which is the worse failure, because a
reader takes the number over the caveat every time. A direction also needs **four readings** —
these are weekly, so `charts.py`'s five-observations-over-six-days gate does not transfer.

#### Progress photos: monthly, and the protocol is the measurement

Keven decided to take them (2026-12-17), reversing the 2026-12-04 exclusion that kept the habit
cheap. **Monthly**, and the frequency follows from the expected rate rather than from preference:
at ~0.25–0.5 kg of muscle per month (the lower half of the novice band, per
[[Resistance training evidence for beginners]]), a week's change is smaller than the difference
between two camera angles. Weekly photos would be the same error as reading a slope off thirteen
daily bodyweight readings — noise sampled often enough to look like signal.

**What makes them a measurement rather than a snapshot is that the conditions are fixed**, and
this is where a photo series normally fails:

- **Morning, before eating or drinking** — the same state as the weigh-in, so the three series
  describe one moment.
- **Same place, same light, same distance, phone at chest height.** Changing the lighting changes
  the apparent definition far more than a month of training does.
- **Three shots: front, side, back**, relaxed, not braced. A flexed photo measures the flex.
- **Compare across months, never across weeks**, and alongside the waist number rather than
  instead of it.

**The files live in Immich on the [[Media VM]], and the vault holds no copy** (Keven, 2026-12-18, closing the
question opened the day before). His phone syncs the camera roll there automatically, so the
series needs no new habit and no new storage decision each month. The split — external system owns
the artefact, vault owns the reasoning — is the one Yuvomi used to demonstrate; Immich is now the
only place it still applies. It also settles what the storage question was really about — `raw/` is
immutable by rule and git history cannot be pruned after a push, so a recurring, permanent body
series committed to the repo would have been irreversible and would land on every clone.

The vault therefore records, per set: the date, the protocol actually used, and the **original
filenames**, which Immich searches on. Nothing else — no image bytes, no thumbnails.

**This agent can read the photos** — Keven provisioned an API key the same day, held as
`IMMICH_API_KEY` in `$HERMES_HOME/.env` and never in the vault. The album is **Body Progression**
(`9ae84ed3-bf8c-4a8c-ae94-ea96eadf21ab`). Verified end to end on 2026-12-18, not assumed: asset
search by album and by filename, `thumbnail`, `preview` and `original` all answer 200, and a
fetched preview was identified as the correct frame. So the month-to-month comparison is
mechanisable rather than his to do by eye.

**The key's reach is the whole library, not the album, and that is a property of Immich rather
than a misconfiguration.** Permissions are user-scoped; none of them restricts to an album, so a
bare `/search/metadata` returns everything in his account — the probe saw two assets from that day
that are not in the album. The album is therefore a *convention* this agent follows, not a
boundary the server enforces: **always query with `albumIds` set**, never a bare search. The only
mechanism that would enforce it is a shared link (`x-immich-share-key`), which was the alternative
offered and not taken. Worth knowing before anything is automated against this key.

#### The first set — 2026-12-18 (baseline)

Taken 08:23–08:24, bathroom, bodyweight **81.2 kg** the same morning. Files
`IMG_20261218_082300190.jpg` … `IMG_20261218_082405444.jpg` (eight, in timestamp order).

**All eight are in the album** (confirmed by a read on 2026-12-18 after he added the last one;
`assetCount` 8). Seven were there initially — `IMG_20261218_082341003.jpg` (08:23:42, fifth by
timestamp, front braced) had synced to the library but was never added to the album, and he added
it once told. The transferable point stands regardless: **"it synced" and "it is in the album" are
different facts**, and only the second is what a comparison reads — so each set's count is checked
against the album, never the library.

**The executed protocol is wider than the one written above and the wider one is now the
standard**: **four angles — front, both sides, back — in two states, relaxed and braced**, rather
than three relaxed shots. Braced photos are not a measurement of body composition (a flexed photo
measures the flex), but they are reproducible and they show where shape changed, so they are worth
keeping as a second, separate series. **Compare relaxed against relaxed and braced against
braced, never across the two**, and read both alongside the waist number.

Next set due **2027-01-18**, same place, same light, morning before eating or drinking.

### Hydration tracking — started 2026-12-07

He asked for fluid intake tracked across the day, coffee and shakes included, converted into a
water equivalent. Built into the same tool, one row per drink in `data/nutrition/hydration.csv`:

```
python3 -I /workspace/tools/nutrition.py drink water 500
python3 -I /workspace/tools/nutrition.py drinks   # the factors and their sources
python3 -I /workspace/tools/nutrition.py day      # protein and fluid against target
```

**The correction worth carrying: coffee and tea count 1:1, the same as water.** The popular idea
that they count for less is not supported by the measurements — full detail, citations and the
target band in [[Hydration tracking]]. Milk and oral rehydration solution are the drinks that
genuinely score *above* water. Target band **2000–2500 ml/day from drinks**, +500 ml on a day with
a logged session, and it is deliberately **not** scaled by bodyweight the way the protein target
is, because EFSA's water figure is flat across adult men.

Liquid cooked into food (the vly in his porridge) is **not** logged as a drink: the band is a
beverage target with the food contribution already subtracted.

## Open questions

- ~~Is the quit-smoking anniversary something he wants noted, or left alone?~~ `[since: 2026-12-04]`
  **Answered 2026-12-26: left alone. No milestones.** He chose that over monthly marks and over
  round marks only. **This is a standing instruction, not a closed data gap, so it binds future
  sessions:** the cessation date stays on record as a health fact and feeds the threshold caveat
  below, but no brief, review, journal scaffold or page may surface a dated milestone from it —
  not at six months, not at a year. The 2026-12-04 framing was that asking was "evidently not
  unwelcome"; that was right, and the answer is still no, which is why it must not be re-asked as
  the dates approach.
- ~~**Does the gym "Fit In" deserve a page?**~~ `[since: 2026-12-06]` **Answered 2026-12-25 — it
  does, and it has one: [[Fit-in Daimlerstrasse]].** He gave the street (Daimlerstrasse, Karlsruhe)
  and asked for the opening hours to be looked up, which was enough to anchor the rest. The worry
  that "a page asserting little is worse than a linked name" turned out to be unfounded for a
  different reason than expected: the venue's **equipment is evidenced by 192 logged sets** in
  `data/training/sessions.csv`, and its coarse pin steps (7 kg upper, 10 kg leg press) are already
  load-bearing for the whole progression scheme. The operator spells it **"Fit-in"**, not "Fit In".

The gym itself now has a page — [[Fit-in Daimlerstrasse]] — carrying the address, the operator's
opening hours and the equipment inventory as the training log evidences it.

Answered since, kept here only as a record of what closed: whether gym progress should be tracked
in the vault at all (yes — tracking built 2026-12-04), whether a baseline was worth recording
(yes — protocol in [[Training plan]], half captured 2026-12-05), where the monthly progress
photos are stored (Immich, not the repo — 2026-12-18), and whether the waist and resting-HR series
start (**not yet — deferred without a date, 2026-12-25**; the status note above has the
consequence, and this is not to be re-raised until he says to start).

## See also

[[About Keven]]
