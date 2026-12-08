# Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-07T17:05:02Z
- **First seen:** 2026-12-08
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 11.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.11498v1
- **PDF:** https://arxiv.org/pdf/2612.11498v1

## Summary / source snapshot

The authors introduce Humanoid World, a comprehensive sim-to-real benchmark designed for humanoid loco-manipulation and dexterous manipulation across diverse reconstructed environments. They utilize LiDAR, 3D Gaussian Splatting, and a coding agent to generate scenes, assets, and demonstrations that facilitate cross-embodiment evaluation.

## Method / approach

Reconstructing 50 real-world scenes using LiDAR and 3D Gaussian Splatting, creating 1K physically validated assets and demonstrations via a coding agent, and evaluating representative imitation-learning policies, vision-language-action models, and world action models.

## Reported contribution / result

Current models struggle with long-horizon execution, dexterous manipulation, and generalization to unseen scenes, while policies trained in simulation achieved zero-shot transfer on foundational interaction tasks on the real Unitree G1.

## Limitations / evidence gaps

Long-horizon compositional tasks require few-shot fine-tuning on real demonstrations for deployment on the real Unitree G1, and existing models show limited success in unseen scenes.

## Why it might matter

It addresses the limitations of existing benchmarks by providing high-fidelity real-world scene reconstructions, diverse interaction assets, and a scalable framework for evaluating and transferring humanoid loco-manipulation skills from simulation to the real world.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
