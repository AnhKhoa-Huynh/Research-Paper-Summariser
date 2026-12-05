# TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-03
- **First seen:** 2026-12-05
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 6.4
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.04906
- **PDF:** https://arxiv.org/pdf/2612.04906

## Summary / source snapshot

The authors introduce TachinPose-VET, an egocentric 3D hand tracking framework that combines stereo vision, wrist-local electromagnetic sensing, and full-hand tactile signals under motion capture supervision. They evaluate various modality configurations to address limitations in tracking accuracy caused by sensing gloves altering the visual appearance of bare hands.

## Method / approach

Fusing stereo vision with wrist-local electromagnetic sensing and full-hand tactile signals from TachinGlove_Pro-E gloves under optical motion capture supervision, and evaluating four modality configurations using a session-disjoint split on a dataset of 161 synchronized sessions.

## Reported contribution / result

Compared to the stereo visual baseline, the full model reduces Procrustes-aligned mean per-joint position error by 27.47%, wrist-relative MPJPE by 14.04%, and camera-space absolute MPJPE by 4.63%, with electromagnetic observations providing most of the articulation improvement and tactile signals adding further gains.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

Provides improved egocentric 3D hand tracking and contact information, which is critical for training robot foundation models.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
