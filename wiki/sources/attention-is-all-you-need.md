---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Attention Is All You Need

**Authors:** Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan Gomez, Łukasz Kaiser, Illia Polosukhin
**Venue:** NeurIPS 2017
**Date:** 2017
**Org:** [[Google Brain]] / Google Research

## Summary

Introduced the **Transformer** — a sequence transduction architecture based entirely on [[Self-Attention]], dispensing with recurrence and convolutions. Became the foundation for all modern large language models.

## Key Contributions

- **Transformer architecture** — encoder-decoder with stacked self-attention + feed-forward layers
- **Scaled Dot-Product Attention**: `Attention(Q,K,V) = softmax(QKᵀ/√dₖ)V`
- **Multi-Head Attention** — h parallel attention heads, jointly attending to different subspaces
- **Positional Encoding** — sinusoidal encoding to inject position information without recurrence
- **Residual connections + Layer Normalization** around each sub-layer
- Parallelizable training — O(1) sequential operations vs O(n) for RNNs

## Architecture

- Encoder: 6 stacked layers, each with Multi-Head Self-Attention + FFN
- Decoder: 6 stacked layers, with additional cross-attention over encoder output
- d_model = 512, 8 heads, d_ff = 2048

## Results

| Task | Score |
|------|-------|
| WMT14 EN→DE | 28.4 BLEU (SOTA +2) |
| WMT14 EN→FR | 41.8 BLEU (new SOTA) |

Training: 3.5 days on 8 P100 GPUs (fraction of prior SOTA cost)

## Why Self-Attention Over RNNs

- O(1) path length between any two positions (RNN: O(n)) → easier long-range dependency learning
- Fully parallelizable (RNN: sequential)
- Constant sequential operations per layer

## Limitations

- O(n²) attention complexity in sequence length — costly for very long sequences
- No inherent position bias (addressed by positional encoding, later by RoPE/ALiBi)
- Addressed by later work: Sparse Attention, Flash Attention, etc.

## Related Wiki Pages

- [[Transformer]]
- [[Self-Attention]]
- [[Google Brain]]
- [[GPT-3 (Language Models are Few-Shot Learners)]]
- [[InstructGPT (RLHF)]]
