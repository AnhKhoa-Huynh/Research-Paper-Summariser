# RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T17:24:48Z
- **First seen:** 2026-12-06
- **Topic matches:** NLP and language models
- **Relevance score:** 0.95
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.06109v1
- **PDF:** https://arxiv.org/pdf/2612.06109v1

## Summary / source snapshot

The authors propose RSPrune, a training-free method designed to perform visual token pruning at an intermediate vision encoder layer for multimodal large language models handling ultra-high-resolution remote sensing images. By simulating group removal to estimate query-conditioned sensitivity, the approach preserves critical semantic relevance and contextual information within a fixed budget.

## Method / approach

Layer-wise group-removal analysis followed by removal-sensitivity-guided visual token pruning at an intermediate ViT layer, formulating fixed-budget selection as a spatially constrained evidence coverage problem.

## Reported contribution / result

RSPrune improves average accuracy across three datasets from 41.6% to 47.1% compared to unpruned Qwen3-VL-8B, while pruning 80% of visual tokens on XLRS-Bench to achieve a 6.43x inference speedup and a 55.8% reduction in FLOPs.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It effectively addresses the substantial computational overhead of processing ultra-high-resolution remote sensing images in multimodal large language models by reducing costs during the visual encoding stage without sacrificing accuracy.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
