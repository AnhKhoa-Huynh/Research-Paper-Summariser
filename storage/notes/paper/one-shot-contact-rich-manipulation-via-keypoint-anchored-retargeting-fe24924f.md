# One-shot contact-rich manipulation via keypoint-anchored retargeting

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T16:08:16Z
- **First seen:** 2026-12-25
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 14.3
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.41192v1
- **PDF:** https://arxiv.org/pdf/2612.41192v1

## Summary / source snapshot

The authors introduce a training-free retargeting method that adapts a demonstrated manipulation skill to a new scene using a single demonstration. The approach combines vision-language models for answering discrete spatial questions with closed-form pose calculation, bounded registration, and admittance control.

## Method / approach

A vision-language model answers multiple-choice questions to identify axial endpoints from image points, after which the object's six-degree-of-freedom pose is computed in closed form using four keypoints derived from the segmentation mask and depth image. Bounded registration further refines the pose, and admittance control manages residual contact errors.

## Reported contribution / result

On a five-task simulation benchmark, the pipeline achieved an 81% success rate with correct discrete answers and 68% using the Qwen3-VL-32B model, outperforming the tested baselines, while physical experiments on a UR3 arm completed 34 out of 50 rollouts across five contact-rich tasks.

## Limitations / evidence gaps

Performance heavily relies on the capability of the specific vision-language model used to answer the discrete questions, as demonstrated by the loss of the lead over the baseline when switching to a different model family.

## Why it might matter

It enables one-shot robot programming for contact-rich manipulation tasks in scenarios with altered object appearance, scale, and pose without requiring training data or policy retraining.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
