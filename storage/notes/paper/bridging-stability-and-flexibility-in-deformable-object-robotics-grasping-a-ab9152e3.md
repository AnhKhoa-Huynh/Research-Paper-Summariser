# Bridging Stability and Flexibility in Deformable Object Robotics Grasping across FEM, SPH and Spring-Regularized SPH Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-11-27T16:51:25Z
- **First seen:** 2026-11-30
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2611.37740v1
- **PDF:** https://arxiv.org/pdf/2611.37740v1

## Summary / source snapshot

This paper investigates how to balance stability and flexibility in deformable object grasping simulations by evaluating three distinct modeling techniques. The authors find that combining smoothed particle hydrodynamics with a sparse mass-spring network improves cohesion and grasp stability while retaining mesh-free advantages.

## Method / approach

The authors compare three approaches: Finite Element Method using DefGraspSim, standard Smoothed Particle Hydrodynamics via PySPH and Taichi, and a spring-regularized SPH variant that overlays a sparse mass-spring network on particles.

## Reported contribution / result

The proposed SPH+MSM model substantially improves cohesion and expands the range of stable grasps compared to baseline SPH, while FEM proves most reliable in mid-range material regimes but struggles with extreme stiffness and near-incompressibility.

## Limitations / evidence gaps

The SPH+MSM model requires additional hyperparameter calibration, baseline SPH often fails to maintain stable load-bearing contact, and FEM struggles at extreme stiffness and near-incompressibility.

## Why it might matter

This work positions the spring-regularized SPH model as a practical middle ground between FEM robustness and mesh-free particle flexibility for simulating the robotic grasping of deformable objects.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
