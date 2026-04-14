---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# ImageNet Classification with Deep Convolutional Neural Networks (AlexNet)

**Authors:** [[Alex Krizhevsky]], [[Ilya Sutskever]], [[Geoffrey Hinton]]
**Venue:** NeurIPS 2012
**Date:** 2012

## Summary

AlexNet demonstrated that deep [[Convolutional Neural Networks]] trained on GPUs could dramatically outperform prior computer vision methods on large-scale image classification, sparking the deep learning revolution.

## Key Contributions

- **Top-5 error: 15.3%** on ILSVRC-2012, vs 26.2% for second place — a ~10 point gap that shocked the field
- First large-scale CNN trained on GPUs (2× GTX 580), making deep networks practical
- **ReLU activations** — showed non-saturating nonlinearity trains 6× faster than tanh
- **Dropout regularization** — applied to FC layers to reduce overfitting
- **Data augmentation** — random crops, flips, PCA color jitter
- **Local Response Normalization** — lateral inhibition between channels (later superseded by Batch Norm)

## Architecture

- 8 layers: 5 conv + 3 fully-connected
- 60M parameters, 650K neurons
- Input: 224×224×3 → Output: 1000-class softmax
- Split across 2 GPUs due to memory constraints

## Results

| Dataset | Top-1 Error | Top-5 Error |
|---------|------------|------------|
| ILSVRC-2010 | 37.5% | 17.0% |
| ILSVRC-2012 | — | **15.3%** |

## Limitations

- Large FC layers are parameter-heavy and prone to overfitting
- Local Response Normalization superseded by [[Batch Normalization]]
- Architecture depth limited by training cost at the time

## Related Wiki Pages

- [[Geoffrey Hinton]]
- [[Ilya Sutskever]]
- [[Convolutional Neural Networks]]
- [[ImageNet]]
- [[Deep Residual Learning for Image Recognition]]
