# STARFlow Policy: Learning Robot Actions with Normalizing Flows

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-10
- **First seen:** 2026-12-12
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 9.05
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.16334
- **PDF:** https://arxiv.org/pdf/2612.16334

## Summary / source snapshot

The authors introduce STARFlow Policy, a generative model utilizing autoregressive normalizing flows to learn joint distributions of continuous robot actions. The approach combines invertible Transformer blocks and a pretrained vision-language backbone to sample actions and state subtasks within a single sequence.

## Method / approach

The model uses autoregressive normalizing flows with invertible Transformer blocks alternating between forward and reverse temporal order to evaluate exact log-likelihoods. Training maximizes likelihood end-to-end on noise-smoothed demonstrations, and inference inverts the flow to sample action chunks.

## Reported contribution / result

Fine-tuning with binary rewards improves test success on bimanual block handover both with and without plans, and the formulation successfully controls a physical robot arm and a simulated humanoid.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It provides a unified policy framework that conditions continuous robot actions on observations, plans, and language instructions for tasks like drawer manipulation and whole-body humanoid control.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
