# WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T18:10:25Z
- **First seen:** 2026-12-04
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.7
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.06185v1
- **PDF:** https://arxiv.org/pdf/2612.06185v1

## Summary / source snapshot

The authors introduce WAX, a world-action model designed to facilitate cross-embodiment robot learning by addressing differences in action spaces and motion patterns. The approach leverages thousands of hours of human and robot data to improve manipulation performance across diverse hardware.

## Method / approach

The method uses a staged training procedure that first learns shared end-effector motion from human and robot data, and then introduces embodiment-specific joint supervision during adaptation while retaining task-space supervision. It also employs a compact visual context representation for dynamics grounding and directed video-to-action attention for action generation.

## Reported contribution / result

Evaluations on diverse benchmarks demonstrate the effectiveness of WAX across gripper and dexterous-hand manipulation, with ablations confirming the benefits of visual context dynamics grounding, shared task-space motion action representations, and the staged training design.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables robot models to effectively benefit from a broader range of manipulation experience from both humans and diverse robots.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
