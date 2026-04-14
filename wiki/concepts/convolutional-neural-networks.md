---
tags: [concept, architecture]
date_updated: 2026-04-14
source_count: 3
---

# Convolutional Neural Networks (CNNs)

**Convolutional Neural Networks** are a class of neural network architecture that exploits spatial locality and translation invariance via shared-weight convolution filters. Dominated computer vision from ~2012 to ~2020.

## Key Properties

- **Local connectivity**: each neuron connects to a small local region (receptive field)
- **Weight sharing**: same filter applied across all positions
- **Translation invariance**: features detected regardless of position
- **Hierarchical features**: low-level (edges) → mid-level (textures) → high-level (objects)

## Key Operations

- **Convolution**: slide filter over input, compute dot product
- **Max pooling**: spatial downsampling by taking local maxima
- **ReLU**: non-saturating nonlinearity (max(0,x)) — crucial for deep training

## Historical Milestones in This Wiki

| Year | Model | Contribution |
|------|-------|-------------|
| 2012 | [[AlexNet]] | Deep CNN + GPU + ReLU + Dropout — sparked DL revolution |
| 2013 | [[DQN]] | CNN for RL from raw pixels |
| 2015 | [[ResNet]] | 152-layer residual CNN — ILSVRC winner |
| 2016 | [[AlphaGo]] | CNN for Go board evaluation |

## Limitation

CNNs have limited global context — fixed receptive fields. The [[Transformer]] and [[Self-Attention]] replaced CNNs for most NLP tasks and are increasingly dominant in vision (ViT).

## Related Wiki Pages

- [[AlexNet]]
- [[ResNet]]
- [[Residual Connections]]
- [[Backpropagation]]
- [[Transformer]]
