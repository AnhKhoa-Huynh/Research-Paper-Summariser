# Safe Multi-Robot Planning under Motion Uncertainty with a Team-wide Risk Budget

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-02T16:58:26Z
- **First seen:** 2026-12-03
- **Topic matches:** Swarm and multi-agent robotics, Robotics and autonomy
- **Relevance score:** 10.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.04167v1
- **PDF:** https://arxiv.org/pdf/2612.04167v1

## Summary / source snapshot

This paper presents a multi-robot navigation planner designed for environments with motion uncertainty modeled by additive Gaussian noise. The approach guarantees that a team-wide probabilistic risk budget for collisions, boundary violations, and goal failure is satisfied.

## Method / approach

The authors develop a planner that computes state-feedback policies, decomposing the overall risk budget into upper bounds on individual failure modes and iteratively reallocating them across robots and along trajectories.

## Reported contribution / result

Comparative simulations demonstrate that adaptive budget allocation allows the planner to compute feasible plans in scenarios where fixed per-step risk allocation fails under the same budget.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The method provides probabilistic safety guarantees for multi-robot teams operating under motion uncertainty, supported by both simulations and hardware experiments with aerial robots.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
