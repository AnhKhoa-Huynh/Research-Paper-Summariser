# TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-29
- **First seen:** 2026-12-30
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI
- **Relevance score:** 11.25
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.46047
- **PDF:** https://arxiv.org/pdf/2612.46047

## Summary / source snapshot

The authors propose TCR-ARM, a vision-language-action policy designed for contact-rich robotic manipulation that separates persistent tactile context from selective local action refinement. They also introduce route-aware tactile pretraining to train tactile context representations effectively under varying tactile route conditions.

## Method / approach

TCR-ARM uses two tactile interfaces derived from a shared encoder, providing compact tactile representations for persistent vision-language model context and spatially dense tactile features for wrist visual token updates via a learned gate. The method employs route-aware tactile pretraining by sampling no-tactile, context-only, and full-tactile routes, followed by post-training on 100 demonstrations per task.

## Reported contribution / result

TCR-ARM achieved a 70.3% average success rate across six real-world contact-rich robotic manipulation tasks, outperforming the strongest evaluated baseline by 15.9 percentage points, while route-aware tactile pretraining improved average success by 10.9 percentage points over full-tactile-only training.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It demonstrates how distinguishing between persistent tactile context and selective tactile-driven action refinement can improve contact-rich robotic manipulation performance.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
