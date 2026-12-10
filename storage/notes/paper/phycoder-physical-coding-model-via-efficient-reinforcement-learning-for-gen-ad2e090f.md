# Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-09T18:51:44Z
- **First seen:** 2026-12-10
- **Topic matches:** Robotics and autonomy, Computer vision and 3D perception, AI and machine learning, NLP and language models
- **Relevance score:** 8.95
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.15470v1
- **PDF:** https://arxiv.org/pdf/2612.15470v1

## Summary / source snapshot

The authors introduce Phycoder, a physical coding model designed to unify robot reasoning and physical control without relying on human demonstrations, external 3D tools, or bespoke action heads. Trained using an efficient reinforcement learning framework called SPARK, the model compiles visual inputs into 6-DoF motion chunks while maintaining a constant Markov state.

## Method / approach

The authors utilize the SPARK reinforcement learning framework to train the model directly from binary simulation rewards using state-aligned credit assignment, balanced thought-action gradients, and frontier self-replay.

## Reported contribution / result

The authors claim that Phycoder achieves 75.0% performance on LIBERO tasks using 3.1k H100 GPU-hours, and reaches 72.5% zero-shot on LIBERO-Plus while doubling initial-state robustness to 80.0%.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The authors claim this approach reduces compute requirements by over 10x and interaction rounds by 6.8x compared to existing pipelines while avoiding context overflow.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
