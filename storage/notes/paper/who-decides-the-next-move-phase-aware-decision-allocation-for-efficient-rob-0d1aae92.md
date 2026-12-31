# Who Decides the Next Move? Phase-Aware Decision Allocation for Efficient Robot-Use Agents

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-30T17:05:28Z
- **First seen:** 2026-12-31
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 7.9
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.48877v1
- **PDF:** https://arxiv.org/pdf/2612.48877v1

## Summary / source snapshot

The authors introduce PhaseRUA, a phase-aware decision allocation framework designed to improve the execution efficiency of robot-use agents. By delegating routine motion adjustments to local controllers and only invoking the vision-language model for critical decisions, the system reduces both invocation frequency and reasoning overhead.

## Method / approach

The authors propose PhaseRUA, which creates an online action phase plan using a vision-language model, delegates motion corrections to local controllers, and learns reusable language-free manipulation skills trained exclusively on randomized synthetic scenes without downstream fine-tuning.

## Reported contribution / result

PhaseRUA reduces the frequency of vision-language model invocations and the reasoning overhead per invocation while maintaining a high task success rate.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It substantially improves the execution efficiency of robot-use agents by minimizing unnecessary vision-language model consultations.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
