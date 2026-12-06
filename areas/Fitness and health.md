---
title: Fitness and health
type: area
created: 2026-12-03
updated: 2026-12-06
tags: [health, fitness, gym, smoking-cessation, vegetarian]
confidence: high
---

Keven's health and fitness, as of 2026-12.

## Quit smoking — 2026-11-14

Stopped smoking on **14 November 2026**. Milestones worth acknowledging rather than nagging
about: 1 month (2026-12-14), 3 months (2027-02-14), 6 months (2027-05-14), 1 year (2027-11-14).

## Gym

Started going to the gym around the same time as quitting. Target: **3 sessions per week**,
on **Monday / Wednesday / Friday** (confirmed 2026-12-04). Goals: build muscle and general
fitness.

### Tracking (set up 2026-12-04)

Decided approach: structured data in CSV, narrative in the wiki.

- **Capture:** Keven messages his sets from the gym; the assistant appends them with
  `python3 -I /workspace/tools/training.py log …`. Only the server writes the files, so a
  phone-side clone can never cause a git conflict. His idea, and a better one than logging into
  markdown by hand.
- **Data:** `data/training/sessions.csv` (one row per set), `data/training/bodyweight.csv`, and
  `data/training/cardio.csv` (one row per cardio segment, added 2026-12-05). Core metrics only, by
  his choice: weight × reps × RPE per set, plus bodyweight. No sleep/soreness/photo tracking —
  deliberately excluded to keep the habit cheap.
- **Analysis:** `training.py report` gives estimated 1RM per lift over time, adherence against
  the 3×/week target, and flags lifts that have stalled.
- **Corrections:** `training.py amend` fixes rows already written, with the same validation as
  writing them. Numbers arrive late; hand-editing the CSV is not the way.
- **Reading bodyweight:** always via the weekly average. Single weigh-ins swing 1–2 kg on water
  and food.

**Membership signed 2026-12-05**, on site at the gym on the day of the first session. Which gym
it is is still unrecorded (see below).

### Baseline — half captured (2026-12-05)

**First session done 2026-12-05**, a Saturday rather than the planned Monday. Workout A's six
slots all have a machine, a setting and a working load; bodyweight recorded at **80.7 kg**.
Workout B has never been run, so six movement patterns are still unmeasured — that is the rest of
the baseline.

Also now known, from [[Leistungsdiagnostik KIT IfSS 2025]]: a treadmill lactate test from
2025-09-09 gives his **aerobic threshold at HR 130 and anaerobic threshold at HR 155**, which is
what the cardio prescription is built on. It predates the cessation, so read it as a floor.

Still outstanding, and still not to be estimated:

- session length
- any injuries, pain or limitations that should constrain exercise selection
- which gym in Karlsruhe (machines are Hammer Strength, Gym 80 and cables; see the equipment
  registry in [[Training plan]])

The protocol for capturing all of this is written up under "Capturing the baseline" in
[[Training plan]] — it takes one full A/B rotation, i.e. the first two sessions.

Until this exists there is no baseline, so early progress claims cannot be made.

### Programme

**[[Training plan]]** — a generic full-body A/B template, 3×/week (Mon/Wed/Fri), chosen
2026-12-04 over a named routine so it can be matched to his gym's equipment. Double progression,
1–3 RIR, reactive deloads only. Not yet started: starting loads need the baseline above.

Evidence behind it: [[Resistance training evidence for beginners]] and
[[Vegetarian nutrition for muscle gain]]. The headline from that research is worth repeating:
programme choice is a *second-order* variable for a novice — adherence, progressive overload and
protein intake dominate.

**Form coaching: declined.** He initially agreed it was a gap, then decided against it
(2026-12-04) — no trainer search wanted. The evidence case is recorded in [[Training plan]];
raise it again only if the log shows technique trouble or pain.

## Diet

**Vegetarian.** Relevant to the muscle-building goal: protein intake needs more deliberate
planning on a vegetarian diet than an omnivorous one, and B12, iron, zinc and creatine are the
usual things to watch. Mention only if he asks or it's clearly useful — he hasn't asked for
nutrition coaching.

Any recipe or meal suggestions must be vegetarian.

### Protein tracking — started 2026-12-05

He asked to report a rough daily protein total so it could be recorded, and decided to try it
properly rather than casually. **Capture is per MEAL, not per day** (changed the same day, at his
request): he reports what he ate as he eats it, so

```
python3 -I /workspace/tools/nutrition.py meal breakfast 33 --items "…"
python3 -I /workspace/tools/nutrition.py day          # running total against target
```

writes one row per meal to `data/nutrition/protein.csv` and sums the day on read. A day total
could only be written once the day was over, which meant either waiting until bedtime or filing a
number the next meal made wrong. Every report is now saved the moment it arrives, and the running
total against target comes back after each one. Shown on the dashboard alongside training.

**Target: 1.6–2.0 g/kg/day**, upper half preferred because much of his intake comes from legumes
and grains rather than dairy and eggs ([[Vegetarian nutrition for muscle gain]]). At 80.7 kg that
is **129–161 g/day**. The target is **recomputed weekly from his bodyweight average** rather than
stored, since the bodyweight is moving.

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
- **Time-boxed by intent.** Two to three weeks should answer the question; after that he will
  know his typical days well enough to steer without logging. Revisit rather than letting it run
  indefinitely — a long series of guessed numbers mostly measures his estimating error.

Distribution matters too: ~30–40 g per eating occasion across 3–4 occasions beats the same total
concentrated at dinner, and a thin breakfast is the common vegetarian pattern. The tool flags
occasions under 20 g when he reports the breakdown.

## Open questions

- Does he want gym sessions and progress tracked in the vault, or is that handled elsewhere?
- Any current programme or lifts worth recording a baseline for?
- Is the quit-smoking anniversary something he wants noted, or left alone?

## See also

[[About Keven]]
