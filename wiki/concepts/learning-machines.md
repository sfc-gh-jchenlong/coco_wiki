---
tags: [concept]
date_updated: 2026-04-14
source_count: 1
---

# Learning Machines

**Origin:** [[Alan Turing]], [[Computing Machinery and Intelligence]] (1950)

## Definition

Turing's term for machines that improve their behavior through experience rather than explicit programming. The core idea: build a "child machine" with minimal initial structure, then train it — rather than trying to hard-code adult-level intelligence.

## Turing's Proposal

> "Instead of trying to produce a programme to simulate the adult mind, why not rather try to produce one which simulates the child's? If this were then subjected to an appropriate course of education one would obtain the adult brain."

### Child Machine Analogy to Evolution

| Evolution | Child Machine |
|-----------|--------------|
| Hereditary material | Structure of the child machine |
| Mutation | Changes to the machine |
| Natural selection | Judgment of the experimenter |

## Core Mechanisms Described

- **Reward/punishment signals** — machine learns to repeat rewarded behaviors, avoid punished ones (anticipates reinforcement learning)
- **Random element** — stochastic search for good behaviors; analogous to genetic mutation
- **Unemotional channels** — symbolic language for richer instruction beyond reward/punishment alone (anticipates supervised learning)
- **Supercriticality** — analogy to nuclear reaction: can a mind (or machine) amplify an idea into a full theory?

## Key Insight

A learning machine's teacher may be "largely ignorant of what is going on inside" — the machine's internal behavior becomes opaque. This directly anticipates the **interpretability problem** in modern deep learning.

## Connection to Modern AI

| Turing's Concept (1950) | Modern Equivalent |
|------------------------|-------------------|
| Child machine | Randomly initialized neural network |
| Reward/punishment | Reinforcement learning (RLHF) |
| Education process | Pre-training + fine-tuning |
| Supercriticality | Emergent capabilities in LLMs |
| Opaque teacher ignorance | Interpretability / black-box problem |

## Open Questions

- At what point does a learning machine acquire genuine understanding vs. mimicry?
- Is the "child machine" framing still the right one, or has scale changed the paradigm?

## Related Wiki Pages

- [[Alan Turing]]
- [[Computing Machinery and Intelligence]]
- [[Turing Test]]
- [[Machine Intelligence]]
