# On-the-fly Knowledge Distillation of Vision Foundation Models on Ultra-low-power MCUs

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-17T13:31:10Z
- **First seen:** 2026-12-19
- **Topic matches:** Swarm and multi-agent robotics, AI and machine learning
- **Relevance score:** 3.9
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.28663v1
- **PDF:** https://arxiv.org/pdf/2612.28663v1

## Summary / source snapshot

Small vision models on ultra-low-power microcontrollers frequently suffer from poor generalization and accuracy drops when facing domain shifts. The authors introduce an on-device knowledge distillation method utilizing a larger vision transformer teacher to generate pseudo-labels that fine-tune a smaller convolutional neural network student directly on the microcontroller.

## Method / approach

The authors deploy a quantized 23.77 million-parameter DINOv3 vision transformer teacher and a 98 thousand-parameter convolutional neural network student on the same GAP9 microcontroller. The teacher generates pseudo-labels to train the student, employing INT8 quantization with per-token scaling for the teacher and extended deployment tools for student training.

## Reported contribution / result

On the PencilNet gate detection dataset for drone racing, the proposed distillation method improves the student model's average joint accuracy by 11.64 percentage points, matching the performance of ground-truth fine-tuning at an on-device cost of 29.8 minutes and 148.27 Joules.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

This approach enables effective on-device adaptation for resource-constrained gram-scale robots, mitigating domain shift without relying on ground-truth supervision during missions.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
