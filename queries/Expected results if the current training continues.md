---
title: Expected results if the current training continues
type: query
created: 2026-12-17
updated: 2026-12-26
tags: [fitness, strength-training, hypertrophy, training-plan, tracking, prediction]
confidence: medium
---

Keven asked (2026-12-17): *"Wenn ich mein Training weiterhin so durch ziehe, welche Ergebnisse sind
zu erwarten?"* **Roughly 2–4 kg of muscle over six months if adherence reaches 3×/week — but the
current data cannot carry an extrapolation, and the two things that will actually decide the
outcome are adherence and protein, not the programme.**

**Revised 2026-12-26, at his request, and the revision is two-sided rather than an upgrade.**
Adherence has run at target for three consecutive weeks, which removes the discount this page
applied to the band — but bodyweight has been **flat for those same three weeks** and protein closed
below band in two of three, so the energy surplus the 0.5–1 kg/month figure assumes is not present.
**The limiter has moved from adherence to intake.** The band itself does not move; what moves is
which variable decides where inside it he lands, and the honest reading is now its **lower half**
until weight starts rising. See the three sections below, each re-derived from the series today.

This page exists to **record the expectation before the data arrives**, so a later session checks
it against the series instead of re-estimating from scratch. Same device as the hip thrust
limiter prediction on [[Training plan]].

## The data this rests on, and why it cannot be extrapolated

**Six sessions across thirteen days** (2026-12-05 → 2026-12-17), 114 sets in
`data/training/sessions.csv`, 13 bodyweight readings and 13 protein days. **As of 2026-12-26 that
basis is 10 sessions over 21 days, 192 sets, 21 bodyweight readings and 22 protein days** — still
inside the three-to-four-week gate below, but no longer the span the figures in this section were
computed from. [[Training plan]] sets
its own gate on this: *"no progress claims for the first 3–4 weeks"*, because early numbers rise
partly from genuine adaptation and partly from effort calibration improving, and **both look
identical in the data**.

That gate is not satisfied yet, so everything below is either a reading of mechanism or an
expectation with its reasoning attached — not a measurement.

## What is already genuine adaptation

The honest signal at this stage is **more reps at an unchanged load with the final set at a real
limit** (`failure` or `form`, never `choice`). Three slots show it:

| Lift | 2026-12-07 | 2026-12-13 | 2026-12-17 | Stop reason |
|---|---|---|---|---|
| Shoulder Press (20 kg, plate weight, both sides) | 5 / 5 / 4 | 6 / 6 / 5 | **8 / 8 / 7** | `failure` |
| MTS Latzug (30 kg **per side**) | 5 / 10 / 10 | 10 / 10 / 8 | **10 / 10 / 12** | `failure` |
| Leg Curl, standing (20 kg **per leg**) | 8 @ 25, then 10 / 12 | 13 / 12 / 12 | **15 / 15 / 16** | `form` |

**The shoulder press is the strongest single finding in the series.** Every set gained two reps at
an unchanged load, and it ran **sixth of seven** on 2026-12-17 (the machine was occupied at its
rotation point) where 2026-12-13 had it second — so the comparison runs *against* those rows, not
in their favour. This is also the slot flagged since 2026-12-07 as the clearest case of *push
finishes near failure*: the pattern holds and the ceiling moved, the same limit now arriving three
reps later.

## What is not adaptation, and will look like it

Three slots are about to take large load jumps that are **calibration catching up**, not strength
arriving:

| Slot | Last AMRAP | Range | Next prescription |
|---|---|---|---|
| Leg Press | 23 reps @ 80 kg | 5–8 | 100 kg (staged) |
| Hip Thrust Machine | 12 reps @ 75 kg | 5–8 | 90 kg (a test, see below) |
| Face Pull | 21 reps @ 12.5 kg | 12–15 | 15 kg |

Each of those was a load that had never been tested against a limit, which is exactly the blind
spot the `stop_reason` column was added for on 2026-12-15. **Expect the loads on these three to
rise fast over the next few sessions and to mean almost nothing about him.**

**The e1RM column overstates it further and should not be quoted.** The ~141 kg reported for the
leg press is Epley applied to a 23-rep set, where the formula holds to roughly 12 — arithmetic, not
a measurement. Same for the hip thrust, whose belt-and-lever ratio is unknown.

## The expectation, and what it is based on

[[Resistance training evidence for beginners]] gives **~0.5–1 kg of muscle per month, decaying** —
fastest at the start, slowing across the first year — and notes that increasing age reduces
supplementation efficacy (Morton et al. 2018), so his **mid-thirties** places him in the **lower
half** of published novice ranges.

→ **Roughly 2–4 kg of lean mass by 2027-06-05** (six months from the first session), conditional on
adherence reaching target. Not a reason to expect little: novice adaptation is the fastest
adaptation available.

**One qualifier the generic figure misses.** Per [[Bouldering]], this is a change of modality
rather than the start of training — three to four years at ~3×/week means his back and arms already
carry capacity and only the external load is new. So visible change should arrive **first in legs,
shoulders and chest**, and his pulling numbers will keep flattering him relative to his pressing.
The prediction that separates the two standing hypotheses is whether the pull loads climb
disproportionately over months; that remains unsettled and is not re-argued here.

**Confirmed 2026-12-25, and it moves the qualifier the favourable way:** it was climbing only, with
no weight training alongside, so the legs-and-pressing side of this projection starts from
genuinely **untrained** rather than detrained. That is the faster of the two starting points, and it
removes the one reading under which the 2–4 kg figure would have been optimistic for those lifts.

## The three variables that actually decide the outcome

The evidence base is explicit that programme choice is **second-order**: adherence, progressive
overload and protein dominate. **On 2026-12-17 all three live measures sat below target; as of
2026-12-26 that is no longer true, and the three have separated** — adherence is at target, protein
is oscillating around its band, and bodyweight has gone flat, which is the one nobody predicted.

### 1. Adherence — no longer the limiter, three weeks at target

```
2026-W49  #..  1   under target (the plan was four days old)
2026-W50  ###  3
2026-W51  ###  3
2026-W52  ###  3   (Mon 12-21, Wed 12-23, Fri 12-25 — one day of the week still to run)
average 2.5 sessions/week
```

**Corrected 2026-12-26.** This section read *"currently 2.0 of 3"* with W51 at 2 and the average at
2.0; both were true when written and both are now stale. W51 closed at 3 rather than 2, W52 has
three sessions logged, and `training.py report` prints **2.5**, which is the ramp-up week W49 still
dragging a four-week mean down. **The figure that matters for a projection is not the mean but the
run: three consecutive complete weeks at target, 2026-W50 through 2026-W52.**

**So the two-thirds discount this page applied is withdrawn.** At a sustained 3×/week the full
2–4 kg band is the right frame — the condition the band was always stated as conditional on is being
met in practice.

**He trained through Christmas** (12-23 and 12-25), which is the strongest adherence evidence in the
series so far: the holiday fortnight is exactly where a 3×/week habit normally breaks, and it did
not.

**The page's own test is HALF satisfied, and must not be reported as passed.** The open question
below sets it as *"if W52 and 2027-W01 both close at 3"*. W52 holds three sessions with only
2026-12-27 left to run, so it can no longer fall below 3 — that half is settled. **2027-W01 has not
happened** (it closes 2027-01-03), so the question of whether 3×/week is the new baseline or a good
fortnight is still open on its own stated terms, and nothing here anticipates it.

### 2. Protein sits at the floor of its own band

| Week | Average | Target band | Verdict |
|---|---|---|---|
| 2026-W50 | 131 g/day (n=7) | 132–164 g | below (1.59 g/kg) |
| 2026-W51 | **149 g/day (n=7)** | 131–164 g | **in target** (1.81 g/kg) |
| 2026-W52 | **125 g/day (n=6)** | 132–164 g | **below** (1.53 g/kg) |

**Updated 2026-12-26.** W51 was listed here at 140 g on four days and closed at **149 on seven**, so
it is comfortably in band rather than "at the low edge" — that row was mid-week when written. W52
then fell **below**, driven by the holiday: 106 g on 12-24 and 93 g on 12-25, against a 196 g day on
12-23. So the pattern over three complete weeks is **below, in, below** — oscillating around the band
rather than sitting at its floor, which is a different and slightly better picture than this section
originally described, and still not an in-band average.

**67 of 101 meals are `guessed` or `estimated`** (17 guessed, 50 estimated, **34 tracked**), and
self-report errs low by construction — so the real figure is probably under these, not over. The
tracked share has improved from 31 % to 34 % as the food registry has filled in, which is the only
mechanism by which these averages get more trustworthy.

**An average oscillating around the band still puts hypertrophy at the low end of the range, even
with adherence fixed** — and as of this revision it is the *surviving* intake problem rather than one
of two, since adherence has closed. The target is a **daily** one regardless of whether a
session falls on that day
([[Protein target applies every day, not only on training days]]); only fluid and energy rise on a
training day.

### 3. Bodyweight has gone FLAT, and that is this revision's real finding

**It is now four weeks in — the window this section nominated — and the answer is the opposite of
the risk it flagged.** Weekly averages over 21 readings:

```
2026-W49  80.90 kg  (n=2)
2026-W50  82.20 kg  (n=7)
2026-W51  82.07 kg  (n=7)
2026-W52  82.22 kg  (n=5)
```

**The three post-ramp weeks span 0.15 kg.** That is flat to within the resolution of a bathroom
scale, across three weeks of weekly means each built from five to seven readings, so it is not the
day-to-day noise this section was written about — averaging n=5–7 is precisely what removes that
(mean day-to-day swing is 0.63 kg, max 2.40 kg).

**The whole of the printed `trend ~+0.44 kg/week` is the W49→W50 step of +1.30 kg**, which is the
water-and-glycogen jump this page itself predicted at two weeks. Strip that one step and the series
has not moved since. Fits confirm it rather than contradict it: OLS over all 21 daily readings gives
**+0.22 kg/week**, over the last 14 **−0.12**, over the last 7 **+0.97** — still not a trend at daily
grain, which is why the weekly means above are the only honest read.

**What flat weight means for the projection, stated plainly: there is no energy surplus.** Flat
bodyweight *is* maintenance, by definition of energy balance. The **0.5–1 kg/month** figure this
page's band rests on comes from novice studies that assume a surplus, so at maintenance it does not
transfer at face value. What remains available is **recomposition** — gaining muscle while losing
fat at stable weight — which is real for a genuine novice and is better supported here than it would
usually be, because 2026-12-25 confirmed his legs and pressing start from **untrained** rather than
detrained. But it is the slower route, which is why the band's **lower half (≈2 kg)** is now the
live reading rather than its middle.

**The risk this section named has not materialised, and the mirror risk has appeared.** It warned
that a settled rate above **+0.3–0.4 kg/week** would mean fat gain outrunning muscle accrual. The
settled rate is ~**0.0**. So nothing needs correcting in the direction of eating less; the live
question is whether he is eating **enough** to support the goal, which is the same finding the
protein section reaches from the other side. Read it only as a weekly average, per
[[Fitness and health]].

## Checkpoints — what should be true, and when

Written now so the claims are falsifiable rather than re-derived later:

- **By 2027-01-30 (8 weeks in).** The three uncalibrated slots have taken their jumps and settled
  into their rep ranges; the remaining slots show rep gains at constant load. **Revised 2026-12-26:
  adherence was named here as the thing to read; read the weekly bodyweight average and the protein
  averages instead.** Adherence is at target and is no longer the open variable, whereas whether the
  flat weight above persists is exactly what the 8-week mark now decides.
  Two slots are at equipment limits where the rule prescribes a step
  the machine cannot take — leg curl (+25 % the only step) and lateral raise (+20 %) — and the
  recorded answer is to extend the rep range, not to jump.
- **2027-01-30 → 2027-02-27 (8–12 weeks).** [[Training plan]] prescribes a full template
  reassessment in this window: if progress has stalled with recovery fine, add 2–4 sets per muscle
  per week, not ten.
- **By 2027-02-27 (12 weeks).** Earliest point at which visible change is a reasonable expectation.
- **By 2027-06-05 (6 months).** The 2–4 kg claim above becomes checkable — against the weekly
  bodyweight average read alongside adherence and the protein averages, since no body-composition
  measurement exists in this vault and none is planned.

## What would falsify this page

- Bodyweight settling well above +0.4 kg/week while the strength rows flatten → the gain is
  substantially fat and the prediction's framing was wrong. **The 2026-12-17 note here said this is
  "directly measurable rather than inferred" via the waist series; corrected 2026-12-26 — that
  instrument was deferred on 12-25 and has never taken a reading** (see the open question below), so
  this condition is currently *not* measurable, only inferable from weight and the monthly photos.
  It also matters less than it did: at ~0.0 kg/week the condition is nowhere near firing.
- Rep gains continuing at constant load on the *calibrated* slots (shoulder press, latzug, seated
  row) past ~12 weeks at the lower-half rate → the mid-thirties discount was too conservative.
- Adherence holding at 3×/week with protein in band and *no* measurable change by 12 weeks → a
  reason to question the template rather than the execution.
- **Added 2026-12-26: bodyweight staying flat for another four to six weeks while protein sits in
  band and the strength rows keep climbing → the 2–4 kg band is wrong at its top end**, and the
  honest projection becomes a recomposition figure (strength and shape changing at a stable weight)
  rather than a mass figure. This is now the most likely way this page turns out to have been
  optimistic, and it is checkable from the series that already exists.

## Open questions

- ~~**No body-composition measurement exists**, so "2–4 kg of muscle" can never be directly
  verified here~~ — **CLOSED 2026-12-17, the same day.** Raising it produced the fix: **weekly
  waist circumference** and **monthly progress photos** were added, which together with the
  bodyweight series separate muscle from fat well enough to check this page's claim. Weight rising
  with the waist flat is the predicted outcome; both rising falsifies it. **Weekly resting HR**
  was added alongside, against the 78 bpm on file from
  [[Leistungsdiagnostik KIT IfSS 2025]]. Protocol and tooling: [[Fitness and health]].
  The 6-month checkpoint below is therefore now verifiable rather than merely inferable.
- **Partly re-opened 2026-12-25: two of those three instruments are deferred, not running.** Asked
  whether the waist and resting-HR series should start or be dropped, Keven chose neither —
  *"aktuell nicht, fangen wir später an"* — so the tooling exists and no reading has been taken.
  Verification currently rests on **bodyweight plus the monthly progress photos**, whose baseline
  set was taken 2026-12-18 and which are running as designed. The photos show *where* shape changed
  but yield no number, so the falsification test stated above — weight rising with the waist flat
  against both rising — **cannot be evaluated at all until the waist series starts**. Four weekly
  readings are needed before any direction prints, so the earliest verdict is four weeks after
  whenever he picks it up. The deferral is recorded on [[Fitness and health]] and is not to be
  re-raised until he says to start.
- **Is this page's 2.0 sessions/week input stale, or still the right figure?** `[since: 2026-12-20]`
  **PARTLY ANSWERED 2026-12-26, on his instruction to correct the projection: the input was stale as
  a FACT and the question behind it is still open.** `training.py report` now prints **2.5**, not
  2.0, and W51 closed at 3 rather than the 2 recorded below — so the paragraph's claim that "the
  page's input and the tool's output agree exactly" stopped being true once W51 and W52 closed. That
  much is arithmetic and has been corrected in the adherence section. **The judgement the item
  actually asks for is NOT settled**: W52 is now safe at 3, but 2027-W01 has not run, so whether
  3×/week is the baseline or a fortnight remains decidable only by looking, on 2027-01-03. **The
  no-silent-edit rule was honoured** — this edit is on his explicit request and says in the section
  itself which half is settled.
  The original reasoning, kept verbatim because it is what drew the distinction — **every present
  tense in it is as of 2026-12-22 and three of its claims are now false** (the tool no longer prints
  2.0, W52 did not stand at 1, and input and output no longer agree):

  > Raised by the 2026-12-20 review, which reported it as a contradiction — **and that report was
  > wrong, corrected here 2026-12-22.** The review said he had "run 3.0/week for two consecutive
  > weeks", which is true of W50 and W51 and *not* a contradiction of this page: `training.py report`
  > still prints **average 2.0 sessions/week**, because W49 opened at 1 (the plan was four days old)
  > and W52 stands at 1 with the week unfinished. The page's input and the tool's output agree
  > exactly. The live question is therefore not "which number is right" but **whether 2.0 is an
  > average over a ramp-up that is now finished**, and the test needs no new instrument: if W52 and
  > 2027-W01 both close at 3, the two-week run was the new baseline and this page's checkpoints move
  > earlier; if either closes at 1 or 2, 2.0 was the honest long-run figure all along. Decided by
  > looking, in two weeks — nothing to change on the page before then, and **no silent edit to the
  > assumption in the meantime.**
- Does the protein shortfall reflect intake or reporting? **67 of 101 meals are soft** (updated
  2026-12-26 from 41 of 59), so the weekly averages may understate. A week of `tracked` or `weighed`
  rows would separate the two — **and this is now the highest-value open question on the page**,
  because with adherence closed and bodyweight flat, intake is the variable the projection turns on
  and it is the one measured worst.
- Session length is still only observable from logs, never estimated — the 2026-12-17 session ran
  1 h 30 min, but on scope (a new machine ramped from zero, two stacks measured) rather than pace.

## See also

[[Training plan]] · [[Fitness and health]] · [[Resistance training evidence for beginners]] ·
[[Vegetarian nutrition for muscle gain]] · [[Bouldering]] ·
[[Protein target applies every day, not only on training days]]
