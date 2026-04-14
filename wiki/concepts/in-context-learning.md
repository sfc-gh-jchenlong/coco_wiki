---
tags: [concept, paradigm]
date_updated: 2026-04-14
source_count: 2
---

# In-Context Learning / Scaling Laws

## In-Context Learning

**In-context learning (ICL)** is the ability of large language models to perform new tasks by conditioning on examples provided in the prompt, without updating model weights.

### Definition (from GPT-3 paper)

- **Zero-shot**: only a task description, no examples
- **One-shot**: one demonstration + description
- **Few-shot**: K demonstrations (K ≈ 10-100, limited by context window)

### Why It Emerges

ICL appears to emerge from large-scale pre-training on diverse data. The model develops broad pattern-recognition abilities that can be rapidly activated by in-context examples. Whether this is "learning" or "retrieval" remains an open research question.

### Limitations

- Performance degrades with complex reasoning chains (without CoT)
- Still significantly below fine-tuned SOTA on many tasks
- Sensitive to prompt format, example order, and wording

## Scaling Laws

**Scaling laws** describe predictable power-law relationships between model performance and scale (parameters, data, compute):

```
L ∝ N^(-α_N) ∝ D^(-α_D) ∝ C^(-α_C)
```

Key finding (Kaplan et al. 2020, Hoffmann/Chinchilla 2022):
- Performance improves smoothly and predictably with scale
- Optimal training: scale data proportionally to parameters
- Emergent capabilities appear at certain scale thresholds

## Impact

Scaling laws provided the scientific justification for building ever-larger models (GPT-3 → GPT-4 → frontier models), making scale the dominant research strategy in AI 2020-present.

## Related Wiki Pages

- [[GPT-3 (Language Models are Few-Shot Learners)]]
- [[InstructGPT (RLHF)]]
- [[Transformer]]
