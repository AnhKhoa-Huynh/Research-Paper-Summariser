# 4DTac: Imagining Touch from Visual Geometry for Contact-Rich Manipulation

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-22
- **First seen:** 2026-12-23
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 12.65
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.36281
- **PDF:** https://arxiv.org/pdf/2612.36281

## Summary / source snapshot

The authors introduce 4DTac, a system that allows robot policies to perceive contact without tactile hardware by treating touch as 3D geometry. The approach uses a geometry-driven synthesis procedure, a 3D-aware renderer, and a dedicated tactile expert to improve robot manipulation performance.

## Method / approach

The method involves synthesizing pseudo-tactile signals from object geometry and pose, using a lightweight 3D-aware renderer to infer signals from camera geometry and kinematics, and employing a dedicated tactile expert to integrate these signals into a world action model.

## Reported contribution / result

Integrating 4DTac improves performance on the UniVTAC benchmark, raises success rates on LIBERO and LIBERO-Plus, and increases zero-shot success on a real UR5 arm without tactile sensors from 63.3% to 73.3%.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables robot policies to perceive and predict contact for contact-rich manipulation without the need for costly and fragile tactile sensors.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
