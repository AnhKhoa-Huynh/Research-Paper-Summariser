# Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T14:01:56Z
- **First seen:** 2026-12-04
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 9.85
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.05733v1
- **PDF:** https://arxiv.org/pdf/2612.05733v1

## Summary / source snapshot

The authors propose an offline approach called AWARE to enable adaptive reasoning in vision-language-action policies. By employing self-distillation from a full-reasoning policy, the model learns when, what, and how much to reason at each control step.

## Method / approach

An offline approach that starts from a full-reasoning policy and uses its action predictions to identify compact, action-predictive reasoning traces learned through self-distillation.

## Reported contribution / result

AWARE reduces generated reasoning primitives by up to 30 percent in simulation and 40.85 percent on a real-world WidowX robot while preserving task success comparable to full reasoning.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the high inference latency of embodied chain-of-thought policies by reducing unnecessary reasoning traces without sacrificing task success.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
