# COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-11-27T18:58:09Z
- **First seen:** 2026-11-30
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 12.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2611.37941v1
- **PDF:** https://arxiv.org/pdf/2611.37941v1

## Summary / source snapshot

The authors introduce COMPASS, a framework designed to bridge the gap between slow vision-language model reasoning and fast visuomotor policies for robotic manipulation. By compiling agent decisions into a stateful potential field over the action space prior to execution, the system guides policy action chunks at runtime without requiring real-time agent queries.

## Method / approach

The authors use an agent to reason about instructions and the scene before execution, compiling decisions into a stateful potential field over the policy's action space. At run time, this field evaluates action chunks proposed by a frozen visuomotor policy, keeping progress-making chunks, correcting deviating ones, and leaving the policy in full control near targets.

## Reported contribution / result

COMPASS improves the average success rate on four real-world bimanual tasks from 6.7% to 76.7%.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It successfully combines the strengths of vision-language model reasoning and dexterous visuomotor policies to achieve smooth and robust contact-rich manipulation without agent queries in the control loop.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
