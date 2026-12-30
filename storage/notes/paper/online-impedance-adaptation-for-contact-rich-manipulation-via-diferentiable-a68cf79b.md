# Online Impedance Adaptation for Contact-Rich Manipulation via Diferentiable Reward Gradients

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-29T08:18:56Z
- **First seen:** 2026-12-30
- **Topic matches:** Human–robot interaction, Dexterous manipulation and embodied AI, AI and machine learning
- **Relevance score:** 12.9
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.46176v1
- **PDF:** https://arxiv.org/pdf/2612.46176v1

## Summary / source snapshot

The paper presents an online impedance adaptation method for contact-rich manipulation using a frozen surrogate reward model and analytic gradients. The approach updates stiffness and damping gains efficiently within a limited budget of physical trials to handle nonlinear and hysteretic tool dynamics.

## Method / approach

A compact frozen surrogate reward model evaluates tactile states and gain candidates, while trust-region steps along analytic gradients update the gains at each stroke boundary using a warm-start approach.

## Reported contribution / result

The bounded local gradient update maintains safe peak normal forces on high-friction surfaces and recovers compliance on unseen surfaces within roughly six strokes, achieving performance and safety comparable to trust-region Bayesian optimization at a much lower computational cost.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables efficient and safe online impedance tuning for contact-rich manipulation tasks with compliant tools while avoiding the high computational costs and out-of-distribution extremes associated with standard reinforcement learning and Bayesian optimization.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
