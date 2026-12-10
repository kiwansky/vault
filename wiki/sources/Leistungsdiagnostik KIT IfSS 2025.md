---
title: Leistungsdiagnostik KIT IfSS 2025
type: source
created: 2026-12-05
updated: 2026-12-10
tags: [fitness, cardio, lactate-test, running, diagnostics, health]
sources: [raw/assets/2025-09-09-leistungsdiagnostik-kit-ifss.pdf]
confidence: high
---

A **treadmill step test with lactate measurement** performed on Keven at the **Karlsruhe Institute
of Technology, Institut für Sport und Sportwissenschaft (IfSS), Abteilung Leistungsdiagnostik** on
**2025-09-09**; report issued 2025-09-12. It is the only objective measurement of his aerobic
capacity in the vault, and it supplies the heart-rate anchors that [[Training plan]] and the
training tooling now use instead of an age-based estimate.

Analysis software: Ergonizer 5.16.5 (K. Röcker).

## Protocol

Treadmill at **1.0 % incline**, step duration **2 minutes**, lactate and heart rate taken at each
step. The final step (13 km/h) was held for the full two minutes. Body measurements on the day:
**174 cm, 78.8 kg**, BMI 26.0.

## The step table

| Speed (km/h) | Power (W) | HR (bpm) | Lactate (mmol/l) |
|---|---|---|---|
| rest | — | 78 | 0.71 |
| 6.0 | 135 | 125 | 1.88 |
| 7.0 | 158 | 151 | 2.79 |
| 8.0 | 181 | 162 | 3.86 |
| 9.0 | 204 | 169 | 4.47 |
| 10.0 | 228 | 175 | 6.07 |
| 11.0 | 251 | 180 | 8.46 |
| 12.0 | 275 | 185 | 10.74 |
| 13.0 | 299 | 190 | 12.90 |

## Headline results

| Metric | Value |
|---|---|
| **LT (aerobic threshold, LT1)** | **6.3 km/h, HR 130**, 2.16 mmol/l — 1000 m in 9:28 |
| **IAS (individual anaerobic threshold, LT2)** | **8.0 km/h, HR 155**, 3.66 mmol/l — 1000 m in 7:30 |
| V̇O₂max (calculated) | 3.24 l/min = **41.1 ml/min/kg** |
| VLa max (max. glycolytic power) | 0.37 mmol/l/s |
| IAS percentile, male age group | **13.7 %** |
| Power at IAS | 173.1 W = 2.2 W/kg, 62 % of peak power |

Also given: HR 127 at 2.0 mmol/l, HR 145 at 3.0, HR 159 at 4.0.

## The lab's own training zones

These are heart-rate bands from the lab, not percentages of a maximum — which is why the tooling
prefers them.

| Zone | Meaning | Speed | Heart rate |
|---|---|---|---|
| LDL/RL | recovery and long easy runs | under 6.3 km/h | **under 129** |
| MDL | medium continuous run | 6.3–7.1 km/h | 130–141 |
| TDL | tempo continuous run | 7.1–8.0 km/h | 142–154 |
| ETL | extensive tempo runs | 8.0–9.4 km/h | 155–168 |

## Three caveats that matter more than the numbers

**It reports no true HRmax.** 190 bpm is simply the highest heart rate observed on the last
completed step, so his real maximum is *at least* 190. Any percent-of-max arithmetic built on it
therefore reads slightly high — a reason to anchor zones on the thresholds, which do not depend
on a maximum at all.

**The lab corrected its own recommendations.** The report footnotes that the load recommendations
were adjusted "aufgrund des untypischen Verlaufs der Laktatkurve" — because the lactate curve was
atypically shaped. Resting lactate 0.71 rising to 1.88 at 6 km/h and 12.90 at 13 km/h is a steep
climb. Treat individual derived figures as indicative rather than precise.

**It predates his smoking cessation by 14 months.** The test is from 2025-09-09; he quit
2026-11-14. Maximum heart rate is largely unaffected by smoking status, but **lactate thresholds
are not** — and cardiovascular capacity improves sharply in the months after quitting. The
thresholds here are best read as a **floor**, not as current values. Repeating the test after six
to twelve smoke-free months would be the honest way to update them.

**Scheduled: spring 2027** (Keven, 2026-12-10). He chose to train first and regain a base level of
fitness before re-testing, which also puts the repeat at roughly sixteen smoke-free months. The
[[Grundumsatz measurement KIT 2025]] is stale for the same reasons and is due in the same visit.
Until then these thresholds remain the working anchors — a floor, used deliberately rather than
for lack of anything better — and the staleness is **not** an open question to re-raise.

## What it changed

Before this report, every heart-rate figure in the training tooling came from `220 − age = 182`.
The measured data moved the easy-session ceiling from a guessed 145 bpm to the lab's **129 bpm** —
a large correction, and in the restrictive direction. It also explained the first logged cardio
session: 20 minutes at 8.0 km/h is *exactly* his IAS pace, so what was intended as an easy run was
a threshold session. See [[Training plan]].

## See also

[[Training plan]] · [[Fitness and health]] · [[About Keven]]
