# Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-09T14:31:40Z
- **First seen:** 2026-12-11
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 4.6
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.15069v1
- **PDF:** https://arxiv.org/pdf/2612.15069v1

## Summary / source snapshot

This paper investigates how to effectively use egocentric human video for pretraining world action models in robot learning. Through controlled experiments, the authors evaluate various design choices regarding human action representation and the role of egocentric video before scaling up the approach.

## Method / approach

The authors conduct a controlled study varying one design choice at a time under a fixed model and robot post-training protocol, covering action reference frames, joint supervision, video-only pretraining, human appearance, and camera motion, followed by scaling up to 17.5k hours of egocentric data.

## Reported contribution / result

Without using any robot data, egocentric pretraining achieves approximately 90 percent of the performance improvement that robot pretraining provides over training from scratch on LIBERO-Plus and RoboTwin.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It clarifies the value of increasingly abundant egocentric human video for robot learning and demonstrates its strong comparative effectiveness against robot data pretraining.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
