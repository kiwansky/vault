---
title: Grundumsatz measurement KIT 2025
type: source
created: 2026-12-10
updated: 2026-12-10
tags: [health, nutrition, metabolism, diagnostics, calorimetry]
sources: [raw/assets/2025-08-22-kit-grundumsatz-measurement.pdf]
confidence: medium
---

An **indirect calorimetry measurement of Keven's basal metabolic rate** (*Grundumsatz*, GU),
performed at the **Karlsruhe Institute of Technology** on **2025-08-22 at 09:11** and reported by
Stefan Altmann. It is the only measured figure for his energy metabolism in the vault, and it was
handed over on 2026-12-10 to answer the question the nutrition dashboard had left open: whether
the energy column could be judged against a range at all.

`confidence: medium` rather than high, and the reason is the report's own: see *The quality score*
below.

## Protocol

Measured with a **MetaLyzer 3B-R2** via **mask**, total recording **39:58**, ambient 21.3 °C and
997 mBar. Body data on the day: **79.0 kg, 176 cm, BMI 26**. Data pre-treatment was a moving
average; the analysed **steady-state interval is given as `0:03:25, 0:13:01` after test start**, so
only a few minutes of the forty-minute recording feed the result.

## Results

| Metric | Value |
|---|---|
| **Measured GU** | **1454 kcal/d** |
| Predicted norm | 1797 kcal/d |
| **Deviation from norm** | **−19 %** |
| GU per kg | 18.4 kcal/d/kg |
| GU per body surface | 745 kcal/d/m² |
| RQ (respiratory quotient) | 0.85 |
| V̇O₂ / V̇CO₂ | 0.21 / 0.18 l/min |

Substrate use derived from the RQ: **carbohydrate 172 g/d, fat 73 g/d, protein 16 g/d**, which as
hourly energy is 29 kcal/h from carbohydrate, 28 from fat and 3 from protein. An RQ of 0.85 is
unremarkable — a normal mixed-substrate value for a rested, fasted adult.

## The quality score, which outranks the headline number

The report scores its own steady-state interval at **14**, on a scale it explains as
*"100 = perfekt, 40 = an der zugelassenen Höchstgrenze"* — 100 perfect, 40 the edge of what is
still admissible. **14 is far outside that boundary.** The supporting figures say the same thing:
deviation of 27.7 % on V̇O₂ and 28.7 % on V̇CO₂ across the analysed window, where a clean resting
measurement would be in single digits. The plotted trace on page 2 is visibly spiky throughout.

So the −19 % gap between measured and predicted is **not** established as a real feature of his
metabolism. It is equally consistent with a measurement that never settled: restlessness, mask
leak or breathing irregularity all push a short analysis window around by this much. Recording the
number without this caveat would turn an unsettled reading into a fact that later pages reason
from.

*(That reading of the quality score is inference made on 2026-12-10 from the report's own legend,
not a statement by the lab. The lab reported the score and did not comment on it.)*

## What it does and does not settle

**It measures basal metabolic rate, not daily energy requirement.** GU is what the body burns at
complete rest. A daily requirement is GU multiplied by a physical-activity level (PAL), and no PAL
for Keven has been measured or agreed — so this report alone does not produce a calorie target,
which is what the dashboard would need. For scale, the plausible sedentary-plus-training range of
PAL 1.4–1.7 puts the requirement somewhere between **~2000 and ~2500 kcal/d on the measured GU**,
against **~2500 to ~3050 on the predicted norm**. The choice between those two anchors is worth
roughly 500 kcal/day, and the quality score is exactly what stops that choice being made
confidently.

## Three reasons it does not describe him today

- **It predates his smoking cessation.** Measured 2025-08-22; he quit **2026-11-14**
  ([[Fitness and health]]). Nicotine is a metabolic stimulant, so a measurement taken while
  smoking tends to read *higher* than the same person measured after quitting.
- **His bodyweight has moved.** 79.0 kg then; the 2026-W50 average is 81.7 kg. More mass raises
  absolute GU, which pushes the opposite way to the point above — so the two cannot simply be
  netted off into a correction factor.
- **Sixteen months have passed**, including the start of structured resistance training
  ([[Training plan]]), which adds lean mass and with it resting expenditure.

## PAL: assembled for comparison, 2026-12-10

Keven asked for a PAL "fürs erste, damit wir wenigstens etwas zum Vergleichen haben". **PAL cannot
be calculated** — it is defined as total expenditure ÷ basal rate, and the total is precisely what
is missing. What follows is therefore *assembled* from DGE reference categories, and is an
estimate with stated assumptions rather than a measurement.

| Component | Value | Reasoning |
|---|---|---|
| Base | **1.45–1.60** | DGE 1.4–1.5 is "exclusively sedentary work with little or no strenuous leisure activity"; he works **fully remote, five days a week, with no commute**, which sits at that band's floor. But the journal records **2–3 dog walks a day** with [[Sam]], which is real daily movement and argues up into the 1.6–1.7 band ("sedentary work with occasional walking"). The band is taken across the boundary rather than as a point in either. |
| Training | **+0.13** | The DGE increment is **+0.3 per day** for 30–60 min of exercise **4–5×/week**. The live log shows **2 sessions/week** (1 strength, 1 cardio), so the full increment does not apply. Pro-rated linearly, which is itself an assumption. |
| **PAL** | **1.58–1.73** | |

Applied to both basal anchors, because choosing one is the ~500 kcal question above:

| Anchor | Daily requirement |
|---|---|
| Measured GU 1454 | 2297–2515 kcal/d |
| Predicted norm 1797 | 2839–3109 kcal/d |
| **Full span** | **2297–3109 kcal/d** (811 kcal wide) |

**Read the span, not the midpoint.** At 811 kcal it cannot distinguish a surplus from a deficit,
which is exactly what a calorie target would need to do — so this is a sanity check on a logged
day, not a goal. The dashboard shows it as an explicitly labelled estimate and **does not colour
the energy column against it**.

**The empirical route will beat it, and sooner.** Energy balance measures expenditure directly:
once logged energy covers whole days and the bodyweight trend is long enough to read, intake at
stable weight *is* the requirement — no activity factor, no basal-rate anchor, no DGE category.
That makes consistent logging worth more here than any refinement of the figures above. The
pro-rated sport increment also rises on its own as training adherence rises, so it needs no
maintenance.

Machine-readable copy: `ENERGY_REFERENCE` in `/workspace/tools/dashboard.py`, flagged
`measured: False` with its assumptions and source, so every figure derived from it says so
inline.

## Status: superseding it is deferred to spring 2027 (Keven, 2026-12-10)

He read the caveats above and decided **not** to re-measure yet: train for a while first and
regain a base level of fitness, then book the repeat for **spring 2027**. That is the right order
— a measurement taken now would describe a detraining baseline he is actively leaving behind, and
would be superseded by the training itself within months.

Consequences to hold to until then:

- **The energy column on the nutrition dashboard stays uncoloured**, and no PAL is adopted. The
  gap is a known, accepted gap, not an oversight to be fixed by picking a factor.
- **Do not re-raise this as an open question** in a brief, a scaffold or a lint pass before
  spring 2027. The answer is on this page.
- When the repeat happens, the honest comparison needs the same protocol (MetaLyzer, mask,
  fasted, morning) and a steady-state quality score worth trusting — ask for the score, not just
  the kcal figure.

The same reasoning applies to [[Leistungsdiagnostik KIT IfSS 2025]], whose lactate thresholds are
stale for the same two reasons (smoking cessation, elapsed time). Both are candidates for one
visit.

## Minor discrepancy with the other KIT report

This report records **176 cm**; [[Leistungsdiagnostik KIT IfSS 2025]], three weeks later, records
**174 cm** (and 78.8 kg against 79.0 kg here). The weight difference is ordinary day-to-day
variation. The height difference is a transcription matter in one of the two and has no bearing on
any figure the vault uses — noted so a later reader does not treat it as a finding.

## See also

[[Fitness and health]] · [[Leistungsdiagnostik KIT IfSS 2025]] · [[Training plan]] ·
[[About Keven]]
