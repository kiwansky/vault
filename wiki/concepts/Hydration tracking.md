---
title: Hydration tracking
type: concept
created: 2026-12-07
updated: 2026-12-29
tags: [hydration, nutrition, tracking, self-report, evidence]
confidence: high
---

How Keven's fluid intake is tracked, why the "water equivalent" factors are almost all 1.0, and
what question the series is actually able to answer.

The numbers live in `data/nutrition/hydration.csv` (one row per drink) and the model in
`data/nutrition/hydration_plan.json` (factors, target band, sources). Both are written only by
`python3 -I /workspace/tools/nutrition.py`. This page is the narrative; the JSON is what the tool
reads, and the two mirror each other.

## What Keven asked for, and the one correction

He asked (2026-12-07) for fluid tracking across the day that counts coffee and shakes too,
converted into a water equivalent, so he can see whether he drinks enough.

The structure of that request is exactly right, and it already has a name in the literature — the
**beverage hydration index** (BHI). The coefficients are the part popular belief gets wrong:

> **Coffee and tea count 1:1, the same as water.** The idea that they count for less, or not at
> all, is not supported by the measurements.

- **Maughan et al. 2016**, *Am J Clin Nutr* 103:717–23, the study that defined the BHI: 72
  euhydrated fasted men, 1 L per drink, 4 h urine collection, index expressed at 2 h relative to
  still water. Coffee, hot tea, iced tea, cola, diet cola, lager, orange juice, sparkling water
  and a sports drink all produced cumulative urine output **not different from still water**.
  Full-fat milk (1.50), skimmed milk (1.58) and an oral rehydration solution (1.54) retained
  significantly **more** fluid than water.
- **Killer et al. 2014**, *PLoS ONE* 9(1):e84154: 50 habitual male coffee drinkers, 4 × 200 ml of
  coffee a day (4 mg/kg caffeine) against the same volume of water, three days, free-living. No
  difference in body mass, urine volume, urine specific gravity or total body water.

Caffeine *is* a mild diuretic in an acute high dose. That mechanism simply does not survive into
net daily fluid balance for someone who drinks coffee habitually — which is the real lesson, and a
good example of a true mechanism implying a false outcome. Had the tracker encoded coffee at 0.5,
it would have manufactured a deficit that is not there and had him chasing it.

So the factor column earns its place for a narrower set of cases than he expected: milk and ORS
above 1.0, higher-ABV alcohol plausibly below it, everything else at 1.0.

## What is deliberately not counted

**Liquid that goes into food is not a drink.** The 125 ml of vly Barista cooked into his porridge
is food moisture, and the target below is a *beverage* target with the food contribution already
subtracted. Logging cooking liquid as a drink would double-count it.

## The target band

From `hydration_plan.json`: **2000–2500 ml/day from drinks**, plus **500 ml on a day that has a
logged training session or cardio segment** (never stored, always derived at read time). Both
halves come from vault CSVs — the strength session from `data/training/sessions.csv`, the cardio
segment from `data/training/cardio.csv`. **From 2026-12-09 to 2026-12-29 the cardio half lived in
[[Yuvomi]]**, which made the allowance depend on a network call: `nutrition.py` then refused the
whole answer with exit 4 rather than quietly dropping the cardio half and computing a target
500 ml too low. That refusal path is gone with the dependency — a local file has no unreachable
state — but the rule it enforced stands: never compute a target from a series you could not read.

The floor comes from EFSA's *Scientific Opinion on Dietary Reference Values for water* (EFSA
Journal 2010;8(3):1459): adequate intake for an adult man is **2.5 L/day of total water including
food moisture**, food contributes 20–30 %, so beverages are ~2.0 L. It applies only at moderate
ambient temperature and moderate activity, and explicitly excludes exercise losses.

Three honest caveats, all of which the tool prints inline rather than burying here:

- An adequate intake is a **population** figure, not a requirement for one man on one day.
- The **training-day allowance of 500 ml is the weakest number in the model.** Sweat rates in the
  literature span 0.5–2.0 L/h and his has never been measured.
- The upper flags are real too: renal clearance is ~0.7–1.0 L/h, so a single very large drink is
  largely passed through rather than retained, and 4 L/day is the 95th percentile of observed male
  intake.

**The target is not scaled by bodyweight, and this differs on purpose from the protein target in
the same tool.** Protein scales with mass because the evidence does; EFSA's water figure is flat
across adult men, so scaling it per kg would dress a practitioner heuristic up as the authority's
number. The 30–35 ml/kg heuristic is kept in the JSON as a cross-check only — at his weight it
yields roughly 1.7–2.3 L from beverages, which brackets the 2.0 L floor and is why the band is
set where it is.

## Why the factor is applied at read time

A row stores the drink and the volume, never the water equivalent. The factor is looked up from
the registry when the series is read, so **updating the evidence reclassifies the whole history in
one edit** rather than leaving old rows computed against a superseded constant. A drink that is
not in the registry contributes **zero** and is named as such in every view — counting it as water
would be the silent guess the design exists to prevent.

A per-row `factor_override` column exists for one-offs, and `nutrition.py drinks` lists every
factor with its source and whether it was measured.

## What this series can and cannot answer

It answers **"roughly enough, or nowhere near?"** — a near-binary question, which is why
estimates suffice and why no scale or measuring jug is needed. It cannot answer how hydrated he
actually is; that would need urine osmolality or specific gravity, which is not worth the friction
for the question being asked.

Its second, less obvious use is **distribution**. A day's total hides its shape, and the shape is
usually the real problem: 2 L drunk between 19:00 and 23:00 is a broken night rather than good
hydration. Every row carries a time, and the tool reports the spread, the longest gap, and the
share taken after 18:00.

### A drink can be a period, not a moment (2026-12-09)

Keven's observation, and his design: he mostly does **not** log drinks as he has them, so what
arrives is a day total — "900 ml of Holy Energy across the day". A single clock time then claims
the whole volume landed in one instant, and because that time is when he *reported* it, the
distribution readings came out actively false rather than merely vague. On 2026-12-09 the tool
said *59 % after 18:00* and *longest gap ~8 h* about a drink he had spread from morning to night.

So `hydration.csv` carries an optional **`time_end`**. Empty means a moment, which is the old
behaviour unchanged; present means the period he drank it over, and the derived readings spread
the volume **evenly** across it.

```
nutrition.py drink energydrink 900 --from 09:00 --to 22:00
nutrition.py amend --series hydration --slot 3 --time 09:00 --time-end 22:00
```

Three consequences worth keeping:

- **Even spreading is a model, not an observation** — he does not sip at a constant rate. It is
  still the right trade, because a point stamp is *also* a model and a strictly false one: a
  window is weakly true where a point is strongly wrong. Every reading built on a window says so
  inline, and the page's own honesty rule applies — the figure is labelled, not quietly improved.
- **Nothing is written back into the row.** The interpolation happens at read time, exactly like
  the hydration factors, so a better model later reclassifies the whole history in one edit.
  Splitting an aggregate into plausible per-serving rows was rejected outright: those would be
  fabricated observations, which the series must never hold.
- **The bolus warning became a rate check.** "Over 1000 ml in one go" is a claim about *rate*, so
  applying it to a period's total would warn about a gulp he explicitly said he did not take. A
  windowed row is now flagged only when its implied ml/hour exceeds renal clearance — which also
  catches the genuinely fast case (1.2 L in half an hour) that the old threshold missed entirely.

This is also the answer to the revisit below: the distribution signal is the series' main
non-obvious value, and with point stamps on aggregates it did not work at all.

## How volumes get reported

Keven's convention (2026-12-07): **he states the volume directly when he knows it; the mug and
glass sizes he uses habitually will be measured once and recorded here**, so the recurring drinks
stop being guessed.

Until those are captured, a drink whose volume he did not state is logged as `guessed` with the
assumed figure spelled out in the row's `note`, so one `amend` fixes it rather than the whole row
having to be re-derived. The first row of the series is exactly that case: a breakfast coffee
assumed at one standard mug of 250 ml.

```
nutrition.py amend --series hydration --date 2026-12-07 --drink coffee --volume-ml <real> \
  --confidence measured
```

## Revisit

**After 2–3 weeks, re-read this against the actual rows** (trigger recorded in the JSON). A
self-reported series answers a binary question, and once he knows his own typical day it mostly
measures his estimating error rather than any change. At that point either keep it for the
distribution signal alone, or stop — a tracker that runs forever gets trusted more the longer it
runs, which is backwards.

## Open questions

- **His usual mug and glass sizes.** `[since: 2026-12-07]` He said on 2026-12-07 he will measure
  and record them; until then recurring drinks are logged as `guessed` with the assumption in the
  row note. This is the one answer that removes most of the series' softness, so it stays open
  until the figures land here. Other volumes he states directly, so they need no defaults.
  **Chased 2026-12-25: still not measured** — eighteen days on, so this is not an oversight but a
  task that keeps losing to everything else. The honest reading is that **asking again will not
  produce it**; it needs a measuring jug in his hand, not another prompt. Two ways out if it stays
  open: accept `guessed` permanently and say so wherever a hydration total is printed, or have him
  measure once, next time he is in the kitchen with the jug already out. Not re-raised as a
  question until then.
- Does he want a hydration card on the `/vault` dashboard, or is the chat echo after each drink
  enough?
- Whether a plant-milk BHI ever appears. The `shake` factor is held at 1.0 rather than borrowing
  dairy milk's 1.5, which under-counts on purpose.

## See also

[[Fitness and health]] · [[Vegetarian nutrition for muscle gain]] · [[Training plan]] ·
[[Vault dashboard]]
