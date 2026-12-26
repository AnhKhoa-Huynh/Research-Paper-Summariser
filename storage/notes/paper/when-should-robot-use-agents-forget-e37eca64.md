# When Should Robot-Use Agents Forget?

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T16:02:48Z
- **First seen:** 2026-12-26
- **Topic matches:** Robotics and autonomy
- **Relevance score:** 5.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.41181v1
- **PDF:** https://arxiv.org/pdf/2612.41181v1

## Summary / source snapshot

This paper investigates how outdated dialogue history impacts robot-use agents when physical states change during a task. The authors introduce counterfactual post-grasp branching and Anchor Preemption to evaluate and improve agent recovery from physical disruptions.

## Method / approach

Counterfactual post-grasp branching comparing retained versus cleared dialogue from identical states and fresh cameras, alongside the Anchor Preemption method and its Pure-Visual variant.

## Reported contribution / result

Clearing dialogue yields a minor overall success change of 1.15 percentage points while masking a 44.3-point gain after slips and a 42.0-point loss on intact grasps, and Anchor Preemption raises closed-loop task success on scheduled slip episodes from 12.1% to 64.3%.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It identifies mechanisms through which stale dialogue hurts execution and provides a method to improve closed-loop task success and slip recovery across various model scales and agent families.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
