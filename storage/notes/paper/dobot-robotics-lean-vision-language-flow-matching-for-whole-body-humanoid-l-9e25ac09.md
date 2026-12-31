# Dobot Robotics: Lean Vision-Language Flow Matching for Whole-Body Humanoid Loco-Manipulation

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-30
- **First seen:** 2026-12-31
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 9.5
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.47654
- **PDF:** https://arxiv.org/pdf/2612.47654

## Summary / source snapshot

The authors introduce Dobot Robotics, a standalone vision-language flow-matching policy designed for whole-body humanoid loco-manipulation using head-only egocentric RGB. The approach utilizes a Qwen3.5-4B initialization without external robot pretraining and is evaluated on standard benchmark protocols.

## Method / approach

The method pairs Qwen3.5-4B with a 14-layer FP32 OT-CFM Action-Chunk DiT, incorporating techniques such as training-only Roll-JEPA, ProgressHead, a ContactGatedTacEncoder, and K=4 geometric-medoid 8-step Heun ODE sampling.

## Reported contribution / result

The policy achieves a 38.34% PS and 23.25% SR on the Main-40 protocol, exceeding certain existing models while reporting zero falls across 800 episodes.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It demonstrates how far a single-GPU policy can reach with zero external robot pretraining for complex humanoid loco-manipulation tasks.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
