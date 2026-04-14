---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Deep Residual Learning for Image Recognition (ResNet)

**Authors:** Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun
**Venue:** CVPR 2016 (arXiv Dec 2015)
**Date:** 2015
**Org:** [[Microsoft Research]]

## Summary

Introduced **residual learning** via skip connections, solving the degradation problem and enabling training of networks 10-100× deeper than previously possible. Won ILSVRC 2015 across 5 tasks.

## Key Contributions

- **Residual learning**: instead of learning H(x), learn F(x) = H(x) - x, so output is F(x) + x
- **Skip connections (shortcuts)**: identity mappings that bypass one or more layers at zero parameter cost
- Solved the **degradation problem**: deeper plain networks had higher training error (not overfitting — an optimization problem)
- 152-layer ResNet, 8× deeper than VGG, with lower complexity
- Won ILSVRC 2015: image classification, detection, localization; COCO detection, segmentation

## Core Building Block

```
y = F(x, {Wᵢ}) + x
```

Layers learn the residual F(x) = H(x) - x. If identity is optimal, weights go to zero.

## Results

| Model | ImageNet Top-5 Error |
|-------|---------------------|
| VGG-16 | 7.3% |
| ResNet-152 | 4.49% |
| ResNet ensemble | **3.57%** |

## Why It Works

- If added layers should be identity, it's easier to push F(x) → 0 than to learn identity from scratch
- Skip connections allow gradients to flow directly to earlier layers, mitigating vanishing gradients
- Enables learning with 100-1000 layers — previously impossible

## Limitations

- Skip connections require matching dimensions (handled by 1×1 projection convolutions)
- ResNet blocks can be improved (Bottleneck, Pre-activation ResNet, Wide ResNet, etc.)

## Related Wiki Pages

- [[Convolutional Neural Networks]]
- [[Residual Connections]]
- [[AlexNet]]
- [[Backpropagation]]
- [[ImageNet]]
