# FoCo-WAM: Force-Enhanced Counterfactual World Action Models for LLM-Based Robot Agents

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-21T14:29:00Z
- **First seen:** 2026-12-22
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 9.05
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.34891v1
- **PDF:** https://arxiv.org/pdf/2612.34891v1

## Summary / source snapshot

The authors introduce FoCo-WAM, a force-enhanced counterfactual world action model that provides large language model-based robot agents with physical foresight before action execution. The method predicts changes in contact forces and physical outcomes for proposed motions to help planners refine actions and avoid failures.

## Method / approach

The approach pre-trains visuo-tactile priors on 1,000 hours of human demonstrations and transfers them into a task-agnostic dual-arm model trained with scale-normalized objectives. At inference, it evaluates local action perturbations at low latency, calibrates force scale online, and applies uncertainty gating to regulate counterfactual guidance.

## Reported contribution / result

Equipped with FoCo-WAM, an LLM agent increases average stage progress in RoboDojo from 20.8 (vision alone) and 24.1 (reactive force feedback) to 42.2 out of 100, and raises physical dual-arm robot task success from 30% to 70%.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It equips LLM-based robot planners with physical foresight to anticipate contact forces and failure modes before executing fine-grained manipulation tasks.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
