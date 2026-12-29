# ActBridge Agent: Task-Agnostic Code-as-Action for Bimanual Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-28T09:46:29Z
- **First seen:** 2026-12-29
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 8.55
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.44558v1
- **PDF:** https://arxiv.org/pdf/2612.44558v1

## Summary / source snapshot

The authors introduce ActBridge Agent, a task-agnostic code-as-action agent designed to comply with updated RoboDojo bimanual manipulation rules. The system relies on a unified text input, an API utilizing perception and IK-checked motion, and a step bridge for simulation efficiency.

## Method / approach

The model operates through an API for perception using open-vocabulary segmentation with SAM 3, back-projection, and triangulation from calibrated cameras alongside IK-checked motion, while a step bridge allows reasoning without consuming simulation steps.

## Reported contribution / result

In the benchmark committee's evaluation across 34 tasks, the agent scored 43.48 using gpt-6.2-sol, ranking third among conforming entries on December 16, 2026, while a self-test on another seed yielded 40.97.

## Limitations / evidence gaps

Run-to-run variance is large, showing a standard deviation of 22.9 points per task-seed unit at two episodes.

## Why it might matter

It demonstrates a task-agnostic code-as-action approach that strictly adheres to recent benchmark rules prohibiting task-specific tuning and knowledge.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
