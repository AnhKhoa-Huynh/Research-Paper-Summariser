# Objectness-Guided Adaptive Patch Tokenization for Efficient 3D Object Detection and Tracking

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-17T13:07:33Z
- **First seen:** 2026-12-19
- **Topic matches:** Computer vision and 3D perception
- **Relevance score:** 4.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.28607v1
- **PDF:** https://arxiv.org/pdf/2612.28607v1

## Summary / source snapshot

The authors propose FocusFormer3D, a method designed to improve the accuracy-latency trade-off in camera-based 3D object detection and tracking. By utilizing an objectness-guided adaptive patching scheme, the approach preserves fine spatial detail for important regions while reducing overall token count.

## Method / approach

A learned objectness heatmap guides an adaptive quadtree patching scheme that allocates fine patches to object regions and coarse patches to context and background, reducing the number of tokens processed by the vision transformer.

## Reported contribution / result

Evaluations on the nuScenes and Argoverse 2 datasets demonstrate that the method achieves competitive performance at a fraction of the computational cost of a standard vision transformer and shifts the Pareto front towards faster and more accurate models.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the high computational cost and inference latency associated with large pretrained vision transformers and high-resolution inputs in autonomous driving applications.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
