# Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-10T17:59:09Z
- **First seen:** 2026-12-13
- **Topic matches:** Dexterous manipulation and embodied AI, NLP and language models
- **Relevance score:** 3.65
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.17206v1
- **PDF:** https://arxiv.org/pdf/2612.17206v1

## Summary / source snapshot

The paper introduces WarpGeo-VLA, a model that merges vision-language-action understanding with geometric prediction to improve fine-grained UAV navigation. By warping current visual observations based on proposed motions and predicting future depths, the system jointly refines action chunks and geometric reasoning.

## Method / approach

Combines a vision-language-action model with a geometric foundation model using a shared geometric backbone, which warps current RGB images into candidate future views using current depth and motion proposals to jointly predict future depth and refine action tokens.

## Reported contribution / result

WarpGeo-VLA achieves 83.88% overall SR and 82.34% mean SR on UAV-Flow-Sim, and 61.13% SR and 21.28% NDTW on IndoorUAV-VLA, outperforming previous state-of-the-art methods while demonstrating faster convergence.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It connects instruction-conditioned control with future geometric reasoning to enhance language-guided UAV navigation under large viewpoint changes.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
