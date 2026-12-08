# ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-07T13:01:45Z
- **First seen:** 2026-12-08
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.11007v1
- **PDF:** https://arxiv.org/pdf/2612.11007v1

## Summary / source snapshot

The authors introduce ReEmbody, a framework designed to facilitate zero-shot cross-embodiment data transfer for robots by converting source demonstrations into usable target training data. The approach utilizes relation contracts, contact and timing evidence, and an LLM agent to generate and refine target-specific controllers and observations for policy fine-tuning.

## Method / approach

ReEmbody binds predefined task-family relation contracts to reconstructed source objects, extracts contact and timing evidence via source replay, and employs an LLM agent to develop and refine target-specific grasps and motions using task and physical feedback.

## Reported contribution / result

Policies fine-tuned on the transferred data achieved 78.3-85.0% mean success across three tasks on two real robots, and achieved 67.7% controller success and 51.8% learned-policy success across 16 RoboTwin 2.0 task-body pairs.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the limitation of lacking training data for new robot embodiments by enabling the reuse of existing demonstrations across different robotic systems.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
