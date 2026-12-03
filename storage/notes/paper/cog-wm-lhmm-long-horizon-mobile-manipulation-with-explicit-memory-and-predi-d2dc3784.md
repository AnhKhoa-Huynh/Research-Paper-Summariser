# Cog-WM LHMM: Long-Horizon Mobile Manipulation with Explicit Memory and Predictive Supervision

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-02T15:31:56Z
- **First seen:** 2026-12-03
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.04008v1
- **PDF:** https://arxiv.org/pdf/2612.04008v1

## Summary / source snapshot

The authors introduce Cog-WM LHMM, a framework designed for long-horizon mobile manipulation that links a language-model planner with an executor, tools, and explicit memory. They evaluate different configurations across multiple test settings to measure success rates and performance changes under varying conditions.

## Method / approach

The approach connects an XR1 executor to a language-model planner, observation and motion tools, and explicit memory interfaces featuring budgeted reads and validity rules. It also employs one-epoch XR1 supervised fine-tuning and future-all teacher-feature supervision.

## Reported contribution / result

An archived RoboCasa365 deployment reaches a 70.60% success rate, while another configuration achieves 65.00%. Future-all supervision yields mixed success-rate changes across training scales, showing positive shifts in some scene splits and negligible or negative shifts with the full Human300 corpus.

## Limitations / evidence gaps

Individual task-performance benefits for modular memory interfaces and a development-time recursive self-improvement controller remain unmeasured.

## Why it might matter

The framework provides structured components for managing long-horizon mobile manipulation tasks, combining memory design, planning, and supervision to assess performance trade-offs.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
