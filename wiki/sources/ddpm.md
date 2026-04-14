---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Denoising Diffusion Probabilistic Models (DDPM)

**Authors:** Jonathan Ho, Ajay Jain, Pieter Abbeel
**Venue:** NeurIPS 2020
**Date:** 2020
**Org:** UC Berkeley

## Summary

Established diffusion probabilistic models as a high-quality image generation method, achieving state-of-the-art FID scores and demonstrating a key connection between diffusion models and denoising score matching.

## Key Contributions

- **DDPM training objective**: predict noise ε rather than mean μ̃ → simpler, better results
- Showed connection between diffusion models and **denoising score matching** with Langevin dynamics
- Demonstrated FID 3.17 on CIFAR-10 (SOTA at publication), FID comparable to ProgressiveGAN on LSUN 256×256
- Progressive lossy decompression interpretation

## Core Idea

Two processes:
- **Forward process** (fixed): gradually add Gaussian noise over T steps until signal is destroyed
  - q(x_t|x_{t-1}) = N(√(1-β_t)x_{t-1}, β_t I)
- **Reverse process** (learned): denoise step by step back to data
  - p_θ(x_{t-1}|x_t) = N(μ_θ(x_t,t), σ²_t I)

Training: minimize ||ε - ε_θ(√ᾱ_t x_0 + √(1-ᾱ_t)ε, t)||²

Sampling: iterative denoising from x_T ~ N(0,I) back to x_0 (T=1000 steps)

## Results

| Dataset | FID | IS |
|---------|-----|-----|
| CIFAR-10 (unconditional) | **3.17** | 9.46 |
| LSUN 256×256 | ~ProgressiveGAN | — |

## Limitations

- Slow sampling: requires 1000 forward passes (later addressed by DDIM, consistency models)
- No competitive log-likelihood vs. autoregressive models
- Conditioning requires additional techniques (classifier guidance, CFG)

## Impact

The paper launched the diffusion model era. Stable Diffusion, DALL·E 2, Imagen, and most modern text-to-image systems are built on this foundation.

## Related Wiki Pages

- [[Diffusion Models]]
- [[Generative Models]]
- [[GANs (Generative Adversarial Nets)]]
