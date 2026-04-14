---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 2
---

# RLHF (Reinforcement Learning from Human Feedback)

**RLHF** is a technique for aligning AI systems by training them to maximize human preferences expressed as reward signals, using reinforcement learning.

## Three-Stage Pipeline (InstructGPT)

**Stage 1 — Supervised Fine-Tuning (SFT)**
- Human labelers demonstrate desired outputs
- Fine-tune pretrained LLM via supervised learning

**Stage 2 — Reward Modeling (RM)**
- Collect pairwise comparisons of model outputs from human labelers
- Train a reward model to predict which outputs humans prefer

**Stage 3 — PPO Optimization**
- Fine-tune the SFT model to maximize reward from RM
- KL penalty prevents reward hacking: R = r_RM - β log(π/π_SFT)

## Why It Works

Human preferences are easier to elicit (compare two outputs) than human demonstrations (write a perfect output). Reward models capture nuanced human judgment that's hard to specify formally.

## Key Results (InstructGPT)

- 1.3B InstructGPT preferred over 175B GPT-3 by human evaluators
- Reduced hallucination rate (21% vs 41%)
- ~25% fewer toxic outputs

## Limitations

- "Reward hacking": model exploits reward model blind spots
- **Alignment tax**: RLHF degrades performance on some NLP benchmarks
- Labeler preferences ≠ universal human values
- Expensive: requires human annotation at scale

## Related Wiki Pages

- [[InstructGPT (RLHF)]]
- [[Reinforcement Learning]]
- [[GPT-3 (Language Models are Few-Shot Learners)]]
- [[OpenAI]]
