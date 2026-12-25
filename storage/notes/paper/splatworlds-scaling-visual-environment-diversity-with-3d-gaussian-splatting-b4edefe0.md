# SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T13:06:26Z
- **First seen:** 2026-12-25
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 12.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.40948v1
- **PDF:** https://arxiv.org/pdf/2612.40948v1

## Summary / source snapshot

The authors introduce SplatWorlds, a generative data engine leveraging 3D Gaussian Splatting to scale visual environment diversity for robot manipulation. By decoupling static environments from dynamic interactions, the approach enables efficient offline recomposition and policy training across diverse simulated and real settings.

## Method / approach

Decoupling static visual environments from dynamic robot-object interactions, automatically generating 3D Gaussian Splatting scenes, converting them into manipulation environments, collecting interaction seeds once, and reusing them via offline environment recomposition.

## Reported contribution / result

Policies trained on SplatWorlds data achieved an average success rate of 82.7% across evaluation environments, and combining the data with limited real-world data improved the real-world success rate from 72.2% to 91.1%.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the limitation of generalization in robot manipulation caused by a lack of training data diversity by offering a scalable and efficient synthetic data generation engine.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
