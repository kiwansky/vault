---
title: Local wearable data capture
type: project
created: 2026-12-10
updated: 2026-12-10
tags: [health, fitness, wearables, privacy, self-hosting, garmin, deferred]
confidence: medium
---

Getting physiological day-data — **resting heart rate, HRV, sleep duration, steps** — off a
wrist-worn device and into this system **without routing it through a vendor cloud**. Researched
2026-12-10; **nothing bought, deliberately parked as a future option** (Keven's call that day:
*"ich werde jetzt keine neue Uhr und keinen Gurt kaufen, aber in der Zukunft ist das eine
Option."*).

## Why it came up

Two separate gaps pointed at the same device:

1. **The energy band's weakest input.** [[Grundumsatz measurement KIT 2025]] gives a measured
   basal rate but no daily requirement, so the PAL band rests on an *assumed* activity base of
   1.45–1.60 — the most judgement-heavy number in the whole construction. Measured step counts
   and active minutes would replace that assumption with data.
2. **Objective evidence that training is working**, before the repeat lab measurement planned for
   spring 2027 ([[Fitness and health]]). A resting-heart-rate trend is the cheapest such evidence
   and is well validated — it is the strongest argument for the device, and it is not the metric
   the question started from.

## The constraint decides the hardware, and it already eliminated one device

Keven's position: **he does not want the watch's data stored in a vendor cloud.** He owns a Google
Pixel Watch and a **Fairphone running /e/OS** (de-googled Android).

**The Pixel Watch cannot satisfy this, and that is a property of the hardware rather than
something to engineer around.** Its sync path is watch → companion app → Google's cloud,
mandatorily: denying that app network access stops the watch syncing at all. Gadgetbridge does
not support Wear OS for health data — its maintainers state nobody has time for the reverse
engineering, and that even then the device remains "a full Android device on your wrist that
expects an internet connection". Their own recommendation for local data ownership is Garmin. A
data-ownership index scores the Pixel Watch 33/100, with 0/20 for Gadgetbridge support.

The local Health-Connect route (an on-device database, no cloud per Google's own documentation)
would have given a *second local copy* rather than *instead of the cloud* — and it is doubly dead
here anyway: the Fitbit→Health-Connect toggle was disabled for non-Pixel Android phones in late
2024, and /e/OS has no Play Services for the companion app.

Worth recording for its own sake: the vendor-API landscape moved underneath this question.
**The Fitbit Web API shut down 2026-11-02** and Google Fit's REST API is ending; the successor is
the **Google Health API** (OAuth 2.0, restricted scopes, with a personal-use exemption from the
security assessment for single-user clients). Feasible, but irrelevant once the cloud is the
objection.

## Selection criteria — the durable half

Models and prices turn over; these do not. Re-derive the pick from these rather than inheriting
the 2026-12 one:

1. **Local extraction must exist without a vendor account.** Garmin is currently the only major
   brand that qualifies: Gadgetbridge supports ~154 Garmin models and pulls FIT files over
   Bluetooth to the phone, and every FIT file is additionally readable over USB/MTP with no app
   and no account at all. That USB path is the fallback that survives software changes.
2. **Check the open-source client's matrix for the specific metric, not the brand.** Support is
   per-device. **Sleep staging requires the watch to compute sleep without a phone connection**
   ("glances"/"widgets" models); older models sync sleep that is *wrong* rather than absent.
3. **GPS is not load-bearing here, and the price ladder is built on it.** His cardio log is
   **treadmill** work ([[Training plan]]: LT1 6.3 km/h, LT2 8.0 km/h — both indoor), so multiband
   GPS and mapping buy nothing. This is what justifies buying at the bottom of the range instead
   of the middle.
4. **Fix the measurement before buying a tier.** Cardio is prescribed by heart rate (LT1 HR 130,
   LT2 HR 155) and wrist optical HR is weakest exactly at steady-state running and resistance
   work — cadence lock. A chest strap costs a fraction of a tier upgrade and fixes the input the
   prescription consumes.

## The picks as of 2026-12-10 — the perishable half

| | Checked price | Note |
|---|---|---|
| **Garmin Forerunner 165** | **159 €** (OTTO/Baur; MediaMarkt refurbished 153,89 €; UVP 229,99 €) | the recommendation. Gadgetbridge "Mostly supported", sleep stages work, AMOLED, 11-day battery |
| Garmin Vivoactive 5 | from 139,99 € | cheaper, also "Mostly supported" with confirmed sleep stages, less run-specific |
| Garmin HRM 200 chest strap | **26,99 €** | better value than any watch upgrade, per criterion 4; tracks HRV per Garmin |
| Garmin Forerunner 255 | 245–287 € | **rejected** — the premium is GPS he would not use |

## Which metrics would actually be used

Gadgetbridge's Garmin activity sync fetches resting heart rate, HRV values and summary, sleep with
stages and score, respiration, metabolic rate, SpO2, stress, body battery, steps and intensity
minutes — more than the Health Connect route would have offered, and notably HRV, which was the
contested metric there.

Of that, what may be *used*:

- **Resting HR and HRV — yes.** The strong signals, and the ones that answer the real question.
- **Sleep duration, timing, regularity — yes.** Total sleep time carries a modest bounded bias
  (roughly 10–45 min overestimate).
- **Sleep stages — no.** Agreement with polysomnography runs ~60–75 %, far below what a
  derivation could rest on. "47 minutes of deep sleep" must never become an input or a judged
  column, even though the Pixel Watch and the better Garmins rank well among consumer devices.
- **Energy expenditure — no, and this is the metric the question started from.** Validation across
  29 brands puts the error above 30 % for all of them (one Apple Watch range spanned 15–211 %).
  Heart-rate-based expenditure is estimated acceptably at moderate-to-high intensity and poorly at
  rest, which is most of a day. The problem is not the width — [[Grundumsatz measurement KIT 2025]]
  already carries an 811 kcal band openly — it is that a device figure is **rendered like a
  measurement while carrying no visible assumptions**. A third wide estimate with false authority
  is worse than two honest ones.
- **Steps and active minutes — yes, indirectly**, as the replacement for the assumed PAL base.
  That is the contribution; the display value is incidental.

## Where the data would live

- **Resting HR fits [[Yuvomi]]** — `/health/vitals` takes a free-text `type`, so `resting_hr`
  needs no schema change.
- **Sleep has no Yuvomi endpoint.** The health module exposes vitals, activities, nutrition,
  fasting and lab results; there is no sleep module. Sleep would therefore need a **new vault
  series**, which is a protected `AGENTS.md` write with its own approval step — not a side effect
  of building the bridge.
- Phone side would need no new code: **Life Dashboard** (MIT, F-Droid, reproducible builds) already
  bridges Health Connect to a webhook with HMAC-SHA256 signing, mTLS, an outbox for server
  downtime, UUID dedup and backfill. Only the receiving end would be new. Note this was researched
  for the Health-Connect path; a Garmin/Gadgetbridge path needs its own egress check before anyone
  counts on it.

## The honest alternative, which is why this is parked

**A resting heart rate read off the device weekly and reported in chat needs no infrastructure at
all**, and RHR moves slowly enough that weekly resolution is sufficient. The pipeline buys
automation and the metrics too tedious to transcribe — not better answers to the question that
started this. Same for the energy question: intake at stable bodyweight measures requirement
directly, so consistent logging outperforms any device here.

## Named risks, if it is ever picked up

1. **Initial setup may need Garmin Connect once.** Documented for some models (Instinct 2S,
   Fenix 5 Plus, Forerunner 245 Music); the Forerunner 165 is not on that list and many models
   carry Gadgetbridge's "No-vendor pair" flag, with one user reporting a Vivoactive 3 working on
   LineageOS with neither Google nor microG. Workarounds if needed: /e/OS App Lounge, or entering
   user data on the watch itself. **Not guaranteed** — verify before buying.
2. **Gadgetbridge's Garmin support is formally experimental**, though sleep sync is confirmed for
   the Forerunner 165 class.
3. **Gadgetbridge warns that Garmin Bluetooth traffic can contain OAuth tokens** — relevant when
   sharing debug logs.

## Open questions

- Does the Forerunner 165 pair with Gadgetbridge on /e/OS without ever running Garmin Connect?
  Unverified, and the one risk that could make the whole plan fail after a purchase.
- Does a Garmin/Gadgetbridge setup need any network egress at all, or is it fully local? Assumed
  local from the FIT-over-Bluetooth design, not confirmed end to end.
- If sleep is ever captured, what would actually be *done* with it? No decision rests on sleep
  data today, and a series nobody acts on is not worth a schema change.

## See also

[[Fitness and health]] · [[Grundumsatz measurement KIT 2025]] · [[Training plan]] ·
[[Leistungsdiagnostik KIT IfSS 2025]] · [[Yuvomi]] · [[About Keven]]
