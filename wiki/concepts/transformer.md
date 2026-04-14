---
tags: [concept, architecture]
date_updated: 2026-04-14
source_count: 4
---

# Transformer

The **Transformer** is a neural network architecture introduced in [[Attention Is All You Need]] (Vaswani et al., 2017) that relies entirely on [[Self-Attention]] mechanisms. It has become the dominant architecture for language modeling, and increasingly for vision and multi-modal tasks.

## Core Architecture

- **Encoder**: stack of N=6 layers, each with multi-head self-attention + position-wise FFN + residual connections + layer norm
- **Decoder**: same, plus cross-attention over encoder output + causal masking
- **Positional Encoding**: sinusoidal (or learned) to inject position info
- **Embedding dimension**: d_model = 512; 8 attention heads

## Attention

```
Attention(Q, K, V) = softmax(QKᵀ / √dₖ) V
```

Multi-Head: h parallel attention heads, outputs concatenated and projected.

## Why Transformers Won

| Property | Transformer | RNN | CNN |
|----------|-------------|-----|-----|
| Max path length | O(1) | O(n) | O(log n) |
| Sequential ops | O(1) | O(n) | O(1) |
| Parallelism | Full | None | Full |
| Global context | Yes | Fades | Limited |

## Descendants

- **GPT series**: decoder-only, autoregressive — [[GPT-3 (Language Models are Few-Shot Learners)]]
- **BERT**: encoder-only, masked LM
- **T5, PaLM, Gemini, Claude, GPT-4**: scaled Transformers

## Related Wiki Pages

- [[Attention Is All You Need]]
- [[Self-Attention]]
- [[GPT-3 (Language Models are Few-Shot Learners)]]
- [[InstructGPT (RLHF)]]
- [[Residual Connections]]
