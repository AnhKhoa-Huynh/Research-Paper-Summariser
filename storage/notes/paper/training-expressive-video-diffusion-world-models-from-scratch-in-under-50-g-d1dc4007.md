# Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T18:59:23Z
- **First seen:** 2026-12-06
- **Topic matches:** AI and machine learning
- **Relevance score:** 0.95
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.06312v1
- **PDF:** https://arxiv.org/pdf/2612.06312v1

## Summary / source snapshot

The authors introduce WDDQ, a computationally efficient training recipe for an autoregressive video diffusion world model in Minecraft. The approach enables training a high-performing model from scratch in under 50 GPU hours without relying on pretrained visual encoder distillation or privileged 3D data.

## Method / approach

The authors develop an autoencoder featuring a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture that combines an efficient masked predictor with a diffusion model generating latent frames conditioned on predictor outputs.

## Reported contribution / result

The authors claim that their recipe trains a world model from scratch in under 50 GPU hours that outperforms existing open-source models without using pretrained visual encoder distillation, scene overfitting, or privileged 3D position and geometry information.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

This work addresses the high computational cost of training video diffusion models, potentially expanding open-source research capabilities by enabling expressive world model training from scratch with minimal GPU resources.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
