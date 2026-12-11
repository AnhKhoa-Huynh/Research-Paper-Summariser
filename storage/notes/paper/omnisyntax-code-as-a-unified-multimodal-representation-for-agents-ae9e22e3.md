# OmniSyntax: Code as a Unified Multimodal Representation for Agents

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-09T18:24:07Z
- **First seen:** 2026-12-11
- **Topic matches:** Robotics and autonomy, NLP and language models
- **Relevance score:** 3.65
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.15424v1
- **PDF:** https://arxiv.org/pdf/2612.15424v1

## Summary / source snapshot

The authors introduce OmniSyntax, a training-free framework that translates various modalities into executable programs using a reconstructor agent. A solver agent then reads these programs to perform multimodal reasoning and control without dedicated modality encoders.

## Method / approach

A reconstructor coding agent writes and revises programs to reconstruct different modalities, and a solver reasoning agent reads the resulting programs to answer questions or control robots, evaluated via the OmniRead benchmark across five tasks.

## Reported contribution / result

OmniSyntax allows models to reason over modalities they lack native training for, such as GPT-6-Astra achieving 62 percent accuracy on a video-audio task, and enhances cross-modal fusion over original contexts across several subtasks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The findings establish executable code as a unified, universal, and inspectable medium for multimodal perception and fusion.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
