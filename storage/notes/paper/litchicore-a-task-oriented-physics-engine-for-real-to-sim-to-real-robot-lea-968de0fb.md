# LitchiCore: A Task-Oriented Physics Engine for Real-to-Sim-to-Real Robot Learning

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T09:59:30Z
- **First seen:** 2026-12-25
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.40699v1
- **PDF:** https://arxiv.org/pdf/2612.40699v1

## Summary / source snapshot

The authors introduce LitchiCore, a task-oriented physics engine designed for real-to-sim-to-real robot learning that builds physics models based on specific task requirements. Additionally, the system employs a real-to-sim-to-real loop and a recording harness to calibrate models, test policies on hardware, and refine simulations iteratively.

## Method / approach

Identifying the physical mechanisms required for each task, reusing existing solvers, adding missing components, and grounding every model in a real-to-sim-to-real loop utilizing human demonstrations and sensor recordings.

## Reported contribution / result

As the solver library expanded across 75 tasks, the share of tasks requiring a new solver decreased from 68 percent to 24 percent, and policies trained in LitchiCore succeeded in 99 out of 120 held-out hardware trials across six tasks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It serves as an early foundation opened to the community to allow the physics library to grow with every new task and improve robot learning transfer from simulation to hardware.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
