# Principal Policy Refinement

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-09
- **First seen:** 2026-12-11
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 3.9
- **Evidence:** gemini from abstract
- **Original link:** https://arxiv.org/abs/2612.14365
- **PDF:** https://arxiv.org/pdf/2612.14365

## Summary / source snapshot

The authors propose Principal Policy Refinement to improve specific behavioral qualities of pretrained robot policies while maintaining other useful features. The approach uses a scaled action correction field derived from the policy-to-value sensitivity operator to balance improvement against intervention limits at deployment time.

## Method / approach

The authors use a scaled action correction field as a residual policy, choosing the principal right singular function of the policy-to-value sensitivity operator as the correction field, and develop a data-driven method to approximate this direction from nominal-policy rollouts.

## Reported contribution / result

The learned refinements yield meaningful behavioral improvements while largely preserving the original behavior in simulation and hardware experiments involving humanoid control and dexterous manipulation.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It allows users to explore the tradeoff between policy improvement and intervention magnitude at deployment time without requiring heavy retraining.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
