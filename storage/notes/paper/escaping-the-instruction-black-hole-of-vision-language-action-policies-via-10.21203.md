# Escaping the instruction black hole of vision-language-action policies via optimal-transport wormholes

- **Type:** paper
- **Source:** OpenAlex
- **Published:** 2026-12-25
- **First seen:** 2026-12-26
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 6.4
- **Evidence:** gemini from abstract
- **Original link:** https://doi.org/10.21203/rs.3.rs-11669963/v1
- **PDF:** Not supplied

## Summary / source snapshot

The authors identify the instruction black hole in vision-language-action policies, where newly provided instructions are ignored during execution after the model commits to a task. To address this limitation of static imitation, they introduce Wormhole, a training-free plug-in that utilizes optimal transport and rate-limited traversal to transition the robot to a state appropriate for the new task.

## Method / approach

Optimal transport selects an approach-phase state associated with the new task, a rate-limited traversal moves the robot to that state, and the unmodified vision-language-action policy then resumes execution.

## Reported contribution / result

On the LIBERO benchmark, Wormhole increases the committed-switch success rate of the π0 and π0.5 models from a maximum of 1.2 percent to 93.1 percent, achieving results that match or exceed scripted retreat-and-restart while producing one fifth of the action discontinuity.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables vision-language-action policies to adapt to mid-execution instruction changes without requiring retraining or suffering from the instruction black hole.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
