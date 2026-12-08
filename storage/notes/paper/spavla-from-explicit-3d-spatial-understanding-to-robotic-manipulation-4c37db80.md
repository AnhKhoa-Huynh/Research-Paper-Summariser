# SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-07T18:25:25Z
- **First seen:** 2026-12-08
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 8.55
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.11628v1
- **PDF:** https://arxiv.org/pdf/2612.11628v1

## Summary / source snapshot

The authors propose SpaVLA, a vision-language-action model designed to integrate explicit 3D spatial understanding with robotic action generation. They also introduce a dataset and training strategies to align geometric perception with robotic control for improved manipulation tasks.

## Method / approach

The authors construct the ManiSpatial-565K dataset for trajectory-aligned 3D spatial question-answering, integrate a 3D-aware module into the vision-language model backbone, utilize a progressive training strategy to align spatial understanding with robotic control, and resolve spatial instructions into explicit targets that condition the action expert.

## Reported contribution / result

SpaVLA achieves scores of 48.6% on MMSI-Bench and 95.1% on MindCube, alongside manipulation success rates of 83.1% on Google Robot under SimplerEnv's Visual Matching and 65.6% on SimplerEnv-Spatial, while also demonstrating real-world spatial instruction following and functioning as a System 1 executor.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It connects geometric perception to action generation in vision-language-action models, addressing the challenge of developing and applying 3D spatial understanding to robotic manipulation.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
