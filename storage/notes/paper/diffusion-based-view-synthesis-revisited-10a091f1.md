# Diffusion-Based View Synthesis Revisited

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T18:18:46Z
- **First seen:** 2026-12-06
- **Topic matches:** General
- **Relevance score:** 1.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.06207v1
- **PDF:** https://arxiv.org/pdf/2612.06207v1

## Summary / source snapshot

This paper investigates the adaptation of pretrained video diffusion models for novel view synthesis by focusing on preserving the frozen backbone while training missing capabilities. The authors introduce ViewNeXt, an architecture designed to route conditioning signals accurately and handle both sparse-view and continuous-trajectory synthesis efficiently.

## Method / approach

Probing a frozen video model and analyzing camera control fidelity across existing conditioning paradigms to introduce an architecture that routes conditioning signals to target frames, combined with specific training and data recipes.

## Reported contribution / result

Frozen video models can transfer content from reference to target views but lack precise camera control, and the proposed ViewNeXt model achieves superior perceptual quality and camera control across various benchmarks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It bridges the longstanding divide between sparse-view and continuous-trajectory novel view synthesis while achieving high perceptual quality and accurate camera control with a training curriculum of only 650 GPU hours.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
