# Parvulus: A 10M-Scale World Action Model for Robot Manipulation

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-11-27T18:24:59Z
- **First seen:** 2026-11-30
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.2
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2611.37870v1
- **PDF:** https://arxiv.org/pdf/2611.37870v1

## Summary / source snapshot

The authors introduce a 9.9M parameter robot manipulation model called Parvulus, which uses latent physical grounding to improve policy efficiency. By employing auxiliary generative decoders during training that detach at inference, the model achieves high success rates while operating at high speeds.

## Method / approach

Trained from scratch on the LIBERO corpus using auxiliary generative decoders that ground representations in spatial geometry and dynamics during training and detach entirely at inference.

## Reported contribution / result

Parvulus achieves a 90-92 percent success rate while operating at over 100 Hz with less than 10 ms of latency, matching models over 100 times larger.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It advances the Pareto frontier of parameter efficiency among language-conditioned policies by matching much larger models with significantly fewer parameters.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
