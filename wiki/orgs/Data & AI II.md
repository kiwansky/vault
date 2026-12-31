---
title: Data & AI II
type: org
created: 2026-12-31
updated: 2026-12-31
tags: [work, team, schwarz-digits, stackit, data-ai]
confidence: medium
---

Keven's team at [[Schwarz Digits]] from **2027-01-04** (Keven, 2026-12-31). He joins it as a
**Software Engineer at career level Senior Professional**; [[Michael Wolber]] is the Engineering
Manager.

## What is actually known

- **The name is `Data & AI II`** — his wording. The roman numeral implies at least one sibling team
  in the same area, which makes **cross-team boundaries a likely feature of the work**; that is an
  inference from the name alone and nothing confirms it yet.
- It sits in what the [[Work]] page recorded on 2026-12-06 as the **Data / AI Platform** area. The
  two descriptions are consistent: the area is the org unit, `Data & AI II` is the team inside it.
- **He works from home five days a week**, with occasional appointments on site (Keven, 2026-12-31);
  the team's nominal site is Bad Friedrichshall.
- **The team sits physically in building C, 3rd floor** — his assigned workstation is
  `BT C 3.OG, AP 32`, and the invitation describes it as the Home Zone he shares with his
  colleagues (Keven, 2026-12-31). That is the first concrete fact about the team's shape: it has a
  fixed floor allocation, and he has a named seat in it despite working remote.

## The portfolio this team's area sells

Read from stackit.com/de/produkte/data-ai on 2026-12-31. **Which of these — if any — the team owns
is unknown**, and an internal-only platform for the Schwarz Gruppe is equally possible. Listed
because it is the public shape of the area he is joining, not because it describes his job:

| Product | What it is |
|---|---|
| STACKIT Dremio | sovereign data lakehouse |
| STACKIT Intake | ingestion gateway into the lakehouse |
| STACKIT Workflows | workflow orchestration |
| STACKIT AI Model Experiments | ML lifecycle / experiment tracking |
| STACKIT AI Model Serving | managed LLM hosting, OpenAI-compatible API, billed per token |

Two things on that page are worth carrying into any design discussion, because they are stated as
the platform's selling points and therefore as constraints on how it may be built: **models run as
an API on STACKIT's own Kubernetes platform** rather than on a third-party inference service, and
the portfolio is positioned on **open standards and no lock-in** (open storage formats,
exchangeable open-source engines, bring-your-own-key). Named partners in the area: Aleph Alpha and
Materna.

This is adjacent to, not the same as, the **AI inference platform** Keven worked on at his previous
employer — serving is one slice of a portfolio that also covers lakehouse, ingestion and ML
lifecycle.

## Open questions

All of these are **week-one questions, not research tasks** — nothing outside the company can
answer them.

- Which product or service the team actually owns, and whether its customer is the Schwarz Gruppe
  internally, STACKIT's external customers, or both.
- Team size and composition, and whether a **Lead Engineer already exists** in it — that single
  answer reshapes [[Path to Lead Engineer]].
- What the other `Data & AI` teams are, and where the boundary runs.
- The stack in practice: Go and Kubernetes carry across on paper, but which parts are Python, which
  are managed open-source engines, and what the GPU story is.
- On-call: whether the team runs it, and from when a new joiner is in the rotation.

## See also

[[Work]] · [[Schwarz Digits]] · [[Michael Wolber]] · [[Path to Lead Engineer]] · [[About Keven]]
