# Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-10T11:42:27Z
- **First seen:** 2026-12-12
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.7
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.16584v1
- **PDF:** https://arxiv.org/pdf/2612.16584v1

## Summary / source snapshot

The authors propose Asynchronous Sim-Real Co-training, a framework designed to facilitate continuous online policy fine-tuning using limited physical robot hardware. The approach uses decoupled asynchronous data collection, availability-aware sampling, and specialized optimization to integrate simulation and physical rollouts.

## Method / approach

A three-stage pipeline consisting of asynchronous collection to decouple rollouts from optimization, availability-aware sampling with latest-first eviction to manage the real-data fraction, and decoupled PPO optimization that accounts for policy lag.

## Reported contribution / result

The authors claim that the proposed framework achieves high final success across three physical manipulation tasks, outperforms real-only, static, and off-policy baselines, executes tasks faster and more consistently, and accelerates wall-clock policy improvement.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It addresses the challenges of online robot policy improvement when only a single physical robot and parallel simulations are available.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
