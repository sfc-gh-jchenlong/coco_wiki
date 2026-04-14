---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Playing Atari with Deep Reinforcement Learning (DQN)

**Authors:** Volodymyr Mnih, Koray Kavukcuoglu, David Silver, Alex Graves, Ioannis Antonoglou, Daan Wierstra, Martin Riedmiller
**Venue:** NeurIPS Deep Learning Workshop 2013 (published); Nature 2015 (extended)
**Date:** 2013
**Org:** [[DeepMind]]

## Summary

Introduced **Deep Q-Network (DQN)** — the first deep learning model to successfully learn control policies directly from raw pixel input using reinforcement learning, demonstrating human-level play on multiple Atari games.

## Key Contributions

- **End-to-end RL from raw pixels**: CNN takes game frames → outputs Q-values for all actions
- **Experience Replay**: store transitions (s,a,r,s'), sample random minibatches → breaks correlations, improves data efficiency
- **Target Network**: fixed separate network for computing targets → stabilizes training
- Single architecture + hyperparameters across 7 games — no game-specific tuning
- Outperformed all prior RL algorithms on 6/7 games; surpassed human experts on 3

## Core Algorithm (Deep Q-Learning)

1. Store experience (φ_t, a_t, r_t, φ_{t+1}) in replay memory D
2. Sample random minibatch from D
3. Compute target: y_j = r_j + γ max_{a'} Q(φ_{j+1}, a'; θ⁻)
4. Update: minimize (y_j - Q(φ_j, a_j; θ))²

## Why Experience Replay Matters

- Breaks temporal correlations between consecutive samples
- Averages behavior distribution over many past states
- Each transition used in multiple weight updates → data efficiency

## Limitations

- Overestimates Q-values (addressed by Double DQN)
- Uniform sampling ignores transition importance (addressed by Prioritized Experience Replay)
- Struggles with very sparse rewards and long-horizon tasks

## Legacy

DQN launched the field of deep reinforcement learning and directly inspired [[AlphaGo]], AlphaZero, and modern RL research.

## Related Wiki Pages

- [[DeepMind]]
- [[David Silver]]
- [[Reinforcement Learning]]
- [[AlphaGo]]
- [[Convolutional Neural Networks]]
