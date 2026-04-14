---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 1
---

# Backpropagation

**Backpropagation** is the algorithm for efficiently computing gradients of a scalar loss function with respect to all parameters in a neural network, using the chain rule of calculus.

## Algorithm

**Forward pass**: compute activations layer by layer, store intermediate values.

**Backward pass**: starting from loss, propagate gradients layer by layer backward:

```
∂E/∂w_ji = ∂E/∂x_j · y_i
∂E/∂y_i = Σⱼ ∂E/∂x_j · w_ji
```

Each weight update: Δw = -ε ∂E/∂w

## Historical Context

- Introduced to neural networks by Rumelhart, Hinton, Williams (1986) — [[Backpropagation (Rumelhart 1986)]]
- Variants discovered independently by Le Cun, Parker (1985)
- Made training multi-layer networks practical for the first time

## Significance

Without backpropagation, none of the following could be trained:
- [[Convolutional Neural Networks]] → [[AlexNet]], [[ResNet]]
- [[Transformer]] → [[GPT-3]], [[InstructGPT]]
- [[GANs (Generative Adversarial Nets)]]

## Known Challenges

- **Vanishing gradients**: deep networks lose gradient signal — mitigated by ReLU, [[Residual Connections]], normalization
- **Exploding gradients**: gradient grows uncontrollably — mitigated by gradient clipping
- **Local minima**: largely resolved empirically by overparameterization and SGD noise

## Related Wiki Pages

- [[Backpropagation (Rumelhart 1986)]]
- [[Convolutional Neural Networks]]
- [[Geoffrey Hinton]]
- [[Residual Connections]]
