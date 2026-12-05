# PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-03
- **First seen:** 2026-12-05
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 6.65
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.05027
- **PDF:** https://arxiv.org/pdf/2612.05027

## Summary / source snapshot

The authors propose PEACH, a method that combines high-speed vision with vision-language-action models to grasp fast and accelerating objects. They hypothesize that explicitly estimating object motion and using high-rate observations overcome perception bottlenecks caused by latency.

## Method / approach

PEACH augments a pretrained vision-language-action model with a lightweight fast module that processes high-speed vision at hundreds of frames per second to encode object motion, alongside an asynchronous flow-matching action expert updating action chunks at about 100 Hz.

## Reported contribution / result

In preliminary simulation experiments on conveyor grasping, PEACH outperformed eight baseline models across all tested conditions and speeds, achieving up to 86.9% success.

## Limitations / evidence gaps

The experiments were limited to preliminary simulations, and validation with a real robot arm and conveyor is planned for future work.

## Why it might matter

This approach addresses the limitations of current vision-language-action models in handling fast and accelerating objects, potentially enabling robots to interact successfully with dynamic environments despite inference latency.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
