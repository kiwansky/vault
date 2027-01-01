---
title: Training plan
type: area
created: 2026-12-04
updated: 2027-01-01
tags: [fitness, strength-training, hypertrophy, training-plan]
sources: [raw/clippings/2026-12-04-research-resistance-training.json]
confidence: high
---

Keven's training programme: a **generic full-body A/B template**, 3×/week. Chosen 2026-12-04 over
a named routine so it can be adapted to the equipment he actually has and the lifts he can
actually perform, rather than inherited wholesale.

Evidence base and the reasoning behind every choice here:
[[Resistance training evidence for beginners]]. Nutrition:
[[Vegetarian nutrition for muscle gain]]. Context: [[Fitness and health]].

The protein band the tracker renders is **per day regardless of whether a session falls on it**,
and the reasoning is in
[[Protein target applies every day, not only on training days]]. Only fluid and energy rise on a
training day.

**What this plan is expected to produce, recorded before the data can say:**
[[Expected results if the current training continues]] (2026-12-17) — ~2–4 kg of muscle over six
months conditional on adherence reaching 3×/week, with dated checkpoints, the slots whose coming
load jumps are calibration rather than strength, and the observations that would falsify it.

`confidence: high` as of 2026-12-07 — the template is sound and grounded, **and the baseline is
now complete**: both halves of the rotation have been run and every one of the fourteen slots has
a named machine, a recorded setting and a logged working load. What remains uncertain is no longer
the plan but his effort calibration (see below), which only accumulating sessions can fix.

## Status: baseline complete — A 2026-12-05, B 2026-12-07

**The baseline is captured.** Workout B ran on Monday 2026-12-07, filling all seven B slots with a
machine, a setting and a working load; `plan.json` has `baseline_captured: true` and the equipment
registry below is complete. Both halves of the first rotation are now on file in
`data/training/sessions.csv`, and from here the plan is executed rather than established.

Workout B's baseline, as logged:

| Pattern | Machine | Baseline | Sets logged | Next session |
|---|---|---|---|---|
| Hinge | Pull Through (Cable), knee height | 26.25 kg | 5 / 8 / 12 | **retired after 2026-12-13 — re-baseline, see below** |
| Vertical push | Shoulder Press (Hammer Strength), seat 3 | 20 kg *(plate weight)* | 5 / 5 / 4 | hold 20 kg until 3 × 8 |
| Vertical pull | ~~MTS Latzug (Hammer Strength), seat 9~~ → **Latzug (Gym 80)** from 2026-12-21 | 30 kg **per side** *(retired scale)* | 5 / 10 / 10 | **60 kg total** — new baseline, see below |
| Hamstrings | Leg Curl, Standing (Gym 80), pad 5 | 20 kg **per leg** | 8 @ 25, then 10 / 12 @ 20 | hold 20 kg until 3 × **20** — range extended 2026-12-17 |
| Biceps | Cable Curl, rope | 16.25 kg | 10 / 9 | hold until 2 × 15 |
| Rear delt | Face Pull (Cable), rope | 11.25 kg | 12 / 12 | hold until 2 × 15 |
| Core (anti-rotation) | Pallof Press (Cable), chest height | 11.25 kg **per side** | 15 / 15 / 15 | **12.5 kg** per side |

### Workout A, 2027-01-01 — two ranges close, and the calf raise moves for the first time without a load step

The seventh full A session: **18 sets across seven slots, 13:46–14:41 (55 min, clocked)**, logged
entirely on `/train`. Third session of 2026-W53, two rest days after Workout B. Tonnage 10,592 kg
against 10,810 on 2026-12-28 — **not a signal**, because reps rose over the same span (203 vs 196);
at shifting loads tonnage mostly reports which slot happens to be heavy.

| Slot | Load | Today | 2026-12-28 | Next |
|---|---|---|---|---|
| Leg Press | 130 kg | 8/8/**6** | 8/8/10 @ 125 | hold 130 |
| Chest Press | 49.5 kg | 8/8/**9** | 8/7/5 | **52 kg** |
| Seated Row | 45 kg | 10/10/**10** | 10/10/9 | **47 kg** |
| Lateral Raise | 25 kg | 20/**17** | 20/16 | hold 25 |
| Cable Pushdown | 17.5 kg | 10/**10** | 10/8 | held |
| Calf Raise | 90 kg | 15/**15** | 15/19 | held |
| Ab Crunch | 30 kg | 15/13/**11** | 12/12/9 | hold 30 |

**The chest press is the session.** 8/8/9 against 8/7/5 at an *identical* 49.5 kg: on 2026-12-28 two
of three sets failed below the 8-rep top, today all three reached it and the AMRAP went one past.
The range closes → 52 kg, which is settable as pin 47 plus both add-ons. The step after it is 2 kg
rather than 2.5, because the add-ons are spent again at 52.

**The seated row is where the load grid stopped being theoretical.** The range closes on
10/10/10, and double progression computes 45 + 2.5 = **47.5 kg, which cannot be set on this
machine** — the add-ons are already spent at 45 kg. The next reachable figure is a whole pin at
**47 kg** (+2.0 kg, +4.4 %). The machine's raster was reconstructed from `pin_start 5 / pin_step 7 /
add-ons 2.5 + 2.5` independently of the tool and compared against what the dashboard publishes: they
agree, and the published text spells the grid reasoning out. Without the grid he would have been
sent to the machine with an unsettable number, which **does not fail loudly** — it reads as an
ordinary step.

**The leg press's 6 is not a regression, and the e1RM that fell says so.** At 125 kg on 2026-12-28
the AMRAP returned ten reps, two clear of the range top: the load was too light. 130 kg is the first
honest reading of the slot in weeks, and the −1.2 % e1RM delta describes the *previous* row's
mis-loading rather than today's work.

**The ab crunch gained the most and its statistic fell the furthest.** 12/12/9 → 15/13/11 at an
unchanged 30 kg. Set 1 reached the 15-rep cap with no stop reason, which is correct rather than a
missing field — the top of the range is where a non-AMRAP set stops. The e1RM fell 2.4 % *because*
his best set reached 15 reps, which Epley excludes above 12, so the comparison fell back to the
11-rep set. On this slot, read reps and never the e1RM.

#### The calf raise finally responded — to tempo, not to load

Set 2 fell **19 → 15 reps at an unchanged 90 kg**, with his own set-1 note reporting strong burning
on the last 3–4 reps. Asked at recap time, he confirmed he had **deliberately slowed the eccentric
and paused at the bottom**.

That is the first of the two options this slot has been held on since 2026-12-28, and it worked on
the first attempt. It is also the first time *anything* has moved this slot's reps downward: three
load steps across a 29 % increase (70 → 75 → 90 kg) returned 17 → 18 → 19. **The local-endurance
reading recorded in advance on 2026-12-19 and 2026-12-23 is supported rather than refuted** — the
slot was never load-limited, it was limited by how cheap each repetition was.

**Tempo is now a load-bearing variable and `sessions.csv` has no column for it.** The series stores
date, workout, exercise, set, weight_kg, reps, rpe, stop_reason and note, and nothing else — so the
standing instruction went into `plan.json` under this slot's hold as `tempo_is_now_load_bearing`,
and the per-session confirmation into the row note. Without it, a future 19 reps at 90 kg reads as
progress when it is a return to the cheaper execution, and a session run at the old tempo silently
reopens the exact pattern the slot was held for. **The rows at the old tempo are a closed segment**
and must not be compared against these.

**The hold stays on the load, for a new and narrower reason.** 15/15 formally closes the 10–15 range
and the rule already wants 95 kg — but that figure rests on one session under a brand-new execution
standard, and stepping now would confound the tempo change with a load change so that neither could
be read afterwards. Next session repeats 90 kg at the same deliberate tempo; if it reproduces, the
step is **92.5 kg** (pin 90 plus one add-on), **not** the 95 kg the rule computes, because
`increment_kg` is 5.0 while this stack's smallest real step is 2.5 kg.

#### The pushdown's hold has outlived its stated reason

17.5 kg was held from 2026-12-28 because the load was measured **above** the rep range — set 2
failed at 8, below the 10-rep bottom. Today both sets reached 10, the range floor, with no load
change. The stated reason therefore no longer describes the data.

The hold nevertheless stands, because what it is *blocked on* is untouched: the printed pin steps
and the add-on inventory of this specific cable tower were asked at the machine on 2026-12-28 and
are still unread, and 17.5 kg was only ever chosen for being reachable on either candidate raster.
One photo of the tower's plate and its add-on pins closes it — and on today's evidence a further
step **down** may no longer be wanted at all, which makes reading the stack the cheaper question
rather than a formality.

#### The easy cardio block that followed — and the clock defect that did not recur

**25 min, 2.500 km, mean 6.00 km/h, duration-weighted mean HR 118.4 bpm**, five 5-minute segments at
6.0 / 6.5 / 6.5 / 6.0 / 5.0 km/h and 113 / 125 / 127 / 120 / 107 bpm. Every segment at or under the
129 bpm easy ceiling, duration inside the 15–30 min window, nothing within 28 bpm of the hard floor:
the prescription is met on every term and this is unambiguously the easy session. Placement is
compliant — the 2026-12-07 rewording forbids a *hard* run before leg work, not an easy one after it,
and Workout A is a leg day.

**The cumulative-treadmill-clock defect did not recur, which is the structural finding.** Durations
stored as 5/5/5/5/5 rather than the 5/10/15/20/25 that eight consecutive earlier sessions had to be
converted out of. The arithmetic check was run before anything was read off the rows. The `/train`
cardio form's basis select — added 2026-12-29 precisely because the chat path's conversion habit is
a judgement check a second caller does not inherit — is doing its job.

**The LT1 question repeats for a fifth time, with a wrinkle that is not a decline.** Segments 2 and
3 ran at 6.5 km/h, above his measured LT1 pace of 6.3 km/h, at 125 and 127 bpm — 3–5 bpm *below* the
lab's 130 bpm LT1 heart rate. The earlier four observations (2026-12-11, -17, -19, -21) all sat at
**120–122 bpm at this identical speed**. This block followed a complete 18-set lifting session where
several of those did not, and 5 bpm is inside the noise of strap placement, hydration state and a
post-lifting heart rate — so it is recorded because the direction matters *if it repeats on a fresh
day*, not because one reading means anything.

**What is outstanding is the AEROBIC half of a RETEST — corrected 2027-01-01, after this section
first said "the step test still has not happened", which was too broad.** A full lab test exists and
is the source of every figure above ([[Leistungsdiagnostik KIT IfSS 2025]], 2025-09-09). And the
**threshold end has already been revalidated post-cessation and agrees with the lab**: 8.0 km/h gave
153 then 158 bpm on 2026-12-20 against a predicted 155, and 8.5 km/h held 158/161/163 on 2026-12-29,
so LT2 needs nothing. The 2026-12-21 note had already reached exactly that conclusion — *"the
aerobic end has moved and the threshold has not"* — so the broad claim ignored the series' own
finding.

**Why five sessions still cannot answer the aerobic half**: every ramp has jumped straight over the
band where LT1 sits — 2026-12-20 went 5.5 → 5.5 → **7.5** km/h, 2026-12-29 went 5.5 → 6.5 → **7.5** —
and on easy days he stops at 6.5 km/h, where he reads 120–127 rather than the 130 he is meant to
climb to. **The missing observation is one single step: 7.0 km/h on a fresh day, heart rate
recorded.** Prescribe that outright rather than as a conditional.

**The near-miss that looks like the answer and is not:** 2026-12-20 segment 7 ran 6.50 km/h at
exactly **130 bpm**, the lab's LT1 heart rate to the digit — but directly after the threshold block
(8.49 km/h / 164 bpm, then 8.0 / 158), so the heart rate was decaying *from above* rather than
settling from below. A reading taken on the way down from a hard effort cannot establish a threshold
approached from underneath.

**Week 2026-W53 is over-delivered on cardio**: four sessions against two prescribed — easy 12-28
(25 min, peak 134), **hard 12-29** (45 min, peak 171), easy 12-30 (25 min, peak 129) and this one.
Nothing is owed.

**He sat 5 minutes in the Finnish sauna afterwards.** Uncounted fluid loss, in no series by standing
decision, so today's hydration figure is a **floor rather than a pass** — the same treatment as
2026-12-19, -20 and -21. His sweat rate has never been measured and the literature spans 0.5–2.0 L/h,
so no allowance is computed.

### Workout B, 2026-12-30 — four ranges close at once, and the dashboard published a load the page had ruled out

The sixth full B session: **19 sets across seven slots, 18:23–19:32 (69 min, clocked)**, followed by
25 min of easy treadmill work. Eight of the nineteen sets ended at a genuine limit. Logged entirely
through `/train`, with **no chat turn between him and the writer** — which is how both of this
session's process findings arose. Execution order was his and departed from the plan: leg curl
first, shoulder press second, hip thrust third.

**Four slots closed their range in one session, which is the most this plan has ever seen at once**
— hip thrust, standing leg curl, face pull and Pallof press. Three of the four are clean; one is
confounded by the reordering and is recorded as a candidate rather than a measurement.

| Slot | Load | Sets | Verdict | Next B |
|---|---|---|---|---|
| 4 Leg curl *(first)* | 20 kg/leg | 20 / 20 / **20** · failure | **closes** — confounded by order | **25 kg/leg, +25 %** |
| 2 Shoulder press | 25 kg | 8 / 8 / **6** · failure | holds — set 2 recovered 6 → 8 | hold 25 kg |
| 1 Hip thrust *(third)* | 90 kg | 8 / 8 / **8** · failure | **closes** — ceiling reading refuted | **95 kg, +5.6 %** |
| 3 Latzug | 65 kg | 10 / 8 · failure / **6** · failure | holds — load was not his call | hold 65 kg |
| 5 Cable curl | 16.25 kg | 13 / **10** · failure | holds — set 1 stop unknown | hold 16.25 kg |
| 6 Face pull | 16.875 kg | 15 / **16** · failure | **closes** — first count past 15 | **17.5 kg**, last fine step |
| 7 Pallof press | 12.5 kg/side | 15 / 15 / **15** · failure | **closes** — position held | **13.75 kg/side, +10 %** |

**The hip thrust answered a test written before the session, and the answer retires a reading this
page carried.** The 2026-12-25 note said: *"WHAT WOULD REFUTE A CEILING READING: a third session at
90 kg returning 7 or 8 on set 3. That is the test, and holding the load is what runs it."* It
returned 8. So 90 kg was never at a three-set ceiling — two identical sessions (12-21 and 12-25,
both 8/8/6) were **one observation of a stable state repeated, not two of a cause**, which is the
same error the chest press page made on 2026-12-15 and had falsified on 2026-12-23. The prediction
was written in advance and this is its result, not the same rows re-argued. The step is also
**under-read rather than flattered**: the slot ran third today where it ran second in both
comparable sessions, so it improved while carrying more fatigue, not less.

**The leg curl's closure points the other way and the confound flatters it.** It ran **first** of
seven on fresh hamstrings, where it ran third on 12-25 and fourth on 12-21, and a slot pulled
forward comes back with reps it did not earn. Four reps is a large single-session jump for a slot
that had been moving two at a time. The +25 % step is taken anyway, because holding costs more than
it buys: the top is the already-extended one, a fourth session at 20/20/20 measures nothing further,
and the rep-range lever is spent on this slot. **Expect a fall to roughly 10–12 reps** — the same
reading as the 2026-12-07 collapse to 8 at this exact step, and not a regression. A landing below 10
means the load is measured above the range and coming back down is then the call.

**The seat-4 question was a typo, and that answer is what keeps the shoulder press comparable.**
The dashboard row carried `Seat: 4` against five sessions at seat 3; asked in the recap, he
confirmed the machine was never moved. Had it actually moved, the sessions either side would have
been **two segments** and 25 kg would have lost its history. As one segment, 8/8/6 against 12-25's
8/6/6 is a real comparison: set 2's genuine failure at 6 did not recur, so the +25 % step has been
absorbed as far as sets 1–2 go, while the AMRAP reproduced at 6.

#### The dashboard prescribed 65 kg for the Latzug, and the page had already ruled it out

He reported the 65 kg as *"Fehlinterpretation von mir des dashboards"*. **That is wrong and the
record should not carry it that way.** `dashboard.prescribe()` genuinely returned
`65 kg × 6-10 (up from 60 kg)`, with the reason *"the best set went 1 past the top of the range
(10), so the load is too light even though set 1 was short"* — verified by replaying the 12-25
state through the function. Meanwhile the 12-25 session note on this page had written the correct
call, **hold 60**. The page and the tool disagreed, and **the tool is the one he reads at the
machine.**

**Root cause, fixed the same evening.** `overshoot` was measured on `max(reps)` across the session
rather than on the AMRAP, so set 1's 11 — taken to failure *by prescription* as a one-off, and a
protocol his own 12-25 decision had explicitly retired — satisfied the progression condition while
the AMRAP ended at 6, below the range. The tell was in the message: it called set 1 short when 11
was the longest set. The max was chosen to catch a ramp leaving set 1 short while later sets sail
past the range, but **in both of its motivating cases the overshoot sat on the AMRAP**, so it was
always wider than its own stated purpose — and what it also matched is the opposite shape, an early
set past the top with the AMRAP failing *below* the range, which is a monotonic fatigue curve at a
calibrated load. Now reads `reps[-1]`. The 11/8/6 state replays as *hold 60*, both motivating cases
still behave, and **all 14 live slots are unchanged** — the fix changes no prescription today and
would have prevented this one.

**The rows stand and 65 kg is now measured rather than assumed.** Set 1 stopped at the 10 top by
instruction (a floor, per his 12-25 protocol decision); sets 2–3 found genuine failure at 8 and 6,
both **inside** the 6–10 range, which is what a correctly calibrated load looks like. **Do not
deload to 60 kg** — that would read as a deload against evidence. It also delivers early what 12-25
already called a legitimate future load. The comparison is nevertheless weaker than it looks, in the
flattering direction: sets 2–3 read 8/6 at 65 kg against 8/6 at 60 kg, but 12-25's sets 2–3 followed
a set 1 taken to failure where today's followed a set 1 stopped at 10, so they started shallower.

#### A missing stop reason, arriving through the surface that cannot ask

**Cable curl set 1 (13 reps) has no stop reason and will not get one.** The dashboard writes the
field onto the last set of a batch only; asked in the recap, he could not remember. It stays blank
rather than guessed — 13 reps is ambiguous between a genuine limit and a set ended with reps in
hand, and the two mean opposite things about the load. This is precisely the ambiguity
`stop_reason` exists to prevent, **arriving through the dashboard path where the chat path would
have asked at the time**, and it is the second process finding of the session alongside the seat
typo. The prescription is invariant to it — 13 is two below the 15 top either way, so the load holds
— which is what makes it a non-blocking question rather than a stalled decision.

**Face pull: the "floor wearing a failure stop" reading is weakly confirmed.** 12-25 argued that two
different loads both failing at exactly 15 was a count anchored to the instructed range top rather
than to capacity, and prescribed an *instruction* fix: issue the AMRAP without naming 15. Run that
way, it went to 16 — the first count on this slot not equal to the range top. One rep is weak
evidence, but it points the way the hypothesis predicted. The load has now absorbed **three
consecutive steps at no rep cost** (12.5 → 16.875 kg, +35 % since 12-17), which remains as much the
control-limit signature as a light load; the torso half of the 12-21 question is still open.

**Pallof: the hold condition is discharged in full, both halves.** The page said *"hold 12.5 kg per
side until all three sets reach 15 with the position intact, then take 13.75."* He confirmed in the
recap that the position held for all 15 reps of set 3, and the failure stop means force was the
limiter rather than the position going first — so the hip-joins-in mode from 12-21 did not recur.
The position half is the one that needed asking: a rep count alone cannot tell a set held from a set
completed by evading, which is why the condition was phrased that way.

**Cardio: 25 min easy, extra rather than owed.** W53 was already 2/2 before today (easy 12-28, hard
12-29), so this is active recovery on top of the programme. 5 × 5 min at 6.0 / 6.5 / 6.5 / 6.0 /
5.0 km/h, 117/126/**129**/124/116 bpm, 2.50 km, weighted mean 122.4 bpm. Segment 3 **is** the 129 bpm
ceiling rather than over it, so nothing is excluded. **The clock check was run rather than assumed**
— flat 5/5/5/5/5 minutes, a total inside the easy window, and speeds recovering to clean half-steps;
the form still has no arithmetic guard of its own and simply did not need one today. The two
6.5 km/h segments are the seventh and eighth observation of the pace that measured the aerobic-
threshold shift, corroborating the step-tested figure rather than extending it. No progression
consequence: only a hard session moves the 14–19 min window. Heart rates sit on legs that had just
done 19 sets, which biases them conservative — the honest direction.

#### The `hold` field, and what a tooling audit found underneath it

Built the same evening, from the open item the Latzug's 65 kg raised. **A `hold` on a slot
suppresses the progression rule's load figure** and says why; it never publishes a number of its
own. The rejected alternative was a `next_load_override` carrying a load the tool would prefer,
and it fails the way this system actually fails: a stale override is a confident wrong load he
lifts at the machine, where a stale hold is *no* load at all and is noticed on the spot. Same
reasoning as emptying the mirror's `exercise` field on a retirement rather than annotating it —
and it also survives the case where the **page** is the wrong half, which has happened: the face
pull's prose once carried an unsettable 15.625 kg, and an override would have made that figure win.
The suppressed prescription is kept on `would_have`, so every surface can show what the rule
wanted; a hold whose condition has resolved is only spottable that way.

**Two slots needed one immediately, and both were slots the tool had a confidently wrong opinion
on.** The cable pushdown, where the load is measured *above* its rep range and double progression
only ever climbs, so the tool asked for reps the weight does not permit; and the calf raise, where
reps rise with the load. Both open items already said the tool had no usable opinion and that this
had to be *said* rather than worked around each session — the hold is the mechanism that says it.
Verified end-to-end: `/train` and `/train/plan` both render *"held, do not step the load"* for both
slots, and all fourteen live prescriptions are otherwise unchanged.

**Then the tooling was audited more broadly, and the largest finding is one the plan had already
reasoned its way to while the tool contradicted it in public.** `e1rm()` carried the rep cap in its
*docstring* and not in its code, and only two of five callers applied it. The three that did not
were the headline surfaces:

| Surface | What it published | What the capped figure is |
|---|---|---|
| `dashboard overview` | calf raise "best e1RM ~147.0 kg" | 91.0 kg (from a 90 kg × 19 set) |
| `training.py report` | calf raise "91.0 → 147.0 kg e1RM **[+]**" | no trend at all |
| `training.py log` | a **PR / matched / below-best verdict** | undefined above 12 reps |
| face pull | "best e1RM ~25.9 kg" | 15.7 kg — a 65 % overstatement |

Seven of eighteen exercises had a "best" driven by a set over twelve reps. The report's
*"91.0 → 147.0 kg [+]"* is the sharpest case: a 62 % gain announced on the **one slot whose own
open item says it is not progressing by load at all**, where rising reps at rising load is the
evidence for that. The tool was contradicting the plan's own analysis, as a headline, in the
flattering direction. The cap now lives **inside** `e1rm()` and defaults on, because "every caller
remembers" has now failed twice in this codebase for two different reasons — the `rep_units` bug
was the same shape, one guard on the chart and three unguarded read paths.

**Fixing it exposed three further defects, each invisible until the first was repaired:**

- A loaded lift with no surviving estimate fell through to **"bodyweight only"** — a 90 kg calf
  raise reported as a bodyweight lift, a different and false claim. Now reports the load and the
  reps and says Epley is what does not apply.
- The report drew a **trend arrow from a single point**: the calf raise rendered as
  "(1 sessions) 91.0 → 91.0 [=]" where six sessions exist and five were excluded. A trend now needs
  two points, and the excluded count is printed — otherwise the session count reads as the number
  he trained.
- A trend built from surviving points can be **entirely stale**: the standing leg curl trends off
  2026-12-07 and -13 while its four most recent sessions are high-rep and invisible there. The last
  point is now dated whenever anything was excluded.

**Two smaller findings.** `protein_weekly()` silently falls back to an *earlier* week's bodyweight
when a week has no weigh-in and then publishes a full in/under/over verdict from it — which
contradicts `brain/AGENTS.md`'s explicit "no bodyweight for a week means no target shown, not a
guessed one". It has never fired, because every protein week on file carries a weigh-in, which is
exactly why an unmarked stale verdict could have sat there for weeks. The provenance is now marked
and the rule conflict is his to settle. And two test fixtures hardcoded `DAY = "2026-12-30"` with
the comment *"a day the series does not hold"* — true when written, false today, so twenty-three
assertions failed at once in tests whose subject is the duplicate guard. Both fixtures now derive
the date from the data they must avoid.

**What the audit did NOT change, deliberately:** `training.py report`'s stall detector classifies
a slot by e1RM movement, where the plan's progression rule reads the AMRAP's rep count and its stop
reason. Those are different criteria and the detector currently calls the cable curl and pushdown
"stalled" on a basis the plan does not use. Changing it would change what gets prescribed, which is
a plan decision rather than a repair — raised as an open item instead.

### Cardio-only, 2026-12-29 — intervals at 8.5 km/h, and the cumulative clock reached the file

The week's owed hard session, run as **intervals rather than the prescribed held block**. No lifting
today, so the day-without-leg-work rule is satisfied without stretching, as on 2026-12-20; yesterday
was Workout A, a leg session, at roughly 24 h, which this page records as a watch item rather than a
constraint. **13 segments, 45 min, 5.17 km, duration-weighted mean 143.8 bpm.** W53 closes **2/2**
(easy on 12-28, hard today).

| Block | Segments | Speed | HR |
|---|---|---|---|
| Warm-up | 5 min | 5.5 km/h | 98 |
| Bridge | 3 + 2 min | 6.5 → 7.5 km/h | 136, 146 |
| **Work** | **5 + 6 + 5 min** | **8.5 km/h** | **158 / 161 / 163** |
| Recoveries | 2 + 2 + 2 min | 5.0 km/h | 133 / 130 / 138 |
| Descent | 3 + 3 + 2 min | 8.0 → 7.0 → 6.0 km/h | 171 / 162 / 144 |
| Cool-down | 5 min | 5.0 km/h | 124 |

#### The window does not advance, and 171 bpm is what decides it

**22 min sat at or above the 155 bpm floor** — past the top of the 14–19 window — and the window
nevertheless **stays at 14–19 min**. The rule is a conjunction and three of its clauses fail:

- **Segment 10 read 171 bpm**, three beats over the 168 cap (top of the lab's ETL band).
- **The prescribed hold speed is 8.0 km/h**; all three work blocks ran at 8.5.
- **Mid-block step-downs are the session's design** — 8.5 → 5.0 three times, then a closing descent
  of 8.0 → 7.0 → 6.0.

The 168 breach alone settles it, which matters: it means the verdict does not depend on how an
interval session is read against a clause written for a continuous block. Nothing in the mirror
changes, and `progression.advanced` gets no new entry.

#### 8.5 km/h is the session's real finding, and it answers this page's own argument

See *Why duration and not pace is the lever* below, which this session partly refutes: three blocks
totalling **16 min at 8.5 km/h returned 158 / 161 / 163 bpm**, every one under the 168 cap and every
one **cooler than the single 12-20 block** (164 bpm) that the argument rests on. Reproduced three
times inside one session, that is a steadier reading than the one it contradicts.

**What it does not establish is 8.5 as a continuous threshold pace.** Every block was entered off a
2 min walk recovery, so this is interval work, and the clause the progression rule actually states is
about a *held* block. The honest reading is that the premise "8.5 sits above the sustainable end" is
now doubtful rather than refuted — a continuous block at 8.5 is the measurement that would settle it,
and nothing on file has run one.

#### Segment 10 is not a zone observation

8.0 km/h at **171 bpm**, against 153/158 on 2026-12-20 and 155/163 on 2026-12-22 — the session's
highest heart rate at a *lower* speed than the three blocks before it, entered directly out of them.
That is cumulative drift, not the cost of 8.0 km/h. **Do not re-anchor LT2 on it**, and do not read
it as a decline against either earlier session.

#### The 2026-12-22 caveat is still unchecked, because today swaps one confounder for the other

That advance asked for the next qualifying session to be run **without caffeine on board and inside
the fluid band**. Caffeine is clear — one 250 ml coffee at 06:33, roughly 14.5 h before the session.
Fluid is not: **750 ml logged for the whole day** (250 ml coffee, 500 ml shake) and nothing at the
session, so he started well under the baseline band plus the training-day allowance. The gate failed
anyway, so there is no advance for the check to gate; the caveat carries forward unresolved.

#### The cumulative clock reached the series for the first time — ninth consecutive session

He logged the segments on the dashboard's `/train` at 21:17, and the minutes field took the
treadmill's **elapsed-time display verbatim**: 5/8/10/15/17/23/25/30/32/35/38/40/45. Stored as
durations, the day read **323 min and 35.2 km** — seven times the longest session on file. Amended to
per-segment durations **5/3/2/5/2/6/2/5/2/3/3/2/5 = 45 min**, each segment's pace preserved so
`distance_km` was rewritten from the corrected duration.

**The reading is certain rather than probable**, because the speeds round-trip exactly: every one is
a clean half-step (5.5/6.5/7.5/8.5/5.0/8.5/5.0/8.5/5.0/8.0/7.0/6.0/5.0), which an arbitrary
misreading would not produce.

**What is new is not the misreading but where it landed.** Eight previous sessions arrived on a
cumulative clock and all eight were converted *in the chat path*, by the assistant, before the writer
saw them — the guard has never been in the tooling. `_log_segment` in `vaultdash/train.py` passes the
field straight to `training.py cardio`, so the new entry surface bypasses the only control this
failure mode has ever had. See the open item below.

> **Fixed the same evening, on his instruction that the error is systematic and belongs in the
> code.** The form now asks whether the minutes are the segment's own length or the clock reading at
> its end, `training.py cardio --clock` does the conversion against the session's logged minutes,
> and without that flag the writer refuses clock-shaped figures outright. `/train` also shows the
> running clock and the session total now. Details and what was verified: the closed open item below.

### Workout A, 2026-12-28 — the sixth full A session, and one step size per slot told the whole story

All seven slots, 18 sets, plus 25 min of easy cardio. **Eleven of the eighteen sets ended at a
genuine limit, all `failure`**; the other seven were stopped at a range top by instruction and are
floors. (A mid-session reply claimed "17 of 18" — that counted the instructed stops as limits and
was corrected the same evening.)

| Slot | Result | Stop | Next A session |
|---|---|---|---|
| 1 Leg Press | 8 / 8 / **10** @ 125 kg | failure @ 11 | **130 kg** — closes, but see below |
| 6 Calf Raise | 15 / **19** @ 90 kg | failure @ 20 | **his call — the slot's premise failed** |
| 3 Seated Row | 10 / 10 / **9** @ 45 kg | failure @ 10 | hold 45 kg — one rep from closing |
| 4 Lateral Raise | 20 / **16** @ 25 kg | failure @ 17 | hold 25 kg — the decision defers again |
| 2 Chest Press | 8 / **7** / **5** @ 49.5 kg | failure ×2 | hold 49.5 kg |
| 5 Cable Pushdown | **10** / **8** @ 17.5 kg | failure ×2 | **his call — still above its range** |
| 7 Ab Crunch | **12** / **12** / **9** @ 30 kg | failure ×3 | hold 30 kg |

Session order was forced once: the **chest press ran fifth** because the machine was occupied at its
rotation point. That is the session's one real confound and it is confined to that slot — the
lateral raise, which shares the front delt, ran *ahead* of it.

#### One session, two steps, opposite results — and that is the lesson

The clearest demonstration this plan has produced that **a step size is judged per slot against that
slot's own AMRAP and never from the increment table**:

| Slot | Step | Cost on the AMRAP |
|---|---|---|
| Chest Press | +2.5 kg = **+5.3 %** | 10 → 5 reps, i.e. **five reps** |
| Calf Raise | +15 kg = **+20 %** | 18 → 19 reps, i.e. **nothing** |

The small step landed where an increment should and the large one did not touch the slot at all.
Nothing about the percentages predicts that; only each slot's own history does.

#### The calf raise's staged-approach prediction is refuted in its own terms

**15/19 at 90 kg, failing on the twentieth** — four reps past the top of the 10–15 range, after a
+20 % step.

2026-12-23 wrote the prediction down in advance: *"expect one jump not to be enough … a second
consecutive overshoot would be the staged approach working rather than failing."* **That prediction
is now refuted, and it is refuted by its own standard.** The staged approach working looks like the
leg press's slope:

| Slot | Load progression | AMRAP |
|---|---|---|
| Leg Press (staged, worked) | 80 → 100 → 120 kg | 23 → 18 → **9** |
| Calf Raise (staged, failed) | 70 → 75 → 90 kg | 17 → 18 → **19** |

The leg press's reps **fell** with each step and the fall steepened. The calf raise's reps **rise**
with the load, across a 29 % total increase. A load that absorbs +20 % with no rep cost is not
approaching its rep range from below; it is not on the way there at all.

**So the local-endurance reading is promoted from a footnote to the leading explanation**, and it
was recorded in advance on both 2026-12-19 and 2026-12-23 rather than invented to fit today: a
standing calf raise is the movement in this plan most likely to be bounded by local muscular
endurance rather than by force, in which case the load will keep absorbing steps indefinitely
without the rep count ever entering a 10–15 window.

**This is the second slot whose rep range the equipment and the movement together cannot deliver,
and it is the mirror image of the first.** The pushdown sits *above* its range and cannot be driven
into it except by coming down; the calf raise sits *below* its range and cannot be driven into it by
load at all. **His decision, and the options are not symmetric:** a lower rep range is unreachable by
load, so the honest alternatives are to change what the set costs at a given load — a slower eccentric
and a pause at the bottom — or to accept the slot as high-rep work judged on reps rather than on load.
Stepping again to 110 kg (+22 %) is available and is a fourth test of a premise that has now failed
three times.

#### The pushdown's drop was right in direction and too small in size

**10 then 8 at 17.5 kg, both at failure** — the first downward load step taken anywhere in this plan,
decided before the session on the 2026-12-23 finding that 18.75 kg sat *above* a 10–15 rep load.

It bought one rep on set 1 and nothing on set 2: 9/8 at 18.75 kg, 10/8 at 17.5 kg. **Set 2 still
fails below the range bottom at a genuine limit, so 17.5 kg is also above a two-set 10–15 load.** A
6.7 % cut against a slot measured two reps under its bottom was not enough. The direction is
vindicated; the size was a guess, and it was a guess because of the item below.

**The grid question is now blocking, and it is this page's oldest open item.** The registry's
"1.25 kg stack steps" for this tower was **never measured**. The 2026-12-17 cable-tower survey
corrected the curl, face pull and Pallof towers to 2.5 kg pin steps off a 1.25 kg first plate plus
two 0.625 kg add-ons — and explicitly left the pushdown towers untouched. 17.5 kg was chosen
precisely because it is reachable on *either* raster. **No further step can be quoted until the
printed steps and the add-ons are read off this machine**, which is why both questions were asked at
the machine this session rather than photographed: two photos and three asks failed to close exactly
this question on the other towers.

#### The leg press closes, and bought a rep instead of costing one

**8/8/10 at 125 kg, failing on the eleventh** — two reps past the top, so double progression closes.

But 120 kg gave an AMRAP of 9 and 125 kg gives 10, so **a +4.2 % step produced no fall-back toward
the range bottom at all** — the calf raise's signature, on the slot that was declared calibrated five
days ago. That is a **candidate signal, not a verdict**, and two confounds push the same way and
cannot be removed from the data: this slot ran **first** of seven today where it ran **fourth** on
2026-12-23, and the gap since the last session was **three days** against two. Fresh legs and extra
rest are each worth reps on a 5–8 set.

**The 2026-12-23 reading is not retired on this.** 120 kg was established as the first calibrated
load this slot ever had, off a slope of 23 → 18 → 9 reps across two +20 kg steps, and one 4 % step
cannot overturn that. Next session **130 kg** (pin 130, add-ons off, +4.0 %), ordered **first again**
so the comparison is like for like. If that session also returns an AMRAP at or above 10 with no
fall-back, the table is the wrong instrument here too.

#### The lateral raise went backwards on the only set that measures anything

**20/16 at 25 kg, failing on the seventeenth**, against 20/**18** at the same load and grip position
on 2026-12-23. The four-session climb 13 → 14 → 14 → 18 has broken.

**Ordering cuts the wrong way for a fatigue explanation.** This slot ran **fourth** today where it
ran **sixth** on 2026-12-23, and the work ahead of it today (leg press, calf raise, seated row)
shares less with the side delts than that session's did — 2026-12-23 had the chest press and the
pushdown ahead of it, both of which load the shoulder girdle. **Today's set 2 ran on fresher delts
than the 18 did and still came back two reps lower.** A displaced-slot reading is not available.

Two readings and nothing separates them: either the 18 was the outlier and 16–17 is the slot's real
figure at 25 kg with a 20-rep set 1 ahead of it, or today was a down day. **A third session at 25 kg
decides it, and that is exactly what the hold prescribes** — so no change of plan follows.

**The deferred decision defers again, and that is a result rather than a stall.** 2026-12-23
recorded this slot as *"one session from a decision it cannot defer again"* — the +20 % jump to
30 kg, the extension lever being spent. Set 2 falling four reps short means **the range did not
close**, so the jump is not due.

#### The seated row is one rep from closing, and its next load is 47 kg, not 47.5

**10/10/9 at 45 kg, failing on the tenth.** Set 2 recovered its full 10 and set 3 is up one rep
against 2026-12-23's 10/9/8, at unchanged settings — the ordinary shape of a correctly sized
increment being absorbed over two sessions, and the cleanest example of it in the plan.

**A grid defect was caught before it could be lifted, which is the first time that has happened on
this page.** The obvious next load is "45 + 2.5 = 47.5 kg". It does not exist: this machine runs
**7 kg pin steps plus two 2.5 kg add-ons**, and 45 kg is pin 40 with **both** add-ons on, so the
add-ons are spent and the next reachable figure is **pin 47 with the add-ons off — 47 kg, +4.4 %**.
Same defect class as the unsettable 15.625 kg the tool published for the face pull on 2026-12-25,
found this time by checking the grid before the range closed rather than after.

#### The ab crunch reproduced, and reproduction is not confirmation

**12/12/9, every set to failure**, against 13/12/9 at the same load and pad setting on 2026-12-23 —
one rep down on set 1, identical on sets 2–3, no floors in either session. It ran seventh of seven
both times, the only slot whose position was unchanged.

**Two sessions agreeing to within one rep is one observation of a stable state, not two of a
trend.** It must not be upgraded to "confirmed", which is the error this page made on the chest
press — inferred 2026-12-15, reproduced 2026-12-19, falsified 2026-12-23. What it does establish is
that 30 kg is correctly calibrated and marginally *above* a three-set 10–15 load, since set 3 fails
one rep under the bottom on both readings.

The form criterion was issued as a **pre-set** criterion before set 1, which is the correction
2026-12-23 recorded as due. Whether he applied it was still not reported, and per the Pallof slot's
lesson that is now unanswerable for these rows — next session confirms it by asking **where the work
was felt**, not whether the position held.

#### Cardio: 6.7 km/h is established inside the easy band, and one segment was not easy

25 min treadmill after the lifting, duration-weighted mean 122 bpm. **The week's first of two; the
hard session is still owed** and was deliberately not run — workout A was a leg session, which is the
plan's own placement rule.

**6.7 km/h is a new pace for this series and the session's most useful reading:** three segments
totalling 12 min returned **126 / 127 / 126 bpm**, a stable steady state two to three beats under the
129 ceiling. That makes 6.7 km/h the fastest pace established as sustainable inside the easy band,
against the lab's 6.3 — and it reproduces three times within one session, which no single segment
does. Caveat in the honest direction: it ran on legs that had just done 18 sets, so the figure is if
anything conservative.

**The 7.0 km/h segment breached the ceiling and is not an easy-session observation.** 134 bpm for
1 min, five beats over the cap; the prescription allowed a step to 6.8 km/h if the watch read under
120 after five minutes, and it read exactly 120. Logged as performed. **What it measures:** the
2026-12-23 step test put LT1 (130 bpm) at 7.0 km/h, and a 1-min rung reached from 6.5 km/h cannot
plateau, so the true steady state at 7.0 is at or above 134. Both readings are floors and both say
7.0 km/h sits **at or just above** the aerobic threshold rather than on it — the step test's figure
sharpened in the conservative direction it was already known to carry, not grounds to move it. The
6.5 km/h segment straight afterwards (122 bpm) is not independent either: heart rate decays out of a
higher rung for minutes.

**Cumulative treadmill clock for the eighth consecutive session** (5/6/8/10/15/20/25), converted by
the assistant; read as durations those seven lines would total 50 min against a 25 min session.

#### Session length: the workout A series is three rows and they are tight

**56 min** (17:46–18:42), lifting only — the 25 min of cardio is a Yuvomi record and is deliberately
not counted, or the same minutes sit in two series. Bounds are message timestamps, so `reported` and
never `clocked`; the start is his own *"Wir fangen an mit der Leg Press"* rather than the 17:42
opening request, which was spent reading the guide.

**This closes the open item that had read "the next A session makes it three" since 2026-12-15.**
Workout A now reads 68 / 54 / 56 min. The 68 carried a new-exercise decision, an attachment switch
and a machine wait; **54 and 56 are both clean runs of the same seven slots and agree to within two
minutes**, which makes ~55 min the honest A figure and the 68 an outlier with a named cause. **Do not
pool A and B:** the B rows are 90 min (a new machine identified from photographs and ramped from
zero) and 65 min, so the activity-wide 54–90 band is a mixture of two rotations and one-off
orientation costs rather than variation in the work.

### Workout B, 2026-12-25 — the fifth full B session, and the tool published a load that does not exist

All seven slots, 19 sets, plus 25 min of easy cardio. **Every slot holds its load** — not one closed
its range. That reads as a flat session and is not: four slots measured their load for the first or
second time instead of assuming it, and the session's most consequential finding is a defect that
would have put an unloadable number on a machine.

| Slot | Result | Stop | Next B session |
|---|---|---|---|
| 2 Shoulder Press | 8 / **6** / **6** @ 25 kg | failure ×2 | **25 kg** — see the plate note |
| 1 Hip Thrust | 8 / 8 / **6** @ 90 kg | failure @ 7 | hold 90 kg |
| 4 Leg Curl | 20 / 20 / **16** @ 20 kg/leg | failure @ 17 | hold 20 kg |
| 3 Latzug | **11** / **8** / **6** @ 60 kg | failure ×3 | hold 60 kg — **protocol changed, below** |
| 5 Cable Curl | **12** / **10** @ 16.25 kg | failure ×2 | hold 16.25 kg |
| 6 Face Pull | 15 / **15** @ 16.25 kg | failure @ 16 | **16.875 kg** — and see the caveat |
| 7 Pallof Press | 15 / 15 / **12** @ 12.5 kg/side | form | hold 12.5 kg/side |

Session order was his: shoulder press first, then hip thrust, then the leg curl pulled ahead of the
Latzug. Hamstrings and lats share nothing, so the Latzug comparison is unaffected.

#### The tool prescribed 15.625 kg for the face pull, and that load does not exist

**`dashboard.py` computed `top + increment_kg` and published a figure the stack cannot be set to.**
15.0 kg was pin 13.75 **plus both** 0.625 kg add-ons, so the add-ons were already spent; another
0.625 step is not available from that position and the next settable load is the next pin, 16.25 kg
(+1.25, +8.3 %). He loaded 16.25 at the machine, so nothing wrong was lifted.

**This defect is worse than the two found on 2026-12-21, because an unsettable load does not fail.**
A retired machine renders as an obviously stale name and a fused ramp load reads as too heavy, but
"15.625 kg" reads as an ordinary small step — he would load the nearest thing to it and the series
would record a load nobody chose, with nothing downstream able to tell.

**And the same defect was sitting in the Pallof slot, in the prose as well as the code.** This page
has carried *"then take 13.125 kg (pin 12.5 plus one 0.625 add-on)"* since 2026-12-17, in the open
items, the slot note and the row notes. 12.5 kg per side is likewise pin 11.25 plus **both**
add-ons, and 12.5 is not itself a pin, so **13.125 kg cannot be loaded at all**. The real step is a
whole pin: **13.75 kg, +10 %, not +5 %.** It would have been loaded the session the slot finally
closed its range. Corrected everywhere in the same pass.

**Fixed structurally rather than per figure.** `increment_kg` describes the smallest step a machine
*offers*; it does not say that step is available from every position. The three cable-tower slots
now carry a `load_grid` (pin start, pin step, the add-on weights), and `next_settable_load()`
returns the smallest load actually settable above the current one, naming the percentage when the
step is a whole pin rather than an add-on. Machines without a grid are unchanged by construction,
verified against the Latzug and hip thrust. Every load ever logged on these towers was checked to
sit on the declared grid before the change was written.

#### The Latzug answers its written prediction, and the protocol changes as a result

**11 reps at 60 kg on fresh lats, failing at the twelfth.** The prediction was written on this page
before the session: *"Set 1 at 60 kg clearing 10 means the fade was the opener; 8 or fewer puts a
ceiling question on the table."* It cleared 10. **The steep 9 → 6 fade of 2026-12-21 was the 65 kg
opener that failed at 8, and nothing else** — the ceiling question never arises. Not re-argued from
the same rows: the test was specified in advance and this is its result.

**It is also the first session in which this slot produced three measurements at one load** —
11/8/6, all three at a genuine failure stop. The 2026-12-21 baseline spanned 65 and 60 kg, so no
single load had ever been read three times.

**The fade is the ordinary direction and must not be read as a problem.** Set 1 was taken to failure
*by prescription*, so sets 2–3 started deeper into the slot than in any previous session, and their
counts are not comparable to 2026-12-21's 9/6, which followed a 65 kg opener instead.

**But taking set 1 to failure spends the range-closing condition, and that is the real decision this
slot faced.** After a set taken to a limit, sets 2–3 cannot reach the 10 top, so double progression
can never close however strong he gets. Put to him in the recap as a genuine choice: stop set 1 at
10 by instruction so all three sets can close, or keep taking set 1 to failure and judge the slot on
set 1 alone. **His call: stop at the range top, last set the AMRAP, like every other slot.** That is
the orthodox route and it restores comparability; the cost, stated and accepted, is that sets 1–2
become floors again and only set 3 measures anything. Today's 11 stands as the one-off fresh-muscle
reading it was prescribed to be.

**Worth separating, because it changes what 65 kg means:** that load looked too heavy on 2026-12-21
because the session dropped off it mid-slot. With 8 reps to failure on fresh muscles it sits
*inside* the 6–10 range, so it is a legitimate future load rather than a rejected one. The drop was
still right at the time — sets 2–3 had to follow it.

#### The face pull absorbed a second step with no rep cost, and the count is suspect

**15 / 15 at 16.25 kg, the AMRAP failing at 16** — and that is *exactly* what 2026-12-21 produced at
15.0 kg. Same rep count, same stop reason, 8.3 % more load.

| Session | Load | AMRAP | Stop |
|---|---|---|---|
| 2026-12-17 | 12.5 kg | **21** | failure |
| 2026-12-21 | 15.0 kg | **15** | failure |
| 2026-12-25 | 16.25 kg | **15** | failure |

The first step was correctly sized: +20 % cost six reps. **The second cost nothing**, which on this
slot is the signature the plan has already written down — a load rise that buys no reps and no extra
effort is what a positional or control limit looks like, not what strength looks like.

**But there is a simpler explanation and it is the more likely one: 15 is the top of the prescribed
range.** Two different loads failing at exactly rep 16 is a coincidence; a rep count anchored to the
number he was told to reach is not. The standing instruction says the last set is a true AMRAP and
must not stop at the range top, and it landed on the range top twice anyway. **So the 15 at 16.25 kg
is probably a floor wearing a failure stop** — the same blind spot that made every earlier "15" on
this slot unreadable, recurring after it was supposedly fixed.

**The fix is the instruction, not the load.** Next session the AMRAP set is issued **without naming
15 at all**: two sets, the second to a genuine limit, no target mentioned. The step to **16.875 kg**
(pin 16.25 plus one add-on, +3.8 %) is taken anyway because it is small and harmless, but the figure
it rests on is not trusted until an AMRAP on this slot lands somewhere other than the range top.

The control caveat stays live and is not resolved by any of this: the slot is deliberately light
because the limiter is meant to be control, and a step absorbed with no rep cost is also what a
changed movement looks like. He reported the rear shoulder on 2026-12-21 and the pre-set lean
criterion was issued today, which is the best available guard.

#### Two slots reproduced their previous session exactly, and neither is a ceiling

**Hip thrust 8/8/6, failing at 7. Cable curl 12/10, both at failure.** Both identical to 2026-12-21
in load, settings, slot position and stop reason.

**Explicitly not a three-set ceiling on either, and the reason is this page's own history.** Two
identical sessions are consistent with a load at its ceiling *and* with a load that has simply not
moved yet, and nothing in these rows separates them. That is precisely the inference made about the
chest press on 2026-12-15, reproduced on 2026-12-19 and upgraded to "tested", then falsified on
2026-12-23 when a third session at an unchanged 47 kg returned 8/8/10. **A recurrence confirms the
measurement, not the explanation of it.** Both loads hold, and holding them is what runs the test.

What *is* confirmed is the hip thrust's force limiter: failure at 7 with the position holding, for
the second session running, against the written prediction that ~12 reps would have meant position.

**The curl's open item is now one session from its test.** 2026-12-21 recorded that if the slot
stalls for two more plan-order sessions, the choice is between accepting 12/10 and putting the curl
back in front so the Latzug's set 1 pays instead. This is the first of those two, so the decision is
not due yet — and 12/10 is now confirmed as the honest plan-order baseline rather than the 15/14 of
2026-12-17, which was measured first of seven on fresh biceps.

#### The shoulder press took a bigger step than prescribed, and it landed correctly

**8/6/6 at 25 kg against 8/8/9 at 20 kg.** The prescription was 24 kg (+20 %, 2 kg per side); he
could not find the 2 kg plates and loaded 2.5 kg per side instead, so the real step was **+25 %**.
That is an availability fact about loose plates on the day, not a correction to the machine —
`increment_kg` stays 4.0, since he confirmed the 2 kg plates exist on 2026-12-13.

**The step cost three reps on the AMRAP, which is an increment landing where one should**, and the
fall-back to roughly 5 documented since 2026-12-07 arrived as 6. Judge it against +25 % rather than
the planned +20 %.

**Set 2 is the session's real measurement on this slot:** it ran to failure at 6, an *undershoot* of
the instructed range-top stop, on relatively fresh muscles. Set 1's 8 is a floor as usual. Next
session 25 kg if the 2.5 kg plates are what is reliably there, 24 kg only if the 2 kg plates turn
up — and 24 would not be a deload.

#### The Pallof's numbers are identical and the session is better

**15 / 15 / 12, the AMRAP at a positional limit** — the same figures as 2026-12-21. The difference is
what the numbers are *of*: on 2026-12-21 set 2 lost the position at rep 13 and ran to the prescribed
15 anyway, because the criterion had been issued for set 3 only. That row carried three reps of a
movement this slot does not train. **Today the criterion was live from set 1, so a 15 is 15 clean
reps.** Twelve clean plus three compensated against fifteen clean: identical in the series, not
identical in substance.

That is the 2026-12-21 prescription error corrected, and it is also the case for pre-set criteria
over post-hoc questions — he was watching for the fault as it happened, which no question asked
afterwards can reproduce.

The load holds for a fourth session by this slot's own criterion: the position still fails inside
the range on set 3.

#### The leg curl's extended range is still the right call

**20/20/16 at 20 kg per leg, failing at 17**, against 20/20/14 on 2026-12-21 — two reps better on the
only set that measures anything, and 56 session reps per leg against 54. Four reps short of closing.

Worth restating because the slot is approaching it: the rep-range extension is a **one-time lever**
and it has been used here. When the range does close, the remaining move is the +25 % jump with an
expected fall to ~10–12, and a second extension is not available — a hamstring accessory past 20
reps stops being limited by the hamstring.

#### Cardio: easy, and a step test that had already been run

25 min treadmill after the lifting — 5.5 / 6.0 / 6.5 / 6.5 / 5.0 km/h at **110 / 115 / 122 / 122 /
107 bpm**, duration-weighted mean 115.2, every segment under the 129 ceiling. W52 was already 3/2
with both types done, so this is extra.

**The session guide prescribed an LT1 step test that had run two days earlier.** It was taken from
the open item near the foot of this page, which still read *"OPEN, and it is now the oldest
unanswered measurement question in the plan"* — written before 2026-12-23 and never struck when the
test ran. **Keven caught it mid-session.** The answer has been on this page since the 23rd, twenty
sections above the item claiming it was open: 130 bpm arrives at 7.0 km/h, an 11 % pace improvement
at the aerobic threshold.

**The lesson is about where a session guide reads from.** The prep procedure says to read the prose
page, the mirror and the series tail — and the open-items list sits at the *end* of a 2700-line page,
so a stale item there is the most authoritative-looking wrong thing in the file. An item is not
closed until its own entry says so; closing it in the session write-up is the step that drops,
exactly as the mirror edit does after a retirement.

Segments 3 and 4 are the fifth and sixth observation of 6.5 km/h at 122 bpm and corroborate the step
test rather than extending it. Segment 5 is a cool-down, not an observation. **Cumulative treadmill
clock for the seventh consecutive session** (5/10/15/20/25), converted; read as durations the five
lines would total 75 minutes.

### Workout A, 2026-12-23 — the fifth full A session, and three readings this page carried are retired

All seven slots, 18 sets, plus an extra easy cardio session carrying the LT1 step test. **Sixteen
of the eighteen sets ended at a stop reason, and fifteen of those were `failure`** — the ab crunch
produced the series' first exercise in which *every* set found a limit.

| Slot | Result | Stop | Next A session |
|---|---|---|---|
| 2 Chest Press | 8 / 8 / **10** @ 47 kg | failure @ 11 | **49.5 kg** — progression closes |
| 3 Seated Row | 10 / 9 / **8** @ 45 kg | choice on set 2, failure @ 9 | hold 45 kg |
| 5 Cable Pushdown | **9** / **8** @ 18.75 kg | failure, failure | **ask: down one step** |
| 1 Leg Press | 8 / 8 / **9** @ 120 kg | failure @ 10 | **125 kg** — progression closes |
| 6 Calf Raise | 15 / **18** @ 75 kg | failure @ 19 | **90 kg — sized from the AMRAP** |
| 4 Lateral Raise | 20 / **18** @ 25 kg | failure @ 19 | **his call — the +20 % jump, see below** |
| 7 Ab Crunch | **13** / **12** / **9** @ 30 kg | failure ×3 | hold 30 kg |

#### The chest press ceiling never existed, and the reading was wrong for two sessions

**8/8/10 at 47 kg, failing on the eleventh** — two reps past the top of the 5–8 range, at the same
seat, the same handles and the same load as the two sessions before it.

**That retires the three-set-ceiling reading, and the retirement is the session's most important
correction.** This page concluded on 2026-12-15 that 47 kg was at its three-set ceiling, then
*reproduced* the conclusion on 2026-12-19 and called it tested rather than inferred: two identical
8/8/7 sessions, rest explicitly applied as a lever, the shape recurring anyway, and the fatigue
explanation retired on those grounds. The argument was sound and the conclusion was false. Three
extra reps on set 3 at an unchanged load says 47 kg was not at a ceiling — it was a load that still
had room and needed a third session at it.

**What was wrong was the inference from a repeated observation, not the observation.** Two
identical sessions are consistent with a ceiling *and* with a load that simply has not moved yet,
and nothing in the data separated them; the page chose the first reading and then treated its
recurrence as confirmation. The lesson worth keeping: a recurrence confirms the measurement, not
the explanation of it.

**The per-set drop to 44.5 kg is therefore superseded, not deferred.** It was live from 2026-12-15,
offered again today, and he chose to hold instead — and the hold answered the question the drop was
designed to work around. Struck from the next-session column rather than carried forward.

Next A session **49.5 kg** (pin 47 plus one 2.5 kg add-on, +5.3 %), dropping back toward the bottom
of the range. The overshoot is two reps, so the step is sized from the table rather than from the
AMRAP.

#### The leg press is calibrated for the first time, and the staged approach is finished

**8/8/9 at 120 kg, failing on the tenth** — one rep past the range top, and **the first time this
slot's AMRAP has landed anywhere near its range.**

The slope is now the evidence rather than the extrapolation:

| Session | Load | AMRAP | Reps bought per +20 kg |
|---|---|---|---|
| 2026-12-15 | 80 kg | 23 | — |
| 2026-12-19 | 100 kg | 18 | −5 |
| 2026-12-23 | 120 kg | **9** | **−9** |

A slope that steepens as the load rises is exactly what approaching a true 5–8 region looks like.
**The 2026-12-19 extrapolation to 130–150 kg was too high**, which is the expected direction for an
estimate resting on two uncalibrated points — and it is why that session prescribed a staged jump
instead of the calculated target.

**The local-endurance caveat is retired rather than deferred.** 2026-12-19 recorded that a leg
press at 18 reps might be bounded by local endurance rather than force, in which case the load
would keep absorbing steps without the rep count falling into the range. One step has now cost nine
reps, so force is the limiter and the caveat is withdrawn.

Next A session **125 kg** (one 5 kg pin step, +4.2 %) — a one-rep overshoot is a table step, and
the staged era on this slot is over.

#### The calf raise step was sized from the wrong instrument, and this page made that call

**15/18 at 75 kg, failing on the nineteenth**, against 15/17 at 70 kg. **A +5 kg step bought one
extra rep and no fall-back toward the range bottom at all.**

A correctly sized increment costs reps. This one did not, so 75 kg is still well below a 10–15 rep
load and **the 2026-12-19 decision to size this slot from the table rather than from the AMRAP was
wrong.** That session read the two-rep overshoot as small; the slot's own history said its counts
were floors, which is the context that should have outranked the overshoot's size.

Next A session **90 kg** (+20 %, three 5 kg pin steps), sized from the AMRAP, with set 2 again a
true AMRAP and the step sized from the AMRAP again if it runs past 15. **Expect one jump not to be
enough** — the leg press needed two, and a second consecutive overshoot here is the staged approach
working rather than failing.

The caveat the leg press just shed applies here with more force, and is recorded rather than acted
on: a calf raise is the movement in this plan most likely to be bounded by local endurance, in
which case the load will keep absorbing steps without the rep count entering the range.

#### The lateral raise has run out of grid, and the extension lever is spent

**20/18 at 25 kg, failing on the nineteenth.** Four sessions at an unchanged load: 14/13 → 15/14 →
16/14 → **20/18**. Four reps on each set, which is the clearest vindication in this plan of the
2026-12-15 decision to extend the range rather than take the load step.

Double progression does not formally close — set 2 is two short of 20 — so **25 kg holds for one
more A session**. But the slot is one session from a decision it cannot defer again, and the
arithmetic is already fixed: this machine has **no add-on weights** and its stack coarsens to 5 kg
steps from 25 kg upward, so the only available step is **25 → 30 kg = +20 %** on a side-delt
accessory, with a fall to roughly 10–12 reps.

**Extending the range a second time is not available.** It would push a lateral raise past 20 reps,
where the limiter stops being the side delt and becomes local endurance. The lever was used once,
correctly, and it is spent — the jump is what remains. **His decision next session.**

Worth separating from the calf raise, because the two look alike and are not: set 2 at 18 is a
genuine limit two reps under the range top, so **this load is correctly calibrated and has run out
of equipment**, where the calf raise's is still far below limiting.

#### The pushdown is measured at last, and it is above its range

**9 then 8 at 18.75 kg, both at failure.** The slot's first session in which both sets found a
limit, and it inverts what the slot has been assumed to be.

**The prescribed test was overtaken by the result.** Set 1 was to be stopped deliberately at 10 reps
to see whether a shorter first set lifted set 2, after 2026-12-19's 12/7 — this slot's largest fade.
It went to failure at 9 on fresh muscles instead, which is an undershoot of an instructed stop and
therefore a genuine limit rather than a floor. **The test is inconclusive rather than failed:** set 1
could not be held back, because the load does not permit 10 reps fresh. What it did deliver is the
flattest profile the slot has produced — **−11 % against −42 %** at the same load and handle — which
is what the test predicted a shorter set 1 would do, arrived at through the load rather than the
instruction.

**The finding is that 18.75 kg sits above a 10–15 rep load**, not inside it. Two failure stops below
the range *bottom* mean the range is not reachable at this weight, so waiting for reps the load
forbids is not a progression plan. **The question for the next A session is whether to come down one
grid step** — raised in the recap, his decision.

**The tower is now partly identified: Life Fitness**, his report at the machine. The series key
stays `Cable Pushdown` and is deliberately **not** renamed to include the make — the name was fixed
at the first row on 2026-12-05 and renaming would fork the history for a cosmetic gain.

**The registry gap is narrowed, not closed, and one figure in it is now suspect.** The make still
does not say *which* of the two towers a row used, so attribution from the data alone remains
impossible. Worse, the registry's **1.25 kg stack steps for this tower was never measured**: the
2026-12-17 cable-tower survey corrected the curl, face pull and Pallof towers to 2.5 kg pin steps
off a 1.25 kg first plate plus two 0.625 kg add-ons, and explicitly left the pushdown towers
untouched. So a one-step drop cannot be quoted as a figure yet — **what is needed is the printed
steps and the add-ons, as two separate questions**, asked at the machine rather than photographed.

#### The ab crunch's first full prescription, and three sets is what the load costs

**13 / 12 / 9, every set to failure** — the slot's first three-set session (the 2026-12-19 baseline
ran two, which is normal for a ramp session) and **the first exercise in this series in which no set
is a floor.**

Double progression does not close: set 1 is two reps below the top and set 3 is one rep below the
*bottom*. **30 kg is correctly calibrated and marginally above a three-set 10–15 load** — set 1
failing at 13 on fresh muscles is what fixes that, and the monotonic 13/12/9 fade is fatigue
accumulating, not a dropped set.

Against 2026-12-19's 10 (choice) / 11 (failure), only the 11 → 12 comparison is real; the 10 was a
floor. Hold 30 kg and climb all three sets toward 15, expecting set 3 to be the slow one — it now
starts 25 reps deep where on 2026-12-19 it did not run at all. When the range closes the only step
is **+5 kg = +16.7 %**, the same coarse-step problem as the lateral raise and the standing leg curl.

**The form cue was issued before set 1 this session** rather than mid-slot, which is the correction
the 2026-12-19 rows needed. Whether he applied it was not asked, and per the Pallof slot's lesson
that question is unanswerable afterwards: next session it becomes a **pre-set criterion** instead.

#### The seated row's increment landed exactly where an increment should

**10 / 9 (choice) / 8 (failure at the ninth).** Double progression does not close — set 3 is two
reps below the 6–10 top — so **45 kg holds** and the reps are the currency.

**The step was correctly sized, and that is the point worth recording:** +2.5 kg (+5.9 %) converted
10/10/10 into 10/9/8. Against this session's calf raise, where +7.1 % bought an extra rep, it is a
direct illustration that a step size is judged per slot against that slot's own AMRAP and never
from the increment table.

Set 2 carries `choice`, which is unusual on a working set and is recorded as reported rather than
reinterpreted: it makes set 2 a floor alongside set 1 (stopped at the range top), leaving set 3 as
the session's only measurement on this slot.

**Ordering caveat, and it does not bite:** this slot ran second today, directly after the chest
press, where on 2026-12-19 it ran third in plan order. A press does not pre-fatigue a pull, so the
rows stay comparable.

#### Cardio: the LT1 step test ran, and it answers a question open since 2026-12-11

20 min treadmill straight after the lifting, converted from a cumulative clock (5/7/9/11/15/20 →
5/2/2/2/4/5). Duration-weighted mean **115 bpm**, every segment under the 129 ceiling. **W52's third
cardio session and an extra one** — the week was already 2/2 before it, so nothing was owed.

| Block | Speed | HR |
|---|---|---|
| Warm-up, 5 min | 5.5 km/h | 105 |
| Step, 2 min | 6.0 km/h | 112 |
| Step, 2 min | 6.5 km/h | 118 |
| **Step, 2 min** | **7.0 km/h** | **128, peak 130** |
| Easy out, 4 min | 6.5 km/h | 125 |
| Cool-down, 5 min | 5.5 km/h | 110 |

**130 bpm arrives at 7.0 km/h, not at the lab's 6.3.** The 2025-09-09 test put LT1 at 130 bpm /
6.3 km/h; the same heart rate now sits **0.7 km/h faster, an 11 % pace improvement at the aerobic
threshold.** Four sessions had pointed this way (6.5 km/h at 122, 122, 120, 120 bpm) and this is the
first to *measure* it rather than imply it, which is what the retest was prescribed for.

**Two caveats, pulling in opposite directions.** Each step ran only ~2 min, so heart rate had not
plateaued and the true steady state at 7.0 km/h is somewhat above 128 — that biases the finding
conservative. Against it, the test ran on legs that had just done 18 sets including 120 kg of leg
press. Neither is quantified; the direction of each is what is recorded.

**Segment 5 is not an independent observation.** 6.5 km/h at 125 bpm is heart rate decaying out of
the step test, the same non-observation as the post-block cool-downs of 2026-12-20 and -22.

**The threshold end is untouched and stays untouched.** 8.0 km/h reproduced its predicted 155 bpm on
both 2026-12-20 and -22. So the aerobic end has moved while LT2 has not — one coherent picture for
someone returning to training, and exactly why the two ends were retested separately rather than the
whole table being discounted.

#### The cumulative clock, for the sixth consecutive session

5/7/9/11/15/20, converted. Read as durations the six lines total 67 minutes, several times any
session on file. Per the 2026-12-21 note the ask has been dropped and the arithmetic check is the
control; the conversion is stated here and in the row note rather than being requested again.

### Cardio-only, 2026-12-22 — the first session to earn the progression step

45 min treadmill, no lifting, **5.02 km**, duration-weighted mean **139.2 bpm**. Second hard session
on file and the first to satisfy every clause of the 2026-12-20 rule, so **the window moves to
14–19 min**.

| Block | Prescribed | Delivered | HF |
|---|---|---|---|
| Warm-up | 10 min ≤ 129 | 5 min @ 5.5, 5 min @ 6.5 km/h | 118, 124 |
| Bridge | 3 min ~140 | 3 min @ 7.5 km/h | 155 |
| **Hard** | **17 min @ 8.0, 155–168** | **7 + 10 min @ 8.0 km/h** | **155, 163** |
| Easy out | 15 min ≤ 129 | 7.5 min @ 6.0, 7.5 min @ 5.0 km/h | 130, 120 |

**Executed block for block as written — the first time a cardio prescription has been.** 17 minutes
at the window's exact top, both hard segments under the 168 bpm cap, and the speed went *up* into
the block and never came back down. The 2026-12-20 failure mode (8.5 → 8.0 mid-block) did not recur,
which is the one clause that session missed. Counting the bridge, 20 min sat at or above 155 bpm.

#### Every matched speed ran 5–22 bpm hotter than 2026-12-20, and that is the session's real finding

Same treadmill, same structure, two days apart:

| Speed | 2026-12-20 | 2026-12-22 |
|---|---|---|
| 5.5 km/h | 96, 102 | **118** |
| 6.5 km/h | 120–122 *(four earlier easy sessions)* | **124** |
| 8.0 km/h | 153, 158 | **155, 163** |
| 6.0 km/h cool-down | 118 | **130** |

A uniform offset across warm-up, work *and* cool-down is a **state effect, not a fitness change** —
nobody loses 20 bpm of warm-up economy in 48 hours. Three candidates are present in today's record
and none is established:

- **900 ml of Holy Energy from 13:00**, i.e. caffeine on board at 19:12, where 2026-12-20's
  afternoon session carried none.
- **Fluid at 1650 ml against a 2500–3000 ml training-day band at session time.** Hypohydration
  raises heart rate at a fixed workload and is the best-evidenced of the three.
- **A full Workout B plus sauna roughly 31 h earlier**, and a 19:12 start against an afternoon one.

**Do not read 163 bpm at 8.0 km/h as a decline and do not re-anchor LT2 off it.** The step to 14–19
min still stands — the rule's clauses are duration, speed and the 168 bpm cap, all met — but the
next qualifying session should be checked on a day without caffeine and inside the fluid band
before this is treated as his normal cost.

**His recap answer rules out the one benign explanation: it felt harder too.** Asked whether the
session *felt* harder than 2026-12-20 or merely looked that way on the watch, he said harder. So the
offset was not a strap artefact or a misread — the same workload genuinely cost more that evening,
and perceived effort moved with heart rate rather than against it. That raises the value of the
three state candidates and removes a fourth that would otherwise have sat unexamined. It does **not**
identify which one: a hard session two days after the previous one, with caffeine on board and
500–850 ml short of the band, is three plausible causes wearing the same symptom.

### The block was not a ceiling — his answer, 2026-12-22

Asked whether 17 min at 8.0 km/h was the top of what is sustainable or whether he had minutes left,
his answer was **"ich denke es wäre noch etwas gegangen"**. So the block ended because the
prescription said 17, not because he ran out — and 17 min is a **floor on his capacity, not a
measurement of it**, the same distinction `stop_reason` draws on the strength series.

**This does not change the step, and the reason matters.** The progression rule he set is +2 min per
qualifying session to a ceiling of 25; it is deliberately not "add as much as he had left", because
nothing in the series measures how much that was. 14–19 stands. What his answer does change is the
confidence in it: the window is now known to be behind him rather than possibly ahead of him, so the
next sessions should keep qualifying and the ceiling arrives in roughly three more steps.

**Third time this ambiguity has decided something, and it is now the series' main gap.** The 10
minutes of 2026-12-20 could not be graded, the floor of 12 was read off delivery rather than
capacity for the same reason, and today a prescribed top was reached with room to spare. Each time
the answer came from asking him afterwards. **The fix is a `stop_reason` on the cardio series** —
`prescription | failure | choice` — which would let the progression rule read capacity directly
instead of inferring it from a duration that only records what was asked for. Not added yet: it is
a schema change to a Yuvomi-backed series and needs his word.

> **Answered 2026-12-29: no column, and the proposal is withdrawn.** His decision, and the reason
> is in this paragraph's own terms: the progression step is a fixed +2 min, so nothing the rule
> reads would change. See the closed open item at the end of this page; do not re-propose it.

#### No new zone evidence at either end, deliberately

The 7.5 km/h bridge averaging 155 bpm sits **above** the lab's TDL band (142–154 at 7.1–8.0 km/h)
and would ordinarily read as hot at the tempo end. It is a 3-minute ramp out of 124 bpm, so its mean
*understates* the steady state — but the whole-session offset above explains it without any
threshold having moved, and one ramp segment cannot separate the two. Segment 6 (6.0 km/h at 130)
is heart rate **decaying out of the hard block**, the same non-observation as segment 7 on
2026-12-20, and is not an LT1 reading.

So the four-observation LT1 contradiction and the open easy-ceiling retest are **untouched**: this
session offered no clean low-intensity steady state, because the warm-up was itself offset.

#### Two notes on how it was run

**The clock was cumulative for the fifth consecutive session** (5/10/13/20/30/37.5/45 → 5/5/3/7/10/
7.5/7.5). The 13-minute line breaks the raster exactly where the bridge sat, 37.5 is not a plausible
block length, and read as durations the seven lines total 108 min. Per the 2026-12-21 note the ask
has been dropped: convert, and state the arithmetic check.

**All treadmills were occupied at the prescribed start.** He was told to run the HF-capped warm-up
on any machine and hold the hard block for a treadmill, since 8.0 km/h is what the progression rule
is written against — a bike or cross-trainer can satisfy the 155 bpm floor and still leave the
window unable to advance. One freed up before the warm-up was needed elsewhere, so the substitution
never happened and the whole session is treadmill.

### Workout B, 2026-12-21 — the fourth full B session, and the vertical pull is re-based

All seven slots, 21 sets, run in **plan order for the first time** (compounds first, cable tower
last). That was prescribed deliberately: slot 3 was setting a new baseline, and running the cable
curl first — as he chose to on 2026-12-17 — would have set it on pre-fatigued biceps. The cost
landed where it was meant to, on the curl, and it is visible in the numbers below.

| Slot | Result | Stop | Next B session |
|---|---|---|---|
| 2 Shoulder Press | 8 / 8 / **9** @ 20 kg | failure @ 10 | **24 kg** — progression closes |
| 1 Hip Thrust | 8 / 8 / **6** @ 90 kg | failure @ 7 | hold 90 kg |
| 3 Latzug (Gym 80) | ramp 40×6, 55×6 · **65×8**, 60×9, **60×6** | failure ×3 | **60 kg**, new baseline |
| 4 Leg Curl | 20 / 20 / **14** @ 20 kg/leg | failure @ 15 | hold 20 kg |
| 5 Cable Curl | **12** / **10** @ 16.25 kg | failure, failure | hold 16.25 kg |
| 6 Face Pull | 15 / **15** @ 15.0 kg | failure @ 16 | **15.625 kg** — progression closes |
| 7 Pallof Press | 15 / 15 / **12** @ 12.5 kg/side | form (position) | hold 12.5 kg |

**Six of the seven AMRAPs ended at a real limit**, which is the first session on file where that
is true of every slot that could produce one. The series is no longer carrying floors.

#### The hinge slot is force-limited, and that closes the question the pull-through opened

**8/8/6 at 90 kg, failing on the seventh rep of set 3**, with no lumbar takeover reported. The
prediction was written on 2026-12-17 and is not re-argued here: ~12 reps again would have meant
**position** — the cable pull-through's signature, which retired that implement — and 6–8 with the
position holding would mean **force**. It is force.

So the hinge does not need re-basing a second time, and the open item closes. **90 kg is also the
first calibrated load this machine has ever carried**: the 2026-12-17 ramp was stopped at the
prescribed 5 reps on every step, and the 75 kg baseline rested on a held position rather than a
found limit. The +20 % staged jump landed at 6 reps on the AMRAP, which is exactly where a staged
jump should land — two reps short of closing, so the load holds.

Do not quote the e1RM the tool prints for this machine. The belt-and-lever ratio is unknown, so
the stack figure is not the force at the hips and compares to nothing outside this station.

#### The shoulder press closed, and the deferral bought exactly what it was meant to

**8/8/9, failing on the tenth rep** — every set at or above the range top and the AMRAP finding a
genuine limit one rep past it. Next B session takes the machine's only step, **24 kg** (+20 %,
2 kg per side on a plate-loaded sled), with a fall back to roughly 5 reps expected and documented
since 2026-12-07.

**This is what the one-session deferral on 2026-12-17 was for.** That session closed the range on
sets 1–2 but gave 7 at failure on set 3, so the step was held back rather than taken on an
unclosed range. It now lands on a fully calibrated load. Where the limit sits has moved a long
way: 4 reps at 20 kg in the first B session, 9 now.

One caveat against reading the gain as four reps: this slot ran **first** today where on
2026-12-17 it ran thirteen sets deep. The ordering flatters today's number.

#### The vertical pull has a station, and the ramp design failed for the third time

He settled it at the machine: **Latzug (Gym 80)**, a fixed station — **one shared stack, so the
load is a total**, printed steps from 5 kg in 5 kg increments, **no add-on weights**. Both halves
asked separately, per the rule the cable towers taught. Grip fixed as the series standard:
overhand, hands just outside shoulder width.

**Worth recording against the plan's other Gym 80 machines:** at a 60 kg working load a 5 kg step
is **+8.3 %**, where the same grid is +25 % on the standing leg curl and +20 % on the lateral
raise. Same make, same steps, same absence of add-ons — and this slot has no coarse-step problem
at all, because the ratio decides and not the step. Nothing about the earlier two decisions
transfers here.

**The MTS's 30 kg does not carry across in any form.** That machine had a separate stack per side
and its figure was per side; a shared stack is a different load scale in kind, not in level, so
"half of 60" is not a conversion either.

**The ramp measured nothing, for the third baseline running.** Steps of 40×6 and 55×6 were both
stopped at the prescribed count by choice, so neither found a limit — and two 15 kg steps from 40
covered the region far too coarsely for a 5 kg grid. Set 1 at 65 kg then **failed at 8 on fresh
muscles**, which is a load at or above a three-set 6–10 figure, so sets 2–3 dropped to 60 kg
mid-slot. The session ended 65×8, 60×9, 60×6, all at failure.

**The baseline is 60 kg and it is a measurement rather than a floor** — three genuine failure
stops in one session, more than either of the other two new stations produced in their whole
baseline sessions. The steep 9 → 6 fade at an unchanged load is the ordinary direction, and its
obvious cause is the 65 kg opener. **The prediction for next session, written now:** set 1 at
60 kg on fresh muscles clearing 10 means today's fade was the opener and nothing else; 8 or fewer
puts a ceiling question on the table.

**The ramp design is the thing to fix, not his execution.** Fixed-rep steps are stopped by
instruction, so a clean-looking ladder can find no limit at all — hip thrust 2026-12-17, ab crunch
2026-12-19, and now this. Two steps then convert into working set 1, which is what was prescribed
today and is why the first true AMRAP arrived inside the baseline session instead of a week later.

#### The leg curl's extended range is working, and the AMRAP is not a decline

**20/20/14 at 20 kg per leg**, the AMRAP failing at 15. Both working sets jumped from 15 to 20 —
exactly what the 2026-12-17 range extension to 10–20 was adopted for, since this machine has no
add-ons and its only step is +25 %. Reps are the currency here and they moved.

**14 against 16 on 2026-12-17 is not a regression and must not be read as one.** Today's AMRAP
started **40 reps per leg deep** where 2026-12-17's started 30; session volume is 54 reps per leg
against 46. Under that load a 14 is at least as good as the 16 was. Six more reps on set 3 closes
the range, and then the +25 % step follows with a fall back to ~10–12 — the coarse tool working as
designed.

#### The curl paid for the session order, and the trade should hold

**12 / 10 at 16.25 kg, both at failure**, against 15/14 on 2026-12-17. The slot ran *fifth* today,
after five Latzug sets to failure; on 2026-12-17 it ran *first* of all seven by his choice. These
are the same slot measured after the pulling instead of before it, so the comparison runs against
today's rows in both the counts and the fade (−17 % against −7 %).

**The consequence is worth recording rather than rediscovering:** this slot's rows are now
comparable only to other plan-order sessions, so 12/10-ish is the honest baseline from here and
progression should be judged against *that*. Otherwise the slot looks permanently stalled while
nothing about the biceps has changed. If it does stall for two more sessions, the real question is
whether two sets of curls after five sets of pulldowns earn their place — and the alternative is
putting the curl back in front and letting the Latzug's set 1 pay instead. One of the two has to.

#### The face pull closed cleanly, and the AMRAP-sized step is vindicated

**15 / 15 at 15.0 kg, the AMRAP failing at 16** — a genuine limit *exactly* at the range top,
neither floor nor overshoot, and the cleanest close this slot has produced. The +20 % jump was
sized from 2026-12-17's 21-rep AMRAP rather than from the table; a table step would have been
+5 % and bought nothing.

**The predicted fall-back to 12–14 did not happen**, which says the old load was even further
below limiting than the 21 suggested. Every earlier "15" on this lift remains a floor.

**But this slot's own caveat is now live.** The face pull is deliberately light because the limiter
is meant to be *control* — load beyond that turns it into a rhomboid swing. A 20 % jump absorbed
with no rep cost is also what a changed movement looks like, and **nothing in the data separates
the two**. He was cued and reported no breakdown, but whether he watched for it was not asked.

**Location answered in the recap: the rear shoulder, on the back** — the rear delt, which is the
tissue this slot exists for, and *not* where a torso-driven swing would be felt most (that is
between the shoulder blades and across the mid-back). So the clean reading is the better-supported
one and **15.0 kg reads as correctly calibrated**, not above the control limit. It is evidence
rather than proof — a set can be swung and still be felt in the rear delt — and the torso half of
the question went unanswered, so the next step is taken on the location while the lean becomes a
**pre-set stop criterion** rather than another post-hoc question. Same correction the Pallof slot
took the same day.

#### The Pallof press is answered: trunk, not arms — and a prescription error was found

**15 (clean) / 15 (hip joined from rep 13) / 12 (stopped at the hip)**, the final set at a
positional limit. Two things close here and they close in opposite directions.

**The cue works.** He reported set 1 in the **lateral trunk on the side away from the tower**,
directly reversing 2026-12-17's "largely in the shoulders". The four-point cue — elbows locked,
press out **once** and hold 2–3 s, hands at sternum height, ribs down and glutes squeezed — was
given *before* the slot this time rather than between sets. The slot stays; the suitcase-carry
fallback is not needed. Keep issuing the cue, because it is the only guard the exercise has.

**His recap verdict, 2026-12-21: the hold was sustainable, but the execution is still hard.** Those
are two separate findings and the second is the live one. *Sustainable* retires the failure mode
the carry fallback existed for — the cue does not decay across the slot, so the suitcase carry can
stay retired. *Still hard* says the difficulty has moved rather than gone: holding the position is
now the work, which is exactly what an anti-rotation slot is supposed to feel like, and it matches
the hip giving out before the arms did. So difficulty here is **not** a reason to change anything
— no load drop, no cue change, no substitution. Watch only that it does not turn back into the
arms taking over, which is the failure the cue guards and the location question detects.

**And it produced the slot's first real measurement.** Every count ever logged here — 15/15/15 on
2026-12-13, 15/15/15 on 2026-12-17 — was stopped at the prescribed range top. Today's 12 is the
first time this lift has found a limit at all.

**The load holds at 12.5 kg per side for a third session, now for a measured reason.** Double
progression closed formally on 2026-12-17 and the tool still prescribes 13.125 kg; the position
fails *inside* the range on sets 2 and 3, so the load is limiting by the criterion this slot
actually uses. Hold until all three sets reach 15 with the position intact.

**A prescription error, found mid-slot and worth more than the session:** the
stop-at-first-compensation instruction was given for set 3 only, so set 2 ran to the prescribed 15
having lost the position at 13 and carried three reps of a movement this slot does not train. **On
a position-limited lift that criterion belongs on every set.** Reps past the position are not
lower-quality reps; they are a different exercise. Written into the slot note.

**The history does not carry forward cleanly**, and this is the harder half to say: the 15s from
2026-12-13 and 2026-12-17 predate the cue and may measure the arm-driven version. The slot
re-baselines here — not by load, which is unchanged, but by what the rep count is *of*.

#### He proposed a Sygnum machine for the anti-rotation slot — declined, for the third time

He photographed a station and asked to replace the Pallof press with it. Refused in-session, and
the answer does not depend on which of the two machines the frame is: **a rotary torso machine
produces rotation under load where this slot exists to resist it**, and the trunk-flexion reading
would be anti-extension, which workout A already covers three times a week. Either adoption leaves
**anti-rotation trained nowhere** — the exact gap the core slots were created to close on
2026-12-05. Same answer as 2026-12-07 and 2026-12-17.

**As an addition rather than a replacement it is a separate and legitimate question**, and it is
his. The caveat recorded on 2026-12-17 stands and still needs researching rather than asserting:
the lumbar spine has little available rotation, so a machine that fixes the pelvis and loads
rotation concentrates it where least of it is designed to happen.

#### Cardio: the week's easy session, and LT1 evidence for the fourth time

15 min treadmill straight after the lifting — 5.0 / 6.0 / 6.5 km/h at **105 / 115 / 120 bpm**,
duration-weighted mean 113.3. Every segment under the 129 bpm ceiling, and the duration is the
**bottom** of the 15–30 window: the prescription offered 25 min with an explicit 15-min fallback
after a full session, and he took it. That is the fallback working, not a shortfall.

Placement is compliant — the 2026-12-07 rewording forbids a *hard* run before leg work, not an
easy one after it.

**6.5 km/h at 120 bpm, for the fourth consecutive easy session** (122, 122, 120, 120). That is
above the lab's 6.3 km/h LT1 pace at ten beats below its 130 bpm LT1 heart rate. **Four
observations is past the point of another row note.** The cheap retest is a step test inside an
easy session: raise the speed in 0.5 km/h steps until the watch reads 130 and record the speed.
It was offered today and not needed, since he stopped at 6.5. **Prescribe it explicitly next easy
session.**

**The contrast with the threshold end is not a contradiction.** On 2026-12-20 the same lab test
held exactly — 8.0 km/h gave 153 then 158 against a predicted 155. So the aerobic end has moved
and the threshold has not, which is one coherent picture and the reason the easy ceiling and the
hard floor should be retested separately.

He went to the sauna afterwards. Uncounted fluid loss, so any hydration verdict for today is a
**floor**, not a pass.

#### The clock misread survived being asked about — stop relying on the ask

The three cardio lines came as "5 min / 10 min / 15 min", a cumulative treadmill clock, for the
**fourth consecutive session**. What is new is that this session's prescription had **explicitly
asked for per-block durations** and it made no difference.

So the ask is not the control. The arithmetic check is: figures rising by a constant step, and a
naive sum several times anything on file. **Convert first and state the reading, rather than
asking and trusting the answer** — the rule in `coaching-a-live-session.md` says asking up front
is "the only thing that prevents the misread", and that is now falsified. Detection still fails
quietly whenever the naive sum is merely large rather than absurd.

#### Two prescriptions in the tool were wrong, and one would have been loaded — found 2026-12-21

Generating this session's successor surfaced a defect worse than the retired-machine one, because
it produces a *plausible* number rather than an obviously stale one.

`prescribe()` took `top = max(weights)` from the last session and paired it with **every** rep
count in that session. On a single-load session that is correct and it has been correct all along.
On a session with a ramp or a mid-exercise drop it fuses a load he could not hold with reps earned
at a lighter one:

| Slot | Session | Tool said | Truth |
|---|---|---|---|
| Ab Crunch Machine | 2026-12-19: ramp 15/25/35, then 30/30 | **35 kg**, aim for 12 | 35 kg **failed at 5 reps**; the baseline is 30 |
| Latzug (Gym 80) | 2026-12-21: 40/55 ramp, 65, then 60/60 | **65 kg**, aim for 10 | 65 kg failed at 8; the session dropped to 60 |

The ab crunch figure had been standing since 2026-12-19 and was live for the **next** A session,
which is the one about to be run. It reads exactly like a normal continuation.

**Fixed:** the prescription now reads the **trailing run** of sets — those at the load the final
set was performed at — and names the excluded loads in its own `why` line, so a window taken over
three of five logged sets cannot look like silently lost rows. The trailing run is the right
window rather than `min()` or the mode: the final set is the AMRAP, `stop_reason` is already read
off that row alone, and a drop mid-exercise is a decision the sets after it carry out.
Single-load sessions are unaffected.

**Also fixed, same cause one layer up:** the session summary rendered "65 kg × 6/6/8/9/6", which
states that nine reps were performed at 65 kg when they were performed at 60. It now renders per
load — "40 kg × 6, 55 kg × 6, 65 kg × 8, 60 kg × 9/6" — in both the terminal overview and the HTML.

### Cardio-only, 2026-12-20 — the first hard session on file

45 min treadmill, no lifting. Ten segments, **4.85 km**, duration-weighted mean **127.6 bpm** —
which is the figure that caused the tooling defect below, because the session was anything but easy.

| Block | Duration | Speed | Pace | HR |
|---|---|---|---|---|
| Warm-up | 5 min | 5.5 km/h | 10:55/km | 96 |
| Warm-up | 5 min | 5.5 km/h | 10:55/km | 102 |
| Transition | 3 min | 7.5 km/h | 8:00/km | 140 |
| Ramp | 2 min | 8.0 km/h | 7:30/km | 153 |
| **Hard** | **5 min** | **8.5 km/h** | **7:04/km** | **164** |
| **Hard** | **5 min** | **8.0 km/h** | **7:30/km** | **158** |
| Easy | 5 min | 6.5 km/h | 9:14/km | 130 |
| Easy | 5 min | 6.0 km/h | 10:00/km | 120 |
| Easy | 5 min | 5.5 km/h | 10:55/km | 118 |
| Cool-down | 5 min | 5.0 km/h | 12:00/km | 115 |

**Prescription met.** The plan asks for 10–15 min at 155+ bpm: 10 min were held at 155+ (164 then
158), 12 min at 153–164 counting the ramp. **First cardio-only day**, per the structure agreed
2026-12-19, and the first time *"the hard session belongs on a day without a leg session"* was
satisfied without being stretched — every lifting day in this plan is a leg day, which is why the
rule had been unsatisfiable since 2026-12-07.

Reported as a **cumulative treadmill clock** for the third session running (5/10/13/15/20/25/30/
35/40/45) and converted. Certain rather than probable this time: the 13-minute line breaks the
5-minute raster at exactly the point the prescribed transition block sat, and read as durations the
ten lines would total 163 min. Paces derived from the km/h he reported.

#### The threshold anchor held — and that cuts against the LT1 evidence

The 2025-09-09 lab put LT2 at **155 bpm / 8.0 km/h**. Today 8.0 km/h gave 153 bpm climbing and 158
descending, and 8.5 km/h gave 164. **At the threshold end the 15-month-old test describes him
well.**

That is the opposite of what three easy sessions showed: on 2026-12-11, -17 and -19 he ran *above*
the 6.3 km/h LT1 pace at 120–122 bpm, roughly 10 bpm better than the test predicts — and this page
has been reading the whole model as a floor on that basis.

**Both readings can be true, and the distinction is worth more than either.** The honest statement
is that the **aerobic end may have moved while the threshold has not**, which is a normal shape for
someone returning to training: easy-pace economy recovers before threshold power does. It is one
hard observation against three easy ones, so it does not settle anything — but it does mean a
retest should report LT1 and LT2 separately rather than being read as a single verdict on the
model's age. **The prediction that separates them:** if this reading is right, the next hard
session will again find 155+ at or near 8.0 km/h while easy sessions keep sitting ~10 bpm under
the predicted heart rate for their pace.

**Segment 7 is not an LT1 observation.** 6.5 km/h at HR 130 appears to contradict the earlier
120–122 at that speed, but it came directly out of the hard block with heart rate still decaying.

#### `cardio_due` classified this session as easy — found and fixed 2026-12-20

The defect, in the direction that matters: **all four read paths reported *"owed: hard"* on the
very day the hard session was finally run.** `cardio_due` in `dashboard.py` classified a session by
its duration-weighted **mean** heart rate against the 129 bpm easy ceiling, and this session's mean
is 127.6 — so a 45-minute session containing 10 minutes at 155–164 bpm came out `easy`.

This is exactly the failure the series is stored per **segment** to avoid, in the schema's own
words: *a mean heart rate over 30 minutes cannot distinguish an easy run from 20 minutes near max
with a walk either side.* The data was right, stored at the right grain, and the consumer collapsed
it back to a mean.

**The spec was right and the code was wrong** — `plan.json`'s hard kind states `hr_floor_bpm: 155`
and `duration_min: [10, 15]`, which only a per-segment test can evaluate. Classification is now
**minutes at or above the floor**.

Verified rather than asserted: re-classifying all seven sessions on file changes **only this one**
(easy → hard) and leaves the other six identical, and `next`, `overview`, the HTML export and the
vault dashboard's collector all now read 2 easy / 1 hard / nothing owed. The vault dashboard binds
`dashboard.py` once at module import, so the running user unit was still serving the old classifier
until it was restarted.

### Workout A, 2026-12-19 — the fourth full A session, and the first A under the AMRAP rule

Logged live, slot by slot. All seven slots done, plus an extra easy cardio session. **Every one of
the seven final sets carried a stop reason, and all seven were `failure`** — the first session in
the series where no slot's last set was left ambiguous, and a sharp contrast with 2026-12-15, whose
A rows carry no stop reason at all because the rule was adopted that same day.

| Lift | This session | Against 2026-12-15 | Next A |
|---|---|---|---|
| Leg Press | 8 / 8 / **18** @ 100 kg, stop `failure` | 8 / 8 / 23 @ 80 kg | **step again from the AMRAP — see below** |
| Chest Press | 8 / 8 / **7** @ 47 kg, stop `failure` | 8 / 8 / 7 @ 47 kg | **his call — the set-3 drop is live** |
| Seated Row | 10 / 10 / **10** @ 42.5 kg, stop `failure` | 10 / 10 / 9 @ 42.5 kg | **45 kg** |
| Lateral Raise | 16 / **14** @ 25 kg, stop `failure` | 15 / 14 @ 25 kg | hold 25 kg |
| Cable Pushdown | 12 / **7** @ 18.75 kg, stop `failure`, usual tower | 9 / 9 @ 17.5 kg, second tower | hold 18.75 kg |
| Calf Raise | 15 / **17** @ 70 kg, stop `failure` | 15 / 14 @ 70 kg | **75 kg** |
| Ab Crunch Machine | ramp 15/25/35, then 10 / **11** @ 30 kg, stop `failure` | — (new machine) | 30 kg, 3 sets |

#### The leg press overshot again, and 100 kg is still not a 5–8 rep load

**8/8/18 at 100 kg**, ten reps past the top of the range, against 8/8/23 at 80 kg. The staged jump
decided on 2026-12-15 was right in direction and still short: +20 kg bought five fewer reps where
a load at its 5–8 ceiling should have bought fifteen.

**Twenty kilos buying five reps is itself the measurement**, and it is the first usable
load-to-reps slope this slot has produced — both earlier AMRAPs sat on uncalibrated loads. Taken
at face value it puts a 5–8 rep load somewhere near 130–150 kg, which is a *larger* extrapolation
than the one rejected on 2026-12-15 and rests on two points. So the staged approach repeats rather
than resolves: **120 kg next A session** (+20 %), three sets of 5–8, set 3 a true AMRAP, and step
again if it runs past 8. Do not read the e1RM the tool printed (~160 kg, flagged as a PR): Epley
holds to roughly 12 reps and 18 is well past it.

Worth separating, because it changes what a third overshoot would mean: a leg press at 18 reps may
be bounded by local endurance rather than by force, in which case the load will keep absorbing
steps without the rep count falling into the range at all. If 120 kg returns another double-digit
AMRAP, that reading moves from a caveat to the leading explanation.

#### The chest press ceiling is now tested rather than inferred

**8/8/7 at failure, identical to 2026-12-15.** He chose to hold 47 kg over the offered per-set
drop, which is what converts a reading into a test: 2026-12-15 retired the fatigue explanation on
the grounds that rest had been applied and the shape recurred, and holding the load once more
with rest no lever leaves no competing account. **47 kg is at its three-set ceiling.**

The new information is the stop reason. 2026-12-15's set 3 carried none, so its 7 could have been
a floor; today's was taken to a genuine failure, so **7 is a measurement** and the slot is one rep
from closing on a load that will not give it.

That makes the per-set drop of set 3 to **44.5 kg** (the 2.5 kg add-ons permit it) the live
option — no slot in this plan has tried a per-set load drop, and it converts a recurring short set
into three honest ones. **His call, offered rather than applied.** The alternative is to keep
holding and accept 8/8/7 as the working reality until it becomes 8/8/8.

This is the fifth consecutive A session where push finished at or near failure.

#### The seated row closed the cleanest progression in the series

**10/10/10 at failure on the eleventh.** All three sets at the top of the 6–10 range with the final
set stopped at a real limit *exactly* at the top — neither a floor nor an overshoot, which no other
slot has managed. Against 10/10/9 at the same load on 2026-12-15, where set 3 failed one rep below
the top at RPE 10: the load was at its limit then and is exactly spent now. **45 kg next A session**
(pin 40 + both 2.5 kg add-ons, +5.9 %), dropping back toward the bottom of the range.

Second genuine failure stop on a pull in this series, after 2026-12-15's row. Both are on the same
pin machine, which is what the equipment hypothesis predicts he judges accurately, so neither
bears on the cable question.

#### The calf raise's history turns out to be floors

**15/17 at failure**, two reps past the top of the 10–15 range. **Set 2 exceeding set 1 is the
diagnostic shape**: fatigue only accumulates, so set 1 did not stop at a limit — it stopped at the
range top by choice.

That reads backwards over the whole slot. 2026-12-11's 15/15 at 65 kg and 2026-12-15's 15/14 at
70 kg contain counts equal to the range top that are now **floors rather than measurements**, so
the 65 → 70 kg step bought reps off a load that was already not limiting and proves nothing about
the increment. Same blind spot as the leg press's three sessions of set 3 at 8 and the face pull's
15s — the third instance of it in this series, and all three were invisible until a real AMRAP ran.

The overshoot is only two reps, so unlike the leg press this one is a table step rather than an
AMRAP-sized one: **75 kg next A session** (+7.1 %).

#### The pushdown resumed on the usual tower, and the set-to-set drop is the largest on file

**12/7 at 18.75 kg, usual tower** — he confirmed it when asked, so these rows continue the
2026-12-11 rope series and 2026-12-15's second-tower rows stay the parallel segment they were
logged as. Against 10/7 at the same load and handle: set 1 up two reps, set 2 identical, and set 2
now carries a failure stop where 2026-12-11 had none.

The load holds — set 2 is three reps below the *bottom* of the 10–15 range. The −42 % set-to-set
drop is this slot's largest (2026-12-11: −30 %, 2026-12-05: −25 %, and 2026-12-15's flat 9/9 was
on the easier second tower). A set 1 taken to 12 by choice and a set 2 that fails at 7 is
consistent with set 1 costing more than its rep count shows; **worth one test — a shorter set 1
next time, and see whether set 2 moves.**

**The registry gap stays blocking.** The usual tower is still unidentified, so nothing in the data
says which machine a row used; today it was established by asking him, which does not scale.

#### The ab crunch machine is identified, measured and baselined

The slot's last open question since 2026-12-15 is closed. He sent a photo and answered two direct
questions, which together settled what the photo alone could not:

- **It is a seated trunk-flexion station** — back against the seat pad, padded lever arm across
  the front of the torso, ankle rollers over a footplate, trunk flexes *forward*. The frame is
  also the common build for a combined abdominal/back station, so the direction of travel was
  asked rather than read off the image.
- **Stack printed 5 → 70 kg in 5 kg steps, and NO add-on weights** — he confirmed the second half
  at the machine. That is the lesson the cable towers taught in December applied in advance: the
  printed plates and the add-ons are two separate questions, and a photo answers only the first.
  **5 kg is therefore the smallest real step**, recorded rather than inherited.
- Pad setting **Stufe 1**, his report. Whether the arm or the seat carries further numbered
  positions is not yet known.

**The ramp measured nothing until its last step**, which is the shape to expect and worth naming
again: 15 kg and 25 kg were both stopped at the prescribed 10 reps by instruction. 35 kg gave 5
reps and he reported the force ran out — a genuine limit, and the ramp's only observation. One step
back to **30 kg** then gave 10 by choice and **11 at failure**, inside the 10–15 range, so the
baseline rests on a found limit rather than on a held position.

**A caveat on the first two ramp steps.** They ran before the flexion-versus-hip-hinge cue was
given, and he reported the movement as correct only from the third step. So 15 kg × 10 and
25 kg × 10 may not measure the same movement as the rows below them. It costs nothing here —
neither was a measurement anyway.

Next A session: 30 kg, **three** sets (two were performed in a ramp session, which is normal),
climbing toward 15. When the range closes, the only step is +5 kg on a 30 kg accessory — **+16.7 %**,
the same coarse-step problem as the lateral raise (+20 %) and the standing leg curl (+25 %), so
weigh extending the range against taking the jump rather than stepping automatically.

#### Cardio: an extra easy session, and LT1 evidence for the third time

25 min treadmill straight after the lifting, five 5-min segments, 5.0 → 6.5 → 5.0 km/h, HR
105 / 108 / 114 / 120 / 105, duration-weighted mean **110 bpm**. Every segment under the 129
ceiling. Reported as a cumulative treadmill clock again (5/10/15/20/25) and converted; same
correction as 2026-12-17.

**This is W51's third cardio session and its second easy one**, so it is extra rather than owed.
The hard session is still outstanding and is planned for a cardio-only day on 2026-12-20.

**Segment 4 ran at 6.5 km/h — above his measured LT1 pace of 6.3 — at HR 120, well below the LT1
heart rate of 130.** Third consecutive session pointing the same way, after 2026-12-11 and
2026-12-17. The 2025-09-09 test predates his cessation by 14 months and reads as a floor; three
observations is the point at which **a retest is worth more than a fourth note**.

#### Two cardio-only days per week — agreed 2026-12-19, and the reason is structural

His proposal, mid-session: two cardio-only sessions a week, on days without lifting. **Agreed, and
the argument holds for the hard session specifically.**

Every lifting day in this plan is a leg day — A has the leg press and calf raise, B the hinge and
the leg curl. The rule *"the hard session belongs on a day without a leg session"* is therefore
**unsatisfiable inside the current structure**, which is why it was stretched on 2026-12-07 and
why the hard session has been owed again all of W51. A dedicated day is the only thing that fixes
it; nothing else does.

**The easy session does not need one.** Under 129 bpm after lifting is active recovery and has now
worked three times (115, 116, 110 bpm). Making it standalone costs a trip for no gain.

**A correction he made, and it stands.** The reply first warned against placing the hard run
*before* a lifting day. He pointed out that the rule is about a single day's ordering, and two
separate days satisfy it in either order — correct, and the warning was wrong as stated. What
survives is weaker and is a watch item rather than a constraint: a threshold run the day before
leaves the calves and hamstrings fatigued going into the session. At roughly 24 hours that is
usually recovered, and if the leg numbers drop after a cardio day the series will show it.

**The cost worth stating:** three lifting plus two cardio days is five training days, and the plan
names adherence as the dominant variable. Against that, he has now hit 3/3 in two consecutive
weeks (W50 and W51), which is a better foundation than this page assumed when it was written.

#### The mirror was prescribing a retired machine again — found 2026-12-19

Generating this session's successor surfaced the same defect the 2026-12-15 session found in the
hinge slot, in the **vertical pull**: his decision of 2026-12-17 to leave the MTS latzug was
recorded in the row notes and on this page, and `plan.json`'s `exercise` field still named it. So
`next`, `overview` and the HTML were all offering **"MTS Latzug → 32.5 kg × 6–10 (up from 30 kg)"**
— a load on a machine he had already retired, and with **B as the next session**, i.e. the very
next time he would have lifted it.

Nothing was lifted on it, as in December's instance, because the next B session had not happened.
But the pattern is now twice-confirmed and worth stating as a rule rather than an incident: **a
retirement decided mid-session is recorded faithfully in prose and dropped from the mirror, because
nothing fails when it is.** The decision is days old before the slot comes round again.

Slot 3's `exercise` is now `null`, the retired name is kept in `exercise_retired`, `increment_kg` is
`null` rather than inheriting 2.5 kg, and the pending block carries the availability argument, the
closed-segment rule and what to settle at the machine. All three read paths were re-run and render
the slot as *"pick the machine first"*.

### Workout B, 2026-12-17 — the third full B session, and the first under the AMRAP rule

Logged live, slot by slot. All seven slots done, plus the week's easy cardio. **1 h 30 min lifting**
— the longest session on file, and the reason is scope rather than pace: a new machine identified
from photographs and ramped from zero, two stacks re-measured mid-session, and two machines
occupied at their rotation point. He opened by pulling the three cable-tower slots to the front,
his choice rather than a forced reordering.

| Lift | This session | Against 2026-12-13 | Next B |
|---|---|---|---|
| Hip Thrust Machine | ramp 25/40/55/70, then 5 / 8 / **12** @ 75 kg, stop `form` | — (new machine) | **90 kg — staged, see below** |
| Shoulder Press | 8 / 8 / **7** @ 20 kg, stop `failure` | 6 / 6 / 5 @ RPE 9.75 | hold 20 kg — one rep to close |
| MTS Latzug | 10 / 10 / **12** @ 30 kg per side, stop `failure` | 10 / 10 / 8 @ form limit | **32.5 kg** per side |
| Leg Curl, standing | 15 / 15 / **16** @ 20 kg per leg, stop `form` | 13 / 12 / 12 | **no step exists — his call, below** |
| Cable Curl | 15 / **14** @ 16.25 kg, stop `failure` | 12 / 12 | hold 16.25 kg |
| Face Pull | 15 / **21** @ 12.5 kg, stop `failure` | 13 / 15 @ 11.25 kg | **15 kg — sized from the AMRAP** |
| Pallof Press | 15 / 15 / 15 @ 12.5 kg per side | 15 / 15 / 15 @ 11.25 kg | **deferred — see the shoulder question** |

**Six of seven final sets carried a stop reason, and five of those were real limits.** That is the
first session in which the rule adopted on 2026-12-15 actually ran on a full rotation, and it did
the job it was adopted for: the same stop reason read *too light* (face pull 21, hip thrust 12),
*exactly spent* (leg curl 16, shoulder press 7) and *closed and slightly light* (latzug 12) from
rep counts alone. No RPE was asked for and none was needed. The open item's stated failure
mode — that stop reasons would go uncollected the way RPE did — did not materialise on its first
full test.

#### The hinge slot has a machine, and the baseline is a floor rather than a measurement

The hip thrust replaced the retired cable pull-through. **It is a Gym 80 station branded
"Booty Optimizer"** — he named the make after the rows were logged, so the series key stays
`Hip Thrust Machine (Booty Optimizer)`; renaming it would fork the history for a cosmetic gain.

Two facts were settled at the machine before the first row, as the slot's pending note required:

- **It is selectorised, not plate-loaded.** He reported it as plate-loaded when naming the
  station and a stack photo corrected that within the minute — the shrouded column reads as a
  plate post head-on. **5 kg steps, 5 to 105 kg**, so `increment_kg` is 5.0 and the slot has
  roughly three jumps of headroom before the machine runs out.
- Setup, now in the registry: pad at the lower edge of the shoulder blades, belt over the hips,
  feet far enough forward for vertical shins at lockout.

**The ramp found nothing, and that is worth stating plainly rather than glossing.** Every step —
25, 40, 55, 70 and then 75 — was stopped at the prescribed five reps by choice, so no step tested
form or capacity. The ramp is **inconclusive, not complete**, and 75 kg entered the series as a
held position rather than a found limit. The fifth step was then logged as working set 1, because
after 25 ramp reps a further climb costs more than it measures.

**Set 3 is the only row in the slot that measures anything: 12 reps at a form limit, against a
5–8 range.** A four-rep overshoot, so the plan's own rule applies and the step is sized from the
AMRAP rather than from the table. **90 kg next B session** (three stack steps, +20 %), three sets
of 5–8 with set 3 again a true AMRAP, and step again if it runs past 8.

**The caveat was real: asked at the recap, he answered that the lower back took over** — the
lockout was being reached through lumbar extension rather than hip extension. So 12 reps measures
**position control under fatigue, not glute capacity**, and the usual rep-to-load extrapolation
does not hold on this row.

That does not invalidate it. A lumbar takeover at the end of a long AMRAP is the *expected* form
stop on a hip thrust, and 12 reps against a 5–8 target still says the load is light. **What it
changes is that 90 kg becomes a test with a named prediction rather than a plain step**, and the
two outcomes are diagnostic:

- **90 kg returns roughly 12 reps again** → the load rise bought nothing and the limiter is
  **position, not force**. That is the exact signature that retired the cable pull-through on
  2026-12-13 (two AMRAPs at 26.25 and 31.25 kg, both 12 reps at RPE 8), and this slot would be
  position-limited in a different way.
- **90 kg returns 6–8 with the position holding** → the limiter is force and the baseline is
  simply catching up.

One session cannot separate them, which is why the prediction is written down before the load is
lifted rather than after.

**Two setup faults are the likelier cause and are cheaper than any load change**, so they get
applied first: feet too close to the hips turn the movement into a quad-and-back push — the shins
should be vertical *at lockout*, which puts the feet further forward than feels natural — and
chasing extra height at the top produces lumbar hyperextension rather than more hip extension.
The lockout is a **neutral pelvis with the ribs down**, not a maximum arch.

**The stop criterion for the next AMRAP is tightened accordingly: end the set at the *first* rep
whose lockout comes from the back**, not after several. A count that includes three compensated
reps measures neither capacity nor position.

#### The shoulder press stopped being a ceiling

**8/8/7 at failure, against 6/6/5 at RPE 9.75 on 2026-12-13.** Every set up two reps at an
unchanged load, the largest session-over-session gain this slot has produced — and it ran **sixth
of seven** rather than second, because the machine was occupied at its rotation point. The
comparison therefore runs against these rows, not in their favour.

This is the slot the plan has flagged since 2026-12-07 as the clearest case of *push finishes near
failure*: RPE 9, then 9.75, now a failure stop at 7. **The pattern holds and the ceiling moved** —
the same limit now arrives three reps later. The load holds at 20 kg with one rep to close, which
is the right outcome: the machine's only step is 4 kg (+20 %, plate-loaded with 2 kg plates), and
deferring it by one session makes the jump land on a fully calibrated load.

#### The latzug's 32.5 kg is finally earned, and it settles the 2026-12-13 ambiguity

**10/10/12 at failure.** The 32.5 kg per side has been proposed twice and withdrawn twice — on
2026-12-07 it came from a ramp with a maxed final set and no effort data, and on 2026-12-13 it was
explicitly superseded when the AMRAP gave 8 at a form limit. This is the first AMRAP this lift has
ever taken to failure, so the step rests on a found limit.

**It also resolves the contradiction this page has been carrying since 2026-12-13.** That session
logged set 2 (10 reps) at RPE 9 and set 3 (8 reps, form limit) at RPE 8 — a shorter set reported
as easier than the longer one before it, left standing as either a mis-reported figure or a
technical stop with reserve remaining. Today, same load and identical sets 1–2, the final set went
to 12 at genuine failure. **The second reading wins:** 2026-12-13's 8 was a form stop with real
capacity left, and the load was never the obstacle.

The result is understated by the ordering, which is the stronger version of the claim: this slot
ran **last of seven**, after the cable curl had been pulled to the front of the session, so twelve
reps to failure came on pre-fatigued biceps where 2026-12-13's eight came on fresh ones.

#### The leg curl earned a progression that does not exist

**15/15/16 at a form limit** — the AMRAP one rep past the top of the 10–15 range, which is the
cleanest possible result: a real limit found immediately above the range, so 20 kg per leg is
exactly spent rather than merely closed.

**And he checked the machine: there are no add-on weights.** That question has been open since
2026-12-07 and was asked three times; the 2026-12-14 photo could not settle it because the stack
sits behind a mesh guard. So the only available step is **20 → 25 kg, +25 %** on a 10–15 rep
accessory — and that exact jump was taken on 2026-12-07 and collapsed to 8 reps.

The slot has therefore earned a step it cannot take, which is a property of the equipment rather
than of him. **This is structurally identical to the lateral raise on 2026-12-15** (no add-ons,
+20 % the only step), where the answer was to extend the rep range rather than take the jump, and
the arguments carry across intact: a hamstring accessory at 15–20 reps is productive work, the
volume logic counts sets rather than loads, and a 25 % jump buys a session or two of broken-down
sets. Recommended, **not applied — his decision**: extend to **10–20 at 20 kg**, climb both
working sets toward 20, then take the 25 kg and expect a fall to ~10–12.

#### Three cable slots exposed a registry figure that was never measured

The session's most consequential finding is not a lift. **12.5 kg was prescribed for the face pull
and does not exist as a pin position**, which sent him to photograph the stack.

- The tower steps **2.5 kg off a 1.25 kg first plate** (1.25 / 3.75 / 6.25 / 8.75 / 11.25 /
  13.75 …), not the **1.25 kg** `plan.json` and the registry had carried since 2026-12-05.
- **Plus two 0.625 kg add-ons**, which he reported a minute later — so the smallest real step is
  **0.625 kg**, the usable grid is pin +0 / +0.625 / +1.25, and the prescribed 12.5 kg existed
  after all, as pin 11.25 plus both add-ons.

**The wrong figure survived six weeks because nothing it produced ever looked wrong.** Every cable
load ever logged — 11.25, 16.25, 18.75, 26.25, 31.25 — sits on the 2.5 kg pin grid, and a finer
grid contains all of them, so an assumed 1.25 kg step produced reachable numbers on every
occasion until one prescription happened to land between pins. Same class of failure as the
lateral raise's assumed increment, found the same way: by a load that could not be set.

**And the photo was only half an answer.** A stack photograph shows the pin plates and says
nothing about add-ons, which hang on the selector rod and sat out of frame — so the measured
2.5 kg was still four times the real step until he mentioned them. The general rule, now recorded
in the registry: **ask for the printed plates and the add-ons as two separate questions**, or a
"measured" increment remains half an assumption. Corrected for the cable curl, face pull and
Pallof press; the second pushdown tower (2026-12-15) is untouched and still unidentified.

#### The face pull was far too light, and the overshoot says why the slot's history is unreadable

**15 then 21 at 12.5 kg**, both stopped at failure — a six-rep overshoot on a 12–15 range. Next
B session **15 kg** (pin 13.75 + both add-ons), sized from the AMRAP rather than the table.

**Set 2 exceeding set 1 is the diagnostic shape, and it retires every "15" this slot has ever
logged.** A second set beating the first by six reps at the same load means set 1 did not stop at
a limit — it stopped at the top of the range by choice. So 2026-12-13's 15 and today's set 1 are
both **floors**, not measurements, and the rise from 11.25 to 12.5 kg proves nothing about the
increment: it bought reps because the load was already far below limiting. Same blind spot as the
leg press's three sessions of set 3 at 8.

One caveat bounds the prescription: this slot is **deliberately light**, because the limiter is
meant to be control — load beyond what he can control turns it into a rhomboid swing. A 21-rep
AMRAP says the load is too light for the rear delts *and* warns that a large jump risks changing
the exercise.

#### The Pallof press raised a question the plan cannot answer with a machine

**15/15/15 at 12.5 kg per side**, the load rise absorbed with no fall-back. On most slots that
reads as too light; here it does not automatically, because the limiter is position rather than
force, and a set can stop at 15 with the position still clean.

**He reported feeling the exercise largely in the shoulders**, and asked whether that is correct.
Some anterior delt is unavoidable — the arms hold the handle out against the cable — but *mostly*
shoulders is the signature of the **arms pressing** rather than the trunk resisting rotation,
which leaves the anti-rotation slot nominally filled and functionally empty. That is the same
failure mode that retired the captain's chair from workout A on 2026-12-15, in a different
movement. A four-point cue was given between sets 2 and 3: elbows locked, press out and **hold**
2–3 s, hands at sternum height, ribs down and glutes squeezed.

**Two unknowns therefore sit on this slot and the progression call is deferred until they close.**
The stop reason for set 3 was never reported, and whether the cue was applied on set 3 is
unreported — so three sessions of identical 15s may measure the arm-driven version of the
movement. Double progression formally prescribes 13.125 kg per side; applying it now would step a
load whose reps may not belong to the muscle the slot exists for.

**His second question — whether a guided machine would suit this slot better — has a flat answer:
no machine in the gym trains anti-rotation.** The ab crunch machine is anti-extension and has been
explicitly forbidden here since 2026-12-07, because adopting it would train anti-extension three
times a week and anti-rotation never.

**He then named a specific machine he had seen: a seated station that rotates left and right.**
That is a rotary torso machine, and it is the sharper version of the same error, because it looks
like a direct fit — it loads the obliques, and it is guided. **It trains the obliques in the
opposite role**: it *produces* rotation under load where this slot exists to *resist* it, so
adopting it leaves anti-rotation trained nowhere in the plan, which is the gap the core slots were
created to close.

A second argument against it is worth recording as a caveat rather than a finding, because this
page has not researched it: the lumbar spine has little available rotation and most trunk rotation
comes from the thoracic spine, so a machine that fixes the pelvis and loads rotation concentrates
it where least of it is designed to happen. That is the usual reason the machine is contested. **If
he wants to adopt it anyway, this gets researched properly first rather than asserted** — and it
would be an addition, never a replacement for the Pallof slot.

**The real fallback, if the shoulder problem survives the cue, is the suitcase carry** — already
listed as this slot's substitute, genuinely anti-rotation, and structurally immune to the failure
mode: the arms cannot press because they only hold a dumbbell. Price: the reps column holds
**metres per side** and it is a separate series that shares no loads with the Pallof press. The
side plank (seconds) is the third option. Both are free-standing, so neither removes the execution
question the way a machine would — which is exactly the trade, and it is his to make.

#### He wants to leave the MTS latzug, and the reason is availability

He asked mid-session whether a normal lat pulldown makes more sense, **because the gym has one MTS
and four fixed stations** — and this machine has now been occupied at its rotation point in two of
three B sessions.

**That argument is already settled policy in this plan**, from the pushdown's V-bar-to-rope switch
on 2026-12-11: a machine he can only sometimes get is a worse standard than one that is always
free, because an ad-hoc substitution every second session forks the series repeatedly with nothing
on the row saying which was used. One deliberate discontinuity beats a recurring undocumented one.

**The MTS's advantage is also going unused.** It was chosen on 2026-12-07 specifically because
independent stacks expose left/right asymmetry — and he has reported a single aggregate figure on
every set of every session, so the asymmetry has never once been observed. The justification no
longer transfers, in the same way the captain's chair's grip argument lapsed.

**His call: switch at the next B session, not today** — correct, since set 3 closed the range and
a change mid-rotation would have cost the measurement. The switch ramps a **new baseline**: one
stack instead of two and a fixed bar instead of independent handles, so the 30 kg per side does
not carry across and the rows up to 2026-12-17 are a closed segment. Settle the make and the grip
before the first row.

#### Cardio: the week's easy session, and LT1 evidence for the second time

25 min treadmill straight after the lifting, five 5-min segments, 5.5 → 6.5 → 5.0 km/h, HR
110 / 115 / 122 / 120 / 111, duration-weighted mean **116 bpm**. Every segment under the 129
ceiling. **Second consecutive easy session that was actually easy**, after 2026-12-11's 115 bpm.

Placement is compliant: the reworded rule forbids a hard run *before* leg work, not an easy run
after it.

**Segments 3 and 4 ran at 6.5 km/h — above his measured LT1 pace of 6.3 — at HR 122 and 120, well
below the LT1 heart rate of 130.** The same observation as 2026-12-11, now twice. The
2025-09-09 test predates his cessation by 14 months and reads as a floor; two sessions are not a
retest, but both point the same way.

W51 stands at **1 of 2**; the hard session is still owed and belongs on a day without leg work.

#### Two reporting corrections worth keeping

- **A figure that breaks a slot's pattern is queried, not logged.** He reported the latzug's set 1
  as 20 kg where the slot has stood at 30 since 2026-12-07; asked, he confirmed a typo. Written as
  given, the row would have read as a deliberate deload forever.
- **Five cumulative clock readings are not five durations.** The cardio arrived as
  "5 / 10 / 15 / 20 / 25 min", which is a treadmill clock, not segment lengths — 25 minutes total,
  not 75. Read as cumulative and flagged in the same turn.

#### A defect found in the mirror while recording the new machine

The hinge slot carried **two `increment_kg` keys**, left over from the 2026-12-15 edit that
inserted the `pending` block. JSON does not error on a duplicate key — the last one wins — so
setting the first to 5.0 parsed cleanly, showed the intended change in the diff, and read back as
`null`. The prescription would have stayed *"hold and measure the increment first"* on a machine
that had just been measured. Both keys now carry 5.0, and the effective value was verified by
parsing the file rather than by reading the diff.

### Workout A, 2026-12-15 — the third full A session

Logged live, slot by slot. All seven slots done; **54 minutes**, lifting only, no cardio. Two slot
reorderings, both his call and both correct: the calf raise was pulled forward to follow the leg
press on the same machine at a different seat (one queue instead of two), and the seated row went
ahead of the chest press (a pull does not pre-fatigue a press, the reverse would have).

| Lift | This session | Against 2026-12-11 | Next A |
|---|---|---|---|
| Leg Press | 8 / 8 / **23** @ 80 kg, RPE 8 / 8 / — | 8/8/8 @ 75 kg, RPE 8 | **large step — see below** |
| Calf Raise | 15 / 14 @ 70 kg, RPE 8 / 8 | 15/15 @ 65 kg | hold 70 kg |
| Seated Row | 10 / 10 / 9 @ 42.5 kg, RPE 9 / 9 / **10** | 10/10/10 @ 40 kg, RPE 8.5 | hold 42.5 kg |
| Chest Press | 8 / 8 / 7 @ 47 kg, RPE 9 / — / — | 8/8/6 @ 47 kg, RPE 10 | hold 47 kg — see below |
| Lateral Raise | 15 / 14 @ 25 kg, RPE 9 / — | 14/13 @ 25 kg, RPE 9 | hold 25 kg |
| Cable Pushdown | 9 / 9 @ 17.5 kg, **different tower** | 10/7 @ 18.75 kg | resume 18.75 kg on the usual tower |
| Captain's Chair | 12 / 7 / 10 BW | 15/12/8 BW | **retired — slot pending** |

**Three loads rose and the three increments behaved completely differently, which is the session's
main finding.** The same +5 kg step on the same machine gave a 23-rep AMRAP on the leg press and a
clean one-rep-short absorption on the calf raise, while +2.5 kg on the seated row produced the
first RPE 10 ever recorded on a pull. An increment table cannot predict this; only the AMRAP can,
which is the argument for taking one on every compound rather than stopping set 3 at the range top.

#### The leg press has never been tested, and 80 kg is far too light

**8/8/23.** Fifteen reps past the top of the 5–8 range — the largest overshoot in this series to
date, beating the cable pull-through's 12-against-a-5–8-range that triggered the hinge re-baseline.

The cause is visible in the history: **set 3 was stopped at 8 reps in every previous session**
(2026-12-05 ramp, 2026-12-07, 2026-12-11), i.e. at the range top rather than at a limit. So the
"working load" was never calibrated against failure at all, and the series has been adding 5 kg a
session to a number that started too low. Today's AMRAP is the first real observation of this
lift's capacity.

**Do not size the next load from the estimated 1RM.** The tool printed ~141 kg and called it a PR;
Epley holds to roughly 12 reps and 23 is nearly double that, so the figure is arithmetic rather
than a measurement — and e1RM is the number most likely to be quoted back later. The rep count is
the honest signal. A conservative read is that 80 kg sits somewhere near 55–60 % of a true max,
which would put a 5–8 rep load near 105–115 kg, but that band rests on exactly the extrapolation
just rejected.

**The recommendation is therefore a staged jump with the AMRAP as the measurement, not a
calculated target: 100 kg next A session** (pin 100, add-ons off — +25 %), three sets of 5–8 with
set 3 again a true AMRAP. If that still runs past 8 reps, step again. One slot overshooting by
fifteen reps is a stronger argument for a big step than any table, and a leg press is the movement
in this plan that can absorb one most safely.

Worth separating: 23 reps at a leg press may also be bounded by local endurance rather than force,
which would make the "too light" reading right and the extrapolation still wrong. The staged
approach is correct under both readings.

#### The chest press reading has changed: it is a ceiling, not fatigue

8/8/7 against 8/8/6, so one rep better — but **RPE 9 arrived on set 1 today**, where on 2026-12-11
the near-failure reading only came on set 3. Rest was explicitly flagged as the lever before the
slot began, and the shape recurred anyway.

**That retires the fatigue explanation the 2026-12-11 row note offered.** Three A sessions have now
produced 8/8 and never the third 8. The honest reading is that 47 kg is at its three-set ceiling
rather than that the third set is being mismanaged. Three options, none applied — his call:

1. Hold 47 kg again and expect the third 8 within a session or two.
2. Accept 8/8/7 as the working reality and move when it becomes 8/8/8.
3. **Drop set 3 alone to 44.5 kg** (the 2.5 kg add-ons permit it) to complete three full sets at a
   load that supports them. No slot in this plan has tried a per-set load drop; it is standard
   practice and would convert a recurring short set into three honest ones.

This is the fourth consecutive A session where push finished at or near failure, alongside both B
sessions' shoulder press. See *Push finishes near failure* in the 2026-12-13 section.

#### A pull reported at RPE 10, which bears on two standing hypotheses

Seated row set 3: 9 reps at 42.5 kg, **RPE 10**. The first genuine failure ever reported on a pull
in this series, and the increment behaved exactly as an increment should — the AMRAP found a limit
one rep below the range top instead of running past it.

It cuts against the **bouldering-derived reading** (2026-12-08) that every pull undershoots and no
push does: here a pull was reported at failure on a pin machine. It leaves the **equipment split**
(cables underestimated, plate and pin accurate) untouched, since a pin machine judged accurately is
what that hypothesis predicts. One row settles neither — the prediction that separates them is
whether his pull loads keep climbing disproportionately against his pressing, which is a question
for the series over months.

#### The Gym 80 lateral raise increment is measured, and it is not what the mirror said

**He read the stack: 2.5 kg steps from 5 to 20 kg, then 5 kg steps from 25 kg upward.** This closes
the last open registry row — open since 2026-12-05, after two photo attempts failed because the
stack sat in the background of frames taken for other questions.

`plan.json` had carried **1.25 kg**, which was an assumption that no measurement ever supported. The
correction is material rather than cosmetic: **his working load of 25 kg sits exactly at the
boundary where the stack coarsens**, so the next step on this lift is 25 → 30 kg, a **+20 %** jump
on a 12–15 rep accessory. That is the same structural problem as the shoulder press (4 kg, +20 %)
and the standing leg curl (20 → 25 kg, +25 %) — and the leg curl's version of it collapsed to 8
reps on 2026-12-07.

The slot is one rep from closing its range (15/14), so **the question of whether this machine has
add-on weights becomes live as soon as set 2 reaches 15**, possibly next session. It was never asked
because a 1.25 kg stack needed no add-ons to be progressible. If none exist, the options are to
extend the rep range upward at 25 kg or to accept a fall to ~8–10 reps at 30 kg.

#### The pushdown ran on a different tower, so today's rows are not comparable

The usual tower was occupied; he used another with **different weight steps**, rope and top pulley
otherwise identical. 9/9 at 17.5 kg, which reads as a regression against 10/7 at 18.75 kg and is
not one: tower-to-tower load is not equivalent, and the differing stack steps are direct evidence
the two are not the same model.

The one thing valid within the session is the **shape: a flat 9/9 with no drop-off**, against −30 %
on 2026-12-11 and −25 % on 2026-12-05. Tempting to read as improved set-to-set endurance, and it
cannot be — a tower whose cable ratio makes 17.5 kg genuinely easier explains it equally well.

**The slot's standing registry gap is now blocking rather than untidy.** The entry has said
*"Cable Pushdown — tower not identified"* since 2026-12-05, so nothing in the data says which
session used which machine, and three sessions have now used three implements (V-bar, rope on the
usual tower, rope on a second tower). A series whose implement changes every session cannot carry a
progression call. Either the usual tower gets identified — position in the gym, make, step size —
or pushdown loads only ever compare within a session. **Next A session resumes from the 18.75 kg
rope baseline on the usual tower**; today's rows are a parallel segment.

#### The captain's chair is retired on a form argument, not a failed progression

**His decision, mid-session after set 2: the station is replaced from the next A session.** He asked
whether the slot could move to a machine that guides the form better. It can — and unlike in
workout B, where the ab machine cannot substitute for the Pallof press, **here it is the
pattern-appropriate choice**, because this slot *is* anti-extension.

Recommended: the **ab crunch machine** (guided trunk plus a dialable stack), with the plan's
original nomination, the **cable crunch**, as the second option. **He has not named one**, so
`plan.json` slot 7 is `null` with a pending note rather than a guess.

The reps fell from 15/12/8 to **12/7/10** while he reported actively trying to curl the pelvis off
the back pad — and that is the reason to replace the station rather than evidence against him.
The cue is this exercise's single failure mode: with a supported back it is easy to raise the legs
from the hip alone, which leaves the anti-extension slot nominally filled and functionally empty.
A drop of three to five reps is what a correctly performed version of the same movement costs, so
**12/7/10 is plausibly a better session than 15/12/8 while reading as worse in the data** — and
2026-12-11's rows may measure a different movement entirely. A machine that enforces the position
removes the ambiguity along with the failure mode.

Set 3 recovering from 7 to 10 is worth noting against a fatigue reading: three sets do not usually
get easier. A set 2 that is the worst of three reads as a lapse in position, not as capacity.

**Rows from 2026-12-11 and 2026-12-15 are a closed segment.** Whatever fills the slot ramps a new
baseline; a loaded crunch and a bodyweight knee raise are different exercises and must not share a
series.

#### The mirror was still prescribing a retired lift — found 2026-12-15

Checking `dashboard.py` after editing slot 7 surfaced a live defect in the **hinge** slot: since
2026-12-13 its note has read *"retired, pending re-baseline, do NOT prescribe from the pull-through
rows"*, but the `exercise` field still named `Pull Through (Cable)`. **The code reads the field, not
the note**, so `next` and `overview` were both offering *"Pull Through (Cable) → 32.5 kg × 5–8 (up
from 31.25 kg)"* — a load for a lift his own decision had removed, with **B as the next session**.

Nothing was lifted on it, because the retirement was discussed in conversation and the B session had
not happened. But it is precisely the failure this page documented on 2026-12-11 for the add-on
increments, in a new location: **a reasoned decision written only in prose leaves the mirror
computing from the superseded figure, and the tool's output looks authoritative either way.**
Retiring a lift means setting `exercise` to `null` — a slot note does not move a prescription.

Both pending slots now render as *"pick the machine first"* in `next`, `overview` and the HTML.

### Workout B, 2026-12-13 — the second full B session

Logged live, slot by slot. **All seven slots done, and it closed the 3×/week target for W50** —
the first week to hit it; W49 managed one session. Two slots were occupied when the rotation
reached them, so the three cable-tower slots were pulled forward and the MTS Latzug and standing
Leg Curl ran last.

| Lift | This session | Against 2026-12-07 | Next B |
|---|---|---|---|
| Pull Through | 8 / 8 / 12 @ 31.25 kg, RPE 8 | 5 / 8 / 12 @ 26.25 kg | **retired** — see the section above |
| Shoulder Press | 6 / 6 / 5 @ 20 kg, RPE 9.75 | 5 / 5 / 4 @ 20 kg | hold 20 kg |
| MTS Latzug | 10 / 10 / 8 @ 30 kg per side, RPE 9 then 8 | 5 / 10 / 10 | hold 30 kg |
| Leg Curl, standing | 13 / 12 / 12 @ 20 kg per leg, RPE 8 | 8 @ 25, then 10 / 12 @ 20 | hold 20 kg |
| Cable Curl | 12 / 12 @ 16.25 kg, RPE 8 then 9 | 10 / 9 | hold 16.25 kg |
| Face Pull | 13 / 15 @ 11.25 kg, RPE 6 | 12 / 12 | **12.5 kg** |
| Pallof Press | 15 / 15 / 15 @ 11.25 kg per side | — (new) | **12.5 kg** per side |

**Every slot gained reps at an unchanged load, and only two of seven earn more weight.** That is
the double-progression scheme working as intended rather than a stall: the reps are the currency
until they reach the top of the range at ≤2 RIR.

**The RPE column did the deciding this session, and twice it overruled a figure the previous
session had already written down.** The MTS Latzug's planned 32.5 kg and the Leg Curl's planned
22.5 kg were both **superseded, not deferred** — each came from a 2026-12-07 ramp with a maxed
final set and *no effort recorded on any set*, which is precisely the evidence an RPE column
exists to replace. Today both lifts reported for the first time (RPE 9 and RPE 8) and both read
as hold. The Face Pull moved the other way: 15 reps at **RPE 6** is not a slot that needs another
consolidation session, so it steps up even though set 1's 13 reps leave the formal condition
unmet.

**One reading does not add up and is left standing rather than reinterpreted.** On the MTS Latzug
he logged set 2 (10 reps) at RPE 9 and set 3 (8 reps, stopped at form limit) at RPE 8 — the
shorter, form-limited set reported as *easier* than the longer one before it. Either an RPE is
off, or "form limit" meant he stopped on technique with effort still in reserve, which is a
different stop from failure and would make the 8 an understatement. Worth one question next
session; the load holds under either reading, since 10/10/8 is short of the range top regardless.

**Push is finishing near failure while pull finishes inside the range.** Shoulder Press ended at
RPE 9.75 today and had RPE 9 on 2026-12-07; Chest Press ended at RPE ≥9.5 in both A sessions
(2026-12-05 and 2026-12-11). The pulls — Latzug, Seated Row, Face Pull, Cable Curl — all finish
with reps in reserve. Two sessions per pattern is not a finding, but it is now a pattern across
the rotation rather than a property of one machine.

**Equipment facts corrected mid-session, both by his own observation:**

- **Shoulder Press increment is 4 kg, not 5** — the machine carries 2 kg plates that the
  2026-12-07 inventory missed, so the step is 2 kg per side (20 → 24 kg, a 20 % jump rather than
  25 %). An answer given earlier in the same session asserted there was no sub-5 kg option; wrong
  on the plates, though the hold at 20 kg follows from reps and RPE either way.
- **Its logged load is the SUM of both sides** (10 kg per side), settling an ambiguity he raised.
  Unlike the MTS Latzug and the standing Leg Curl, this machine is not per-side — the sum reading
  had been *inferred* from the 5 kg step out of 2.5 kg plate pairs and is now his own report.
- **MTS Latzug seat is 9, not 12.** He confirmed the 12 was a mis-record rather than a setting he
  has since changed, which matters more than the number: the rows stay **one comparable segment**,
  where a moved seat would have split 2026-12-07 from everything after it, since seat height
  changes the pull angle and range of motion. Corrected retroactively on all three baseline rows.

**Still unreproducible, and still unanswered after three asks:** the MTS Latzug's leg pad is
stepless with no scale, and the Gym 80 Leg Curl's add-on weights have not been checked. The
latter now blocks a real decision — without add-ons the only step is 20 → 25 kg, a 25 % jump on a
10–15 rep accessory, and that is exactly the jump that failed on 2026-12-07.

### The hinge slot is being re-based — decided 2026-12-13

**Keven's call, made mid-session after the third set: the machine changes next B session.** The
cable pull-through is retired from slot 1; which movement replaces it is **still open** (see
*Open questions*).

The evidence is two AMRAPs that refused to move. On 2026-12-07 the AMRAP gave **12 reps at
26.25 kg at RPE 8**; on 2026-12-13, after a deliberate four-step jump, it gave **12 reps at
31.25 kg at RPE 8**. A 5 kg load rise bought exactly zero reps and no extra perceived effort,
which is not what a strength gain looks like.

That is the ceiling the slot note predicted when the lift was chosen on 2026-12-07: **the limiter
on a cable pull-through is the cable pulling him forward, not his hips.** An AMRAP that lands on
12 regardless of load is the position failing, so the e1RM the series now reports for this lift
(43.8 kg, up from 36.8) measures the apparatus rather than him. Carrying the arithmetic forward
would have prescribed **~37.5 kg for 5 reps — five stack steps at once**, which is exactly the
blind extrapolation the re-baseline exists to avoid.

Today's rows stay as logged: double progression *was* formally satisfied (8/8/12, all at or above
the top of the 5–8 range, max RPE 8 < 9). The slot is being retired despite a clean progression
pass, not because of a failed one, and **rows up to and including 2026-12-13 are one segment of
the hinge series; whatever replaces it starts a new baseline** rather than continuing these loads.

**The session ran long, and his own account is the better explanation.** Asked about it, Keven said
the time went into **finding the machines and working out how to perform the exercises** — not into
the sets. That is the correct reading and it reframes the ramp problem: an eight-set vertical pull
was a symptom of meeting an unfamiliar machine, not of bad ramp discipline. Both matter, but the
dominant cost on a first-ever session is orientation, and it is a **one-off cost** — the machines
are now named, the settings recorded, and the loads known. The ramp rule still stands for future
new machines (five reps per step, working load in three or four steps), but no process change is
warranted on the basis of this session's duration. **Do not read it as evidence that the template
is too long**; the next B session is the first one that can be timed meaningfully.

### Original status, 2026-12-05 (kept for the reasoning)

**Workout A ran on 2026-12-05** (a Saturday — and as of 2026-12-06 the schedule has no fixed
weekdays at all, so there is no rotation to shift; see *Shape* below). All
six A slots now have a machine, a setting and a logged working load — see the registry below and
`data/training/sessions.csv`. Bodyweight recorded: 80.7 kg.

**The baseline is still incomplete**: Workout B — hinge, vertical push, vertical pull, hamstrings,
biceps, rear delt — has never been run, so six patterns have no machine and no load. The dashboard
correctly reports `Baseline captured: NO` until that session happens. **How it gets filled is now
settled: machines and loads for B are chosen live, in the gym, during the session** (Keven,
2026-12-06) — the same way A was. So nothing is pending from him beforehand; the gap closes by
training B and reporting each machine as he goes.

Supplied 2026-12-06:

- **Gym: "Fit In"** (Karlsruhe). Machines seen so far are Hammer Strength, Gym 80 and cables.
  **It has its own page since 2026-12-25: [[Fit-in Daimlerstrasse]]** — Daimlerstrasse 1–5, opening
  hours, and the station list as the log actually evidences it. The operator spells it "Fit-in".
- **No injuries, pain or limitations** at present — so exercise selection is unconstrained.

Still not supplied, and not to be estimated:

- **session length** — he cannot estimate it yet, having no routine to judge by. It will become
  observable from the logged sessions rather than being asked for again.

### Effort calibration, measured 2026-12-05

The first session gave real data on the known beginner trap, and it is worse than a single bias:
his RPE calls were wrong in **both directions**, by several reps, depending on the exercise.

| Lift | Ramp stop | What the working sets did |
|---|---|---|
| Leg Press | 75 kg, RPE ~7–8 | 2 × 8 — on target |
| Chest Press | 47 kg, RPE ~8–9 | 8 then 9 reps at RPE ~9–10 — **overshot**, effectively to failure |
| Seated Row | 33 kg, RPE ~8 | 12 then 14 reps — **undershot**, well above the 6–10 window |

So "RPE 8" meant ~2 RIR on one machine and ~6 RIR on another in the same hour. Consequence: for
the first weeks, trust the **rep count against the prescribed range** over his RPE figure when
deciding whether to add load. The range is observed, the RPE is a guess that is currently
unreliable.

### The error is equipment-specific, not a general bias — measured 2026-12-07

Workout B doubled the sample and overturned the simplest reading of the table above. His RPE calls
were not uniformly wrong; they split cleanly by **equipment type**:

| Lift | Equipment | Ramp-stop call | AMRAP actually gave | Error |
|---|---|---|---|---|
| Pull Through | cable tower | RPE ~8 at 5 reps | **12 reps** | ~7 reps under |
| Cable Curl | cable tower | "nothing left" at 10 | 9 on the next set | reserve remained |
| Shoulder Press | plate-loaded | "maybe 1 more" at 5 | 5, then 4 | **accurate** |
| MTS Latzug | pin + add-ons | stopped by choice at 5 | 10, 10 | under, but untested |

Read with 2026-12-05 (Chest Press overshot, Seated Row undershot — both selectorised), the pattern
that survives is: **he underestimates effort badly on cables and judges plate-loaded and pin
machines roughly correctly.**

### His own explanation supersedes the proposed mechanism — 2026-12-07

**Asked that evening, he answered: "Ich bin am Kabelzug recht unsicher was die Ausführung angeht,
vielleicht hängt es damit zusammen."** That is a better explanation than the one below, and it was
available only from him.

The mechanism proposed here was *perceptual*: a cable gives constant, smooth resistance with no
mass to decelerate and no visible plate stack moving, so the proprioceptive cues that say "this is
heavy" are mostly absent, while a plate-loaded sled delivers inertia, a direct line of force and a
visible load. Plausible, and it predicted the split correctly.

But his account points at something simpler: **he stops because he does not yet trust the
movement, not because the muscle is close to done.** On an unfamiliar cable exercise the limiter is
confidence in the execution; the plate-loaded press is a short, obvious push he can read. That
explains the same data with no claim about proprioception at all, and he has direct access to the
experience where this page only had seven numbers.

**The two explanations make different predictions, which settles it without guessing.** Technique
uncertainty **fades** as the movements become familiar, so the cable error should shrink over the
next few sessions. A perceptual deficit in how cables feel would **persist** indefinitely. The
next full rotation therefore distinguishes them — that is what to watch, rather than re-arguing it.

**What changes in practice:** nothing about the two rules below, but their reason changes, and so
does the real fix. If the cause is familiarity, the answer is reps at a manageable load to groove
the pattern — which is exactly what the plan's 3 × 5–8 and 2 × 10–15 ranges already do — and the
load is not the thing to push hardest right now. Treating it as a perception problem would have
meant loading more aggressively to compensate, which on a movement he is unsure of is the wrong
direction.

Noted for the record, not as a proposal: the CLOSED *in-person form coaching* item under
*Open items* sets its own trigger as "technique problems or pain show up in the log". A
self-reported uncertainty about execution is a partial match. It stays closed — he asked for it not
to be re-raised unprompted (2026-12-04) — and this is recorded only so the trigger is traceable.

Two consequences, both already applied above:

- **On cables, do not stop the ramp on feel — take at least one more step than feels right**, and
  always take the last set as a true AMRAP. The pull-through's baseline is only correct because the
  AMRAP caught the error; stopping at his RPE 8 call would have set a load ~7 reps too light.
- **On plate and pin machines his call can be trusted** for load decisions, which is the first
  usable thing to come out of this measurement.

This is a hypothesis with four data points on one side and three on the other — re-check it after
the next A/B rotation rather than treating it as settled. If it holds, it is more useful than
"improve your RIR estimates", because it says *where* to distrust himself.

### A third reading arrived with his training history — 2026-12-08

**Keven has bouldered ~3× a week for the last three to four years** (reported 2026-12-08, see
[[Bouldering]]). The vault did not know this when either explanation above was written, and it
reorganises the same seven data points: sorted by **movement pattern** rather than by machine,
**every pull undershot and neither push did** — and the two misfits of the equipment hypothesis
disappear, since the Seated Row is selectorised and the MTS Latzug is a pin machine, both of which
it predicts he judges correctly.

The mechanism is the part the vault previously lacked: years of bodyweight pulling leave real
capacity in his back and arms with **no reference for where that limit sits under an external
load**, while pressing is genuinely new and therefore honestly reported. Full table and the
caveats on [[Bouldering]].

**This does not displace his own cable explanation** — that is first-hand and this is inference —
and the two are compatible. What separates them is a prediction, not an argument: his explanation
says the error shrinks on every unfamiliar movement, pushes included; this one says it persists on
pulls specifically, and that **his pull loads climb faster and settle disproportionately high**
against his pressing. That is visible in `data/training/sessions.csv` over the next months, so
neither needs re-arguing now.

**It also corrects the word "novice" that this page uses throughout.** He is new to external loads;
he is not untrained, and the 3×/week target is the frequency he already sustained for years in
another modality. The programming below is unaffected — a low-to-middle starting volume is right
either way — but the adherence risk is lower than a true beginner's, and his pulling capacity is
probably ahead of his pressing by more than the baseline loads suggest.

### Effort reporting may need to stop being a scale — his question, 2026-12-15

**He raised it himself after the session:** *"Ich denke ich kann es einfach noch so gar nicht
einschätzen was noch drin ist (Die RPE). Also generell. Vielleicht müssen wir da anders ran
gehen?"* That is a sharper diagnosis than the three readings above, because it questions the
instrument rather than his use of it.

**The data says he is right, and says something more specific: he can recognise failure, he cannot
estimate distance from it.** Those are two different skills, and RPE conflates them.

| What he was asked to do | Evidence | Verdict |
|---|---|---|
| Report effort *at* failure | Row RPE 10 at 9 reps (2026-12-15); Shoulder Press 9.5–10 at 5 reps (2026-12-13) | **accurate and internally coherent** |
| Estimate reps left *before* failure | Pull Through: RPE 8 called at 5 reps, AMRAP gave 12; Chest Press 2026-12-05: RPE ~8–9 call, actually went to failure | **wrong by up to 7 reps** |

The row that settles it is today's seated row: 10/10 at RPE 9 then 9 at RPE 10 — effort up, reps
down, fully consistent. He is not a bad reporter. He is being asked an unanswerable question on the
working sets and an answerable one on the last.

**A second problem is ours, not his: the scale has false precision.** The series contains 8.5, 8.75
and 9.75 — the last one a midpoint this assistant computed from a span *he* gave ("9.5 to 10"),
which is honest about the span and then stores a quarter-point as if it were read off an instrument.
Nobody resolves perceived effort to quarters. The plan's progression rule then tests `RPE < 9.0`
against exactly those invented decimals.

#### The redesign — APPLIED 2026-12-15 on his instruction ("Passe die Planregel entsprechend an")

1. **Working sets carry no effort number.** If distance-from-failure cannot be estimated, a figure
   there is noise that looks like data.
2. **The AMRAP is the measurement.** It already proved itself three times in one session: the rep
   count alone said *too light* (leg press 8/8/23), *exactly right* (seated row 10/10/9) and *at its
   ceiling* (chest press 8/8/7). The RPE added nothing those counts did not carry.
3. **The last set reports a stop reason, not a score** — `failure` / `form` / `choice`. He can
   answer that with certainty, and it is strictly more informative: "stopped at form limit" versus
   "stopped at failure" is exactly the ambiguity that made the 2026-12-13 MTS Latzug rows
   unreadable, and no number would have resolved it.
4. **Where a reserve estimate is genuinely wanted, the question is a binary** — "two more reps, yes
   or no?" — because a judgement about a small concrete number is answerable where an abstract 1–10
   scale is not.
5. **The RPE condition is out of double progression.** The rule no longer reads "at ≤2 RIR"; the
   AMRAP rep count and its stop reason carry it.

**`choice` is the value that earns the change.** It marks a final set that found no limit, which is
not a detail — it is the leg press's entire three-session history. Set 3 was stopped at the range
top every time, so 5 kg was added to an uncalibrated load three sessions running, and nothing in the
data said so until a real AMRAP returned 23 reps. A bare rep count cannot distinguish "eight was all
he had" from "eight was where he stopped counting"; the stop reason can, and it is the one question
he can always answer.

**What was lost, stated rather than glossed.** RPE was kept partly because *its drift over weeks was
meant to be how the calibration itself gets measured*, and that measurement ends here. The
counter-argument that won: eleven sessions in, the drift was never readable anyway — figures arrived
on some sets and not others, with invented decimals, against ranges he was not stopping at. A coarse
three-way stop reason collected on every final set is a better series than a decimal scale collected
unevenly. **RPE is still accepted and still stored when he volunteers one**, and the historical
column is untouched, because rows before this date were decided under the old rule and must stay
readable. It simply no longer decides anything.

**Not a reason to change anything on its own:** he has been training 3×/week for three to four years
in bouldering ([[Bouldering]]), where effort is judged by whether you fall off, not by a scale. The
instrument was new to him, not the effort.

#### What changed in the tooling, and one bug the change exposed

`plan.json`'s `progression` block now carries `decided_by: "amrap_reps"`, the three `stop_reasons`
with their meanings, and the full argument in its `_comment`. `sessions.csv` gained a
**`stop_reason`** column — set on the final set of an exercise only, empty on working sets by
design and on every row before this date. `training.py log --stop` and `amend --stop` write it;
`amend` refuses a `--stop` without `--index` on a multi-set day, because writing it across a session
would claim every working set was taken to a limit. Verified against a temp directory, and the
91-row migration to the new column was checked field-by-field (zero mismatches).

**Then the rule change surfaced a reporting bug that had been live all along.** `prescribe()`
detected an overshoot with `mean reps >= top of range`, and guarded the message with
`over_range and not all_at_top_range`. Today's leg press — **8/8/23 in a 5–8 range** — satisfies
both halves of that guard in the wrong direction: every set cleared the top, so the tool reported
*"all sets hit 8 reps"* and the 23-rep AMRAP, the loudest signal this series has ever produced,
never appeared in the output at all. The overshoot is now measured on the **maximum** rep count,
and past three reps over the top the tool refuses to print a one-step figure, saying instead
*"size the step from the AMRAP, not the table"*. A mean can be dragged over the top by one long set
while the others fall short — the same misreading mirrored — so the max is the right statistic for
both.

**The whole 14-slot prescription set was computed under the old and the new rule and compared: zero
action changes.** That was the point of checking rather than asserting — a rule change that quietly
made the plan more aggressive would be indistinguishable from one that did not.

**His own read, 2026-12-06:** he has to get better at judging effort and expects that to come with
time — and, asked what else he is judging by feel, he named **muscular load in training**,
reasoning that it is the same problem as the cardio pacing. That is the right inference and it
matches the table above, which is the measurement of exactly that. Two things follow:

- The fix is not "estimate harder". While the estimate is unreliable, the **numbers decide**: reps
  against the prescribed range for load progression, heart rate for cardio intensity (see *Cardio*
  below). RPE stays logged because its drift over weeks is how the calibration gets measured.
- Improvement with exposure is the expected course, not optimism — but it is a claim the log can
  check. Re-read the ramp-stop-vs-working-set gap after a few more sessions rather than assuming
  it closed.

## Capturing the baseline — the first full rotation

**Do not test 1RMs.** A novice has neither the technique nor the RIR accuracy for a true max, and
it carries the highest injury risk of anything in this plan. The baseline is instead the
**working load** for each movement pattern.

**It takes two sessions, not one** — workout A covers three compounds, workout B the other three.
One full rotation, so the baseline is complete after the first week.

### Before the first session

- **Weigh in at home**, morning, after the toilet, before eating or drinking. Record it.
  This is a single point, not a trend: expect the next weeks to make it look noisy.
- Note any pain, stiffness or old injuries. These constrain exercise selection and must be
  recorded rather than trained through.

### For each main compound, ramp to a working weight

1. Start obviously light — empty bar, or the lightest plate on the machine. 8–10 reps.
2. Add load in moderate jumps, **5 reps per step**, resting 1–2 minutes.
3. Stop climbing as soon as **either** happens: form starts to degrade, **or** the set feels like
   roughly **RPE 8** (about 2 reps left in the tank).
4. **That load is the baseline.** Log it with the reps achieved.

Then do the remaining prescribed sets at that load. The ramp itself is the session.

### For the accessories

Don't ramp. Pick something you can do ~12 reps with comfortably, log it, and move on. These
self-calibrate within two or three sessions, so precision now is wasted effort.

### Expect to underestimate, and let it happen

The first baseline will almost certainly be **lighter than what you could actually lift** — the
research is explicit that novices systematically stop short while believing they were close to
failure. That is fine, and arguably correct: the first weeks exist to learn the movements, and
double progression will catch up within two or three sessions. **A baseline that is too light
costs a fortnight; one that is too heavy costs technique and possibly an injury.**

Deliberate consequence: **no progress claims for the first 3–4 weeks.** Early numbers rise partly
because of genuine adaptation and partly because effort calibration is improving. Both look
identical in the data.

## Equipment registry — fix the machines, or the numbers mean nothing

**This is load-bearing, not bookkeeping.** Machine-to-machine load is not comparable: two
manufacturers' chest presses differ in leverage, cable ratio and starting resistance, so "50 kg"
on one is not 50 kg on another. Seat height and pin position change the effective moment arm on
the *same* machine. Changing either silently invalidates the trend — and estimated 1RM, stall
detection and PR calls are all computed from that trend.

Rules:

1. **Pick one machine per movement pattern and keep using it.** Prefer whichever allows good
   form; machines are a legitimate choice, not a compromise.
2. **Name it in the log, including the machine**, e.g. `Chest Press (Technogym)` — distinct from
   `Bench Press`. `training.py` warns when a new name closely resembles an existing one, so a
   typo cannot silently fork a lift's history. `training.py exercises` lists the names in use.
3. **Record the settings here**, because they are constant per exercise and belong in one place
   rather than repeated on every row.
4. **If a machine is occupied or you switch gyms, note it** — the substituted load is not
   comparable and the trend should be read with that break in mind.

**Complete as of 2026-12-07, and complete again as of 2026-12-21** — workout B filled the
remaining seven rows. Three slots have gone pending since, all deliberate retirements rather than
gaps, and **all three are now closed**: **the hinge as of 2026-12-17** (hip thrust machine,
identified and measured at the first session), **A's core as of 2026-12-19** (ab crunch machine,
confirmed at the station, stack measured, baseline logged) and **the vertical pull as of
2026-12-21** (Latzug (Gym 80), one shared stack, 5 kg steps, no add-ons, baseline 60 kg). No slot
carries `null` in `plan.json` and every slot prescribes a load.

| Pattern | Machine / implement | Seat | Pin / other settings |
|---|---|---|---|
| Squat | Leg Press (Hammer Strength) | 6 | 10 kg pin steps + 2 × 2.5 kg add-ons |
| Horizontal push | Chest Press (Hammer Strength) | 10 | handles C; 7 kg pin steps + 2 × 2.5 kg add-ons |
| Horizontal pull | Seated Row (Hammer Strength) | 5 | chest pad 7; neutral grip; 7 kg pin steps + 2 × 2.5 kg add-ons |
| Hinge | **Hip Thrust Machine (Booty Optimizer)** — made by **Gym 80** | — | **Replaces the Pull Through (Cable), retired 2026-12-13; first used 2026-12-17.** **Selectorised stack, NOT plate-loaded** (he reported it as plate-loaded and the stack photo corrected that the same minute): printed plates **5 → 105 kg in 5 kg steps**, so the increment is **5 kg**. Belt over the hips, feet driving a diamond-plate footplate. Setup: pad at the **lower edge of the shoulder blades**, belt on the hips not the abdomen, feet far enough forward for **vertical shins at lockout**. Load is the stack figure; the belt-and-lever ratio is unknown, so these numbers compare to nothing outside this station — in particular **not** to a barbell hip thrust. The make was reported after the first rows, so the **series key keeps the name above** rather than being renamed. Still open: whether the back pad or footplate carry numbered positions. Photos: `raw/assets/2026-12-17-hip-thrust-machine-station.jpg`, `raw/assets/2026-12-17-hip-thrust-machine-stack.jpg`. Retired predecessor, for reading the old rows: cable at **knee height**, straight bar, normal grip |
| Vertical push | Shoulder Press (Hammer Strength) | 3 | **plate-loaded, no pin stack** — plates 2.5/5/10/15/20 kg, so smallest step is **5 kg**; logged load is plate weight only |
| Vertical pull | **Latzug (Gym 80)** | — | **first used 2026-12-21**, replacing the MTS retired 2026-12-17. **Fixed station, ONE shared stack ⇒ the logged load is a TOTAL**, which is the key break from its predecessor's per-side figures and why nothing carries across. Stack printed **from 5 kg in 5 kg steps**, and he confirmed at the machine there are **no add-on weights** (both halves asked separately). **Not a coarse-step slot**: 5 kg on a 60 kg load is **+8.3 %**, against +25 % on the standing leg curl and +20 % on the lateral raise — same make, same grid, and the ratio is what decides. Grip fixed as the series standard: **overhand, hands just outside shoulder width**. Thigh pad holds the knees. **Still open: whether the thigh pad carries a numbered scale** — read it off next session or the setting is not reproducible, the same gap the MTS's leg pad left. No photo on file |
| Vertical pull *(retired 2026-12-17)* | MTS Latzug (Hammer Strength) | **9** | seat on a **ratcheted rack** — discrete notches, unlabelled, so countable from the stop; leg pad stepless (**no scale — needs a reference mark**); grip not adjustable; **separate stack per side, load logged per side**; 5 kg plates + 2.5 kg add-on (stack sticker: `2.5 KG INCREMENT WEIGHT`); **stack max 60 kg per side**. Photo: `raw/assets/2026-12-07-mts-latzug-hammer-strength.jpg` |
| Hamstrings | Leg Curl, Standing (Gym 80) | — | leg pad 5; **standing ⇒ unilateral**, load and reps logged **per leg**; **NO add-on weights — he checked the machine 2026-12-17**, closing a question open since 2026-12-07 that two asks and one photo could not settle (the stack sits behind a mesh guard). The only step is therefore **20 → 25 kg = +25 %** on a 10–15 rep accessory, which is the jump that collapsed to 8 reps on 2026-12-07. Photo: `raw/assets/2026-12-07-leg-curl-standing-gym80.jpg` |
| Lateral delt | Lateral Raise (Gym 80) | — | **grip position 2**, set on the two numbered pivot discs (engraved `2` beside a detent hole) — confirmed by him 2026-12-14 from the photo, so the setting is **reproducible**; **increment measured 2026-12-15, read off the stack by him: 2.5 kg steps from 5 to 20 kg, then 5 kg steps from 25 kg up, and NO add-on weights** (the mirror had carried an assumed 1.25 kg). His 25 kg sits at the boundary, so the only step is +5 kg = **+20 %** — hence the rep range was extended to **12–20** rather than taking the jump. Seated machine with upper-arm pads, **one shared stack for both arms** ⇒ load is the total, not per side. Photo: `raw/assets/2026-12-05-lateral-raise.jpg` |
| Triceps | Cable Pushdown — **tower still not identified** | — | **rope** handle (since 2026-12-11); pulley at the **top** position; 1.25 kg stack steps. **A second, different tower was used on 2026-12-15** (usual one occupied) with different stack steps — those rows are a parallel segment, not a continuation |
| Biceps | Cable Curl | — | **rope** handle, low pulley; **stack measured 2026-12-17 from his photo: 2.5 kg pin steps off a 1.25 kg first plate** (1.25 / 3.75 / 6.25 / 8.75 / 11.25 / 13.75 … / 48.75), **plus two 0.625 kg add-ons** he reported the same minute — so the **smallest real step is 0.625 kg** and the usable grid is pin +0 / +0.625 / +1.25. The registry had carried an assumed **1.25 kg** since 2026-12-05. Photo: `raw/assets/2026-12-17-cable-tower-stack-cable-curl.jpg` (pin plates only; the add-ons are out of frame). Measured on **this** tower — the gym has at least two different ones |
| Rear delt | Face Pull (Cable) | — | rope handle, pulley at face height; **same tower type as the Cable Curl** — 2.5 kg pin steps off a 1.25 kg first plate plus two 0.625 kg add-ons, so the smallest real step is **0.625 kg** (corrected 2026-12-17 from an assumed 1.25 kg). Evidenced on this slot directly: he ran it at **12.5 kg**, reachable only as pin 11.25 plus both add-ons. Only the Cable Curl's stack was photographed; this row rests on the loads actually lifted here |
| Calves | Calf Raise (Leg Press, Hammer Strength) | 14 | balls of feet on plate; same machine as Squat but **seat 14, not 6** |
| Core (anti-extension) | **Ab Crunch Machine** | pad **Stufe 1** | **Replaces the Captain's Chair Leg Raise, retired 2026-12-15; first used 2026-12-19.** **Confirmed at the station**: seated **trunk-flexion** machine — back against the seat pad, padded lever arm across the **front** of the torso, ankle rollers over a diamond-plate footplate, trunk flexes **forward**. The frame is also the common build for a combined abdominal/back station, so the direction of travel was asked rather than read off the photo. **Selectorised stack, printed 5 → 70 kg in 5 kg steps, and NO add-on weights** (he checked at the machine), so the smallest real step is **5 kg** — on his 30 kg working load that is +16.7 %. Form, and it decides what this trains: curl the ribcage toward the pelvis so the **spine flexes**, pelvis stays on the seat, arms rest on the pad without pulling. Hinging forward from the hip with a straight trunk leaves the anti-extension slot nominally filled and functionally empty — the failure mode that retired the predecessor. Still open: whether the arm or seat carry further numbered positions. Photo: `raw/assets/2026-12-19-ab-crunch-machine.jpg`. Retired predecessor: bodyweight (`BW×reps`), vertical knee-raise frame, forearms on the pads, back against the pad; its rows (2026-12-11, 2026-12-15) are a **closed segment** |
| Core (anti-rotation) | Pallof Press *(preferred)* / Suitcase Carry | — | Pallof: cable at **chest height**, load and reps **per side**; same tower grid as the Cable Curl — 2.5 kg pin steps plus two 0.625 kg add-ons ⇒ **0.625 kg smallest step** (corrected 2026-12-17; he ran it at 12.5 kg per side, reachable only as pin 11.25 + both add-ons). **Stop criterion is POSITION, not effort.** Carry: single dumbbell, **metres per side**, not reps |

Three measurement conventions in that table are load-bearing, because getting them wrong changes
the numbers by a factor rather than a rounding:

- **MTS Latzug: load is per side.** The machine has an independent stack per arm, so "30 kg" is
  30 per side, 60 total. Logging the total next week would look like a doubling.
- **Leg Curl: load and reps are per leg.** A standing curl is unilateral by construction, which is
  also why the same absolute load feels far heavier here than on a seated two-leg machine — one
  hamstring carries all of it. It is not a weak lift; it is a different measurement.
- **Shoulder Press: plate weight only.** The empty sled's tare is unknown, so this lift's numbers
  are *internally* comparable and comparable to nothing else. Do not read it against the
  selectorised presses.

### Photographs of the machines — 2026-12-14

Keven offered to photograph the machines he uses, and the first two are filed in `raw/assets/`
and linked from the registry rows above. The precedent is the captain's chair on 2026-12-11:
an exercise agreed in words is not the exercise until the equipment is seen.

What the two photos actually settled, which is less than a photo appears to promise:

- **MTS Latzug** — the `2.5 KG INCREMENT WEIGHT` sticker and a stack labelled in fives are now
  *read* rather than inferred, and the stack's ceiling of **60 kg per side** is new information:
  his 30 kg sits at half the machine's range, so there is plenty of room above the slot.
- **Standing Leg Curl** — confirms the unilateral station (two footplates, one roller), so the
  per-leg convention rests on the equipment rather than on the exercise's name. It did **not**
  answer the add-on question, which was the reason to take it.

**A photo answers a question about geometry, not about a number behind a guard**, and the two
failures here were worth more than the confirmations. An inference drawn from the Leg Curl image —
that its ratcheted rack meant the registry's "stepless" was wrong — was **mistaken, and he
corrected it**: on the MTS Latzug the ratchet is the *seat*, the leg pad really is stepless. The
general rule: a photo taken for one question will contain a second mechanism that invites a guess
about an adjacent one, and the guess is worth asking about rather than writing. Ask which pad the
mechanism belongs to before recording it.

Useful for future photos: frame the **selector pin and the plates above it** head-on when the
question is an increment, since side-on shots of a guarded stack show nothing.

**Third photo, 2026-12-05 Lateral Raise — and the increment question failed the same way again.**
The stack is a background object in that frame: the selector pin is visible, the printed numbers
are about ten pixels tall and do not resolve at any crop. Two machines in a row have now left the
increment open for a reason that is about *framing*, not about the machines, which makes the rule
above the practical takeaway from all three. What the image does settle is the station type — a
seated machine with upper-arm pads and **a single stack driving both arms**, so its load is a
total and must not be read like the MTS Latzug's per-side figures.

### The pushdown moved from the V-bar to the rope — 2026-12-11

**Keven's decision, made mid-session and for availability rather than preference:** the gym has
exactly one V-bar and many ropes, so the V-bar is the attachment most likely to be in use when he
arrives. A handle he can only sometimes get is a worse standard than a slightly different handle he
can always get — an attachment substituted ad hoc every second session forks the series exactly as
a machine change would, with nothing on the row to say which it was.

The cost is one discontinuity rather than a recurring one: **rows up to 2026-12-05 are V-bar, rows
from 2026-12-11 are rope**, and the break is recorded in the row notes and in
`plan.json`'s `equipment.settings`. The rope removes the rigid support and allows the hands to
separate and rotate at lockout, which is why the same 18.75 kg gave 12 reps on the V-bar and 10
then 7 on the rope. Read the drop as the handle, not as a regression — and read the pre- and
post-switch rows as two segments of the series, not one trend.

The general rule this instance illustrates: **an attachment is a setting until it changes often,
and then it becomes the thing to fix.** Prefer the attachment the gym has in quantity.

### Not every machine can do the plan's increment — 2026-12-07

The **Shoulder Press is plate-loaded** with 2.5 kg as the smallest plate, loaded in pairs. Its
smallest possible step is therefore **5 kg**, and the plan's nominal **+2.5 kg** upper-body
increment **does not exist on this machine**. On a lift whose working load is 20 kg, a forced 5 kg
jump is +25 % — far too large for a 5–8 rep set.

Consequence, and this is the general rule the earlier Hammer Strength note only half-stated:
**progress this lift through reps first, load second.** Hold the load until all three sets reach 8
reps, then take the 5 kg and expect to fall back to 5. That is double progression working as
designed with a coarse tool, and it is why `increment_kg` in `plan.json` is now recorded
**per slot from measurement**, not inherited from the plan's nominal figure.

Granularity across the gym, now measured on nine machines:

| Equipment type | Smallest step |
|---|---|
| Ab crunch machine (seated, pin) | **5 kg — no add-ons exist** *(measured 2026-12-19)*, range 5–70 kg |
| Cable tower — curl / face pull / Pallof | **0.625 kg** *(measured 2026-12-17)* — 2.5 kg pin steps off a 1.25 kg first plate, **plus two 0.625 kg add-ons**. The previously recorded **1.25 kg was never measured**; see below |
| Cable tower — pushdown (usual one) | **1.25 kg, still assumed** — this tower has never been identified, let alone measured. A second, different pushdown tower was used 2026-12-15 |
| Hip thrust (Gym 80 "Booty Optimizer", pin) | **5 kg**, range 5–105 kg *(measured 2026-12-17)* |
| Lateral raise (Gym 80, pin) | 2.5 kg to 20 kg, then **5 kg from 25 kg up** *(measured 2026-12-15)* |
| MTS Latzug (pin + add-ons) | 2.5 kg |
| Chest press, seated row (pin + add-ons) | 2.5 kg |
| Leg curl (Gym 80, pin) | **5 kg — no add-ons exist** *(checked at the machine 2026-12-17)*, so +25 % is the only step |
| Shoulder press (plate-loaded) | **5 kg — no finer step possible** |
| Leg press (pin + add-ons) | 2.5 kg |

So **cables are where small, frequent progressions belong**, and the plate-loaded press is where
rep-progression has to carry the load. Check the increment when adopting any new machine and
record it in the row — it is a property of the machine, not of the gym.

Also worth recording once: the gym itself, and whether the plate increments are 1.25 kg or 2.5 kg,
since that sets the smallest possible progression step.

### Load increments at this gym — resolved 2026-12-05

The selectorised Hammer Strength machines have **coarse pin steps**: 7 kg on the chest press and
seated row (5 · 12 · 19 · 26 · 33 · 40 · 47 kg), 10 kg on the leg press. Alone that would make the
plan's nominal **+2.5 kg** upper-body increment unavailable, and a single pin step a ~15 % jump —
far too large for a 5–8 rep compound.

**Each of the three machines recorded so far carries two 2.5 kg add-on weights**, which resolves it
*for those machines*. Combining them with the pin gives intermediate steps of **+2.5 kg and
+5 kg**, so on the leg press, chest press and seated row the smallest usable increment is
**2.5 kg** and the plan's increments are achievable as written: +2.5 kg upper body, +5 kg lower
body.

**This is not known to be true of the gym generally** (Keven, 2026-12-05) — only of the three
machines above. Treat the increment as a **per-machine property to be checked when each new
machine is adopted**, and record it in the registry row rather than assuming it. A machine with no
add-ons would force progression through reps alone, which changes how its rows should be read.

Practical consequence: **use the add-ons rather than jumping a pin step.** A pin step is two or
three progressions' worth of load at once, and taking it in one go is what makes a 5–8 rep set
collapse to 3. The add-ons are the difference between double progression working as designed and
lurching between loads that are too easy and too hard.

Also still unknown: whether anything finer than 2.5 kg exists anywhere in the gym.

**`plan.json` kept the pre-add-on increments for two weeks — corrected 2026-12-11.** The paragraph
above was written on 2026-12-05 and settled that the add-ons make 2.5 kg available on the leg
press, chest press and seated row. The machine-readable mirror was never updated: it still carried
the bare pin steps (`7.0` on both upper-body machines, `10.0` on the leg press and calf raise), so
every load the dashboard proposed for those four slots was a whole pin step. On a seated row at
40 kg that is 47 kg, a +17.5 % jump the page explicitly warns against — *"use the add-ons rather
than jumping a pin step"*.

Now `2.5` upper body and `5.0` lower body, which is what both this page and the plan's progression
section always said. The lesson is about the failure mode, not the numbers: **a reasoned
correction written only in prose leaves the tooling computing from the superseded figure, and the
tool's output looks authoritative either way.** When a measurement changes a rule, change
`plan.json` in the same pass — the page says "keep the two in sync" and this is what the drift
costs.

**Finer steps do exist — 2026-12-05.** The cable tower used for triceps pushdowns moves in
**1.25 kg** steps (logged loads 16.25 and 18.75 kg). So increment granularity varies by equipment
type as well as by machine: the selectorised Hammer Strength plate stacks are coarse, the cable
stack is fine. Nothing to change in the plan — 1.25 kg is below every prescribed increment — but it
means cables are the right place for small, frequent progressions, and an accessory on a cable can
be progressed far more smoothly than one on a plate-loaded machine.

## Shape: full-body, 3×/week, two rotations

**Week 1:** A – B – A  **Week 2:** B – A – B

**Days are flexible** (Keven's decision, 2026-12-06): three sessions a week with at least one rest
day between them, on whichever weekdays life allows. The Mon/Wed/Fri written here originally was
an assumption, not a commitment — his constraint is regularity plus sensible recovery gaps, and the
rotation is an alternation (A then B then A), so it never depended on the calendar. Recorded
machine-readably as `schedule.day_policy` in `data/training/plan.json`; `schedule.days` is now
null. Adherence was always counted as sessions per week, so nothing in the tooling changes.

Every muscle group gets trained **2–3× per week** automatically. Why this shape, in priority order:

1. **Maximum technical exposure** to the loaded compounds — the genuine rate-limiter at this stage.
   More practice reps on a squat pattern is worth more right now than an optimal set distribution.
2. **Moderate per-session volume**, which protects set quality and keeps sessions 60–70 minutes.
3. **Robust to a missed session** — drop the middle session of a week and everything was still
   trained twice. Adherence is the dominant variable, more so alongside smoking cessation. The
   flexible-days rule leans on this directly: a session moved by a day or two costs nothing.
4. Sits comfortably inside what the frequency literature supports, without depending on the
   contested claim that higher frequency is better.

Rejected: **push/pull/legs**, which at 3 sessions/week trains each muscle only once, concentrates
fatigue, minimises skill practice, and means a missed leg day leaves legs untrained for a
fortnight. It is a good structure at 5–6 sessions/week — the wrong tool at three.
**Upper/lower alternating** is a reasonable second choice and likely becomes the better option
around months 6–12, when per-muscle volume needs to exceed what full-body sessions hold
comfortably.

## The template

Organised by **movement pattern**, not by exercise name — so a machine, barbell or dumbbell
variant all count, whichever is available and performable with good form. Machines are a
legitimate choice, not a compromise.

### Workout A

| # | Pattern | Trains | Example | Sets × reps |
|---|---|---|---|---|
| 1 | **Squat** | quads, glutes, core (isometric) | back squat, goblet squat, leg press, hack squat | 3 × 5–8 |
| 2 | **Horizontal push** | chest, front delts, triceps | bench press, dumbbell bench, chest press machine | 3 × 5–8 |
| 3 | **Horizontal pull** | **lats, mid back**, rhomboids, biceps | barbell row, seated cable row, chest-supported row | 3 × 6–10 |
| 4 | Lateral delt | side delts | lateral raise (cable or dumbbell) | 2 × 12–15 |
| 5 | Triceps | triceps | cable pushdown, overhead extension | 2 × 10–15 |
| 6 | Calves | calves | calf raise | 2 × 10–15 |
| 7 | **Core (anti-extension)** | rectus abdominis, deep core | cable crunch, plank, dead bug | 3 × 10–15 |

### Workout B

| # | Pattern | Trains | Example | Sets × reps |
|---|---|---|---|---|
| 1 | **Hinge** | glutes, hamstrings, **spinal erectors** | Romanian deadlift, conventional deadlift, hip thrust | 3 × 5–8 |
| 2 | **Vertical push** | shoulders, triceps, upper core | overhead press, dumbbell shoulder press, machine press | 3 × 5–8 |
| 3 | **Vertical pull** | **lats, upper back**, biceps | lat pulldown, assisted or weighted chin-up | 3 × 6–10 |
| 4 | Hamstrings | hamstrings | leg curl | 3 × 10–15 |
| 5 | Biceps | biceps | curl (any variant) | 2 × 10–15 |
| 6 | Rear delt / upper back | rear delts, **upper back** | face pull, reverse fly | 2 × 12–15 |
| 7 | **Core (anti-rotation)** | obliques, deep core | Pallof press, side plank, suitcase carry | 3 × 10–15 |

**Discipline point:** seven exercises, not nine — the core work at the end costs 5–6 minutes and
the rest stays as planned. The failure mode of full-body programming is a 110-minute session that
eventually gets skipped.

### Why the table is named after patterns — and what that hid

The **Pattern** column names movements, not muscles, so a machine, barbell or dumbbell variant can
be used interchangeably. The cost, which Keven rightly spotted on 2026-12-05: it is not obvious at
a glance that **back work is already well covered** — "horizontal pull" and "vertical pull" are
rows and pulldowns, together 6–8 hard sets per week, plus the erectors from the hinge. Hence the
*Trains* column.

### Core work (added 2026-12-05)

**This was a genuine gap, not a deliberate omission.** The rationale for the accessories —
compounds systematically under-serve small muscles — applies to the core exactly as it does to
calves and side delts. Compounds load the core hard isometrically, but "not untrained" is not the
same as "trained".

Two patterns rather than one exercise, because they do different jobs:

- **Anti-extension** (A) — resisting lumbar extension. **Prefer the cable crunch**, because it can
  be progressed with load; use a plank only if no machine is free (then record seconds, not reps).
- **Anti-rotation** (B) — resisting rotation. **Pallof press.** This pattern is *not* covered by
  squats or deadlifts, unlike anti-extension.

Conventional crunches are not wrong, just harder to progress — past a point the only lever left is
adding reps, which runs out quickly.

### The A core slot is filled: Captain's Chair Leg Raise — 2026-12-11

**The plan's last unassigned slot.** The template nominated the cable crunch because load is
progressible; Keven asked what else would work, chose a hanging leg raise, and then sent a photo
of the station he was standing at — a **captain's chair** (vertical knee-raise frame: forearms on
pads, back against a pad, footplates to step up). Not a free hang.

**The correction matters more than the choice, and it is the reusable part: an exercise agreed in
words is not the exercise until the equipment is seen.** Hanging and captain's chair train the
same pattern and are commonly used interchangeably in conversation, but they are different
exercises — different shoulder and lat involvement, different stability demand, different
progression ceiling. Logged under one name they would fork the series exactly as two machines
would. The photo arrived within the minute, so nothing was logged wrong; had he simply done it,
the row would have read as a hang forever.

**It also retires the reason the exercise was picked.** The hanging variant was argued for
specifically because ~4 years of bouldering 3×/week ([[Bouldering]]) mean grip and hang time are
not his limiter, which is what makes the movement fail for most beginners. On a captain's chair
the forearms rest on pads and grip never enters it — so the advantage is simply unused. That is
not an argument against the station; it is a note that the justification on this page no longer
transfers, and a later session should not cite it.

Consequences for the series, all applied:

- **Bodyweight, so it is logged `BW×reps` and load is 0.** e1RM, PR calls and load-progression are
  meaningless here — **the rep count is the entire signal**, the same exception already carried by
  the suitcase carry (metres) and a plank (seconds).
- **Progression ladder, and it has two free steps before load:** hold 15 reps across **all three**
  sets with bent knees → straighten the legs (expect a fall back to ~8–10) → hold 15 again → only
  then a dumbbell between the feet. `increment_kg` applies from that last step and not before.
  Adding load to a bent-knee raise skips the cheaper and more useful progression.
- **The form cue is stricter on this station than on a bar, not looser: the pelvis must curl off
  the back pad at the top.** A supported back makes it easy to raise the legs from the hip alone,
  which is hip-flexor work with the trunk braced — it would leave the anti-extension slot
  nominally filled and functionally empty, the same failure the slot was created to avoid. The
  knee-raise variant is fine and is logged as such.

The ab machine remains a legitimate choice for *this* slot — unlike in workout B, where it cannot
substitute (see above).

**The ab machine is not a substitute for the Pallof press — asked and answered 2026-12-07.** He
asked mid-session whether the B core slot could be done on the ab crunch machine. It cannot, and
the reason is structural rather than a preference: the ab machine is **anti-extension**, the same
pattern as workout A's cable crunch. Swapping it in trains anti-extension three times a week and
**anti-rotation never** — which is precisely the gap the core slots were added to close, since
squats, deadlifts and overhead pressing all load the trunk against flexion but none against
rotation. Expect this question to recur, because the ab machine is the obvious-looking choice.

Acceptable anti-rotation substitutes when the cable tower is busy, in order: **Pallof press**
(preferred — load is dialable and the position is reproducible), **suitcase carry** (log metres per
side, not reps), **side plank** (log seconds). The ab machine is a reasonable *addition* if core
volume ever needs raising, never a replacement for this slot.

### Why the accessories are not optional

Compounds systematically under-serve **lateral delts, hamstrings, calves, the core** and to a
degree **biceps**. Squats barely train hamstrings. Since the goal is how he looks, "compounds are
enough" leaves visible gaps — this is exactly where Starting Strength and StrongLifts 5×5 fall
short for a hypertrophy goal.

**Back is explicitly not a gap here:** it is covered by the compounds (rows, pulldowns) and needs
no accessory. The core did need one — see above.

## Volume check

**CORRECTED 2026-12-30 — every figure in this section was overstated by about a third, and the
error was an accounting one rather than a programming failure.** The old text claimed *"roughly
10–16 hard fractional sets per major muscle per week — the intended starting band"*, which assumed
each workout runs **twice** weekly. It does not: strict A-B-A / B-A-B at 3×/week means each letter
runs three times per fortnight, i.e. **1.5×/week**. Workout A holds 18 sets and B holds 19, so a
rotation pair is 37 and the real weekly total is **55.5 hard sets**. Spread across ~12 muscle
groups with fractional credit, the per-muscle ceiling is structurally ~10 — so **not one muscle
reaches 16, and only back/lats enters the claimed band at all.** Recomputed with the same
convention, this template delivers:

| Muscle | Fractional sets/week | Pelland tier |
|---|---|---|
| Back / lats | **10.5** | intermediate |
| Core | **9.0** | highest efficiency |
| Biceps · triceps · rear delt | **7.5** each | highest efficiency |
| Front delt · glutes | **6.75** | highest efficiency |
| **Hamstrings** | **6.75**, or **4.5** crediting the hip thrust honestly | at the minimum effective dose |
| Side delts | **5.25** | highest efficiency |
| Quads · chest | **4.5** | at the minimum effective dose |
| Calves | **3.0** | **below** the minimum effective dose |

**Back was understated by the same conflation running the other way:** direct back sets are
1.5×3 (row) + 1.5×3 (pulldown) = **9 per week**, not the "6–8" this section used to claim. **Core
at 9.0** is right as it stood. **Arms at 7.5 each** — the old "6–12 including indirect" was the one
figure here that was accurate.

Why it matters beyond tidiness: every volume decision on this page was anchored to a number ~33 %
too high, including the standing argument that the accessories are not optional. They are *more*
load-bearing than that argument assumed, not less.

**Attribution, corrected in the same pass.** Fractional counting was proposed by **Schoenfeld et
al. 2019** (doi:10.3390/sports7070177); Pelland et al. 2025 (doi:10.1007/s40279-025-02344-w, 67
studies, 2 058 participants) *tested* it and found it the best-supported of the three methods. Both
papers' authors explicitly disown the 0.5 weight as empirical — *"the counting of indirect sets as
0.5 is not empirically derived"* (Remmert 2026) — so it is a defensible modelling convention, not a
measured exchange rate. Pelland's own efficiency tiers are **4 = minimum effective dose, 5–10 =
highest efficiency, 11–18 = intermediate**, so the old 10–16 target was never the band he endorses:
it sits at the top of the efficient tier, where more volume still means more growth but buys
diminishing returns (marginal slope **+0.24 % muscle size per added set**, CrI 0.15–0.33).

Warm-up sets do not count. **"Sets taken more than ~4 reps from failure do not count" was folklore
and is retired** — Robinson et al. 2024 (doi:10.1007/s40279-024-02069-2) found hypertrophy rises
*continuously* as sets end closer to failure, with no threshold at 4 RIR. A 4-RIR set is worth
less, not nothing. The replacement rule is to count the set and target 0–2 RIR on the highest-value
slots.

Full review, the muscles this leaves under-served, and what is his to decide:
[[Is the training programme sound against current evidence]].

## Progression: double progression

**Revised 2026-12-15 — the effort condition is gone.** The rule used to read "all sets at the top
of the range **at ≤2 RIR**"; it no longer mentions RIR, because he cannot produce that figure and
the AMRAP measures the same thing directly. Reasoning and what it costs:
*Effort reporting may need to stop being a scale*, above.

**On every exercise:**

1. Work within the prescribed rep range. The **last set is a true AMRAP** — taken to failure or to
   form breakdown, not stopped at the top of the range.
2. **Report how that last set ended**, which is the input the rule actually reads:

   | Stop reason | Meaning | What it does to the decision |
   |---|---|---|
   | `failure` | no further rep was possible | a real limit — the rep count is a measurement |
   | `form` | form broke down first | also a real limit, and the expected AMRAP stop on a compound |
   | `choice` | stopped deliberately with reps left | **no limit found** — the count is a floor, so the next step is a guess and probably too small |

3. When **all sets** reach the **top** of the range → add load next session.
4. Drop back to the **bottom** of the range at the new load. Climb again.

Increments: **+2.5 kg** upper body, **+5 kg** lower body — **or the smallest step the machine
actually has**, which is a per-machine measurement, not a plan constant (see the registry).

**A fixed increment is the wrong instrument when the AMRAP blew past the range.** Three or more reps
over the top means the step is sized from the overshoot, not from the table — `dashboard.py` now
refuses to print a one-step figure in that case and says so. Adding one step there answers "the
range is closed" when the question was "how far off is this load".

Why not linear progression: a fixed per-session increment against a decaying adaptation rate
**must** fail, and it teaches that progress means "the bar moved today" — false, and a leading
cause of beginners abandoning programmes. Double progression still shows progress on weeks when
load cannot move.

**Reassess the whole template at 8–12 weeks.** If progress has stalled and recovery is fine, add
**2–4 sets per muscle per week** — not ten. Volume is the most useful knob available later; spend
it slowly.

## Effort calibration — the known beginner trap

Novices are measurably **bad at judging reps-in-reserve**, and the typical error is
**underestimating effort**: stopping well short while believing the set was close to failure.

**As of 2026-12-15 the plan stops asking him to estimate it at all** — the AMRAP and a three-way
stop reason replaced the RIR figure, because eleven sessions showed he reads failure accurately and
cannot read distance from it. See *Effort reporting may need to stop being a scale*. What remains
from this section is the part that was always about behaviour rather than about a number:

- Take the **last set** of each main compound as an **AMRAP** — go until form degrades or bar speed
  visibly drops. This teaches what "near failure" actually feels like, and it is now also the one
  measurement the progression rule runs on. **A last set stopped at the top of the range is not an
  AMRAP**, and the `choice` stop reason exists to mark exactly that.
- Taking **machine or isolation** sets to genuine failure is safe and instructive.
- **Do not** take a barbell squat or bench to failure alone in a commercial gym.
- RIR estimates were expected to be wrong for the first few months and were — Keven's own
  expectation too (2026-12-06), and his own conclusion on 2026-12-15 that he cannot judge it yet
  is what retired the figure. The measured evidence of how wrong is under *Effort calibration,
  measured 2026-12-05* above.

## Deloads: reactive, not scheduled

**No calendar deloads.** The one randomised test (Coleman et al. 2024) found a scheduled deload
gave no hypertrophy benefit and *worse* strength outcomes than training straight through, and
concluded programmes up to 9 weeks don't require them in young trainees.

Deload when there is a **reason**: several lifts stalling together, persistent joint complaints, or
clearly degraded sleep and recovery. Then take one week at ~60% of normal load or volume.

## Cardio

Two easy sessions per week for the general-fitness goal and cardiovascular health — one 15–30 min
low-intensity, one **14–19 min** harder. **Do not put a hard run *before* leg work; the same day
after lifting is fine.**

**QUALIFIED 2026-12-30 by the evidence review, and the qualification splits the two session types
apart.** "Same day after lifting is fine" holds for the **easy** session and should stay — at 46 %
heart-rate reserve it is active recovery rather than a second stressor, there is no interference
signal at this dose (Schumann 2022: hypertrophy SMD −0.01, strength −0.06, both null), and lifting
first is independently the better order (+3.96 kg lower-body 1RM, Murlasits 2018). It does **not**
hold for the **hard** session, for a reason that is about measurement rather than adaptation: its
progression gate reads *heart rate at a fixed 8.0 km/h*, and residual resistance-training fatigue
raises the energy cost of a fixed speed for hours to days (Doma 2017), so the gate **under-triggers
on post-lift days and over-triggers on fresh ones**. The window is then advanced or held by
whatever happened in the gym twenty minutes earlier. Moving it to a non-lifting day costs nothing —
three lifting days leave four free — and it is decision 5 in the open item, so it is his.

**And the mirror's own `cardio.note` is the unsatisfiable version of this rule:** *"Keep off
leg-session days where practical"* cannot be partially satisfied in a full-body programme where
every lifting day is a leg day. The prose above is the more precise statement and is the one to
trust; the mirror line is left in place pending that same decision rather than edited out from
under it.

**Weekly volume is the gap this section does not name.** ~25 min easy + ~19 min hard ≈ **44
min/week** is roughly 40 % of the WHO moderate-equivalent floor and ~25 % of the vigorous one, for a
goal that is explicitly half cardiovascular. Mitigations are real but partial: the dose-response
curve is steepest at the low end and WHO states benefits occur below the recommended levels, 3×/week
lifting already exceeds the muscle-strengthening recommendation (worth 10–17 % lower all-cause
mortality on its own, Momma 2022) without substituting for the aerobic target, and at a measured
41.1 ml/kg/min he is not in a high-risk fitness bracket. Raising the **easy** volume is the cheap
fix — no interference signal, no eccentric cost, and it can sit on lifting days. The hard block
should not be touched to achieve it.

### Lengthen the hard block, don't speed it up — decided 2026-12-20

His instruction: *"ich denke wir können die harten Cardio Einheiten langsam strecken"*. The German
reads two ways and they need opposite edits — fewer hard sessions, or longer ones — so he was asked
rather than having one written in. **Answer: longer.**

| | |
|---|---|
| **Window** | **14–19 min** at ≥155 bpm since 2026-12-22; 12–17 from 2026-12-20, 10–15 from 2026-12-05 |
| **Step** | +2 min on both ends per qualifying session |
| **Ceiling** | 25 min at or above the floor |
| **Speed** | held at **8.0 km/h**, his measured IAS pace — the duration moves, not the pace |
| **Advances when** | the window's **top** is reached with every segment ≤168 bpm (top of the ETL band) and no mid-block step-down in speed. Otherwise the window repeats. |

**Why duration and not pace is the lever.** On 2026-12-20 he ran 8.5 km/h for 5 min at 164 bpm and
then stepped back to 8.0, where 158 held. 8.0 km/h is the lab's LT2 pace and is where he can stay;
8.5 put him 9 bpm over LT2 and he came off it. So the pace already sits at the top of what is
sustainable, and minutes are the only dimension with headroom.

> **Partly answered 2026-12-29, and this paragraph is the weaker half of the argument now.** That
> session ran **three blocks totalling 16 min at 8.5 km/h at 158 / 161 / 163 bpm** — all under the
> 168 cap and all cooler than the single 12-20 block this reasoning rests on, reproduced three times
> in one session. "8.5 put him 9 bpm over LT2 and he came off it" is therefore one observation that
> has not replicated. **The rule is unchanged**, because those blocks were each entered off a 2 min
> walk recovery and the clause is about a *held* block — interval work at a pace says nothing
> directly about holding it. What has changed is the confidence: treat "the pace is at the top of
> what is sustainable" as unsettled rather than established, and settle it with one continuous block
> at 8.5 km/h when a hard session is due. Nothing on file has ever run one.

**Why the floor moved to 12 and not to 15.** The two hard sessions on file disagree: 2026-12-07
delivered **15 min at 162 bpm**, 2026-12-20 only **10 min at 155+** (12 counting the 153 bpm ramp).
The new floor is read off what he *delivered* most recently, not off the better of the two.

**The reason it cannot be read off capacity is a gap in the series, and it is worth naming.** The
cardio series has **no `stop_reason` column**, so a hard block that ended at a limit is
indistinguishable from one he chose to end — exactly the ambiguity `stop_reason` was added to the
strength series to fix on 2026-12-15, where an uncalibrated leg press sat still for three sessions
because every set 3 ended unmarked. Here it means the 10 minutes of 2026-12-20 cannot be graded. If
that block was a choice rather than a ceiling, the window should start at 17–19 instead and this
page is a step behind; **one word from him moves it**, and the conservative version costs a single
session either way.

**The conservative version cost exactly the one session it was supposed to — 2026-12-22.** The first
session under the 12–17 window hit its top on the first attempt (17 min at 8.0 km/h, 155 then 163
bpm, no step-down), so the window advanced to **14–19 min** and the whole question of whether the
floor should have opened at 17 is settled by a single session rather than by an argument. The
`stop_reason` gap is **not** closed by this: 17 min was the prescribed top, so what ended the block
is still a prescription and not a limit, and the series still cannot say whether he had more.

> **And it never will, by decision — 2026-12-29.** Keven's call: no `stop_reason` column on the
> cardio series. The gap described above is real and stays open as a *description of what the
> series knows*; what is settled is that it will not be closed with a column, because the
> progression step is a fixed +2 min and no value of that column would move a single prescription.
> The paragraphs above are kept as the reasoning that led to the question, not as a live request.

### The prescription and the classification are now separate fields — 2026-12-20

A consequence of a moving window, found before it could bite. `cardio_due` read its "was this a hard
session" threshold off `duration_min[0]`, so **raising the prescription would have reclassified
history**: the moment the floor passed 10, the 2026-12-20 session would have stopped counting as
hard and the week would again have reported the hard session owed on the day it was run — the
identical failure fixed four hours earlier the same day, from the opposite direction.

`plan.json`'s hard kind therefore carries both:

- **`qualifies_min: 10`** — fixed. Minutes at or above 155 bpm for a session to *count* as hard.
- **`duration_min: [12, 17]`** — moving. What he is *prescribed* next.

Verified rather than asserted: re-running the old and new rule over all seven sessions reclassifies
**none**, while the naive edit (just raise `duration_min`) flips 2026-12-20 to easy. All four read
paths — `next`, the HTML export, `render_html` and the served page's `render_fragment` — render
"12–17 min, 155+ bpm", the last two exercised with a synthetic owed state because nothing is
actually owed this week. The user unit was restarted, since `vaultdash/health.py` binds
`dashboard.py` at module import.

> **Reworded 2026-12-07.** This said "keep it away from leg-session days where practical", and
> that wording failed twice in two weeks — first on 2026-12-07 when the hard session followed
> Workout B, then the same evening when Keven chose to put the owed easy session **right after the
> next workout** ("am liebsten nach dem nächsten Workout"). The constraint exists to protect
> leg-session quality, which only a hard run *beforehand* threatens; cardio after the lifting
> leaves nothing to compromise. The old phrasing made his natural schedule look like a deviation
> every week, which is a sign the rule was wrong rather than the schedule. Flagged as needing this
> change the same day it was first stretched, so this is the predicted fix, not a concession.

An easy session under 129 bpm after lifting is the mildest form of this and is closer to active
recovery than to a second training stimulus. Workout A does contain leg press and calf raise, so
the easy session lands on a leg day — which the reworded rule permits, because it comes after.

Relevant: **cardiovascular capacity improves sharply in the first months after quitting smoking**,
so early conditioning gains will look dramatic. That is partly training and partly the lungs
recovering — worth knowing so the data is read correctly, not a reason to discount it.

### Prescribe cardio by heart rate, not by feel — 2026-12-05

First cardio session: 30 min treadmill, 5 min walk at 12:00/km, **20 min run at 7:30/km (8 km/h)
at HR ~165**, 5 min walk down to 135. Intended as the *easy* session; it was not one.

**Confirmed by measurement the same evening** ([[Leistungsdiagnostik KIT IfSS 2025]]): 8.0 km/h is
**exactly his individual anaerobic threshold pace**, and HR 165 sits ten beats above his measured
IAS heart rate of 155, inside the lab's ETL band. So the session was a threshold run, not an easy
run — and the error was larger than first estimated.

The mechanism is the one already noted above: post-cessation recovery means a pace that *feels*
easy is not aerobically easy, so **"keep it conversational" is not a usable instruction for him
right now.** Use the lab's numbers instead:

- **Low-intensity session: stay under 129 bpm** (the lab's LDL/RL band, i.e. slower than
  6.3 km/h). This is much lower than the 145 bpm first guessed from an age formula — in practice
  it means brisk walking or a very slow jog, and it will feel almost too easy. That is correct.
- **Harder session: 155–168 bpm** (ETL, 8.0–9.4 km/h), the 10–15 min one *(the window is 12–17 min
  since 2026-12-20 and growing — see **Lengthen the hard block** above; the band itself is
  unchanged)*, on a day without a leg
  session.
- Between them sit MDL (130–141) and TDL (142–154), available when the plan grows a third
  cardio session.

### W50's hard session: correctly prescribed, wrongly placed — 2026-12-07

The hard cardio session was done **immediately after Workout B**: 15 min at 7:30/km, HR 160–165.
Against the prescription this is right on target — 7:30/km is his measured IAS pace, HR 162 sits
inside the ETL band (155–168), and 15 min is the top of the 10–15 window. **This is the first
cardio session that matched its own intent**, in contrast to 2026-12-05, where an "easy" session
was run at threshold.

The one deviation is placement: the rule says the hard session belongs **on a day without a leg
session**, and Workout B is a leg session — hinge plus hamstrings. So the hamstrings took heavy
loaded work and then 15 minutes at threshold.

Worth recording but **not worth correcting retroactively**, for two reasons. The constraint exists
to protect leg-session quality, and here the cardio came *after* the lifting, so nothing was
compromised in the session that mattered. And W50 opened with B on the Monday, which leaves no
leg-free day available for a hard session without pushing it to midweek. The honest framing: the
rule is about not having a hard run *before* leg work, and the ordering here respected the spirit
of it. If the pattern repeats weekly, the rule needs rewording rather than his schedule needing to
bend — the plan's cardio section should say *before*, not *on the same day as*.

W50 stands at **1 of 2**, with the easy session still owed: 15–30 min **under 129 bpm**.

### W50 closed 2 of 2, and the easy session finally matched its prescription — 2026-12-11

The owed easy session was run straight after Workout A: **25 min treadmill, 5 × 5-min segments,
5.5 → 6.5 km/h, HR 110 / 110 / 115 / 118 / 120**, duration-weighted mean 115 bpm.

**This is the first easy session that was actually easy**, and it is worth stating against the
two that were not. On 2026-12-05 an intended easy session ran at HR 165 — his measured threshold
— because it was prescribed by feel; on 2026-12-07 the hard session was correctly placed but
there was no easy one. Here every single segment sat under the 129 ceiling with ten beats to
spare, which is what prescribing by heart rate instead of by feel is for.

Two details worth keeping:

- **He raised the speed within the session and the heart rate stayed in band** — 5.5 km/h at 110
  to 6.5 km/h at 120. The last two segments are *above* his measured LT1 pace of 6.3 km/h while
  his HR remained well below the LT1 heart rate of 130. That is the first direct evidence for
  what *Measured thresholds* predicts in words: the 2025 test predates his cessation by 14
  months and reads as a **floor**, so his easy pace today is genuinely faster than 6.3 km/h.
  One session is not a retest, but it points the same way.
- **Placement after lifting, which the reworded cardio rule permits.** Workout A contains leg
  press and calf raise; the rule only forbids a hard run *before* leg work, and this was an easy
  run after it. No deviation to record — exactly the outcome the 2026-12-07 rewording predicted,
  which is the point of having reworded it rather than treating his schedule as the problem.

W50 therefore closes cardio at **2 of 2**. Strength stands at 2 of 3 with workout B planned for
Sunday 13 Dec.

### Week 2026-W49 closed 1 of 2 — recorded, not rolled forward

The first training week ended **Sun 2026-12-06 with one cardio session instead of two**: the
2026-12-05 treadmill run, which turned out to be the hard one. The easy session did not happen.

Keven's call that evening, asked whether a Sunday of two dog walks should count: **no — close the
week as it actually was and start the new week regularly.** Two things follow, and both are the
point of recording this:

- **An unmeasured dog walk is not a logged session.** No row went into `cardio.csv` for it, because
  a walk with no duration and no heart rate cannot be shown to have been under 129 bpm. Writing one
  to close the gap would have fabricated the evidence that the gap was closed.
- **A missed target is not re-based.** The shortfall stays attached to W49 rather than becoming
  "owed" in W50, which would make every later week's adherence figure a fiction. Adherence is only
  informative if a missed week is allowed to read as missed.

### Measured thresholds — 2025-09-09, and what they do and don't say

Full detail, step table and caveats: **[[Leistungsdiagnostik KIT IfSS 2025]]**.

| | |
|---|---|
| LT1 (aerobic) | **6.3 km/h, HR 130**, 2.16 mmol/l |
| LT2 / IAS (anaerobic) | **8.0 km/h, HR 155**, 3.66 mmol/l |
| V̇O₂max (calculated) | 41.1 ml/min/kg |
| Peak HR observed | 190 bpm — **not a true max** |
| Resting HR | 78 bpm |

All of this lives in `plan.json` under `cardio.hr` and `cardio.lab_zones`, in one place. The
dashboard now classifies time-in-zone using the **lab's bpm bands** rather than percentages of a
maximum, because the report gives no true maximum: 190 is only the peak on the last completed
step, so percent-of-max figures read slightly high while the threshold bands stay valid.

**The test predates his cessation (2026-11-14) by 14 months.** HRmax barely moves with smoking
status; lactate thresholds do. Read these as a **floor**, not as today's physiology — his actual
easy pace is probably already faster than 6.3 km/h. Retesting after six to twelve smoke-free
months is the honest way to find out, and would also replace the "not a true max" caveat.

Context worth stating plainly, since the goal is partly general fitness: his IAS sits at the
**13.7th percentile** for his age group, and V̇O₂max at 41.1 ml/min/kg is modest. That is the
starting point the plan is working from, and it is the kind of number that moves most in the
first year of consistent training.

**Cardio has no capture layer yet.** `training.py` logs resistance sets and bodyweight only, so
this session exists in `journal/2026-12-05.md` and here, not in `data/`. If cardio is to be
tracked as a series (duration, pace, mean HR), that is a tooling change — don't improvise rows
into `sessions.csv`, whose schema is per-set resistance work.

**Resolved the same day:** cardio got its own series, written by `training.py cardio`. It lived in
`data/training/cardio.csv` until 2026-12-09, when it moved to Yuvomi `/health/activities` — the
command is unchanged. See Dashboard below.

### A measured HRmax and lactate test exist — 2026-12-05

**SUPPLIED the same day.** Keven sent the report; it is filed as
[[Leistungsdiagnostik KIT IfSS 2025]] with the raw PDF in `raw/assets/`, and its values are in
`plan.json` under `cardio.hr` and `cardio.lab_zones`. The age estimate (220 − 38 = 182) is gone
from the tooling — and that formula had a second error on top of being the wrong method: the 38
was itself wrong (see the age correction below). Nothing depends on it; HRmax is measured at 190.
See *Measured thresholds* above for what the numbers are and what they do not say.

## Dashboard

```
python3 -I /workspace/tools/dashboard.py next       # what to do in the next session
python3 -I /workspace/tools/dashboard.py overview   # plan + progress in the terminal
python3 -I /workspace/tools/dashboard.py html       # -> data/training/dashboard.html
```

The template above is mirrored in **`data/training/plan.json`**, which is what the tooling
computes from. **Keep the two in sync** — this page is the narrative and the reasoning, the JSON
is the machine-readable version. `plan.json` also holds `cardio.hr`, the single place any heart
rate anchor is defined.

The HTML page's **The plan** section carries a **Current** and a **Next** column for *both*
workouts, so the working loads of the session that is *not* next are still visible. `overview`
prints the same thing as `CURRENT WORKING LOADS`. Added 2026-12-05 after the dashboard showed only
the increment step, which did not answer "what am I lifting right now?".

`next` applies the double-progression rule per exercise and says *why* (**revised 2026-12-15 — the
RPE branch is gone**):

- all sets at the top of the range → **add load**, drop back to the bottom. The *why* names the
  last set's stop reason, and says plainly when there wasn't one
- the AMRAP went **≥3 reps past the top** → **add load, but refuse to print a one-step figure**:
  *"size the step from the AMRAP, not the table"*
- otherwise → **same load, add a rep**, plus a warning if the last set was stopped by choice
  (the count is then a floor, not a limit)
- the machine's increment is not yet measured → **hold and measure it first**, never a guessed or
  inherited step
- never logged → **ramp to a working load** (no invented starting number)

> **The old second branch read "at the top of the range but RPE ≥9 → hold and consolidate", and it
> is retired, not merely reworded.** RPE no longer gates anything. Both of this page's earlier
> entries about that branch — the `<= 8.0` versus `< 9.0` cut found on 2026-12-11, and the
> quarter-point values it was tested against — are now history rather than live behaviour.
> Worth keeping for reading old rows: any *recommendation* for a top-of-range set logged at RPE 8.5
> or 8.75 before 2026-12-11 was one session too conservative, and no wrong load was ever lifted.

> **The code disagreed with the second rule until 2026-12-11.** `prescribe()` tested
> `max(rpe) <= 8.0`, so it held the load from RPE 8.5 upward while this page and `plan.json`
> both put the cut at 9 (RPE 8.5 is 1.5 RIR, which satisfies "≤2 RIR"). The gap caught exactly
> the half-steps a verbal *"1–2 reps left"* gets logged as — found on a seated row at
> 40 kg × 10/10/10 @8.5, where the tool said repeat and the rule said add load. Now `< 9.0`.
> Worth knowing for the rows logged before that date: no wrong load was ever lifted, but any
> *recommendation* for a top-of-range set logged at RPE 8.5 or 8.75 was one session too
> conservative.

It also reports **which cardio session type is still owed this week**, bounded by heart rate
rather than by feel: a logged session counts as *hard* if its duration-weighted mean HR exceeds
`easy_ceiling_bpm`, otherwise as *easy*. A session with no HR recorded counts as easy — never as
the hard one, so the dashboard cannot quietly mark the harder session done on missing data.

Rotation comes from the `workout` column in `sessions.csv`, so log with `--workout A` or
`--workout B`. Next session is simply the other letter.

The HTML page is self-contained (no network, no JS) and safe to open from the filesystem or
serve. It renders only logged data and states plainly when the baseline is missing.

### Charts: the gate is the feature — 2026-12-11

Series that change over time are drawn as inline SVG (`tools/charts.py`). Inline SVG rather than
a charting library because it needs no JavaScript at all, so the standalone file keeps its
self-contained guarantee and the file, the served page and a PDF export render identically.
Keven allowed JavaScript when he asked for this; none was needed.

**The module's main job is refusing to draw.** A line through two points is indistinguishable
from a trend, which is exactly the claim this page forbids for the first 3–4 weeks — early
numbers rise partly from adaptation and partly from effort calibration improving, and the two
look identical in the data. So a chart needs **5 observations spanning 6 days**, and below that
the page prints *why* there is no chart instead of nothing: an absent chart and a broken one look
the same otherwise.

On the day it was built, that gate did most of the work — two of four charts correctly refused:

| Chart | State on 2026-12-11 |
|---|---|
| Bodyweight, daily | **drawn** — 7 readings, with the weekly average dashed over the daily dots |
| Protein per day | **drawn** — 7 days against the derived band |
| Estimated 1RM per exercise | **refused** — best lift has 2 sessions |
| Mean HR per cardio session | **refused** — 2 sessions |

Four conventions carried over from the `data/` rules, because a chart can launder away exactly
the caveats the columns exist to preserve:

- **A soft row must look soft.** `confidence` is rendered as fill — hatched for guessed or
  estimated — so a chart cannot present a guess at the same visual weight as a weighed figure.
- **A period still being reported is not a low reading.** Today's protein bar is drawn open and
  dashed; a solid short bar would read as a collapse rather than as a day in progress.
- **The target band is per-day, not a constant line**, recomputed from that week's bodyweight
  average. A week with no bodyweight shows a gap in the band rather than carrying the last one
  forward.
- **e1RM is not plotted where it is meaningless**: sets above 12 reps are excluded, and lifts
  whose reps column holds metres (suitcase carry) are excluded entirely. That exclusion is now
  declared as data in `plan.json`'s **`rep_units`** map, keyed by exercise — add a lift there and
  every surface picks it up at once.

  **It used to be a hardcoded name set in `dashboard.py`, and it guarded the chart and nothing
  else** (found by audit, 2026-12-15). The suitcase carry's 20 kg × 30 m therefore came out as a
  **"40.0 kg e1RM"** in `training.py report`, in `dashboard.py overview`'s per-exercise state and
  in the progress table on `/vault/health` — three surfaces publishing Epley's formula applied to
  metres. The rows themselves carried the warning all along, in prose no code reads. The lesson
  worth keeping: **a unit is a property of the data, so it belongs in the plan, not in a display
  filter** — and a guard that sits on one of four read paths is indistinguishable from no guard
  at the other three. Bodyweight lifts need no entry, since a load of 0 already returns no e1RM.

The bodyweight chart earned its keep immediately: it makes the 2026-12-11 reading of 84.4 kg
visible as the outlier it is against a series whose day-to-day spread is 0.3–0.7 kg.

**Organised into tabs** (2026-12-05, at his request — the page had grown to seven sections):
*Next session · Strength · Cardio · Nutrition · Body · Plan*, with the headline cards and the
baseline warning pinned above the bar so they are visible from every tab. The counter on each tab
shows how much is behind it, and a tab with nothing in it is omitted rather than shown empty.

The tabs are **pure CSS** — hidden radio inputs plus sibling selectors — which keeps the page's
no-JavaScript property intact and leaves it keyboard-operable. A `@media print` rule expands every
panel again, so printing or saving to PDF never silently drops the hidden tabs. Caveat worth
knowing: the browser's in-page search only finds text in the *open* tab.

### Live at https://hermes.iwansky.dev/vault/health

Since 2026-12-06 this dashboard is the **Health** section of the [[Vault dashboard]]. The old
address `/gym` redirects there. `dashboard.py` is unchanged as the place the numbers are computed
and still works as a CLI; the web page embeds its output inside the shared navigation.

The page is **rendered fresh on every request**, so a set logged from the gym shows up on the
next page load with nothing to regenerate. The open tab is now kept in the address
(`/vault/health#cardio`), so a tab can be bookmarked and survives a reload; the tabs themselves
are still pure CSS and work without JavaScript.

**It is password-protected** (HTTP Basic) and reachable from the home LAN and VPN only. Serving,
authentication and the reload behaviour are described on [[Vault dashboard]] and in
`native-deployment.md`.

## Tracking

Logged through `python3 -I /workspace/tools/training.py` — Keven messages his sets from the gym and
the assistant appends them. See [[Fitness and health]] for the full capture design.

```
training.py log --workout A --exercise "Chest Press (Hammer Strength)" --sets "47x8,47x8"
training.py log --workout A --exercise "Chest Press (Hammer Strength)" --sets "47x7" --force --stop failure
training.py cardio --modality Treadmill --segments "5@12:00,20@7:30/165,5@12:00/135"
training.py weight 80.7
training.py amend --exercise "Lateral Raise (Gym 80)" --index 2 --stop form   # late-arriving fields
training.py amend --series cardio --modality Treadmill --index 2 --avg-hr 167
```

**`--stop` goes on the final set and is what the progression rule reads** (since 2026-12-15 —
see *Progression* above). It takes `failure`, `form` or `choice`, applies to the last set of the
batch, and `log` prints a reminder when a batch carries none. `amend --stop` needs `--index`
whenever the day has more than one set, because writing a stop reason across a whole session would
claim every working set was taken to a limit.

**Cardio is one row per segment, not per session** (Yuvomi `/health/activities` since
2026-12-09; previously `data/training/cardio.csv`). A single mean
heart rate over 30 minutes hides whether it was a steady easy run or 20 minutes in Z5 with a
walk either side — which was exactly the question on 2026-12-05. Distance is derived from
duration and pace, never entered by hand.

**`amend` exists because numbers arrive late** — an RPE recalled after the set was logged, a heart
rate read off the watch afterwards. It applies the same validation as writing a row, shows a
before/after diff, supports `--dry-run`, and rewrites the file atomically. **Use it instead of
editing a CSV by hand**, which bypasses every range and duplicate check.

What to watch, in order of usefulness:

1. **Load × reps per exercise over time** — the actual progress signal.
2. **Adherence** against 3×/week. `training.py report` charts it.
3. **Bodyweight as a weekly average.** Never react to a single weigh-in: daily swings of 1–2 kg are
   water and food. Expect extra noise for a few months (post-cessation change, and creatine water
   retention if started).
4. **Waist, weekly** (`training.py waist`, added 2026-12-17) — read *together* with bodyweight,
   never alone. Weight rising with the waist flat is the outcome this plan is for; both rising
   means the surplus has outrun what can be built. Bodyweight on its own cannot make that
   distinction, which is why the six-month expectation on
   [[Expected results if the current training continues]] was previously unverifiable.
5. **Resting HR, weekly** (`training.py rhr`) — the cheapest objective evidence that the training
   is working, against the **78 bpm** on file from [[Leistungsdiagnostik KIT IfSS 2025]].
   Also tracks post-cessation recovery, and bridges to a lab retest no earlier than 2027-05-15.
6. **Estimated 1RM trend** per lift — computed automatically, but treat as indicative above ~12 reps.

Both new series refuse to print a direction under four readings, and refuse entirely when the
`[site: …]` / `[source: …]` tag is mixed — readings taken differently are separate segments, not
one trend. Details and the measurement protocol: [[Fitness and health]].

**Not progress signals:** soreness (DOMS does not track muscle damage, and hypertrophy occurs
without it), and how heavy a session *felt*.

Realistic expectation: **~0.5–1 kg of muscle per month, decaying**, and in his **mid-thirties**
plan for the lower half of published novice ranges.

> **Corrected 2026-12-07:** this page previously said "at 38", carried over from the research
> briefing's unverified "Keven, ~38". [[Yuvomi]] holds his actual birth date: he turns **37 on
> 2026-12-09**, so he was **36** throughout the first weeks of this plan. The conclusion is
> unchanged — Morton et al. 2018's age effect is a gradient, not a cliff at a particular year —
> but the figure was wrong and is not repeated. Ages are written as a decade band here rather
> than a number, so the page cannot go stale on a birthday; the date itself is Yuvomi's record,
> not the vault's.

## Open items

- **Seven programme decisions from the 2026-12-30 evidence review** `[since: 2026-12-30]` —
  **OPEN, all his, and listed together because they were raised in one pass rather than discovered
  one at a time.** Full reasoning and citations:
  [[Is the training programme sound against current evidence]]. None was acted on, because each
  changes what he does in the gym rather than repairing something.
  1. **A seated leg curl**, replacing the standing one or added to Workout A. Best-evidenced single
     change available: standing is the hip-extended short-hamstring position and the losing arm of
     Maeo 2021 (+9 % vs seated +14 %, the gap in exactly the biarticular heads the slot exists for),
     and hamstrings sit at 4.5 fractional sets/week crediting the hip thrust honestly — barely over
     the minimum effective dose. It would also resolve this slot's +25 % grid problem.
  2. **Direct quad and chest work in Workout B**, both currently at 4.5 sets/week.
  3. **An overhead triceps extension** instead of the pushdown — Maeo 2023's winning position
     (+19.9 % vs +13.9 %), and it inherits the measured 0.625 kg grid, so it would also lift the
     hold now sitting on that slot.
  4. **Raising easy cardio to 40–50 min and/or a third easy session.** ~44 min/week is ~40 % of the
     WHO floor for his stated cardiovascular goal. Low-intensity volume has no interference signal
     and can sit on lifting days.
  5. **Moving the hard cardio session off lifting days — free, and the only finding with no
     trade-off.** Its progression gate reads heart rate at a fixed 8.0 km/h, and lifting 19 sets
     twenty minutes earlier inflates that, so the rule under-triggers on post-lift days and
     over-triggers on fresh ones. With three lifting days there are four free ones.
  6. **Per-slot rest periods** (2:30–3:00 compounds, 2:00 isolation, 60–90 s core, longest before
     the AMRAP), replacing the 2-minute UI default. Two minutes is adequate for growth; the problem
     is that rest moves the AMRAP count, which is the only progression input there is.
  7. **Whether sets 1–2 stay instructed floors.** With no effort scale, nothing records whether a
     capped set was 1 RIR or 6, and this plan's own 5-reps-vs-12-reps episode proves it can be 5+.
     The AMRAP-minus-cap gap is computable and currently is not computed.

  **One rule on this page was retired outright and one is flagged pending his decision.** Retired:
  the "~4 reps from failure do not count" cutoff, folklore against Robinson 2024 — that is a
  counting convention and a factual matter, so the Volume check section carries the correction along
  with the recomputed arithmetic. Flagged but **not** removed: *"cardio belongs on a day without a
  leg session"*, which is **unsatisfiable by construction** in a full-body programme where every
  lifting day is a leg day, and is already ignored in practice. Its replacement is decision 5 above
  and therefore his, so the rule stays on the page with the defect named beside it rather than being
  deleted out from under a decision that has not been taken.
- **Should the `/train` cardio form guard against the cumulative treadmill clock?**
  `[since: 2026-12-29]` — **CLOSED 2026-12-29, fixed in three places rather than guarded in one.**
  His call: the error is systematic and belongs in the code, not in a habit. What shipped:
  1. **The form asks what the minutes mean** — *this segment's own length* or *the clock reading at
     its end* — and the basis sticks for the session. The instrument's own output is now a
     first-class input instead of something he has to convert in his head.
  2. **`training.py cardio --clock` does the conversion**, against the session's already-logged
     minutes, so it works one segment at a time from the form and in a batch from chat. It prints
     the conversion it made and refuses a reading that does not rise. The chat path stops doing the
     arithmetic by hand — that was the only control for nine sessions and it was never the
     writer's, which is precisely why the form bypassed it.
  3. **Without `--clock` the writer refuses clock-shaped figures**: strictly rising, three or more
     segments, and a total beyond twice the longest session on file. It names the naive total, the
     longest on file, and the conversion it would have made. `--no-clock-check` logs them anyway.
  **Why not a silent conversion:** a stated reading he can correct beats a corrected one he never
  sees. The refusal is also deliberately session-scoped rather than call-scoped — the per-call
  check the form would have had fires on nothing, because one segment per call is one figure.
  **And `/train` now shows the running clock per segment plus the session total**, which is the
  cheap half: the page used to echo exactly what he typed, so nothing on screen ever contradicted a
  323-minute session. Verified against the real 13-figure report (refused as durations, converted
  correctly with `--clock`, and refused mid-session at figure 7 of 13 when entered one at a time),
  and six real sessions from the series still log unchanged. **The test exclusion that let this
  through is also closed:** `test_train_write.py` said "cardio is NOT written at all - its store is
  Yuvomi", true when written and stale the same day, so the form shipped untested; it now covers
  both bases and the guard.
- **Does the cardio series get a `stop_reason` column?** `[since: 2026-12-20]` — **CLOSED
  2026-12-29: NO, and the question is retired rather than deferred.** His decision, asked directly
  after the fourth time its absence had decided something: *"Lass den stop reason für cardio einfach
  komplett weg, das ergibt keinen Sinn."*
  **The case against it was already in the argument for it**, and it is the half worth keeping: the
  column would change **no prescription at all**. The progression step is a fixed +2 min to a 25 min
  ceiling by his own decision of 2026-12-20 — explicitly *not* "add what he had left" — so knowing
  whether a block ended at a limit or at its prescribed top moves nothing the rule reads. It would
  only ever have adjusted the *confidence* in a figure, and confidence is what a row note already
  carries.
  **The strength series is not the precedent it looks like.** There, the stop reason decides the
  next load, because the rep count is the measurement and `choice` turns it into a floor. Here the
  prescribed length *is* the instruction and the block ends when it is met, so the honest value
  would be `prescription` on nearly every qualifying row — a column that is a constant is not
  evidence, and a constant that looks like evidence is worse than no column.
  **What replaces it: nothing, deliberately.** Where a session leaves the question open, it goes in
  the row note and in the write-up, as it has four times. **Do not propose this column again** — the
  "it has decided something N times" counter is retired with it, since the thing it was counting was
  never a prescription changing. If the question ever does bite, it will bite as a *rule* change
  (the step size stopping being fixed), and that is the thing to raise instead.
- **Does the calf raise stay a load-progressed slot at all?** `[since: 2026-12-28]` — **ANSWERED
  2027-01-01, and the answer is that tempo rather than load is this slot's lever.** He chose the
  first of the two options below and it worked on the first attempt: at an unchanged 90 kg, with a
  deliberately slowed eccentric and a pause at the bottom, set 2 fell **19 → 15 reps** and he
  reported strong burning on the last 3–4. Three load steps across a 29 % increase could not move
  this slot downward; one tempo change did, which *supports* the local-endurance reading rather than
  refuting it. **Two consequences, both recorded:** tempo is now load-bearing with no column in
  `sessions.csv`, so it lives in `plan.json` under the slot's hold as `tempo_is_now_load_bearing`
  and the old-tempo rows are a closed segment; and the hold stays on the **load** for a narrower
  reason — 15/15 closes the range and the rule wants 95 kg, but that rests on one session under a
  new execution standard, so the next session repeats 90 kg and only then steps, to **92.5 kg**
  (pin 90 + one add-on) rather than the 95 the rule computes. The original reasoning is kept below
  because it records what was known and why the slot was held at all.
  Three load steps have now returned
  17 → 18 → 19 reps at 70 → 75 → 90 kg: the reps **rise** with the load, across a 29 % increase, so
  the slot is not approaching its 10–15 range from below and a fourth step would be a fourth test of
  a premise that has failed three times. The staged-approach prediction written on 2026-12-23 is
  refuted by its own standard — the leg press's working version fell 23 → 18 → 9. **The
  local-endurance reading, recorded in advance on 2026-12-19 and 2026-12-23, is now the leading
  explanation.** His decision, and the options are not symmetric because a lower rep range is
  unreachable by load: either change what a set costs at a given load (slower eccentric, pause at the
  bottom), or accept the slot as high-rep work judged on reps rather than load. Stepping to 110 kg
  (+22 %) remains available.
- **How far down does the pushdown have to come, and on which grid?** `[since: 2026-12-28]` —
  **STILL OPEN, but the LOAD half may have answered itself on 2027-01-01.** Both sets reached 10 at
  an unchanged 17.5 kg (against 10/8 on 2026-12-28), i.e. the load is now at the range floor rather
  than above it, so the premise quoted below — "17.5 kg is **also** above the range" — no longer
  describes the data and a further step down may no longer be wanted at all. The **grid half is
  untouched and still blocking**: the tower's printed pin steps and add-on inventory were asked at
  the machine on 2026-12-28 and remain unread, so no downward figure can be quoted regardless. One
  photo of the plate and the add-on pins closes it, and it is now the cheaper question rather than a
  formality. The original reasoning is kept because it records why the hold was taken.
  18.75 kg was measured above a 10–15 rep
  load on 2026-12-23 (both sets failing below the range bottom); the first downward step in this
  plan, to 17.5 kg, bought one rep on set 1 and nothing on set 2, which still failed below the
  bottom — so 17.5 kg is **also** above the range. The direction is vindicated and the size was a
  guess. **17.5 kg was chosen only because it is reachable on either candidate raster**, and no
  further step can be quoted until the printed steps *and* the add-ons are read off this machine.
  Both were asked at the machine on 2026-12-28; see the tower-identification item below, which this
  now gates.
  **A TOOL GAP SITS UNDERNEATH THIS AND IS WORTH NAMING SEPARATELY.** `dashboard.py` still prints
  *"17.5 kg, aim for 11 reps on every set"* for this slot, because double progression as implemented
  only ever climbs: it reads "the range is not closed" and asks for more reps, with no notion that a
  load can sit *above* its range and forbid them. Two `failure` stops below the range **bottom** are
  precisely that signal, and the code cannot see it. The prescription given on 2026-12-28 was
  therefore the assistant's, against the tool — the first time the two have disagreed on direction
  rather than on size. **Not fixed in code**, because the rule it would implement ("come down a grid
  step when the final sets fail below the bottom") changes prescriptions and is his decision, not a
  tidy-up. Until then this slot is one the tool has no usable opinion on, and that must be said
  rather than silently worked around each session.
- **Does the seated row's next load exist on its grid?** `[since: 2026-12-28]` — **ANSWERED in
  advance of needing it: it is 47 kg, not 47.5.** The slot is one rep from closing (10/10/9 at
  45 kg, failure at the tenth), and the obvious "+2.5 kg" figure is unsettable: this machine runs
  **7 kg pin steps plus two 2.5 kg add-ons**, and 45 kg is pin 40 with *both* add-ons on, so the
  add-ons are spent and the next reachable load is **pin 47 with the add-ons off — 47 kg, +4.4 %**.
  Same defect class as the unsettable 15.625 kg published for the face pull on 2026-12-25, caught
  this time *before* the range closed rather than after. Kept as an item only until the step is
  actually taken.
- **Does the lateral raise take the +20 % jump?** `[since: 2026-12-23]` — **NOT DUE YET, and the
  deferral is a result rather than a stall.** 2026-12-23 recorded the slot as "one session from a
  decision it cannot defer again"; on 2026-12-28 set 2 came back **16** against 18 at the same load
  and grip, four reps short of the 20 top, so **the range did not close**. The ordering cuts against
  a fatigue explanation — the slot ran *fourth* today against *sixth* on the 23rd, on fresher delts
  than the 18 was measured on. Two readings and nothing separates them: the 18 was an outlier, or
  today was a down day. **A third session at 25 kg decides it, which is exactly what the hold
  prescribes.** When the range does close, the only step is 25 → 30 kg = +20 % with a fall to
  ~10–12, and the rep-range extension lever is spent.
- **Does the standing leg curl's closed range become a +25 % jump or a wider rep range?** —
  **DECIDED 2026-12-17 and APPLIED: the rep range is extended to 10–20 at 20 kg per leg**, his
  agreement, exactly as the lateral raise was handled on 2026-12-15 under an identical constraint
  (no add-ons, a single oversized step). Climb all three sets to 20, then take the 5 kg and expect
  a fall back to ~10–12 — the coarse tool working as designed, not a regression. A property of
  this machine's stack, not a general change.
- **Does the fourth consecutive LT1 observation get a retest?** `[since: 2026-12-11]` — **ANSWERED
  2026-12-23: the test ran, and 130 bpm arrives at 7.0 km/h**, against the lab's 6.3 — an 11 % pace
  improvement at the aerobic threshold. Four easy sessions (6.5 km/h at 120–122 bpm on 2026-12-11,
  -17, -19, -21) had pointed this way and the step test measured it. The threshold end is untouched:
  8.0 km/h reproduced its predicted 155 bpm on 2026-12-20 and -22, so the aerobic end has moved while
  LT2 has not, which is one coherent picture for someone returning to training. Caveats on the
  figure, pulling opposite ways, are in the 2026-12-23 section: ~2-min steps mean heart rate had not
  plateaued (biases it conservative), and the test ran on legs that had just done 18 sets.
  **THIS ITEM STAYED OPEN FOR TWO DAYS AFTER ITS OWN ANSWER AND THAT COST A WRONG PRESCRIPTION.**
  The 2026-12-25 session guide prescribed the step test again, reading this entry rather than the
  write-up twenty sections above it; Keven caught it mid-session. An item is not closed until its own
  entry says so — the open-items list sits at the end of a 2700-line page, so a stale entry here is
  the most authoritative-looking wrong thing in the file. Close items in the session write-up that
  answers them, in the same pass, exactly as a mirror edit follows a retirement.
  **Still open and deliberately separate:** 6.5 km/h at 122 bpm recurred on 2026-12-25, now six
  observations, and they corroborate the measured figure rather than extending it. No further note
  is warranted on that pace alone.
- **Does the Pallof press train the trunk or the arms?** — **ANSWERED 2026-12-21: the trunk**, with
  the cue applied. He reported set 1 in the **lateral trunk on the side away from the tower**,
  reversing 2026-12-17's "largely in the shoulders". The difference was giving the four-point cue
  *before* the slot rather than between sets 2 and 3. The slot stays and the suitcase-carry
  fallback is not needed — but the cue is the only guard the exercise has, so it is issued before
  the slot every session. **Two consequences stand.** The 15s of 2026-12-13 and 2026-12-17 predate
  the cue and may measure the arm-driven movement, so they are not comparable to rows from
  2026-12-21 on: the slot re-baselines by *meaning*, not by load. And a second failure mode
  replaced the first — the **hip** now joins in before the arms do, which is the slot being limited
  by the thing it trains.
- **Does the Pallof load step to 13.125 kg?** — **NO, for a fourth session — and 13.125 kg is not a
  load this stack can be set to.** Corrected 2026-12-25: 12.5 kg per side is pin 11.25 plus **both**
  0.625 kg add-ons, and 12.5 is not itself a pin (1.25 / 3.75 / 6.25 / 8.75 / 11.25 / 13.75 / 16.25),
  so the add-ons are spent and another 0.625 step cannot be loaded at all. **The step, when it comes,
  is 13.75 kg — a whole pin, +10 %, not +5 %.** The wrong figure had stood here, in the slot note and
  in the row notes since 2026-12-17 and would have been loaded the session the range closed; it was
  found only because the identical defect produced an unsettable 15.625 kg for the face pull the same
  day. `plan.json` now carries a `load_grid` per cable slot so the tool computes this instead of
  assuming every multiple of `increment_kg` is available.
  **The hold itself is unchanged and is for a measured reason.** Double progression closed formally
  on 2026-12-17; 2026-12-21 and again 2026-12-25 showed the position failing **inside** the range
  (15, 15, then 12 at the positional limit), so the load is limiting by this slot's own criterion.
  Hold 12.5 kg per side until all three sets reach 15 **with the position intact**, then take 13.75.
  **CLOSED 2026-12-30: both halves of that condition are now met, so 13.75 kg per side is the next
  load.** 15/15/15 with the AMRAP at *failure* rather than at the positional limit, and he confirmed
  in the recap that the position held for all 15 reps of set 3. The position half is the one that
  needed asking — a rep count alone cannot tell a held set from one completed by evading — and the
  failure stop additionally says force was the limiter, so the hip-joins-in mode from 2026-12-21 did
  not recur. The step is **+10 %, a whole pin**, exactly as this item worked out in advance. Expect
  the position to be the limiter again at the new load, and keep the criterion pre-set.
- **Does the face pull's 20 % jump change the exercise?** — **LOCATION ANSWERED 2026-12-21, torso
  half still open.** He reported feeling it in the **rear shoulder, on the back** — the rear delt,
  the tissue this slot exists for, and not where a torso-driven rhomboid swing would be felt most
  (between the shoulder blades, across the mid-back). That makes the clean reading the
  better-supported one and **15.0 kg correctly calibrated**, so **15.625 kg is prescribed**. It is
  evidence, not proof: a set can be swung and still be felt in the rear delt, and he was never
  asked whether the torso stayed still. **The fix is procedural, not another question** — next
  session the lean is a *pre-set* stop criterion (stop if the torso leans back or the shoulders
  shrug), the same correction the Pallof slot took the same day.
  **2026-12-25 sharpens this into a different question, and the load is no longer the suspect part:**
  a second step (+8.3 %, to 16.25 kg) was absorbed with **zero** rep cost — 15 at failure, exactly as
  at 15.0 kg. A load rise buying no reps and no extra effort is the control-limit signature, but the
  likelier reading is simpler: **15 is the top of the prescribed range**, and two different loads
  failing at precisely rep 16 is a coincidence where a count anchored to the instructed target is
  not. So that 15 is probably a floor wearing a `failure` stop — the blind spot this slot already
  had, recurring after it was thought fixed. **The fix is again the instruction: issue the AMRAP set
  without naming 15 at all.** The step to 16.875 kg is taken because it is small and harmless, not
  because the rep count earned it.
  **2026-12-30 weakly confirms that reading, and the instruction fix is what produced it.** Run with
  the AMRAP issued without naming 15, the set went to **16** — the first count this slot has ever
  logged that is not equal to the range top, across four sessions. One rep is weak evidence and does
  not settle the control-limit question, but it points the way the hypothesis predicted, which a
  further 15 would not have. **The load has now absorbed three consecutive steps at no rep cost**
  (12.5 → 15.0 → 16.25 → 16.875 kg, +35 % since 2026-12-17, AMRAP 21/15/15/16), so the signature is
  still live. **The torso half remains open and is now the only way to settle it** — he has still
  never been asked whether the torso stayed still, and the pre-set criterion is still not confirmed
  as having been issued on any session. **Grid consequence worth knowing before it bites:** the next
  load, 17.5 kg, spends this slot's **second and last** 0.625 kg add-on; after that the next settable
  figure is a whole pin at 18.75 kg, +7.1 %, with no finer option available.
- **Does the page's "next session" column reach him, or does the dashboard overrule it?** —
  **ANSWERED 2026-12-30: it does not, and the fix is the `hold` field.** The 12-25 note wrote
  *hold 60* for the Latzug; `dashboard.prescribe()` independently computed *65 kg, up from 60* from
  the same rows; he read the dashboard at the machine and lifted 65. The code defect behind that
  figure is fixed, but the **structural** point survived it: a reasoned call written only in prose
  has no path into the tool, which recomputes from the numbers every session, and **the tool is the
  surface he actually reads.** A per-slot `hold` now suppresses the rule's figure and says why,
  carrying the suppressed prescription on `would_have` so a resolved hold is spottable. A
  suppression rather than an override on purpose: a stale override publishes a confident wrong load
  he lifts, a stale hold publishes none and is noticed. Live on the cable pushdown and the calf
  raise. **What stays his:** some forward decisions are not numbers at all — *"25 kg if the 2.5 kg
  plates are there, 24 only if the 2 kg ones turn up"* is an availability condition no field holds —
  so the prose column keeps that job and only the *load must not move* half moved into the mirror.
- **Should the report's stall detector read e1RM or the AMRAP?** `[since: 2026-12-30]` — **OPEN,
  and it is a plan decision rather than a repair.** `training.py report` classifies a slot as
  stalled when its best e1RM has not risen over the last three sessions against everything before,
  while the plan's own progression rule reads the final set's rep count and its stop reason and
  never computes an e1RM at all. The two criteria disagree: the cable curl is currently called
  stalled on an unchanged e1RM while its AMRAP went 12 → 13 at a held load, which under the written
  rule is the currency moving exactly as intended. Left unchanged in the 2026-12-30 audit because
  altering it changes what the tool recommends, which is his call and not a tidy-up — the same line
  that kept the "come down a grid step" rule out of the code. Until it is settled, a stall report
  on an accessory is not evidence against that slot.
- **Is the hip thrust slot position-limited like the pull-through was?** — **ANSWERED 2026-12-21:
  no, it is force-limited.** 90 kg gave 8/8/6 with the AMRAP failing at 7 and no lumbar takeover,
  against the written prediction that ~12 reps again would mean position. The hinge does not need
  re-basing a second time, and 90 kg is the first calibrated load this machine has carried.
- **Move the vertical pull off the MTS latzug?** — **DONE 2026-12-21.** Decided 2026-12-17 on
  availability (one MTS against four fixed stations, occupied at its rotation point in two of three
  B sessions); its own advantage, independent stacks exposing asymmetry, had never once been used.
  The replacement is the **Latzug (Gym 80)**: one shared stack so the load is a **total**, 5 kg
  steps from 5 kg, no add-ons, overhand grip just outside shoulder width as the series standard.
  **Baseline 60 kg** from three genuine failure stops (65×8 fresh, 60×9, 60×6). The MTS rows to
  2026-12-17 are a closed segment and its per-side figures convert to nothing.
  **His verdict on the machine, 2026-12-21 recap: it "felt better" than the MTS.** The move was
  decided purely on availability, so this is a second, independent reason to keep it — but it is a
  bare preference, not a mechanism: he named neither grip, path nor range, and none was asked for.
  Record it as the one-line verdict it is rather than reading a biomechanical claim into it.
- **Does the Latzug's 60 kg hold on fresh muscles?** — **ANSWERED 2026-12-25: yes, 11 reps to
  failure.** The prediction written before the session was *"Set 1 at 60 kg clearing 10 means the
  fade was the opener; 8 or fewer puts a ceiling question on the table"* — it cleared 10, so the
  steep 9 → 6 fade of 2026-12-21 was the 65 kg opener that failed at 8 and the ceiling question
  never arises. Also the first session giving three measurements at one load on this slot (11/8/6,
  all at failure). Side effect worth keeping: **65 kg is a legitimate future load**, since 8 reps to
  failure on fresh muscles sits inside the 6–10 range — it only looked too heavy because the session
  dropped off it mid-slot.
- **How is the Latzug's set 1 run from here?** — **DECIDED 2026-12-25, his call: stop sets 1–2 at the
  range top and make set 3 the only AMRAP, like every other slot.** The question arose because taking
  set 1 to failure, which produced the measurement above, makes double progression unclosable: after
  a set taken to a limit, sets 2–3 cannot reach the 10 top however strong he gets. The orthodox route
  restores comparability with the rest of the plan. **The cost was stated and accepted:** sets 1–2
  become floors again and only set 3 measures anything. Today's 11 stands as the one-off fresh-muscle
  reading it was prescribed to be, not as a protocol.
- **Does the cable curl earn its place after five Latzug sets?** — OPEN, raised 2026-12-21. Plan
  order moved the curl from first to fifth so the Latzug baseline would not run on pre-fatigued
  biceps, and the curl fell from 15/14 to 12/10. **That is the trade working, not a decline** — but
  it means this slot's rows only compare to other plan-order sessions, and 12/10 is the honest
  baseline from here. If it stalls for two more sessions, the choice is between accepting it and
  putting the curl back in front so the Latzug's set 1 pays instead. One of the two has to.
- **Does the ramp design keep producing floors?** — OPEN as a method question, three for three.
  Hip thrust (2026-12-17), ab crunch (2026-12-19) and Latzug (2026-12-21) all ran fixed-rep ramp
  steps that were stopped by instruction and therefore measured nothing. The 2026-12-21 mitigation
  — cap at two steps, convert the third into working set 1 — got the first AMRAP inside the
  baseline session, but the two blind steps still under-informed the jump and cost a load
  correction mid-slot. **A ramp step taken to a limit would measure something; a fixed-rep one
  cannot.** Worth deciding deliberately rather than repeating.
- **How to size the next hip thrust load** — **DECIDED 2026-12-17: 90 kg** (three stack steps,
  +20 %), three sets of 5–8, set 3 a true AMRAP. **But it is a test, not a plain step**: he
  confirmed at the recap that the lower back took over at rep 12, so that count measures position
  under fatigue rather than capacity. 90 kg returning ~12 again means the limiter is **position**
  (the pull-through's signature); 6–8 with the position holding means it is force. Setup fixes
  first — shins vertical *at lockout*, neutral pelvis with ribs down at the top — and the AMRAP
  ends at the **first** compensated rep.
  **RESULT 2026-12-21: the test ran and the answer is force** — 8/8/6, failing at 7, no lumbar
  takeover. 90 kg holds, two reps short of closing.
- **Which movement replaces the cable pull-through in the hinge slot** — **CLOSED 2026-12-17.**
  Decided 2026-12-15 as the hip thrust machine; the station is now identified and used: a **Gym 80
  "Booty Optimizer"**, **selectorised, 5 kg steps, 5–105 kg** — not plate-loaded as first reported.
  `increment_kg` is 5.0 from measurement. Baseline 75 kg, but see the caveat above: the ramp found
  no limit, so that figure is a floor.
- **Which machine fills the A core slot** — **DECIDED 2026-12-15: the ab crunch machine**
  ("Bauchpresse"). Confirm at the machine that it is a seated trunk-flexion station with a stack,
  then record the increment. Legitimate here because this slot *is* anti-extension — the same
  machine remains forbidden in workout B's anti-rotation slot. Ramps a new baseline. **Cost worth
  knowing: the free progression steps are gone** — the captain's chair had reps → straight legs →
  load, a stack has load only, so this slot now progresses like any other accessory.
- **How to size the next leg press load** — **DECIDED 2026-12-15: 100 kg** (pin 100, add-ons off),
  three sets of 5–8 with set 3 a true AMRAP, and step again if it still runs past 8. Rests on the
  8/8/23 overshoot, not on the invalid ~141 kg e1RM.
- **Does the chest press need a per-set load drop?** — **DECIDED 2026-12-15: hold 47 kg.** The
  per-set drop to 44.5 kg stays available if the third 8 does not arrive in a session or two.
- **Does the Gym 80 lateral raise have add-on weights?** — **ANSWERED 2026-12-15: no.** The only
  step at his working load is +5 kg = +20 %, so **the slot's rep range was extended to 12–20**
  rather than taking the jump; climb both sets to 20 at 25 kg, then take the 5 kg and expect a fall
  back to ~12. That fall is the coarse tool working as designed, not a regression. The extension is
  a property of this machine's stack and must not be read as a general change.
- **Can he judge reps-in-reserve at all, and should the plan stop asking?** — **DECIDED 2026-12-15
  and APPLIED: yes, it stops asking.** He raised it (*"Ich kann es einfach noch so gar nicht
  einschätzen was noch drin ist"*), the data agreed, and he instructed the rule change the same
  evening. RPE is out of double progression; the last set's AMRAP and a three-way stop reason
  (`failure` / `form` / `choice`) decide. RPE is still accepted and stored, just never tested.
  **What to watch, since this replaced the plan's own calibration measurement:** whether the stop
  reasons arrive consistently, and whether `choice` on a final set becomes rare as the AMRAP habit
  settles. If stop reasons go uncollected the way RPE did, the rule has no input at all — that is
  the new failure mode and it is quieter than the old one.
- **Backfilling stop reasons for 2026-12-15 and earlier** — deliberately NOT done. The column is
  empty on all 91 historical rows, and deriving one from an RPE (RPE 10 ⇒ `failure`) would be
  filling a column from a different column and would look identical to a reported value afterwards.
  He can supply any he actually remembers; otherwise the series simply starts here.
- **Identify the usual pushdown tower** `[since: 2026-12-05]` — the registry has said "tower not
  identified" since 2026-12-05, and 2026-12-15 used a second tower with different stack steps.
  Three sessions, three implements. Until the usual one is identified, pushdown loads only compare
  within a session. **The oldest live item on this page** — raised with the registry on 2026-12-05
  and unanswered since; read its age off that date rather than off a number written into the page
  (this sentence said "17 days" from 2026-12-22 until 2026-12-27, when it had become 22).
  **ESCALATED 2026-12-28: this item now BLOCKS a live load decision and is no longer merely a
  comparability gap.** The slot needs a second downward step and the figure cannot be named, because
  the registry's "1.25 kg stack steps" was never measured and the 2026-12-17 cable-tower survey
  corrected the other three towers while explicitly leaving the pushdown towers untouched. 17.5 kg
  was only quotable because it happens to sit on **both** candidate rasters; nothing finer does. The
  printed steps and the add-ons were asked for at the machine on 2026-12-28, as two separate
  questions rather than a photograph — two photos and three asks failed to close exactly this on the
  other towers.
- **Workout B baseline** — CLOSED 2026-12-07. All seven slots have a machine, a setting and a
  logged load; `baseline_captured: true`. See Status above.
- **Equipment registry** — CLOSED 2026-12-07, all fourteen rows filled with the measured increment
  per machine. Still open as a habit, not a gap: check and record the increment whenever a *new*
  machine is adopted, since it is a per-machine property.
- **Measured thresholds are on file** ([[Leistungsdiagnostik KIT IfSS 2025]]) but **predate his
  cessation by 14 months** and give no true HRmax. Retest after six to twelve smoke-free months
  if cardio becomes a focus; until then the thresholds are a floor, not current values.
- ~~**MTS Latzug leg pad has no scale** — find a reference mark next session~~ — **RETIRED WITH THE
  MACHINE, closed 2026-12-22.** The item asked for an action on the MTS, which was retired
  2026-12-17 and last used that day; the vertical pull has run on the Gym 80 Latzug since
  2026-12-21, so there is no next session on it and the seat-9 rows are a closed segment either
  way. Narrowed 2026-12-14 by photo (the *seat* ratchets and is countable, the leg pad is genuinely
  stepless) and never settled. Retired because the machine left the plan, **not** because the
  question was answered — the same gap now sits on the successor, one item below. This item had
  been asserting "next session" in the present tense for five days after the move.
- **Does the Gym 80 Latzug's thigh pad carry a numbered scale?** `[since: 2026-12-21]` — **ANSWERED
  2026-12-25: no, there is no scale.** Asked once at the machine and closed on his answer, rather
  than carried as a recurring prompt the way the MTS's leg pad was for three sessions. **The
  consequence is real and is not a gap to keep reporting:** the thigh-pad setting is not
  reproducible on this station, so it cannot be recorded as a comparability condition and the 60 kg
  baseline rests on grip and load alone. That is a property of the machine, not an unanswered
  question — do not re-ask it, and do not read a future rep change as a pad-position artefact
  without independent evidence.
- **Leg Curl (Gym 80) add-on weights** — **ANSWERED 2026-12-17: there are none.** Open since
  2026-12-07, asked three times, and the 2026-12-14 photo could not settle it because the stack
  sits behind a mesh guard — in the end he simply checked the machine. The only step is therefore
  20 → 25 kg = **+25 %** on a 10–15 rep accessory, which is the jump that collapsed to 8 reps on
  2026-12-07. What to do about it is the separate open item at the top of this list.
- **The cable towers' increment was never measured, and the recorded 1.25 kg was wrong** —
  corrected 2026-12-17 for the curl, face pull and Pallof slots: **2.5 kg pin steps off a 1.25 kg
  first plate, plus two 0.625 kg add-ons**, so the smallest real step is **0.625 kg**. Found only
  because a prescribed 12.5 kg landed between pins; every load ever logged on these slots sits on
  the pin grid, so the wrong figure produced reachable numbers for six weeks. **Two lessons, both
  general:** a stack photo answers the *pin* steps and says nothing about *add-ons*, which hang on
  the selector rod and sit out of frame — ask for both, or a "measured" increment is still half an
  assumption; and an increment is only confirmed when a load *between* two pins has been set.
- **Does the effort-calibration split by equipment hold, and which explanation is right?** Cables
  underestimated, plate and pin machines accurate (2026-12-07, seven data points). Keven's own
  account — uncertainty about *execution* on cables, not misread effort — predicts the error
  **shrinks** as the movements become familiar, while the perceptual explanation predicts it
  persists. Re-check after the next full rotation and read the direction, not just the size.
- **Session length** — **second observation 2026-12-15: 54 min** (20:17–21:11, workout A, lifting
  only, no cardio; the sauna afterwards is not part of the activity). 14 min faster than 2026-12-11
  across the same seven slots, and this one carried an occupied cable tower and two reorderings.
  Still **two observations, so still no band** — `chores.py` refuses under three, correctly. Both
  bounds are message timestamps again, so confidence is `reported`, not `clocked`. First
  observation below.
  **CLOSED 2026-12-28: the third A observation arrived at 56 min**, so workout A reads 68 / 54 / 56.
  The 54 and the 56 are both clean runs of the same seven slots and agree to within two minutes,
  which makes **~55 min the honest A figure** and the 68 an outlier with a named cause (a
  new-exercise decision, an attachment switch and a machine wait). **Do not pool A and B:** the B
  rows are 90 and 65 min, so the activity-wide 54–90 min band `chores.py` prints is a mixture of two
  rotations plus one-off orientation cost rather than variation in the work. Per rotation the
  picture is far tighter than the pooled band suggests.
- **Session length** — **first observation on file, 2026-12-11: 1 h 8 min** (14:52–16:00, workout
  A, lifting only). Logged to `data/chores/durations.csv` under the new `Strength training`
  activity; the 25 min of cardio that followed is a Yuvomi record and is deliberately not counted
  into it, or the two series would double-count the same hour. Confidence `reported`, not
  `clocked`: the start is his own statement that the session began with the chat session, and both
  bounds are message timestamps, which measure messages rather than the session. **One observation
  is not a figure** — `chores.py` refuses to produce a planning band under three, which is correct,
  and this one still carries a new-exercise decision and a wait for an occupied leg press.
  2026-12-05 (baseline ramp) and 2026-12-07 (dominated by one-off orientation, his account) remain
  unusable for this. **Gym and injuries are answered** (Fit In; none) — see Status.
- **In-person form coaching** — CLOSED 2026-12-04: he does not want a trainer searched for. The
  evidence case remains on record (supervised training beat identical unsupervised training,
  Mazzetti et al. 2000), so it is worth raising again only if technique problems or pain show up
  in the log. Do not re-propose it unprompted.
- Revisit the upper/lower option around months 6–12.

## See also

[[Fitness and health]] · [[Resistance training evidence for beginners]] ·
[[Vegetarian nutrition for muscle gain]] · [[Fit-in Daimlerstrasse]] · [[About Keven]]
