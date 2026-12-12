# OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-10
- **First seen:** 2026-12-12
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 9.0
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.16075
- **PDF:** https://arxiv.org/pdf/2612.16075

## Summary / source snapshot

The authors introduce OnCue, a deployment-time method designed to reuse a fixed whole-body humanoid policy for precision manipulation without retraining. The approach uses a causal joint-response model to subtract command-induced joint motion from feedback and incorporates a local stability screen.

## Method / approach

A causal joint-response model predicts command-induced joint motion and subtracts it from measured joint positions and velocities while leaving physical IMU feedback untouched, paired with a local stability screen.

## Reported contribution / result

OnCue enables a physical humanoid to successfully pocket 18 of 24 long cut shots using onboard sensing, completes every trial across three simulated tasks where naive overriding fails, and matches lower-body retraining performance on drawing.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

These results enable practical policy reuse for precision tasks on humanoid robots without the high costs and limitations of retraining lower bodies or learning task-specific residuals.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
