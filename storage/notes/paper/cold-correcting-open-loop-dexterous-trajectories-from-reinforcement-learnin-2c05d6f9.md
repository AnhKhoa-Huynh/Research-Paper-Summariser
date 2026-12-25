# COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T15:33:52Z
- **First seen:** 2026-12-25
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning, NLP and language models
- **Relevance score:** 13.4
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.41132v1
- **PDF:** https://arxiv.org/pdf/2612.41132v1

## Summary / source snapshot

The authors introduce COLD, a system designed to correct open-loop dexterous trajectories obtained from reinforcement learning by leveraging large language models and human feedback. The approach enables the adjustment of high-dimensional joint trajectories without the need to retrain the underlying policy.

## Method / approach

The robot replays the current trajectory open-loop, and a human operator provides a brief one or two-sentence description of the failure. A large language model then analyzes the recorded video, point clouds, and joint data to identify the cause of failure and output a trajectory modification.

## Reported contribution / result

Using seven edits totaling 40 real runs, the method extended a trajectory to a complete 52-second task, improved insertion success from zero out of five to three out of three within two edits, and enabled the robot to complete the full task 2 hours and 24 minutes after the first trial.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The results demonstrate the broad potential of large language models for solving the sim-to-real gap in reinforcement learning for long-horizon dexterous manipulation.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
