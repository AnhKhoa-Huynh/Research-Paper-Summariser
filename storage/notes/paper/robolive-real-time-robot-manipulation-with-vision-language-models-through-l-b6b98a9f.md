# RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-09T14:50:48Z
- **First seen:** 2026-12-10
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.15093v1
- **PDF:** https://arxiv.org/pdf/2612.15093v1

## Summary / source snapshot

The authors propose RoboLive, a framework that uses vision-language models for real-time robot manipulation in dynamic environments. By extracting continuous action targets directly from model latents using a lightweight probe, the system achieves fast, reactive control without generating code or pausing for tools.

## Method / approach

The method introduces Latent2Target, a control interface that extracts continuous action targets from frozen VLM attention maps after the prefill phase using a lightweight probe. This is integrated into RoboLive via a multi-rate harness that decouples event-driven composition, continuous latent grounding, and 20 Hz control.

## Reported contribution / result

The authors claim that the trained probe localizes targets more accurately than decoded bounding boxes, decoded points, and VLM-assisted SAM 3, while running 17 times faster than decoded boxes. Additionally, RoboLive succeeds six times faster than the strongest baseline on LIBERO-PRO, achieves the highest success rate at every time budget, succeeds on a real-time moving object grasping benchmark where baselines fail, and transfers zero-shot to a real robot.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the speed limitations of existing vision-language model robot frameworks in dynamic environments by enabling real-time manipulation and zero-shot transfer to real robots without task-specific policy training or pausing.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
