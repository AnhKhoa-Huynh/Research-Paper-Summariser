# Live Imitation: Robot Learning in Minutes

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-10
- **First seen:** 2026-12-12
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy, AI and machine learning
- **Relevance score:** 9.95
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.16126
- **PDF:** https://arxiv.org/pdf/2612.16126

## Summary / source snapshot

The authors propose a live imitation algorithm that updates robot manipulation policies concurrently with human intervention collection to improve learning speed. By starting from a randomly initialized policy and deploying weights continuously, the approach enables rapid policy improvement on real-world tasks.

## Method / approach

The method performs gradient steps concurrently with human intervention collection and deploys the latest weights at every policy query, even mid-episode, starting from a randomly initialized policy and optionally seeding residual reinforcement learning.

## Reported contribution / result

Across nine real-world bimanual tasks, the approach achieves 88 to 100 percent success on seven tasks in 17 to 40 minutes and 63 to 69 percent on the two hardest tasks within an hour, outperforming prior human-in-the-loop imitation and reinforcement learning methods.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It demonstrates that updating policies as quickly as possible without offline demonstration collection or pretraining can significantly improve both time and sample efficiency for robot learning.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
