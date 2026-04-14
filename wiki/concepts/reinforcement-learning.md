---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 3
---

# Reinforcement Learning (Deep RL)

**Reinforcement Learning (RL)** is a paradigm where an agent learns to take actions in an environment to maximize cumulative reward, without labeled examples.

## Core Formulation

- **State** s, **Action** a, **Reward** r, **Transition** s' ~ P(s'|s,a)
- **Policy** π(a|s): agent's behavior
- **Value function** Q*(s,a) = max_π E[Σ γᵗ rₜ | s₀=s, a₀=a]
- **Bellman equation**: Q*(s,a) = E[r + γ max_{a'} Q*(s',a')]

## Deep RL

Combines RL with deep neural networks to handle high-dimensional state spaces (raw pixels, etc.)

## Key Innovations in This Wiki

| Innovation | Source | Contribution |
|-----------|--------|-------------|
| Experience Replay | [[DQN (Playing Atari)]] | Break correlations, reuse transitions |
| CNN Q-function | [[DQN (Playing Atari)]] | Raw pixel → Q-value |
| Policy/Value Networks | [[AlphaGo]] | Neural guided MCTS |
| PPO | [[InstructGPT (RLHF)]] | Stable policy gradient for alignment |

## RLHF

A key application: using human feedback as reward signal to align LLMs. See [[InstructGPT (RLHF)]].

## Related Wiki Pages

- [[DQN (Playing Atari with Deep Reinforcement Learning)]]
- [[AlphaGo (Mastering Go)]]
- [[InstructGPT (RLHF)]]
- [[RLHF]]
- [[DeepMind]]
