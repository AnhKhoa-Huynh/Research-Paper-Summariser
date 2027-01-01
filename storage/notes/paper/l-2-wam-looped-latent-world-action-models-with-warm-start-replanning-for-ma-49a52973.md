# L$^2$WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-31T13:30:45Z
- **First seen:** 2027-01-01
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning, NLP and language models
- **Relevance score:** 9.0
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.50474v1
- **PDF:** https://arxiv.org/pdf/2612.50474v1

## Summary / source snapshot

The authors introduce L2WAM, a compact 0.2B architecture designed for real-time closed-loop robotic manipulation control. The model uses single-pass latent feature prediction and a weight-shared action Transformer with warm-start replanning to refine action velocities.

## Method / approach

L2WAM predicts future spatial visual features in a frozen latent space in one pass and iterates a weight-shared action Transformer over cached multimodal KV projections. It carries over unexecuted prefixes, aligns them to updated robot states, and warm-starts flow integration under fresh visual predictions.

## Reported contribution / result

A single 0.2B checkpoint achieves a 97.7% average success rate across four single-arm LIBERO suites at 69.9 Hz, and improves recovery under mid-grasp perturbations by +11.0 pp to 87.0% with a 3x shorter reaction delay.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It demonstrates that a compact, lightweight architecture can surpass much larger models in manipulation success and real-time responsiveness through closed-loop replanning and warm-starting.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
