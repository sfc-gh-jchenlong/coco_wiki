---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Efficient Estimation of Word Representations in Vector Space (Word2Vec)

**Authors:** Tomas Mikolov, Kai Chen, Greg Corrado, Jeffrey Dean
**Venue:** ICLR 2013 (arXiv)
**Date:** 2013
**Org:** Google

## Summary

Introduced **Word2Vec** — two architectures (CBOW and Skip-gram) for learning dense word vector representations from large corpora efficiently, capturing semantic and syntactic regularities as linear vector operations.

## Key Contributions

- **CBOW** (Continuous Bag-of-Words): predict center word from context words
- **Skip-gram**: predict surrounding words given center word
- Word vectors encode semantic relationships as vector arithmetic: `king - man + woman ≈ queen`
- Highly efficient: learn from 1.6 billion words in < 1 day
- Hierarchical softmax + negative sampling for computational efficiency

## Key Finding

Word analogies solvable by vector arithmetic:
- Syntactic: big → bigger :: small → smaller
- Semantic: France → Paris :: Germany → Berlin

## Why It Mattered

Before Word2Vec, words were treated as atomic indices (one-hot). Word2Vec showed dense distributed representations capture meaning, enabling transfer across NLP tasks. It directly preceded BERT, GPT, and modern LLM embedding layers.

## Architecture Comparison

| Model | Complexity per example |
|-------|----------------------|
| NNLM | N×D + N×D×H + H×V |
| CBOW | N×D + D×log₂(V) |
| Skip-gram | C×(D + D×log₂(V)) |

## Limitations

- Context-independent embeddings — same vector for "bank" regardless of meaning
- Addressed by [[ELMo]], [[BERT]], and contextual embeddings from [[Transformer]] models

## Related Wiki Pages

- [[Transformer]]
- [[Word Embeddings]]
- [[Self-Attention]]
- [[GPT-3 (Language Models are Few-Shot Learners)]]
