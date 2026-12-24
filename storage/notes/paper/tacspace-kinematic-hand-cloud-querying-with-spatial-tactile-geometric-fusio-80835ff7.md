# TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-23T18:05:30Z
- **First seen:** 2026-12-24
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 13.85
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.39639v1
- **PDF:** https://arxiv.org/pdf/2612.39639v1

## Summary / source snapshot

The authors introduce TacSpace, a language-conditioned, hand-anchored 3D visual-tactile policy framework designed to address occlusion and contact feedback limitations in dexterous manipulation. By utilizing forward kinematics to map hand morphology and fingertip forces into a shared robot-base frame, the system fuses local visual-tactile features for flow-matching action generation.

## Method / approach

Forward kinematics is used to sample the articulated hand surface into an RGB-D scene cloud and a three-axis fingertip tactile cloud in a shared robot-base frame. Language, robot state, and global observations are fused to query local visual-tactile features at these anchors, which are then injected into flow-matching action generation via a gated residual.

## Reported contribution / result

A single multi-task TacSpace policy achieves a 77.8% mean success rate across six real-world contact-rich tasks, outperforming the strongest baseline by 13.4 percentage points while generalizing across zero-shot and few-shot out-of-distribution variations.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It improves contact-rich dexterous manipulation by coupling finger-level contact feedback with nearby object surfaces, maintaining stable contact-phase predictions and higher 3D hand-target accuracy even under occlusion.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
