# SuperDexGen: Generating Dexterous Manipulation Demonstrations from Egocentric Human Videos via Hand-Object Tracking and Contact-Guided Curriculum Learning

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-14T14:31:43Z
- **First seen:** 2026-12-16
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 8.35
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.22349v1
- **PDF:** https://arxiv.org/pdf/2612.22349v1

## Summary / source snapshot

The authors introduce SuperDexGen, a framework designed to generate dexterous manipulation demonstrations from egocentric human videos for robot learning. The system utilizes occlusion-robust tracking refinement and contact-guided dynamics optimization to convert human motions into robot demonstrations used for policy fine-tuning.

## Method / approach

The framework combines an occlusion-robust hand-object tracking refinement component using geometric alignment and temporal completion with a contact-guided dynamics optimization component featuring contact-aware segmentation, reset optimization, and a unified curriculum.

## Reported contribution / result

The authors claim that SuperDexGen achieves higher hand-object intersection-over-union than AGILE-preprocess, reduces training GPU time per input reference by 47.36 percent compared to FlashDexRetarget, and attains a 36.88 percent zero-shot success rate across eight real-robot tasks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It provides a more efficient and robust way to leverage accessible egocentric human videos for generating robot dexterous manipulation demonstrations and policy fine-tuning.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
