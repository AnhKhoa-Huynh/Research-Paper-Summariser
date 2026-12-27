# Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T14:43:31Z
- **First seen:** 2026-12-27
- **Topic matches:** AI and machine learning, NLP and language models
- **Relevance score:** 1.9
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.41068v1
- **PDF:** https://arxiv.org/pdf/2612.41068v1

## Summary / source snapshot

The authors propose Prax, a framework that uses a multimodal large language model to autoregressively predict continuous visual tokens to condition a video diffusion transformer. The approach incorporates a compact channel bottleneck, history-adaptive supervision, and temporal semantic alignment to improve video generation and editing.

## Method / approach

A multimodal large language model autoregressively predicts continuous visual tokens using a compact channel bottleneck, trained with teacher forcing, history-adaptive supervision, and temporal semantic alignment, followed by post-training with rewards on synthesized videos.

## Reported contribution / result

With a 5B synthesizer, Prax achieves an 82.83 Semantic Score and a 27.93 Overall Consistency on VBench, and scores 3.26 on OpenVE-Bench for instruction-guided video editing.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It avoids quantization error and secondary re-encoding while providing strong guidance for video generation and editing.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
