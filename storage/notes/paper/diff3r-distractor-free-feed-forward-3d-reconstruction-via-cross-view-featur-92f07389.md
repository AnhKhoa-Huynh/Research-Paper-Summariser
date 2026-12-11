# DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-09T18:58:13Z
- **First seen:** 2026-12-11
- **Topic matches:** Computer vision and 3D perception, AI and machine learning
- **Relevance score:** 3.7
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.15485v1
- **PDF:** https://arxiv.org/pdf/2612.15485v1

## Summary / source snapshot

The authors introduce DiFF3R, a feed-forward framework for distractor-free 3D reconstruction that frames the problem as a representation space completion task. The method utilizes a flow-matching model alongside a novel-view synthesis branch to identify corruptions and retrieve occluded static content from alternative views without requiring distractor masks during inference.

## Method / approach

A flow-matching model is trained to transport view features to distractor-free counterparts, supported by a novel-view synthesis branch, a distractor-aware supervised contrastive loss, and token-wise adaptive inference for efficient sampling.

## Reported contribution / result

The authors claim that the proposed representation space completion approach effectively recovers static content occluded by transient objects and distinguishes distractors through cross-view consistency, supported by experiments on real-world benchmarks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the limitation of existing methods that leave holes by merely removing distractors, enabling complete static scene recovery from casually captured images with transient occlusions.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
