# EvEgoIMU: Event-based Egocentric-Inertial 3D Human Motion Capture

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-03T18:59:56Z
- **First seen:** 2026-12-06
- **Topic matches:** Computer vision and 3D perception
- **Relevance score:** 1.05
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.06320v1
- **PDF:** https://arxiv.org/pdf/2612.06320v1

## Summary / source snapshot

The authors introduce EvEgoIMU, a novel approach for egocentric 3D human motion capture that integrates a body-facing monocular event camera with sparse body-worn IMUs. By combining these complementary modalities through a dedicated fusion architecture with spatiotemporal tokens and temporal cross-attention, the method addresses the limitations of RGB-based, visual-only, and IMU-only systems.

## Method / approach

A fusion architecture processes event streams and IMU measurements using dedicated encoders to convert heterogeneous data into spatiotemporal tokens, which are then aggregated via joint queries with temporal cross-attention.

## Reported contribution / result

EvEgoIMU reduces MPJPE relative to EventEgo3D++ and E-3DPSM by 8.4% and 22.1% on the EIHP-FastMotion dataset, and achieves a 49.9% MPJPE reduction over GlobalPose on the EIHP-Visibility dataset.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It presents the first human motion capture setting combining event and IMU sensing for egocentric 3D full-body pose estimation, improving robustness during fast movements, challenging illumination, and severe occlusions.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
