---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 2
---

# Residual Connections (Skip Connections)

**Residual connections** (skip connections) are architectural shortcuts that add the input of a block directly to its output, allowing networks to be trained at unprecedented depth.

## Formulation

Instead of learning H(x) directly, a block learns the residual:

```
y = F(x, {Wᵢ}) + x
```

where F(x) = H(x) - x is the residual. If identity is optimal, F(x) → 0 is easier to learn.

## Why They Work

1. **Gradient highway**: gradients flow directly backward without modification → mitigate vanishing gradients
2. **Identity shortcut**: if extra layers hurt, they can learn to do nothing (F → 0)
3. **Better optimization landscape**: fewer sharp local minima

## Origins

- Introduced in **[[ResNet (Deep Residual Learning)]]** (He et al., 2015)
- Same idea independently used in [[Transformer]] (Vaswani et al., 2017)

## Modern Ubiquity

Residual connections are now in virtually every deep architecture:
- [[Transformer]]: residual around each attention and FFN sub-layer
- ResNets (all variants): fundamental building block
- [[Diffusion Models]]: U-Net backbone uses skip connections

## Related Wiki Pages

- [[ResNet (Deep Residual Learning)]]
- [[Transformer]]
- [[Backpropagation]]
- [[Convolutional Neural Networks]]
