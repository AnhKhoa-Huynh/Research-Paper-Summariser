# Splice: Vision-Language Models Share Perception, Not Reasoning

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-31T16:44:38Z
- **First seen:** 2027-01-02
- **Topic matches:** NLP and language models
- **Relevance score:** 3.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.50862v1
- **PDF:** https://arxiv.org/pdf/2612.50862v1

## Summary / source snapshot

The authors examine whether independently trained vision-language models can seamlessly continue each other's computations using only linear maps. They discover that while vision-language models share perceptual representations, they do not share the subsequent reasoning process.

## Method / approach

The researchers test video question answering by using a source vision-language model to watch a video, and then transferring its hidden state via a closed-form linear map into a frozen target model from a different family so the target can answer without seeing the video.

## Reported contribution / result

Target models can accept a source model's hidden state within the first third of their depth, but must independently compute the subsequent layers where frames are related to one another.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

This demonstrates that vision-language models share perception up to a linear map rather than reasoning, allowing a small source model to watch a video once while larger models from other families perform the thinking.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
