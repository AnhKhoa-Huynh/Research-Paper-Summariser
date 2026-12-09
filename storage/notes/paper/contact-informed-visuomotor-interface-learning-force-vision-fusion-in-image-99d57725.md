# Contact-Informed Visuomotor Interface: Learning Force-Vision Fusion in Image Space for Contact-Rich Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-08T17:02:33Z
- **First seen:** 2026-12-09
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI
- **Relevance score:** 12.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.13510v1
- **PDF:** https://arxiv.org/pdf/2612.13510v1

## Summary / source snapshot

The authors introduce CIVI, a Contact-Informed Visuomotor Interface that encodes force and torque data into RGB observations to improve contact-rich manipulation. Through a teacher-student distillation process, the approach renders contact-sensitive features as image residuals that can be integrated into downstream visuomotor policies.

## Method / approach

An action-supervised teacher fuses wrench histories with visual tokens, and a student renderer distills these representations into image residuals using response alignment and an auxiliary absolute-context loss, with contact gating activating the rendering during interaction.

## Reported contribution / result

CIVI improves success rates across multiple benchmarks, such as increasing the $\pi_0$ success rate on Weight Sort from 44.5% to 79.0% and raising average success on real-world tasks by 20.0 percentage points for $\pi_0$ and 18.3 percentage points for Diffusion Policy.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables the incorporation of force and torque information into standard RGB-based visuomotor policies, improving performance on contact-rich manipulation tasks.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
