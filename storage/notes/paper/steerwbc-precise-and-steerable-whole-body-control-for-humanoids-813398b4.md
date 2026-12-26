# SteerWBC: Precise and Steerable Whole-Body Control for Humanoids

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T09:28:19Z
- **First seen:** 2026-12-26
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 5.05
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.40660v1
- **PDF:** https://arxiv.org/pdf/2612.40660v1

## Summary / source snapshot

The authors introduce SteerWBC, a whole-body controller designed to execute sparse keypoint trajectories for humanoids with high precision and coordination. By leveraging command-dependent supervision and explicit heading-frame pose feedback, the method aims to eliminate global drift while maintaining accurate end-effector control.

## Method / approach

Training a single masked Transformer directly with reinforcement learning on a curated physics-verified loco-manipulation corpus to track subsets of keypoints using command-dependent supervision and explicit heading-frame pose errors.

## Reported contribution / result

The authors claim that SteerWBC achieves 7.0 to 7.2 millimeter wrist error across 1,383 unseen test motions, which is nearly 3 times lower than Anchor 1 and 7 times lower than ScaleBFM, while maintaining millimeter-level accuracy on gripper and humanoid trajectories in simulation and on a real Unitree G1.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The authors claim this controller enables humanoids to directly replay diverse demonstrations from other embodiments and serves as an execution layer for closed-loop visuomotor policies.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
