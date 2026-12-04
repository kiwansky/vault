---
title: Fitness and health
type: area
created: 2026-12-03
updated: 2026-12-03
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
- **Data:** `data/training/sessions.csv` (one row per set) and
  `data/training/bodyweight.csv`. Core metrics only, by his choice: weight × reps × RPE per set,
  plus bodyweight. No sleep/soreness/photo tracking — deliberately excluded to keep the habit
  cheap.
- **Analysis:** `training.py report` gives estimated 1RM per lift over time, adherence against
  the 3×/week target, and flags lifts that have stalled.
- **Reading bodyweight:** always via the weekly average. Single weigh-ins swing 1–2 kg on water
  and food.

### Baseline — NOT YET CAPTURED

He did not have the numbers to hand on 2026-12-04 and asked to supply them later. **Ask for these
when he next trains or weighs in** (and do not estimate any of them):

- current bodyweight
- the exercises he is currently doing, with working weight × reps
- session length, and whether he follows any plan at the moment
- any injuries, pain or limitations that should constrain exercise selection
- which gym in Karlsruhe, and the machines available (see the equipment registry in
  [[Training plan]])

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

## Open questions

- Does he want gym sessions and progress tracked in the vault, or is that handled elsewhere?
- Any current programme or lifts worth recording a baseline for?
- Is the quit-smoking anniversary something he wants noted, or left alone?

## See also

[[About Keven]]
