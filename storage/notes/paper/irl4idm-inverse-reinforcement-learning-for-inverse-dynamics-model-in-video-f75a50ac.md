# IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-30
- **First seen:** 2026-12-31
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 8.0
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.47745
- **PDF:** https://arxiv.org/pdf/2612.47745

## Summary / source snapshot

The authors propose IRL4IDM, an inverse reinforcement learning approach designed to address the challenge of grounding video generation models to executable robot actions without relying on action labels or heuristics. By learning a dense reward function from temporal alignment and training a goal-conditioned policy, the method enables the learning of inverse dynamics models directly from video demonstrations.

## Method / approach

The approach first learns a dense reward function from video demonstrations using temporal alignment, then trains a goal-conditioned policy with online reinforcement learning by sampling pseudo-subgoals, and finally fine-tunes the model by substituting pseudo-subgoals with model-generated videos.

## Reported contribution / result

The authors demonstrate that their approach substantially improves success rates in robot manipulation benchmarks, particularly for precise manipulation tasks across Meta-World and LIBERO.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It offers a way to improve inverse dynamics in video generative robot planners without needing action labels or heuristic designs for robot behaviors.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
