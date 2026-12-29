# Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-28T18:59:09Z
- **First seen:** 2026-12-29
- **Topic matches:** Dexterous manipulation and embodied AI, Swarm and multi-agent robotics, Robotics and autonomy
- **Relevance score:** 15.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.45387v1
- **PDF:** https://arxiv.org/pdf/2612.45387v1

## Summary / source snapshot

The authors propose a multi-robot manipulation framework that separates coordination from control using a shared predictive brain and individual action experts. This design aims to achieve global coordination while preserving per-robot modularity and decentralized control.

## Method / approach

A shared predictive brain predicts the collaborative future from multi-robot observations and language instructions by aligning with future multi-view 3D features, and then provides guidance to frozen, independently adapted single-robot action experts.

## Reported contribution / result

The method achieved average success rates of 86.8% on RoboFactory and 73.5% on bimanual tasks in RoboTwin 2.0, outperforming decentralized and centralized baselines.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables coordinated multi-robot action while maintaining a modular interface that allows individual experts to be replaced without retraining the rest of the system.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
