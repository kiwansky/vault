---
title: Protein target applies every day, not only on training days
type: query
created: 2026-12-13
updated: 2026-12-13
tags: [nutrition, protein, training, evidence, tracking]
confidence: medium
---

Keven asked (2026-12-13) whether his protein requirement is raised only on training days or
generally. **Generally — the 1.6–2.0 g/kg figure is a daily target, and there is no evidence
basis for cycling it down on rest days.**

## Why the target is per-day by construction

The number comes from **Morton et al. 2018** (BJSM meta-regression, 49 RCTs, 1,863 participants),
where the benefit plateaued at **~1.62 g/kg/day total intake** with the 95 % CI reaching
~2.2 g/kg/day — recorded in [[Vegetarian nutrition for muscle gain]]. Every trial in that pool
prescribed and measured **total daily intake averaged across all days**, training and rest alike.
So "1.6 g/kg" is a daily figure not by interpretation but by how the evidence was gathered; there
is no training-day variant of it to read off. The ISSN position stand (1.4–2.0 g/kg/day) and the
IOC consensus figure are framed the same way.

**No RCT has tested day-to-day cycling of protein against a flat intake for hypertrophy.** The
distribution literature studies *within-day* spacing, not between-day variation: Schoenfeld and
Aragon 2018 (JISSN) land on ~0.4 g/kg per meal across at least four meals to reach 1.6 g/kg/day,
and Schoenfeld et al. 2013 found no hypertrophy effect of post-training timing once total daily
protein was controlled. So the absence here is not "cycling was tried and failed" — it was never
tested, which is a weaker claim and the honest one.

## The mechanism, and where it is genuinely contested

Muscle protein synthesis stays elevated well beyond the session, so with three sessions a week
few days sit outside a post-training window. **But the tail of the time course is disputed, and
the two studies were not measuring quite the same thing:**

> **Contested (2026-12-13):** **Phillips et al. 1997** (Am J Physiol Endocrinol Metab 273:E99)
> report mixed-muscle FSR elevated **+112 % at 3 h, +65 % at 24 h and still +34 % at 48 h**, with
> net protein balance improved for up to 48 h and independent of contraction type.
> **MacDougall et al. 1995** (Can J Appl Physiol, 10.1139/h95-038) conclude the opposite for the
> tail: MPS "is more than double at 24 hrs, and thereafter declines rapidly so that at 36 hrs it
> has almost returned to baseline" — n = 6, 12 sets of 6–12 RM single-arm elbow flexion with the
> other arm as control. Chesley et al. 1992 similarly found biceps MPS raised up to 24 h.
> Unresolved, and it does not need resolving for this answer: both agree MPS is still substantially
> elevated across the whole of the day *after* a session, which is the only claim the daily target
> leans on. A small single-joint arm protocol also plausibly decays faster than the multi-joint
> machine work in [[Training plan]].

## One finding points the other way, and it is worth knowing

**Moore et al. 2024** (Appl Physiol Nutr Metab, online 2024-04-11) estimated whole-body protein
requirements by indicator amino acid oxidation on a rest day, a 10 km day and a 20 km day, and
found requirements **lower on the training days than on the rest day** — plausibly because the
remodelling of the previous day's training is what drives the demand. Training volume made no
difference between 10 km and 20 km.

Read it as a caution against the intuition, not as a prescription: **n = 7 endurance-trained male
runners**, carbohydrate-replete, IAAO — a method whose acceptance for optimal-requirement
estimation is itself not universal (noted in Schoenfeld and Aragon 2018). It does not transfer
cleanly to a resistance-training context. Its value here is that the one study to look directly
at rest-versus-training days found no elevated training-day requirement at all.

## What this means for the tracking

`nutrition.py` shows the band **every day** and recomputes it only from that week's bodyweight
average, never from training status — which is the correct behaviour on the above and needs no
change. What genuinely does move on a training day is **fluid** (+500 ml in the hydration target,
see [[Hydration tracking]]) and energy, not protein.

## Correction logged

An earlier answer in the same conversation cited the time course as a clean "24–48 h elevated"
and credited MacDougall 1995 for the 4 h and 24 h figures without saying that the same paper
reports a **return to near baseline by 36 h**. That omission made the mechanism look settled when
it is not. The conclusion is unchanged, because it rests on how the Morton trials measured intake
rather than on the MPS tail.

## Open questions

- Is his own intake actually distributed across four-plus occasions at ~0.4 g/kg, or concentrated?
  The logged rows since 2026-12-07 could answer this directly and have not been read for it.
- Does a resistance-training replication of Moore et al. 2024 exist? If one appears and agrees,
  the rest-day-is-not-lower point becomes considerably stronger than "untested".

## See also

[[Vegetarian nutrition for muscle gain]] · [[Training plan]] · [[Fitness and health]] ·
[[Hydration tracking]]
