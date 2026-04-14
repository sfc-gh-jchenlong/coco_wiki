---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Mastering the Game of Go with Deep Neural Networks and Tree Search (AlphaGo)

**Authors:** David Silver, Aja Huang, Chris J. Maddison, Arthur Guez, et al.
**Venue:** Nature, Vol. 529
**Date:** 2016
**Org:** [[DeepMind]]

> **Note:** The local PDF file for this paper appeared to contain "Playing Atari with Deep Reinforcement Learning" content instead. This entry is based on known published facts about AlphaGo (Silver et al., 2016).

## Summary

AlphaGo became the first program to defeat a professional human Go player, combining deep [[Convolutional Neural Networks]] with Monte Carlo Tree Search (MCTS) and [[Reinforcement Learning]].

## Key Contributions

- **Policy network**: CNN trained by supervised learning on expert moves, then fine-tuned by RL self-play
- **Value network**: CNN trained to predict game outcome from board position
- **MCTS guided by neural networks**: replaces hand-crafted rollout policies with learned ones
- Defeated 3-time European champion Fan Hui 5-0 (2015), then 9-dan Lee Sedol 4-1 (2016)
- Showed RL + deep learning can master tasks previously requiring human intuition

## Architecture

1. **SL Policy Network** (13-layer CNN): predicts expert moves — 57% accuracy
2. **RL Policy Network**: fine-tuned via self-play (wins 80% vs. SL policy)
3. **Value Network**: predicts win probability — trained on RL self-play games
4. **MCTS**: combines policy + value networks with tree search

## Why Go Was Hard

- Board has ~10^170 positions (chess ~10^43)
- Branching factor ~250 (chess ~35)
- No compact evaluation function exists
- Prior programs relied on handcrafted rules and shallow search

## Impact

AlphaGo demonstrated that RL + deep learning could master complex strategic reasoning. Later succeeded by AlphaGo Zero (2017) which learned from scratch without human games, and AlphaZero.

## Related Wiki Pages

- [[DeepMind]]
- [[David Silver]]
- [[Reinforcement Learning]]
- [[DQN (Playing Atari with Deep Reinforcement Learning)]]
- [[Convolutional Neural Networks]]
