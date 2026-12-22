---
title: Heating defect
type: project
created: 2026-12-22
updated: 2026-12-22
tags: [home, heating, defect, karlsruhe]
confidence: medium
---

The heating in Keven and [[Fabiola Papke]]'s flat is defective. Reported to the **landlord**
2026-12-10, who **passed it to the Bauträger**; as of 2026-12-22 Keven is in **direct exchange with
the Bauträger**, who asked for tests to be carried out before responding.

Keven has now run them: **no signal at the actuators, and the control LEDs stay dark with the
thermostat at maximum.** Bypassing the actuators by hand **warmed the bedroom but not the bathroom**
— so the bedroom is a pure control fault on sound hydraulics, and the bathroom has a second problem
underneath it.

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

## What the tests showed

On his report of 2026-12-22:

- **No signal at the actuators** (Stellmotoren). They are not being driven.
- **The control LEDs do not light even with the room thermostat turned to maximum** — and this is
  **confirmed rather than a single observation** (his wording: *"mittlerweile bestätigt"*). Maximum
  thermostat is the position that must produce a call for heat, so this is the demand side tested
  at its strongest.
- He then **opened the corresponding levers by hand**, bypassing the actuators to establish whether
  the circuits carry water. **The result differs by room:**

| Room | With the lever opened by hand |
|---|---|
| Bedroom | **got warmer** |
| Bathroom | **stayed cold** |

### That differential is the most informative fact on this page

It splits one defect into two, and the two need different fixes:

- **The bedroom circuit is hydraulically sound.** Open the valve and heat arrives, so nothing is
  wrong with the pipe, the flow or the supply to that loop. Its only fault is that the actuator was
  never driven — **a pure control-side fault**, exactly the branch this page predicted.
- **The bathroom did not respond to the same intervention**, so its problem survives the control
  fault being bypassed. Something else is in the way there. Candidates, none established and none
  distinguishable from what he reported: an air lock in that loop, a closed or seized valve
  elsewhere on it, no flow reaching the manifold for that circuit, a towel radiator fed from a
  different circuit than the lever he opened — or that the bathroom's lever was not among the ones
  he opened. **He said the bathroom stayed cold, not that he opened its lever and it stayed cold**;
  the page must not quietly upgrade one to the other.

## Reading it, carefully

Stated as inference, not as his conclusion — he reported observations, not a diagnosis:

- No signal at an actuator points **away from the actuators themselves** and towards whatever
  should be driving them: a room thermostat, the wiring centre the actuators plug into, a blown
  fuse, or a controller that was never commissioned. With the thermostat at maximum and the LEDs
  still dark, the **demand signal is not arriving at the wiring centre at all** — which puts the
  thermostat, its wiring, or the centre's power supply ahead of the actuators in the queue of
  suspects. Several actuators failing at once makes a common upstream cause more likely than
  several simultaneous component failures — but "several" is still an assumption; he has not said
  how many.
- **There are now at least two faults, or one fault plus one unexplained room.** The bedroom result
  establishes the hydraulics for its own loop only; it says nothing about the bathroom's.
- Manually opened levers are a **diagnostic state, not a fix**: the affected circuits are now
  permanently open, so those rooms heat without regulation until it is resolved. Worth knowing
  before it reads as "the heating works again". The bedroom is now in exactly that state —
  heating, unregulated.

## Open questions

- **What did the flow check show — ANSWERED 2026-12-22.** Bedroom warmed, bathroom stayed cold. See
  *What the tests showed*: the bedroom's hydraulics are sound and its fault is control-side only,
  while the bathroom has something further wrong. The question that replaces it is the next one.
- **Why did the bathroom stay cold** when the same intervention warmed the bedroom? And,
  first: **was the bathroom's own lever actually opened**, or does "stayed cold" describe a room
  whose circuit was never bypassed? Those are different findings and only he can say which it is.
- **How many actuators show no signal** — one circuit, or all of them?
- **Does the drafted reply contain the bedroom/bathroom differential?** It is the most diagnostic
  thing he has, and a Bauträger reading "no signal at the actuators" alone will send someone to
  look at actuators that are not the problem. Worth checking before it goes.
- **Bauträger or landlord? — ANSWERED 2026-12-22.** Both: the **first request went to the
  landlord, who passed it on to the Bauträger**, and the exchange is now **direct with the
  Bauträger**. So the 2026-12-09/10 record ("to the landlords") and today's wording are the same
  thread at two stages, not two parties — and the counterparty changed mid-case rather than either
  entry being wrong. Which legal frame governs is still unstated and is **not** inferred here: a
  landlord forwarding a defect is routine in both a tenancy (Mietmangel, the landlord stays
  Keven's counterparty and merely delegates the work) and a warranty case (Gewährleistung against
  the Bauträger on a new build, with its own deadlines). The practical question that survives is
  below.
- **Who is Keven's counterparty for the obligation**, as opposed to for the correspondence? He now
  talks to the Bauträger directly, but it does not follow that the landlord has dropped out of the
  duty to fix it. Worth knowing before any deadline matters.
- **What exactly did the Bauträger ask to be tested**, and does the draft answer all of it?
- **Is there a deadline** attached to the Bauträger's request or to the warranty period?

## Not recorded here

- The **draft e-mail's contents**. It lives in his mail client; this page records only that it
  exists and is unsent, on his report of 2026-12-22.
- **Task state.** Reporting the defect was Yuvomi task 34 (closed 2026-12-10). Any chasing, sending
  or follow-up is a board item, not a line here — the board is what a brief reads.

## See also

[[Household]] · [[About Keven]] · [[Yuvomi]]
