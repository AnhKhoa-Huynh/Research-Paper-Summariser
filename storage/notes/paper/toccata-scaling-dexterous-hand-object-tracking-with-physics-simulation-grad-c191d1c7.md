# Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T18:17:04Z
- **First seen:** 2026-12-04
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 8.8
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.06199v1
- **PDF:** https://arxiv.org/pdf/2612.06199v1

## Summary / source snapshot

The paper introduces Toccata, a generalist dexterous hand-object tracking policy trained using world-model gradients to overcome the limitations of reinforcement learning and vanishing simulator gradients at contact. Through experiments on thousands of trajectories, the authors demonstrate that this approach achieves higher success with significantly less compute and faster fine-tuning compared to PPO.

## Method / approach

Training an object-conditioned world model that moves objects through predicted contact wrenches, combined with signed-distance guidance prior to contact, a phase-resolved gradient diagnostic, and a randomized-dynamics evaluation.

## Reported contribution / result

Model gradients align with the simulator across all contact phases, yielding higher success rates than PPO with up to 28x less compute, 72x faster fine-tuning, and potential for zero-shot generalization that scales with data.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It offers a more computationally efficient and effective alternative to reinforcement learning for making human hand-object demonstrations executable by robots.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
