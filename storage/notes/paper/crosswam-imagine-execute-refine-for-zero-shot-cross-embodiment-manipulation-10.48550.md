# CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-03
- **First seen:** 2026-12-05
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 6.65
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.05268
- **PDF:** https://arxiv.org/pdf/2612.05268

## Summary / source snapshot

The authors investigate zero-shot cross-embodiment transfer for generalist robot policies, aiming to adapt models to unseen robot morphologies and camera setups without target demonstrations. They propose CrossWAM, which decouples task execution from robot appearance by making the imagined future embodiment-agnostic, using an imagination-observation refiner to correct actions, and applying an asynchronous denoising schedule.

## Method / approach

CrossWAM uses video inpainting to remove the source arm and express its motion as an abstract gripper trace, applies an imagination-observation refiner to correct unexecuted actions by comparing the imagined future with actual outcomes, and employs an asynchronous denoising schedule to reduce latency.

## Reported contribution / result

On the bimanual RoboTwin 2.0 benchmark, CrossWAM improves the success rate by up to 22.1% compared to the strongest prior method.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables robot policies to transfer successfully under simultaneous embodiment and viewpoint shifts without requiring any target demonstrations.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
