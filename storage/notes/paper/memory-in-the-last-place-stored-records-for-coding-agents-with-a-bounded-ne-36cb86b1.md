# Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

- **Type:** paper
- **Source:** arXiv
- **Published:** 2026-12-24T18:43:14Z
- **First seen:** 2026-12-27
- **Topic matches:** NLP and language models
- **Relevance score:** 0.95
- **Evidence:** gemini from abstract
- **Original link:** http://arxiv.org/abs/2612.41406v1
- **PDF:** https://arxiv.org/pdf/2612.41406v1

## Summary / source snapshot

This paper investigates how large language model coding agents can utilize stored records of earlier issues as memory while bounding worst-case performance harm. The authors develop a last-place memory rule using a prepaid loss account to limit potential negative impacts when retrieving unverified records.

## Method / approach

The study evaluates a last-place memory rule offline using outputs from Qwen3.5-4B and Qwen2.5-1.5B models on 274 faulty MBPP+ functions and 108 HumanEvalFix functions, testing both constructed repair records and incorrect patches.

## Reported contribution / result

The last-place memory rule yielded a net gain of 0.461 solved functions per failed one on MBPP+ with constructed records, while bounding the maximum net loss of the larger LLM to 4.0 functions across 400 replayed streams using a budget of 5.

## Limitations / evidence gaps

Not specified in source

## Why it might matter

The approach demonstrates that memory can add solutions within a preset loss limit without requiring the agent to learn which records to trust.

## Personal notes

- [ ] Read full source
- [ ] Save to reading list

> Research assistant output is not a fact-checked literature review. Verify claims in the original paper or reporting.
