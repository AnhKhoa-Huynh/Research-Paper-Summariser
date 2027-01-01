# DexTactile-Harness: Visuotactile In-Context Learning for Dexterous Manipulation

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-31
- **First seen:** 2027-01-01
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 9.45
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.50100
- **PDF:** https://arxiv.org/pdf/2612.50100

## Summary / source snapshot

The authors introduce DexTactile-Harness, a framework that utilizes closed-source multimodal agents for visuotactile in-context learning in dexterous manipulation tasks. An offline agent processes synchronized demonstrations to create a task package, which an online agent uses during execution to interpret live tactile feedback and plan actions.

## Method / approach

An offline agent analyzes synchronized images, tactile readings, and demonstration actions to link contact patterns to specific task stages, encoding them into a task package of instructions, references, and tools that an online agent consults during execution.

## Reported contribution / result

The method achieved an 88.5% success rate on 78 Bench2Dex episodes compared to 25.6% for RoboRSI, and a 90.5% success rate across 220 matched episodes on 11 DexJoCo2 tasks versus 87.3% for visual in-context learning under the same standard control-step limit.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables multimodal agents to effectively combine visual demonstrations and live tactile feedback to interpret contact patterns and improve decision-making in contact-rich dexterous manipulation tasks.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
