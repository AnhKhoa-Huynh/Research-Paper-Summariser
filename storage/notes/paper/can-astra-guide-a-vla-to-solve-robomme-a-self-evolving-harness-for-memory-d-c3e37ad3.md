# Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-16T15:09:25Z
- **First seen:** 2026-12-17
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, NLP and language models
- **Relevance score:** 8.55
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.26742v1
- **PDF:** https://arxiv.org/pdf/2612.26742v1

## Summary / source snapshot

The authors introduce a self-evolving harness that integrates a reasoning system with a vision-language-action model to handle memory-dependent robot manipulation. By learning from past episodes without modifying the underlying model weights, the approach balances execution autonomy with targeted supervision.

## Method / approach

Combining GPT-6 Astra with the RoboMME GroundSG VLA, where Astra reasons over task history to set subgoals, assign execution budgets, select robot-state monitors, and directly intervene when necessary while accumulating experience across episodes starting from subtask-duration priors.

## Reported contribution / result

Across 800 evaluation episodes covering 16 RoboMME tasks, the harness achieves a 97.1 percent success rate while executing 54.9 percent of control steps without additional review.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The results demonstrate that high task success can coexist with a reduced frequency of supervision, highlighting the potential of experience-guided coordination between high-level reasoning and low-level robot control.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
