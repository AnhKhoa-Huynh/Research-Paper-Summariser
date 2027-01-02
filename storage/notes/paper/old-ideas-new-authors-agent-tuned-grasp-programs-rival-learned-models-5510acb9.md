# Old Ideas, New Authors: Agent-Tuned Grasp Programs Rival Learned Models

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-31T15:24:29Z
- **First seen:** 2027-01-02
- **Topic matches:** Robotics and autonomy, AI and machine learning
- **Relevance score:** 3.3
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.50692v1
- **PDF:** https://arxiv.org/pdf/2612.50692v1

## Summary / source snapshot

The authors investigate whether the dominance of learning-based grasp generation over geometry-based methods stems from inherent superiority or merely a historical lack of engineering effort, which coding agents can now address. By treating heuristic code as a search space and utilizing a coding agent as an optimizer, they develop agent-written programs that rival or exceed current learned state-of-the-art models in grasping and shape decomposition tasks.

## Method / approach

Treating heuristic code as the search space and a coding agent as the optimizer, the authors generated a grasp program (GraspProg) that fits superquadric parts to an object point cloud and ranks antipodal grasps on them, as well as a superquadric decomposition program (SuperQProg).

## Reported contribution / result

GraspProg matches or exceeds the learned state-of-the-art GraspGen on validation objects, ACRONYM, and FetchBench, performs equally to GraspGen-X on a real robot, and SuperQProg achieves higher decomposition accuracy than SuperFlex.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The authors claim their results show that agent-written programs now constitute a strong baseline that learned methods must surpass.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
