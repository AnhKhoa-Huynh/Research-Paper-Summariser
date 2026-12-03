# What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-02T12:36:19Z
- **First seen:** 2026-12-03
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 11.4
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.03747v1
- **PDF:** https://arxiv.org/pdf/2612.03747v1

## Summary / source snapshot

The authors examine the crucial interface and training choices required for successful sim-to-real locomotion policy transfer on newly built humanoids. By building the firmware and training pipeline from scratch for the Asimov 1 robot, they determine which simulation mismatches demand explicit modeling rather than domain randomization.

## Method / approach

The authors developed the firmware and training pipeline for the open-source Asimov 1 humanoid, carefully matching design choices to simulation and explicitly modeling specific mismatches.

## Reported contribution / result

A single trained policy successfully transfers to three independently assembled robot units without requiring per-robot tuning, achieving stable omnidirectional walking across four floor surfaces and resilience against physical kicks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It provides undocumented guidance on making critical interface and training decisions from scratch for newly built humanoids, facilitating reliable sim-to-real transfer without per-robot tuning.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
