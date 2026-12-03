---
title: Work
type: area
created: 2026-12-03
updated: 2026-12-03
tags: [work, kubernetes, go, ai-infrastructure]
confidence: medium
---

Keven's job: software engineer at a European cloud provider, currently working on an **AI
inference platform**.

## Stack

- **Kubernetes** — the platform runs on it; presumably operators/controllers and workload
  orchestration, though his exact surface is unconfirmed.
- **Go** — his primary language day to day.

## Why this matters for the assistant

Technical help should default to Go and Kubernetes idioms. Inference-platform concerns worth
tracking as they come up: GPU scheduling and node pools, autoscaling (including scale-to-zero),
batching and throughput vs. latency, model loading and cold starts, multi-tenancy and isolation,
observability of inference workloads, and cost per token/request.

European cloud provider also implies that data residency, GDPR and digital-sovereignty
requirements may shape design decisions — relevant context when reviewing architecture.

## Open questions

- Team shape, and what Keven personally owns vs. contributes to.
- Which recurring work is worth supporting: on-call, code review, RFCs, incident write-ups,
  documentation?
- Is the platform serving third-party customers, internal teams, or both?
- Which inference stack (vLLM, TGI, Triton, something in-house)?
- Does he want work knowledge in this vault at all, given it's a personal repo — any employer
  confidentiality limits to respect?

## See also

[[About Keven]]
