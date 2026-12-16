# Collective Robot Learning through Shared Motor Experience

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-14T16:37:37Z
- **First seen:** 2026-12-16
- **Topic matches:** Dexterous manipulation and embodied AI, Robotics and autonomy
- **Relevance score:** 10.45
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.22644v1
- **PDF:** https://arxiv.org/pdf/2612.22644v1

## Summary / source snapshot

The authors investigate how heterogeneous robot clients can perform effective federated learning without sharing raw camera images. They propose federated co-training using image-free motor experience, consisting of encoded instructions, states, and actions, to supervise unobserved tasks and reduce aggregation interference.

## Method / approach

The authors use a controlled modality-ablation probe and federated co-training, where each client trains jointly on local demonstrations and shared peer data, updates only the action module on peer experience, and weights senders by trajectory consistency.

## Reported contribution / result

Evaluations with specific models across LIBERO, RoboCasa365, and real-world experiments consistently outperform FedAvg and common federated learning drift-mitigation algorithms.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

It enables effective federated learning across heterogeneous robot clients while avoiding the transmission and storage costs or privacy issues associated with centralizing raw multi-view camera videos.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
