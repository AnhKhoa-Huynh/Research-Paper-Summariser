# GeoAuto: Output-Level Geometry Supervision for Driving VLAs

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-09T16:01:04Z
- **First seen:** 2026-12-11
- **Topic matches:** Dexterous manipulation and embodied AI, AI and machine learning
- **Relevance score:** 3.65
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.15210v1
- **PDF:** https://arxiv.org/pdf/2612.15210v1

## Summary / source snapshot

The authors propose GeoAuto, a method that applies output-level geometry supervision to vision-language-action models for autonomous driving. By training the model to predict metric point maps and occupancy scene flow from visual tokens using offline LiDAR and 3D box targets, the approach improves planning performance while removing the geometry heads at inference.

## Method / approach

The approach supervises geometry at the output level by having the vision-language-action model predict a metric point map from its visual tokens, while an occupancy expert predicts class-agnostic occupancy and its scene flow against targets built offline from LiDAR and 3D boxes.

## Reported contribution / result

Output-level supervision improves planning performance without increasing inference cost, whereas input- and feature-level injection fail to improve planning while adding latency and memory usage, and GeoAuto achieves top results on nuScenes, Bench2Drive, and NAVSIM.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables camera-only vision-language-action models for autonomous driving to learn metric 3D structure and improve planning without incurring additional inference latency or memory overhead.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
