# REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-21T16:34:27Z
- **First seen:** 2026-12-22
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 11.15
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.35153v1
- **PDF:** https://arxiv.org/pdf/2612.35153v1

## Summary / source snapshot

The authors propose REARVIEW, a memory-augmented world-action model designed for long-horizon humanoid whole-body manipulation. The model addresses the limitations of short-window conditioning by selectively retaining past events and looking ahead to key future moments.

## Method / approach

The model uses a streaming memory with a fixed number of slots that update via a learned write gate, and it selects a single latent key moment from future predictions without decoding. Both mechanisms are learned end-to-end from the action loss without relevance annotations, allowing the world model to run asynchronously at a lower rate.

## Reported contribution / result

REARVIEW improves the average stage-completion score by 24.3 points over the strongest baseline on a suite of humanoid tasks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It provides an efficient approach to handling long-horizon tasks for humanoid robots by overcoming the context length and latency growth associated with retaining full episode histories.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
