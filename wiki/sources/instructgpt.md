---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Training Language Models to Follow Instructions with Human Feedback (InstructGPT)

**Authors:** Long Ouyang, Jeff Wu, Xu Jiang, Diogo Almeida, Carroll Wainwright, et al.
**Venue:** NeurIPS 2022
**Date:** 2022
**Org:** [[OpenAI]]

## Summary

Introduced **InstructGPT** — fine-tuning [[GPT-3 (Language Models are Few-Shot Learners)]] with **Reinforcement Learning from Human Feedback (RLHF)** to align LLMs with human intent. A 1.3B InstructGPT was preferred by labelers over 175B GPT-3.

## Key Contributions

- **RLHF pipeline** for aligning LLMs — three-stage process
- Showed alignment is orthogonal to scale: 1.3B aligned model preferred over 175B base model
- Reduced hallucination rate: 21% vs 41% for GPT-3 on closed-domain tasks
- ~25% fewer toxic outputs than GPT-3 when prompted to be respectful
- Demonstrated that instruction-following generalizes outside RLHF training distribution

## RLHF Three-Stage Pipeline

**Step 1: Supervised Fine-Tuning (SFT)**
- Human labelers write demonstration outputs for prompts
- Fine-tune GPT-3 via supervised learning

**Step 2: Reward Model (RM) Training**
- Collect human rankings of multiple model outputs
- Train RM to predict human-preferred output

**Step 3: PPO Optimization**
- Fine-tune SFT model to maximize RM reward using PPO
- Add KL penalty to prevent reward hacking: PPO-ptx = PPO + pretraining mix

## Results

| Model | Win Rate vs SFT 175B |
|-------|---------------------|
| 175B GPT-3 | ~50% |
| 1.3B InstructGPT (PPO-ptx) | ~57% |
| 175B InstructGPT (PPO-ptx) | ~85% |

## Key Concept: Alignment Tax

Fine-tuning for human preference causes regressions on some NLP benchmarks (SQuAD, WMT, etc.). Mixing PPO with pretraining log-likelihood (PPO-ptx) largely mitigates this.

## Limitations

- "Alignment" reflects labeler preferences, not universal human values
- Labeler diversity limited — doesn't represent all user groups
- Still makes simple mistakes (hallucination, following false premises)
- RLHF is expensive and unstable to train

## Related Wiki Pages

- [[OpenAI]]
- [[GPT-3 (Language Models are Few-Shot Learners)]]
- [[RLHF]]
- [[Transformer]]
- [[DQN (Playing Atari with Deep Reinforcement Learning)]]
- [[Learning Machines]]
