# DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-21T16:51:08Z
- **First seen:** 2026-12-22
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 8.55
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.35193v1
- **PDF:** https://arxiv.org/pdf/2612.35193v1

## Summary / source snapshot

The authors propose DR-JEPA, a lightweight world model designed to handle long-horizon language-conditioned manipulation tasks even when visual inputs are unreliable. The approach utilizes a shared latent space for prediction and control, enabling the system to function through dead reckoning when observations are missing or delayed.

## Method / approach

The authors introduce DR-JEPA, a 30M-parameter model that jointly learns forward and inverse dynamics in a compact latent space. It decomposes tasks into subgoals using inverse dynamics and estimates the robot's current state via a belief state updated by actions and corrected by observations.

## Reported contribution / result

The authors claim that DR-JEPA achieves a 75.7% average success rate on LIBERO even with one image every 50 steps, and achieves the highest success rate of 58.9% under stale camera streams in LIBERO-VPro.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The authors claim this approach allows robots to continue performing long-horizon manipulation tasks reliably despite missing, delayed, or corrupted visual frames.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
