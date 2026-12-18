# MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-17T17:57:48Z
- **First seen:** 2026-12-18
- **Topic matches:** Swarm and multi-agent robotics, Robotics and autonomy, AI and machine learning
- **Relevance score:** 10.1
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.29267v1
- **PDF:** https://arxiv.org/pdf/2612.29267v1

## Summary / source snapshot

The authors introduce MA-BPTT, a method that uses differentiable world models to scale multi-agent reinforcement learning by replacing expensive simulator rollouts with backpropagation through time. They claim this approach accelerates data collection and assigns credit more effectively by eliminating teammates' exploration noise.

## Method / approach

Learning a differentiable world model of a single agent, composing copies into a team model, and training policies using backpropagation through time through autoregressive rollouts.

## Reported contribution / result

MA-BPTT outperforms MAPPO across humanoid robot tasks including Formation, Counterflow, and Football in terms of performance metrics and training time.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It suggests that differentiable world models offer a new route to achieving emergent cooperation in multi-agent reinforcement learning.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
