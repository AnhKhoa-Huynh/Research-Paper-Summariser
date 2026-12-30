# RegICL: In-Context Robot Learning with Region-Level Retrieval

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-29T13:22:13Z
- **First seen:** 2026-12-30
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.46574v1
- **PDF:** https://arxiv.org/pdf/2612.46574v1

## Summary / source snapshot

The authors introduce RegICL, a method that enhances in-context robot learning by incorporating object bounding boxes into a vision-language-action policy. This approach utilizes box-aware retrieval and text-based box inputs to improve task execution in cluttered environments.

## Method / approach

The method uses box-aware retrieval to rank demonstrations based on image and box distance, and provides text boxes indicating object locations in the policy input.

## Reported contribution / result

With ground-truth boxes, RegICL increases success rates in cluttered scenes compared to an image-only baseline, with text boxes driving most of the performance gain and box-aware retrieval aiding correct object contact.

## Limitations / evidence gaps

Boxes do not improve success rates in fixed layouts, and the approach is evaluated on held-out tasks in LIBERO and position-randomised scenes.

## Why it might matter

It addresses the limitation of whole-image retrieval by specifying object identities and locations for manipulation, potentially outperforming fine-tuning in heavily cluttered scenes.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
