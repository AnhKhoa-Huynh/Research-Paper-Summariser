# Data Poisoning That Accelerates Hardware Fatigue in Data-Centric Robot Learning

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-29T09:26:08Z
- **First seen:** 2026-12-30
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.46278v1
- **PDF:** https://arxiv.org/pdf/2612.46278v1

## Summary / source snapshot

The authors examine a safety blind spot in robot learning pipelines where successful demonstrations can still encode physically costly execution patterns. To address this, they introduce a diagnostic data-poisoning method called Fatigue Injection that targets physical execution costs rather than task behavior.

## Method / approach

Fatigue Injection, a diagnostic data-poisoning method that injects small, structured perturbations into successful demonstrations during data collection, and the quantification of burden using cumulative fatigue damage and operating energy.

## Reported contribution / result

Policies trained on poisoned data achieve success rates comparable to clean baselines while incurring substantially higher cumulative fatigue damage exceeding 100 times that of clean policies, as well as higher energy costs.

## Limitations / evidence gaps

The negative effects persist under partial poisoning and across diverse policy architectures, and are only partially mitigated by simple inference-time smoothing and only partially detected by generic data-inspection baselines.

## Why it might matter

The findings show that task success alone is an insufficient quality gate for safe robot learning, motivating hardware-aware auditing of execution-level dynamics and physical burden in demonstration data.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
