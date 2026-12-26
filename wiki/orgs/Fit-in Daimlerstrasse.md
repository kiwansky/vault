---
title: Fit-in Daimlerstrasse
type: org
created: 2026-12-25
updated: 2026-12-25
tags: [fitness, gym, karlsruhe, strength-training]
sources: [https://fit-in.de/daimlerstrasse.html]
confidence: high
---

The gym Keven trains at, named on [[Fitness and health]] and [[Training plan]] since 2026-12-06 but
without a page until now. **Fit-in Daimlerstrasse, Daimlerstrasse 1–5, 76185 Karlsruhe**, phone
(0721) 98 22 8 22 — one club of the **Fit-in FitnessClubs GmbH** chain, which also runs sites on
Ebertstrasse and Kaiserstrasse in Karlsruhe. He gave the street on 2026-12-25 and asked for the
opening hours to be looked up. OpenStreetMap carries the club at that address under the name
"Fit-in", which corroborates the street independently of the operator's own site.

**On the name:** the vault wrote it "Fit In" from 2026-12-06 onward. The operator spells it
**"Fit-in"**, and this club is listed as *Fit-in Daimlerstrasse* (also *FitnessClub 2* in some
directories). The old spelling is not wrong enough to chase through the history, but new mentions
should use this one.

## Opening hours

From the operator's own club page (fit-in.de/daimlerstrasse.html, read 2026-12-25):

| | Gym | Sauna | Women's sauna |
|---|---|---|---|
| **Mon–Fri** | 06:00–23:00 | 10:00–22:00 | Mon, Wed, Fri 10:00–22:00 |
| **Sat–Sun** | 08:00–22:00 | 10:00–21:00 | 10:00–21:00 |
| **Public holidays** | 08:00–22:00 | 08:00–21:00 | — |

**The directory listings disagree with this and should not be trusted.** Gelbe Seiten gives
Sat/Sun 08:00–22:00 (agrees), while 11880 and Cylex both print **Mon–Fri 09:00–23:00 and Sat/Sun
09:00–20:00** — a three-hour error on the morning and a two-hour one on the evening at weekends.
Several of the same pages simultaneously quote the correct "weekdays 6–23, weekends 8–20" in their
FAQ block, so they contradict themselves on one page. Only the operator's figures are recorded
here. Worth re-checking at the source if a session is ever planned against the edge of a window.

**He has never trained near either boundary.** The sessions on record run from the early afternoon
to the early evening — the 2026-12-25 session was 16:27–17:32 — so the hours have not yet
constrained anything, and this table is for planning rather than a record of a problem.

## The equipment, as the log actually evidences it

Not a brochure inventory: this is what appears in `data/training/sessions.csv` across 192 logged
sets, which is the only equipment claim this vault can make honestly. **Hammer Strength is the
dominant brand**, with Gym 80 as the second, plus cable stations and a few single machines.

| Brand | Stations he has logged |
|---|---|
| **Hammer Strength** | Leg Press (with calf raise off it), Chest Press, Seated Row, Shoulder Press, MTS Latzug |
| **Gym 80** | Latzug, Standing Leg Curl, Lateral Raise |
| **Cable** | Pallof Press, Pushdown, Curl, Face Pull, Pull Through |
| **Other** | Hip Thrust (Booty Optimizer), Ab Crunch Machine, Captain's Chair |

There is also a **sauna** (hours above; he used it on 2026-12-05) and **treadmills** — the KIT
threshold run of 2026-12-05 and the easy cardio blocks since were done there.

### Two properties of this gym that the training data depends on

- **The pin steps are coarse: 7 kg on the upper-body machines, 10 kg on the leg press.** The plan's
  nominal 2.5 kg increment does not exist on these stacks. It was restored only because he found
  **two 2.5 kg add-on weights per machine**, and `increment_kg` in `data/training/plan.json` carries
  the real measured step per slot rather than the nominal one. This is the single most consequential
  fact about the venue: it is why progression is planned in 7 kg and 10 kg jumps, and the shoulder
  press being plate-loaded is why its step is 4.0 kg.
- **Machines get occupied, and substitutions have to be flagged in the log.** A lift's trend
  (e1RM, stall detection, PR calls) is only valid against the same machine, so the equipment
  registry on [[Training plan]] and the naming convention in the log exist specifically because
  this is a busy commercial club rather than a private setup. The 2026-12-17 session lost time to
  two occupied machines.

## Open questions

- **Why this gym?** `[since: 2026-12-25]` Price, proximity, the equipment, or simply the nearest
  one — not recorded, and the page does not guess. Proximity is at least plausible: **2.3 km and
  about 4 minutes by road** from the flat in Knielingen (OSRM, checked 2026-12-25), which is near
  enough that a session costs almost no travel time.
- **What is missing from it?** `[since: 2026-12-25]` Named as a question on [[Fitness and health]]
  when the page was still hypothetical. Nothing in 192 sets suggests a gap he has worked around,
  but absence of a workaround in the log is not evidence that nothing is missing.
- **Contract, cost and tenure** — when he joined and on what terms. The gym habit started around
  2026-11-14 per [[Fitness and health]], which bounds the membership but does not date it.

## See also

[[Fitness and health]] · [[Training plan]] · [[Bouldering]] ·
[[Expected results if the current training continues]] · [[About Keven]]
