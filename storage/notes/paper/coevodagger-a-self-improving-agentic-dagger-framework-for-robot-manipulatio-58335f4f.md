# CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-08T16:33:14Z
- **First seen:** 2026-12-09
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.13474v1
- **PDF:** https://arxiv.org/pdf/2612.13474v1

## Summary / source snapshot

The authors introduce CoEvoDAgger, a self-improving agentic DAgger framework designed to enhance robot manipulation without relying on online human supervision. The system co-evolves a teacher and a standalone student by utilizing a reversible exploration tree and retention-aware fine-tuning.

## Method / approach

The framework builds a reversible exploration tree where the teacher attempts repairs, fails, and backtracks, using contrasting successful and failed branches to generate reusable skills and code. It alternates takeover and reversible handback to minimize distribution mismatch, followed by agentic, retention-aware fine-tuning of the student.

## Reported contribution / result

On RoboCasa365, continual teacher evolution achieves higher correction success on transfer tasks at lower API cost than a static teacher, while the pi0.5 student improves out-of-distribution success on eight target tasks and preserves retention-task performance. In real-world tasks via digital twins, the framework improves end-to-end drawer success and grasp success over a co-trained baseline.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It offers a scalable alternative to online human supervision for addressing distribution shift and compounding errors in pretrained vision-language-action policies for robot manipulation.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
