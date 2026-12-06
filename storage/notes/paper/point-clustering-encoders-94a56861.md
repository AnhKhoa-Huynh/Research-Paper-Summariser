# Point Clustering Encoders

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T16:27:57Z
- **First seen:** 2026-12-06
- **Topic matches:** General
- **Relevance score:** 1.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.06017v1
- **PDF:** https://arxiv.org/pdf/2612.06017v1

## Summary / source snapshot

The authors introduce Point Clustering Encoders, a minimal and decoder-free network designed to learn expressive representations from unstructured 3D data. The approach uses a hierarchical downsampling mechanism based on a reversible Markov chain to eliminate the need for traditional decoders and prevent overfitting to local spatial patterns.

## Method / approach

The method uses a decoder-free network built around a Reversible Attention Pooling layer that models hierarchical downsampling as a time-reversible Markov chain and couples upsampling to the reverse chain.

## Reported contribution / result

The proposed network achieves competitive or improved segmentation accuracy with fewer parameters in fully supervised and self-supervised outdoor LiDAR settings and indoor open-vocabulary segmentation, while enabling parameter-efficient fine-tuning and generalization to large scenes.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the vulnerability of 3D models to sensor-specific sampling patterns by removing large parametric decoders and feature skip connections, leading to robust semantic abstractions and efficient processing.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
