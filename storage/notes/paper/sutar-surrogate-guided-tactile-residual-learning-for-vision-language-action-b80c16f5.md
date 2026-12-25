# SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T08:15:59Z
- **First seen:** 2026-12-25
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 9.95
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.40558v1
- **PDF:** https://arxiv.org/pdf/2612.40558v1

## Summary / source snapshot

The authors introduce SuTaR, a post-training method designed to adapt pretrained vision-language-action models for contact-rich manipulation tasks using limited tactile demonstrations. The approach employs a response surrogate during training to guide the search for tactile residuals that reduce prediction errors, while deploying the adapted policy directly without the surrogate.

## Method / approach

Constructing explicit supervision for tactile residuals by reusing a frozen pretrained tactile encoder, integrating features via lightweight adapters, and using a response surrogate during training to guide a search for residual modifications that reduce prediction error, which are then verified by the current policy.

## Reported contribution / result

Across six UniVTAC simulation tasks, SuTaR achieves mean success rates of 72.0% with GR00T and 69.0% with SmolVLA, and across three real-robot tasks, it achieves a 62.7% mean success rate.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It improves the adaptation of pretrained vision-language-action models to contact-rich manipulation under limited tactile demonstrations.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
