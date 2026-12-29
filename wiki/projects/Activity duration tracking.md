---
title: Activity duration tracking
type: project
created: 2026-12-10
updated: 2026-12-29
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

[[Yuvomi]] was the system of record for tasks when this was designed, so that was the first place
to look. Checked against its OpenAPI 2.98.0 on 2026-12-10: **a task could not hold a duration.**
`TaskCreateInput` carried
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

`chores.py board` prices a list of intended activities through the registry, so an overbooked day
becomes visible before it is attempted. Crucially it **separates what it priced from what it could
not**, and states that the true total is higher by an unknown amount — a partial sum presented as
a total would be worse than no estimate.

**Until 2026-12-29 it read the open tasks due today out of Yuvomi.** Retiring that store removed
the input, not the value: the pricing was always the useful half, so the names now arrive as
arguments (`chores.py board 'Bad putzen' 'Wäsche einräumen'`). What is genuinely lost is the
automatic "what is on for today" — he has to name the jobs.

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

- Will the bands narrow enough to plan with? `[since: 2026-12-10]` Deliberately unanswered; revisit
  after ~3 weeks of observations. **Status at 17 days (2026-12-27): 18 observations across 5
  activities, 2 of them plannable** — `Strength training` (n=4, 54 min–1 h 30 min) and `Dog walk`
  (n=10, 15–35 min). *(Previous reading, 12 days / 12 observations / 4 activities, 2026-12-22.)*
  **Twelve** registered activities still have **zero** observations — `Cooking` left that list on
  2026-12-23 with a single 55-minute row, and `Clean the kitchen` and all three laundry stages are
  still on it, all of which he has performed repeatedly in that window. The
  pattern is clear enough to name early: durations get logged when a *session is in progress* and
  he is asked, and never when a job is reported after the fact — so the series is sampling his
  conversations rather than his week.
- **Are the two self-reported round numbers per activity evidence, or one figure repeated?**
  `[since: 2026-12-22]` `Tidy the kitchen` now reads 20 and 20 min, but the second came from him
  picking a "same as yesterday" option, and the two 30-minute dog walks of 2026-12-22 are both
  recalled round figures. The series is accumulating self-reports that agree *because they are the
  same recollection*, which looks identical to a tight band once n reaches 3. A single clocked
  observation per activity would settle it; the alternative is to accept that these bands are
  planning hints, not measurements, and say so wherever they are printed.
- ~~**Which day does the paper recycling belong to?**~~ `[since: 2026-12-12]` **Closed undecided,
  2026-12-25: he does not remember.** Asked directly, with the board's 10th and his own recounted
  11th as the two options, the answer was *"Weiß ich nicht mehr"* — so the vault's only contested
  block has no evidence left that could settle it and is retired rather than resolved. The bullet
  stays under 2026-12-11 where his first-hand account put it, with the board's timestamp recorded
  beside it; `journal/2026-12-11.md` now carries that closure. **Not to be re-raised.** The series
  consequence is separate and survives: `Take out the paper recycling` holds no duration
  observation and will not gain one retroactively, because no minutes were ever reported for
  either candidate day.

Answered since, kept as a record of what closed (both by Keven, 2026-12-10): the two dog-blanket
jobs are **not** the same activity and were split into separate canonical names; `Laundry: wash`
means **hands-on time only**, not the machine's running time.

## See also

[[Yuvomi]] · [[Fitness and health]] · [[Hydration tracking]] · [[About Keven]]
