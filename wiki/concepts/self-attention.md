---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 2
---

# Self-Attention

**Self-attention** (intra-attention) is a mechanism where a sequence attends to itself to compute representations, enabling each position to gather information from all other positions in a single step.

## Formal Definition

Given a sequence of embeddings, compute query Q, key K, value V matrices:

```
Attention(Q, K, V) = softmax(QKᵀ / √dₖ) V
```

- **Query**: what the current position is looking for
- **Key**: what each position offers to be matched against
- **Value**: what each position contributes if matched

## Multi-Head Attention

Run h attention heads in parallel with different linear projections, then concatenate:

```
MultiHead(Q, K, V) = Concat(head₁, ..., headₕ) Wᴼ
where headᵢ = Attention(Q Wᵢᴼ, K Wᵢᴷ, V Wᵢᵛ)
```

## Key Properties

- **Global receptive field**: any position attends any other in one operation
- **Permutation equivariant**: no inherent position bias (handled by [[Positional Encoding]])
- **O(n²) complexity** in sequence length — main scaling bottleneck

## Variants

- **Causal/Masked self-attention**: future positions masked (used in GPT-style decoders)
- **Cross-attention**: Q from one sequence, K/V from another (encoder-decoder)
- **Sparse attention**: restrict attention to local windows or learned patterns

## Related Wiki Pages

- [[Transformer]]
- [[Attention Is All You Need]]
- [[GPT-3 (Language Models are Few-Shot Learners)]]
