# Hybrid Reinforcement Learning and Planning for Whole-Body Contact-Rich Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-28T18:27:09Z
- **First seen:** 2026-12-29
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 15.85
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.45315v1
- **PDF:** https://arxiv.org/pdf/2612.45315v1

## Summary / source snapshot

The paper investigates combining reinforcement learning and motion planning to address whole-body contact-rich manipulation tasks. The authors propose using a learned external critic to coordinate a contact-rich RL policy with an online motion planner.

## Method / approach

The authors train an RL policy starting from a nominal configuration close to contact to learn the contact-rich phase, employ an online planner for contact-free motions, and introduce a learned external critic to evaluate task success and manage transitions at runtime.

## Reported contribution / result

The proposed hybrid framework achieved a higher success rate than pure RL and a reset-based baseline within the same training budget, while reducing training cost and improving reliability across training runs in simulation.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It offers a more reliable and cost-effective approach for training robots on complex whole-body contact-rich manipulation tasks by avoiding the difficulties of discovering contact-free motions with sparse rewards alone.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
