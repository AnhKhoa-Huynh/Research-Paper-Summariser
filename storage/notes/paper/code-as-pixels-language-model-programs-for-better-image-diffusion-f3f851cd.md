# Code as Pixels: Language Model Programs for Better Image Diffusion

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-10T18:59:58Z
- **First seen:** 2026-12-13
- **Topic matches:** Dexterous manipulation and embodied AI, NLP and language models
- **Relevance score:** 3.75
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.17346v1
- **PDF:** https://arxiv.org/pdf/2612.17346v1

## Summary / source snapshot

The authors introduce Code as Pixels, a training-free framework that uses language model programs to guide image diffusion models in explicit pixel space. By having a coding agent inspect and edit decoded intermediate latents, the approach achieves precise spatial and textual control without requiring fine-tuning.

## Method / approach

The framework decodes the one-step clean latent estimate at an intermediate diffusion step for a coding agent to inspect and edit in pixel space, followed by re-encoding and denoising the modified region.

## Reported contribution / result

The authors claim that the framework achieves open-source state of the art on six of seven benchmarks in single-round text-to-image generation and enables frozen models to perform drift-free single-turn and multi-turn editing.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It combines deterministic code for precise layout and text control with diffusion models for realistic image generation and editing.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
