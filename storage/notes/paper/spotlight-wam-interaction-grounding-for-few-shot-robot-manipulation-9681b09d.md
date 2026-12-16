# Spotlight-WAM: Interaction Grounding for Few-Shot Robot Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-14T18:49:33Z
- **First seen:** 2026-12-16
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.22905v1
- **PDF:** https://arxiv.org/pdf/2612.22905v1

## Summary / source snapshot

The authors identify that nearly thirty percent of failures in video-pretrained world-action models stem from acting on incorrect objects or stages when using single-demonstration tasks. They introduce Spotlight-WAM, a method incorporating interaction grounding as a prior to direct the model on target selection.

## Method / approach

The policy incorporates a signed distance map of the active target as input and jointly predicts future maps alongside actions, supported by a training-free estimator that identifies and tracks the target from instructions and camera observations.

## Reported contribution / result

Interaction grounding improves manipulation performance with minimal demonstrations, yielding gains comparable to large-scale robot pretraining while also proving complementary to it.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

This approach enhances few-shot robot manipulation, works across different world-action model backbones, remains effective with action-only inference, and improves out-of-distribution generalization.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
