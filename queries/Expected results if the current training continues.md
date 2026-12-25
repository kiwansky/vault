---
title: Expected results if the current training continues
type: query
created: 2026-12-17
updated: 2026-12-25
tags: [fitness, strength-training, hypertrophy, training-plan, tracking, prediction]
confidence: medium
---

Keven asked (2026-12-17): *"Wenn ich mein Training weiterhin so durch ziehe, welche Ergebnisse sind
zu erwarten?"* **Roughly 2–4 kg of muscle over six months if adherence reaches 3×/week — but the
current data cannot carry an extrapolation, and the two things that will actually decide the
outcome are adherence and protein, not the programme.**

This page exists to **record the expectation before the data arrives**, so a later session checks
it against the series instead of re-estimating from scratch. Same device as the hip thrust
limiter prediction on [[Training plan]].

## The data this rests on, and why it cannot be extrapolated

**Six sessions across thirteen days** (2026-12-05 → 2026-12-17), 114 sets in
`data/training/sessions.csv`, 13 bodyweight readings and 13 protein days. [[Training plan]] sets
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
overload and protein dominate. All three live measures sit below target.

### 1. Adherence — the dominant variable, currently 2.0 of 3

```
2026-W49  #..  1   under target
2026-W50  ###  3
2026-W51  ##.  2   under target (week still open at the time of writing)
average 2.0 sessions/week
```

At a sustained 2×/week the six-month expectation lands at roughly **two thirds** of the band
above. This is the largest single lever available and the cheapest to move.

### 2. Protein sits at the floor of its own band

| Week | Average | Target band | Verdict |
|---|---|---|---|
| 2026-W50 | 131 g/day (n=7) | 132–164 g | below |
| 2026-W51 | 140 g/day (n=4) | 132–165 g | in, at the low edge |

**41 of 59 meals are `guessed` or `estimated`**, and self-report errs low by construction — so the
real figure is probably under these, not over. Intake at the band floor puts hypertrophy at the low
end of the range even with adherence fixed. The target is a **daily** one regardless of whether a
session falls on that day
([[Protein target applies every day, not only on training days]]); only fluid and energy rise on a
training day.

### 3. Bodyweight is currently noise, and will become the most important number

**The series' own `trend ~+0.77 kg/week` must not be extrapolated.** Checked in code against the
13 daily readings: mean day-to-day swing **0.81 kg**, maximum **2.40 kg**. An ordinary least
squares fit over all 13 days gives **+0.86 kg/week**; over the last 7 days alone it gives
**−1.90 kg/week**. Those annualise to +20 kg and −50 kg over six months respectively, which is the
proof that neither is a trend.

What the data supports and nothing more: **mean of the first five days 81.3 kg, mean of the last
five 82.3 kg** (+1.0 kg over twelve days). At two weeks, glycogen, water and the smoking cessation
of 2026-11-14 ([[Fitness and health]]) are more plausible explanations than tissue.

**Why it becomes the key figure in four to six weeks.** Once the noise is swamped by signal, a
settled rate above roughly **+0.3–0.4 kg/week** means the surplus is outrunning the ceiling on
muscle accrual and the remainder is fat — which works directly against the stated goal of how he
looks. Read it only as a weekly average, per [[Fitness and health]].

## Checkpoints — what should be true, and when

Written now so the claims are falsifiable rather than re-derived later:

- **By 2027-01-30 (8 weeks in).** The three uncalibrated slots have taken their jumps and settled
  into their rep ranges; the remaining slots show rep gains at constant load. Adherence is the
  thing to read, not the loads. Two slots are at equipment limits where the rule prescribes a step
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
  substantially fat and the prediction's framing was wrong. **As of 2026-12-17 this is directly
  measurable rather than inferred**: the waist series moving with the weight confirms it, the
  waist staying flat refutes it.
- Rep gains continuing at constant load on the *calibrated* slots (shoulder press, latzug, seated
  row) past ~12 weeks at the lower-half rate → the mid-thirties discount was too conservative.
- Adherence holding at 3×/week with protein in band and *no* measurable change by 12 weeks → a
  reason to question the template rather than the execution.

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
  Raised by the 2026-12-20 review, which reported it as a contradiction — **and that report was
  wrong, corrected here 2026-12-22.** The review said he had "run 3.0/week for two consecutive
  weeks", which is true of W50 and W51 and *not* a contradiction of this page: `training.py report`
  still prints **average 2.0 sessions/week**, because W49 opened at 1 (the plan was four days old)
  and W52 stands at 1 with the week unfinished. The page's input and the tool's output agree
  exactly. The live question is therefore not "which number is right" but **whether 2.0 is an
  average over a ramp-up that is now finished**, and the test needs no new instrument: if W52 and
  2027-W01 both close at 3, the two-week run was the new baseline and this page's checkpoints move
  earlier; if either closes at 1 or 2, 2.0 was the honest long-run figure all along. Decided by
  looking, in two weeks — nothing to change on the page before then, and **no silent edit to the
  assumption in the meantime.**
- Does the protein shortfall reflect intake or reporting? 41 of 59 meals are soft, so the weekly
  averages may understate. A week of `tracked` or `weighed` rows would separate the two.
- Session length is still only observable from logs, never estimated — the 2026-12-17 session ran
  1 h 30 min, but on scope (a new machine ramped from zero, two stacks measured) rather than pace.

## See also

[[Training plan]] · [[Fitness and health]] · [[Resistance training evidence for beginners]] ·
[[Vegetarian nutrition for muscle gain]] · [[Bouldering]] ·
[[Protein target applies every day, not only on training days]]
