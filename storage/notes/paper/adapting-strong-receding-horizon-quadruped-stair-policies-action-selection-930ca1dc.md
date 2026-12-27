# Adapting Strong Receding-Horizon Quadruped Stair Policies: Action Selection, Dynamics Identification, Tracking Compensation, and Capability Retention

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T11:33:17Z
- **First seen:** 2026-12-27
- **Topic matches:** General
- **Relevance score:** 1.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.40820v1
- **PDF:** https://arxiv.org/pdf/2612.40820v1

## Summary / source snapshot

The paper investigates the adaptation of a quadruped stair-climbing policy to handle out-of-distribution physical perturbations without losing existing capabilities. The authors isolate four specific adaptation mechanisms across numerous simulated rollouts to evaluate their impact on performance and retention.

## Method / approach

Conducting over 1.8 million simulated rollouts on a twelve-degree-of-freedom quadruped across an eight-source unconditioned cohort and a sixteen-source dynamics-conditioned cohort.

## Reported contribution / result

Structured short-horizon replanning increases unseen completion from 59.38% to 89.94%, while specific tracking-error lead approaches achieve high completion under proportional-gain degradation.

## Limitations / evidence gaps

Pre-contact selection fails across unseen geometries, and nominal-anchored sidecars do not establish target gains.

## Why it might matter

It addresses the challenge of adapting robust quadruped robot policies to physical perturbations while maintaining prior operational capabilities.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
