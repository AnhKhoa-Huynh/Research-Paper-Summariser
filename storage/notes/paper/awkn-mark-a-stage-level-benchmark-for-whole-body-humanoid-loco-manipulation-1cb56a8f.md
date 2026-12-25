# AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T16:24:52Z
- **First seen:** 2026-12-25
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.7
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.41209v1
- **PDF:** https://arxiv.org/pdf/2612.41209v1

## Summary / source snapshot

The authors introduce AWKN-Mark, a diagnostic simulation benchmark designed to evaluate whole-body humanoid loco-manipulation using the EngineAI T800 Pro. The framework features multi-stage tasks and automated stage progression to provide fine-grained performance insights and real-to-sim validation.

## Method / approach

The benchmark includes 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations evaluated automatically through physical criteria. The authors tested six methods across 4,320 simulation trials and conducted a zero-shot real-to-sim evaluation of Awaken-HI and GR00T N1.7 after calibrating the simulator against real-world measurements.

## Reported contribution / result

Mean stage scores revealed performance differences between methods that had identical whole-task success rates, and simulation successfully preserved the real-world ranking of the tested policies across four tasks.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

AWKN-Mark enables researchers to evaluate humanoid loco-manipulation at scale, identify specific skill deficiencies, and screen policies prior to real-world deployment.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
