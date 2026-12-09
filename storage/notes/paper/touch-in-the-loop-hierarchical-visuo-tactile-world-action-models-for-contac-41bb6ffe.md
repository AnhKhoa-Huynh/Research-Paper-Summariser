# Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-08T17:13:06Z
- **First seen:** 2026-12-09
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, NLP and language models
- **Relevance score:** 12.9
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.13532v1
- **PDF:** https://arxiv.org/pdf/2612.13532v1

## Summary / source snapshot

The authors introduce TouchAtlas, a large-scale vision-tactile-language-action dataset containing multimodal trajectories for contact-rich manipulation tasks. They also propose TouchCompass, a hierarchical visuo-tactile world action modeling paradigm that integrates tactile feedback across multiple timescales.

## Method / approach

TouchCompass integrates touch across three timescales using a slow visuo-tactile world action model to predict future observations and actions, a fast module to correct current actions with live touch, and an intermediate module to aggregate live touch and corrections into an Interaction State.

## Reported contribution / result

TouchCompass achieves an average task score of 73.75 in real-world experiments, which increases to 79.75 with additional pretraining on TouchAtlas, while demonstrating robustness to perturbations and generalization to unseen objects and initial positions.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It advances contact-rich manipulation by closing the tactile feedback loop at both execution and prediction levels using multimodal trajectories and hierarchical modeling.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
