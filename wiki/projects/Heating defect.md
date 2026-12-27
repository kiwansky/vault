---
title: Heating defect
type: project
created: 2026-12-22
updated: 2026-12-27
tags: [home, heating, defect, karlsruhe]
confidence: medium
---

The heating in Keven and [[Fabiola Papke]]'s flat is defective. Reported to the **landlord**
2026-12-10, who **passed it to the Bauträger**; as of 2026-12-22 Keven is in **direct exchange with
the Bauträger**, who asked for tests to be carried out before responding. **The reply was sent
between 2026-12-22 and 2026-12-25 and no answer has come back** — so the case is now **blocked on
the counterparty**, with no deadline on either side.

**This is a tenancy, and the landlord remains the obligated party** (Keven, 2026-12-25): the
Bauträger does the work, the duty to fix it stays with the landlord. The direct exchange is a
shortcut in the correspondence, not a transfer of the obligation.

Keven has now run the tests: **no signal at the actuators of the bedroom and bathroom circuits —
those two only — and the control LEDs stay dark with the thermostat at maximum.** Bypassing them by
hand **warmed the bedroom but not the bathroom, with the bathroom's own lever confirmed open**
(2026-12-25). So the bedroom is a pure control fault on sound hydraulics, and the bathroom carries
**two stacked faults**: no control signal *and* no heat when the valve is opened anyway.

This page holds the diagnosis and the state of the exchange. The *tasks* live in [[Yuvomi]].

## Timeline

- **2026-12-09** — Noticed and written down the same evening, together with holes in the grout in
  both bathrooms. Both were to be reported "to the landlords, with photos" (`journal/2026-12-09.md`).
- **2026-12-10** — Both reports made, **to the landlord**. The matching Yuvomi tasks (heating,
  grout) were closed that day after lapsing once.
- **Between 12-10 and 12-22** — The landlord **forwarded the heating defect to the Bauträger**, who
  became Keven's direct counterparty for it (Keven, 2026-12-22). No date recorded for the handover;
  he did not give one and none is inferred.
- **2026-12-17** — Getting at the **heating manifold cabinet** (Heizkreisverteiler) turned out to
  need a tool: it is held by a **slotted quarter-turn catch, not a cylinder lock**. He looked up
  which key fits and bought a **Knipex TwinKey (00 11 01)** from Bauhaus — 10 profiles including
  that slot (`journal/2026-12-17.md`).
- **2026-12-22** — The tests the Bauträger required were carried out. Findings below. A reply
  e-mail has been **drafted but, as reported, not yet sent**.
- **Between 12-22 and 12-25** — The reply **was sent**; no answer yet (Keven, 2026-12-25). No exact
  date recorded; he did not give one and none is inferred. **No board item exists for chasing it** —
  the original Yuvomi task (34) was scoped to *reporting* the defect and closed on 2026-12-10, so
  nothing in the system of record now holds this case.

## What the tests showed

On his report of 2026-12-22:

- **No signal at the actuators** (Stellmotoren) — **of the bedroom and bathroom circuits, and those
  two only** (Keven, 2026-12-25). The remaining circuits in the manifold are not reported as faulty.
- **The control LEDs do not light even with the room thermostat turned to maximum** — and this is
  **confirmed rather than a single observation** (his wording: *"mittlerweile bestätigt"*). Maximum
  thermostat is the position that must produce a call for heat, so this is the demand side tested
  at its strongest.
- He then **opened the corresponding levers by hand**, bypassing the actuators to establish whether
  the circuits carry water. **The result differs by room:**

| Room | With the lever opened by hand |
|---|---|
| Bedroom | **got warmer** |
| Bathroom | **stayed cold — and its own lever was confirmed open** (2026-12-25) |

### That differential is the most informative fact on this page

It splits one defect into two, and the two need different fixes:

- **The bedroom circuit is hydraulically sound.** Open the valve and heat arrives, so nothing is
  wrong with the pipe, the flow or the supply to that loop. Its only fault is that the actuator was
  never driven — **a pure control-side fault**, exactly the branch this page predicted.
- **The bathroom did not respond to the same intervention**, so its problem survives the control
  fault being bypassed. **Confirmed 2026-12-25: its own lever was open and it still stayed cold**,
  which removes the reading this page was careful to keep open — the circuit *was* bypassed. The
  earlier caution ("he said the bathroom stayed cold, not that he opened its lever and it stayed
  cold") is now answered rather than merely unresolved, and the bathroom therefore carries **two
  independent faults**: no drive signal, and no heat with the valve open. Candidates for the second
  one, none established: an air lock in that loop, a closed or seized valve elsewhere on it, no flow
  reaching the manifold for that circuit, or **a towel radiator fed from a different circuit than
  the lever he opened** — the last of which is the only candidate that would still make the lever
  test misleading, and it is now the one worth checking first.

## Reading it, carefully

Stated as inference, not as his conclusion — he reported observations, not a diagnosis:

- No signal at an actuator points **away from the actuators themselves** and towards whatever
  should be driving them: a room thermostat, the wiring centre the actuators plug into, a blown
  fuse, or a controller that was never commissioned. With the thermostat at maximum and the LEDs
  still dark, the **demand signal is not arriving at the wiring centre at all** — which puts the
  thermostat, its wiring, or the centre's power supply ahead of the actuators in the queue of
  suspects.

  **Corrected 2026-12-25, and it reverses the weighting above.** This section used to reason that
  "several actuators failing at once makes a common upstream cause more likely", while flagging
  "several" as an assumption. The assumption was wrong in the informative direction: **exactly two
  actuators show no signal — the bedroom's and the bathroom's — and no other circuit is reported
  faulty.** So the shared infrastructure appears to be working: a wiring centre without power or a
  blown fuse would silence every circuit, not two. That moves the suspects to **what those two
  circuits do not share with the rest** — their own room thermostats and that wiring, or their two
  channels on the wiring centre. A whole-system cause is now the *less* likely reading, where this
  page previously leaned on it.

  **The coincidence is worth stating rather than smoothing over:** the two rooms with no drive
  signal are the same two rooms that are cold, and the bathroom additionally fails a test the
  bedroom passes. Either one cause produces both symptoms in the bathroom, or that room has
  genuinely independent electrical and hydraulic faults. Nothing he has reported separates those.
- **There are now two confirmed faults** (2026-12-25), not one fault plus one unexplained room: the
  bedroom's control-side fault, and the bathroom's hydraulic fault beneath its own control fault.
  The bedroom result establishes the hydraulics for its own loop only; it never said anything about
  the bathroom's, and the bathroom's lever test has now answered that separately.
- Manually opened levers are a **diagnostic state, not a fix**: the affected circuits are now
  permanently open, so those rooms heat without regulation until it is resolved. Worth knowing
  before it reads as "the heating works again". The bedroom is now in exactly that state —
  heating, unregulated.

## Open questions

- **What did the flow check show — ANSWERED 2026-12-22.** Bedroom warmed, bathroom stayed cold. See
  *What the tests showed*: the bedroom's hydraulics are sound and its fault is control-side only,
  while the bathroom has something further wrong. The question that replaces it is the next one.
- ~~**Why did the bathroom stay cold** when the same intervention warmed the bedroom?~~ — the
  sub-question is **answered 2026-12-25: the bathroom's own lever was open and it stayed cold
  anyway**, so the circuit was genuinely bypassed and the room has a second, hydraulic fault on top
  of the control one. **Why** is still open and is not Keven's to answer — it needs someone at the
  manifold. The one check he could still make cheaply: whether the towel radiator is fed by the
  circuit whose lever he opened.
- ~~**How many actuators show no signal** — one circuit, or all of them?~~ **Answered 2026-12-25:
  exactly two, the bedroom's and the bathroom's.** This is the most consequential of the five
  answers, because it **reverses** the upstream-cause reasoning in *Reading it, carefully* — see the
  correction there. A fuse or an unpowered wiring centre is now unlikely; the two rooms' own
  thermostats and their channels are the live suspects.
- ~~**Does the drafted reply contain the bedroom/bathroom differential?**~~ **Moot 2026-12-25 — the
  mail is sent.** Whether it carried the differential was never established and now cannot be
  changed; the question is retired rather than answered. If the Bauträger's reply addresses
  actuators alone, that is the signal the differential did not land, and the differential is the
  thing to repeat.
- ~~**Who is Keven's counterparty for the obligation**, as opposed to for the correspondence?~~
  **Answered 2026-12-25: this is a tenancy and the landlord remains obligated.** The Bauträger
  carries out the work; the duty to restore the heating stays with the landlord, so the direct
  exchange is a shortcut in the correspondence and not a transfer. The practical consequence:
  **the landlord is the party to hold to it if the Bauträger goes quiet**, and he is currently
  outside a thread he has not dropped out of.
- **What exactly did the Bauträger ask to be tested?** Still unrecorded — the request lives in his
  mail client. Lower value now that the reply has gone, but it is what any dispute about
  completeness would turn on.
- ~~**Is there a deadline** attached to the Bauträger's request or to the warranty period?~~
  **Answered 2026-12-25: none was named.** That cuts both ways and the second half is the part worth
  keeping: **nothing obliges the Bauträger to answer by any date**, so an unanswered mail can sit
  indefinitely while the flat stays cold. A heating defect in a tenancy is time-sensitive in a way
  this case has no mechanism to express — the absence of a deadline is itself the finding, not a
  reassurance.
- **Should a chasing item go on the board, and with what date?** `[since: 2026-12-25]` Raised by the
  weekly review of 2026-12-27 because the absence has now survived two days of silence and is only
  recorded under *Not recorded here*, where no brief reads it. The facts behind it: the defect was
  reported 2026-12-09, the reply went out by 2026-12-25, **no deadline binds anyone**, the
  counterparty has not answered, and **Yuvomi holds no open item for the case** (checked
  2026-12-27 — the only open board rows are task 68 and three undated ones). Single-sourcing means
  every brief's silence about the heating reads as *nothing pending*. Either put one dated item on
  the board, or decide the case is deliberately parked and nothing is owed — the one state to avoid
  is the current one, where neither the board nor a brief can tell the difference.
- **How long has the bathroom been without heat, and is a Mietminderung being considered?** Opened
  2026-12-25 as the question the answers above raise: the defect was noticed 2026-12-09, the
  landlord is the obligated party, and no deadline exists on anyone. Not advice, and not something
  to be decided here — but nothing in the vault records whether he intends to pursue it.
- **Bauträger or landlord? — ANSWERED 2026-12-22.** Both: the **first request went to the
  landlord, who passed it on to the Bauträger**, and the exchange is now **direct with the
  Bauträger**. So the 2026-12-09/10 record ("to the landlords") and today's wording are the same
  thread at two stages, not two parties — and the counterparty changed mid-case rather than either
  entry being wrong. Which legal frame governs is still unstated and is **not** inferred here: a
  landlord forwarding a defect is routine in both a tenancy (Mietmangel, the landlord stays
  Keven's counterparty and merely delegates the work) and a warranty case (Gewährleistung against
  the Bauträger on a new build, with its own deadlines). The practical question that survives is
  below.
- ~~**Who is Keven's counterparty for the obligation**, as opposed to for the correspondence? He now
  talks to the Bauträger directly, but it does not follow that the landlord has dropped out of the
  duty to fix it.~~ · ~~**What exactly did the Bauträger ask to be tested**, and does the draft
  answer all of it?~~ · ~~**Is there a deadline** attached to the Bauträger's request or to the
  warranty period?~~ — **struck as duplicates 2026-12-27.** These are the 2026-12-22 originals. The
  2026-12-25 pass inserted its *answered* versions at the top of this section and left these
  standing, so the page carried each of the three questions twice, once answered and once open, both
  reading as authoritative. Current state is above: the obligation sits with the landlord, no
  deadline was named, and what the Bauträger asked to be tested is still unrecorded — the one
  genuinely live item of the three. Kept struck rather than deleted so the trail survives.

## Not recorded here

- The **reply e-mail's contents**. It lives in his mail client; this page records only that it
  existed as a draft on 2026-12-22 and **was sent by 2026-12-25**, on his report. Whether it carried
  the bedroom/bathroom differential was never established and is not inferred.
- **Task state.** Reporting the defect was Yuvomi task 34 (closed 2026-12-10). Any chasing, sending
  or follow-up is a board item, not a line here — the board is what a brief reads. **As of
  2026-12-25 no such item exists**, which is recorded in the timeline because it means a case
  blocked on a silent counterparty is invisible to every brief.

## See also

[[Household]] · [[About Keven]] · [[Yuvomi]]
