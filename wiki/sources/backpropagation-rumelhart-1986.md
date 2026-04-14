---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Learning Representations by Back-Propagating Errors

**Authors:** David E. Rumelhart, [[Geoffrey Hinton]], Ronald J. Williams
**Venue:** Nature, Vol. 323
**Date:** 1986

## Summary

The paper that made training deep neural networks practical. Backpropagation provides an efficient algorithm to compute gradients of a loss function with respect to all weights in a multi-layer network, enabling learning of useful internal representations.

## Key Contributions

- **Backpropagation algorithm** — efficient computation of ∂E/∂w for all weights via chain rule
- Demonstrated that hidden units can learn to represent useful internal features of data — not specified by the designer
- Showed networks learn to encode structural regularities (e.g., family relationship triples)
- Distinguished from simpler perceptron-convergence methods — works for arbitrary depth

## Core Idea

For a network with error E, the gradient for any weight w_ji is:

∂E/∂w_ji = ∂E/∂x_j · y_i

Computed in two passes:
1. **Forward pass** — compute activations layer by layer
2. **Backward pass** — propagate error derivatives from output to input

## Significance

This paper is arguably the most important in the history of deep learning. Every modern neural network training pipeline is a variant of this algorithm. It directly enables:
- [[Convolutional Neural Networks]] training ([[AlexNet]], [[ResNet]])
- [[Transformer]] training
- All of modern deep learning

## Limitations

- Gradient vanishing/exploding in deep networks — addressed later by ReLU, Batch Norm, [[Residual Connections]]
- Local minima concern (largely empirically resolved by overparameterization)

## Related Wiki Pages

- [[Geoffrey Hinton]]
- [[Convolutional Neural Networks]]
- [[Backpropagation]]
- [[AlexNet]]
