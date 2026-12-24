# Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-23T15:19:15Z
- **First seen:** 2026-12-24
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.39328v1
- **PDF:** https://arxiv.org/pdf/2612.39328v1

## Summary / source snapshot

The authors examine how regularization techniques and action learning impact joint-embedding predictive architectures for robotic manipulation. They find that closer Gaussian matches do not necessarily predict better control and introduce an end-to-end policy that outperforms frozen feature baselines across multiple benchmarks.

## Method / approach

The study evaluates a compact LeWorldModel variant pretrained on robot demonstrations across four adaptation settings, paired trials, and LIBERO and Piper manipulation tasks using a designed compact action head.

## Reported contribution / result

Neither a closer Gaussian match nor higher effective rank consistently predicts better control, while retaining regularization during fine-tuning lowers success rates and end-to-end training raises mean success across LIBERO tasks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It clarifies the relationship between regularization matching and feature usefulness in robotics, while demonstrating that end-to-end policy adaptation significantly improves task success rates.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
