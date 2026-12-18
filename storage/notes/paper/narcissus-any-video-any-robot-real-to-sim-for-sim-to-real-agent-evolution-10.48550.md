# Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-16
- **First seen:** 2026-12-18
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 9.25
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.26114
- **PDF:** https://arxiv.org/pdf/2612.26114

## Summary / source snapshot

The authors introduce Narcissus, an open-source real-to-sim framework designed to support sim-to-real agent evolution across various robot types and video inputs. The system decouples fast physics from offline camera optics, unifies multiple physical materials in a friction solver, and integrates calibration features to refine digital twins.

## Method / approach

Using ordinary robot video and known robot geometry, the framework decouples fast physics from offline path-traced camera optics, uses a weld-free friction solver to unify rigid bodies with elastic plush, cables, and thin sheets, and incorporates a configurable hardware stress suite alongside autonomous recovery with real-feedback calibration.

## Reported contribution / result

Narcissus builds faithful twins where vision-language judges classify real and rendered frames near chance, an unmodified policy runs zero-shot, a coding agent passes checks the base model fails, and calibration on a single physical mosaic transfers unmodified to five unseen layouts without safety halts or human resets.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables embodied agents to practice under realistic hardware quirks, deploy to physical hardware, and utilize real logs to refine the digital twin, overcoming the failure of zero-shot and one-shot real-to-sim baselines on hardware.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
