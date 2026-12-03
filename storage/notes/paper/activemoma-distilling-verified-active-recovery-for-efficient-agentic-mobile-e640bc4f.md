# ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-02T12:26:21Z
- **First seen:** 2026-12-03
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.7
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.03729v1
- **PDF:** https://arxiv.org/pdf/2612.03729v1

## Summary / source snapshot

The authors propose ActiveMoMa, a framework designed to improve the active recovery capabilities of distilled vision-language agents in mobile manipulation. By decoupling recovery proposal from verification using executed outcomes, the student model learns when to retry and when to replan.

## Method / approach

The framework executes candidates from the teacher, the student, and a parameter grid from saved states of student failures to supervise retry-or-replan decisions, skill parameterization, and replan targets.

## Reported contribution / result

On BEHAVIOR-1K, ActiveMoMa replans at 54 percent of unrecoverable failures and 13 percent of recoverable ones, attains 72.4 percent on unseen instances of six household tasks, decides over 8 times faster than its teacher, and wastes about 40 percent fewer calls after failures.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The study demonstrates that executed outcomes supervise recovery more effectively than relying on a stronger model's untested judgment, enabling efficient local deployment on real robots.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
