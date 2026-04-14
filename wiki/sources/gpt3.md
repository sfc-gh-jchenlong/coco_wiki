---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Language Models are Few-Shot Learners (GPT-3)

**Authors:** Tom Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, et al. (OpenAI)
**Venue:** NeurIPS 2020
**Date:** 2020
**Org:** [[OpenAI]]

## Summary

Introduced **GPT-3** — a 175B parameter autoregressive language model demonstrating that scale alone enables strong few-shot task performance without fine-tuning, via **in-context learning**.

## Key Contributions

- GPT-3: 175B parameters, 10× larger than any prior non-sparse LM
- **In-context learning**: task specified via examples in the prompt, no weight updates
- Zero-shot, one-shot, few-shot performance often competitive with fine-tuned models
- Demonstrated **scaling laws**: performance improves smoothly and predictably with model size
- Generated news articles indistinguishable from human-written text by evaluators

## In-Context Learning Paradigm

| Setting | Demonstrations | Weight Updates |
|---------|---------------|----------------|
| Zero-shot | 0 | No |
| One-shot | 1 | No |
| Few-shot | K (10-100) | No |
| Fine-tuning | Thousands | Yes |

## Results

- CoQA zero-shot: 81.5 F1 (vs 86 SOTA fine-tuned)
- TriviaQA few-shot: 71.2% (SOTA closed-book)
- Arithmetic, word scrambling, novel word use — emergent capabilities

## Key Finding: Scaling

> Larger models make increasingly efficient use of in-context information. Few-shot performance improves more rapidly than zero-shot with scale.

## Limitations

- In-context performance still below fine-tuned SOTA on many tasks
- No explicit weight updates → poor at tasks requiring precise recall
- Data contamination risk (train set may include test benchmarks)
- Not instruction-following by default → addressed by [[InstructGPT (RLHF)]]
- High compute cost, closed source at release

## Related Wiki Pages

- [[OpenAI]]
- [[Transformer]]
- [[Scaling Laws]]
- [[InstructGPT (RLHF)]]
- [[In-Context Learning]]
- [[Word2Vec]]
