# PEAR-Go: Learning to Use Robots Efficiently

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-17T16:26:37Z
- **First seen:** 2026-12-19
- **Topic matches:** Robotics and autonomy, AI and machine learning, NLP and language models
- **Relevance score:** 4.0
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.29072v1
- **PDF:** https://arxiv.org/pdf/2612.29072v1

## Summary / source snapshot

Robot-use agents controlled by general-purpose reasoning models often face high reinforcement learning costs due to the limitations of binary success rewards. To address this, the authors introduce PEAR-Go, a post-training method designed to improve robot-use agent capabilities while lowering training and inference expenses.

## Method / approach

PEAR-Go utilizes Atomic-Task Training to divide demonstrations into verifiable tasks, a Thinking Allowance Reward to penalize excessive reasoning, and Action-aware Context Dropping to remove finished subtask information during inference.

## Reported contribution / result

PEAR-Go reduces training costs by over 80% and inference token costs by 78% on LIBERO while improving success rates, and similarly cuts inference token costs by 80% and improves success rates on the RoboLab benchmark.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It significantly lowers the high computational and token costs associated with training and deploying general-purpose reasoning models for robot control.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
