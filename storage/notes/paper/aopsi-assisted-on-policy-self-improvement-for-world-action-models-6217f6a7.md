# AOPSI: Assisted On-Policy Self-Improvement for World Action Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-04T18:59:39Z
- **First seen:** 2026-12-07
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 4.35
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.07980v1
- **PDF:** https://arxiv.org/pdf/2612.07980v1

## Summary / source snapshot

The authors propose an iterative pipeline called Assisted On-Policy Self-Improvement to address action-exposure bias in World Action Models during robot learning. By utilizing a predicate-language scene graph to diagnose failures and trigger assistive actions, the method collects successful unannotated rollouts without human experts.

## Method / approach

An iterative pipeline that rolls out the latest policy on composite training tasks, diagnoses semantic failures using a predicate-language scene graph, triggers assistive actions for failed attempts, and appends successful rollouts to the training pool.

## Reported contribution / result

Under the same training budget, the approach improves success by 3.2 points on RoboCasa and 15.6 points on the first composite task, more than doubles full-composition success, and raises future-prediction PSNR by up to 3.56 dB.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables models to learn from unannotated datasets and overcome action-exposure bias without relying on costly expert demonstrations or teacher models.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
