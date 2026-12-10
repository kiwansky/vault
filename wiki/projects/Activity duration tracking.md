---
title: Activity duration tracking
type: project
created: 2026-12-10
updated: 2026-12-10
tags: [household, planning, tracking, data]
confidence: medium
---

Recording how long recurring activities actually take — chores, dog walks, errands — so a day can
be planned against evidence rather than optimism. Keven's request, 2026-12-10: *"kannst du diese
Informationen tracken und dann in Zukunft bei der Planung meines Tages beruecksichtigen wie lange
etwas ungefaehr dauert?"*

Data: `data/chores/durations.csv` (one row per performance) and `data/chores/activities.json`
(the name registry). Sole writer: `/workspace/tools/chores.py`.

## Why this is a vault series and not a Yuvomi field

[[Yuvomi]] is the system of record for tasks, so that was the first place to look. Checked against
its OpenAPI 2.98.0 on 2026-12-10: **a task cannot hold a duration.** `TaskCreateInput` carries
title, description, category, priority, dates, assignee, tags, recurrence, points, visibility,
countdown, lock, rotation, sync target, status and parent — and no duration. `GET
/tasks/completions` records *who* finished a task and *when*, never how long it took.

The API does have minute fields, and all three belong to something else:

| Field | Module | Why it is wrong here |
|---|---|---|
| `minutes_worked` | Housekeeping work-sessions | the **paid** cleaner with an hourly rate — his own chores there would corrupt billing data |
| `duration_min` | `/health/activities` | the cardio series; a dog walk is not a training segment |
| `goal_minutes` | `/health/fasting` | unrelated |

So this is one of the cases the single-source rule explicitly allows: the external system has no
column for it, and cramming it into a free-text note would destroy every computation built on it.

## The registry exists because task titles are not keys

This is the finding that shaped the design, and it came straight off his live board:

- `Spülmaschine aus- und einräumen` (id 13) and `Geschirrspülmaschine Ein und Ausräumen` (id 33)
  are **one job under two titles**.
- `Hundedecken auf der Couch frisch machen` (17) and `Hunde Decken Waschen` (32) looked like one
  job under two titles. **They are not** (Keven, 2026-12-10): they are separate activities and now
  have separate canonical names. Recording the suspicion as an open question rather than merging
  the series was what made this a one-line correction instead of unrecoverable data loss.
- `Küche aufräumen` (14, 28, 37) and `Küche putzen` (29) are **two different jobs** whose titles
  differ by one word.

Keying the series on the title alone would therefore have **split one activity into two series and
merged two activities into one**, in the same dataset. Hence canonical names plus alias lists,
matched umlaut-folded so `Küche`, `Kueche` and `kuche` all resolve — the same pattern already used
by `data/nutrition/foods.json`.

## The three gates that stop the figures lying

1. **Confidence is mandatory**, weakest first: `guessed` → `reported` → `clocked`. "08:35 to
   09:10" is a measurement; "about twenty minutes" is a recollection. Self-reported elapsed time
   is biased and not symmetrically so, and the tool refuses `clocked` unless start and end times
   are actually present. An aggregate inherits its **weakest** row's confidence.
2. **No typical figure under three observations.** A mean of one measurement has no spread and
   still renders like an answer; the tool prints `1 observation (35 min) — too few for a typical
   figure` instead, and says how many more are needed. This is the same empty-state honesty gate
   as the rest of the tracking.
3. **The band is the answer, never the midpoint.** A plan sums lows and highs separately. Where
   the ratio exceeds 2.5× the tool flags the activity as scope-dependent and says to plan the
   high end, rather than averaging the swing away.

## The payoff, and the honest doubt about it

`chores.py board` reads the open Yuvomi tasks due today and prices them through the registry, so
an overbooked day becomes visible before it is attempted. Crucially it **separates what it priced
from what it could not**, and states that the true total is higher by an unknown amount — a
partial sum presented as a total would be worse than no estimate.

First run, 2026-12-10, with one observation in the series: ten open items, four decodable but
unpriced, six titles unmapped. Most of those six (`Bei Bauhaus wegen Wandanker nachfragen`,
`Defekte Heizung melden`, `Küchenpanel montieren`) are **one-off errands rather than recurring
activities**, so they belong outside the registry — a registry of things that happen once has no
predictive value.

**The doubt worth recording: the spread may turn out too wide to plan against**, exactly as the
811 kcal energy band in [[Grundumsatz measurement KIT 2025]] is too wide to be a target. The
difference is that collecting these costs nothing — he reports a time, one command stores it — and
two or three weeks of data answers the question by itself. If the bands stay narrow, the planning
figure is real; if they do not, the finding is that these jobs are scope-dominated, which is
itself worth knowing.

## Open questions

- Will the bands narrow enough to plan with? Deliberately unanswered; revisit after ~3 weeks of
  observations.

Answered since, kept as a record of what closed (both by Keven, 2026-12-10): the two dog-blanket
jobs are **not** the same activity and were split into separate canonical names; `Laundry: wash`
means **hands-on time only**, not the machine's running time.

## See also

[[Yuvomi]] · [[Fitness and health]] · [[Hydration tracking]] · [[About Keven]]
