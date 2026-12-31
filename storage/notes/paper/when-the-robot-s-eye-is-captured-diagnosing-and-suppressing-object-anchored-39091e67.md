# When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-30T13:36:17Z
- **First seen:** 2026-12-31
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 9.3
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.48454v1
- **PDF:** https://arxiv.org/pdf/2612.48454v1

## Summary / source snapshot

Robot foundation models often learn unintended visual shortcuts due to the frequent co-occurrence of certain objects and actions in their training data. The authors propose a training-free method called COPC to suppress these biases and redirect the robot's attention toward task-relevant objects.

## Method / approach

COPC probes the robot foundation model with semantically inconsistent language prompts to identify persistently activated regions as shortcut candidates, and then combines this candidate saliency with semantic grounding of the instruction-referred region to suppress biased responses.

## Reported contribution / result

The authors claim that COPC reduces shortcut-driven attention and significantly improves the robustness of existing robot foundation models in both simulation and real-world scenes.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the degradation of robot manipulation caused by task-irrelevant distractors in open-world settings without requiring model retraining.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
