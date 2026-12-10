# Unified Grasp Planning: Feasibility-Aware Refinement for Dexterous Grasping

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-09T09:11:33Z
- **First seen:** 2026-12-10
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 8.1
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.14616v1
- **PDF:** https://arxiv.org/pdf/2612.14616v1

## Summary / source snapshot

The authors propose Unified Grasp Planning to refine dexterous hand and manipulator configurations while accounting for robot and scene constraints. They evaluate the approach through acceptance checks, simulation, and hardware transfers across household objects.

## Method / approach

The method builds upon DexGraspNet hand-object energies to refine final hand and manipulator configurations under robot and scene constraints, and it is evaluated using five-gate acceptance, simulated lifting, and conditional hardware transfer.

## Reported contribution / result

The authors report that Unified Grasp Planning achieves 626 out of 1,150 simulated lifts compared to 494 out of 1,150 for DexGraspNet, and achieves 21 out of 25 successes in hardware testing compared to 18 out of 25 for DexGraspNet.

## Limitations / evidence gaps

The pipeline-level results do not isolate the effect of refinement from execution control, and endpoint feasibility does not guarantee successful lifting.

## Why it might matter

It demonstrates an approach to improve dexterous grasping success rates for mounted manipulators operating under environmental constraints.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
