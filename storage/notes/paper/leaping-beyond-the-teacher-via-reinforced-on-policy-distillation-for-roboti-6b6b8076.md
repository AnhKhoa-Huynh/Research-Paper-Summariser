# Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-16T14:39:22Z
- **First seen:** 2026-12-17
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 8.8
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.26675v1
- **PDF:** https://arxiv.org/pdf/2612.26675v1

## Summary / source snapshot

The paper introduces Reinforced On-Policy Distillation, a method designed to improve vision-language-action post-training for robotic manipulation by combining teacher guidance with environmental feedback. The approach prioritizes initial teacher supervision and gradually shifts toward task success, allowing student policies to eventually surpass their teachers.

## Method / approach

The authors propose Reinforced On-Policy Distillation, which dynamically adjusts priority between teacher guidance and environmental feedback while keeping secondary credits aligned with the primary signal. They instantiate this with discrete and flow-matching continuous action generation, and introduce HIL-ReOPD to incorporate human-corrected trajectory segments for real-world learning.

## Reported contribution / result

The proposed instantiations converge rapidly and outperform reinforcement learning-only training on LIBERO and RoboTwin 2.0 benchmarks, with the student policies ultimately exceeding the task performance of their 4B teachers. Additionally, HIL-ReOPD improves task success and generalization across four real-world tasks, yielding a 2.1x inference speedup over the teachers.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables smaller student models to learn efficiently and surpass larger teacher models in both simulated benchmarks and real-world robotic manipulation tasks.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
