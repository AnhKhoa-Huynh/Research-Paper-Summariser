# PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-28T18:57:20Z
- **First seen:** 2026-12-29
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, Computer vision and 3D perception, NLP and language models
- **Relevance score:** 9.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.45377v1
- **PDF:** https://arxiv.org/pdf/2612.45377v1

## Summary / source snapshot

The authors introduce PodeRUA, a robot-use agent powered by a 2B vision-language model that operates entirely through Python code generation. The system integrates code at every stage to handle 3D vision, motion control, data generation, and inference acceleration.

## Method / approach

The model writes a Python cell every turn that predicts 2D image positions and 3D offsets to drive a harness of nine primitives across three modules, using code-template-based speculative decoding and 8-bit quantization for efficiency.

## Reported contribution / result

The authors claim that PodeRUA-2B achieves a 90.2% success rate on LIBERO, retains 58.7% on LIBERO-PRO suites, reaches 30.1% on RoboDojo, and achieves an 84.4% success rate on a real Franka arm across three tasks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The approach demonstrates that compact vision-language models using code generation can perform complex robot manipulation efficiently without relying on external detectors or high-latency frontier models.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
