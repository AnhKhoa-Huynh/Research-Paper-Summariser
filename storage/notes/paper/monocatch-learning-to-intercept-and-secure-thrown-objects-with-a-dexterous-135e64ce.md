# MonoCatch: Learning to Intercept and Secure Thrown Objects with a Dexterous Hand

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-16T16:50:35Z
- **First seen:** 2026-12-17
- **Topic matches:** Dexterous manipulation and embodied AI, Swarm and multi-agent robotics, Robotics and autonomy, AI and machine learning
- **Relevance score:** 10.3
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.26945v1
- **PDF:** https://arxiv.org/pdf/2612.26945v1

## Summary / source snapshot

The authors present MonoCatch, a system utilizing a single fixed RGB camera to enable a robotic hand to intercept and secure thrown objects at close range. Through multi-agent reinforcement learning and system identification, the framework integrates trajectory prediction, pre-contact cushioning, and conditioned finger closure.

## Method / approach

The approach uses the first few frames from one fixed RGB camera with a learned depth prior and a gravity-based trajectory fit for intercept prediction, combined with multi-agent reinforcement learning trained across 25,000 parallel environments using sparse ray tracing.

## Reported contribution / result

The authors claim a mean catch rate of 79.55% on ten unseen objects in simulation, with performance decreasing when removing specific components like intercept prediction, cushioning, or arm-action conditioning, and report that a real robot catches 88 of 120 throws across 12 objects without additional training.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It demonstrates a method for robotic systems to handle fast-moving, thrown objects using visual input and reinforcement learning, which could improve dynamic manipulation capabilities.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
