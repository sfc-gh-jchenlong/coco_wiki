---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 2
---

# Diffusion Models

**Diffusion probabilistic models** are a class of generative model that learns to reverse a gradual noise-adding process, effectively learning to denoise data.

## Core Idea

**Forward process** (fixed): gradually corrupt data x_0 into Gaussian noise x_T over T steps
```
q(x_t|x_{t-1}) = N(√(1-β_t) x_{t-1}, β_t I)
```

**Reverse process** (learned): denoise step by step
```
p_θ(x_{t-1}|x_t) = N(μ_θ(x_t, t), σ²_t I)
```

## DDPM Training Objective

Simplified: predict the noise ε added at step t:
```
L_simple = E[||ε - ε_θ(√ᾱ_t x_0 + √(1-ᾱ_t) ε, t)||²]
```

This is equivalent to denoising score matching at multiple noise scales.

## Key Properties

- **Stable training**: no adversarial game, unlike [[GANs (Generative Adversarial Nets)]]
- **High quality**: FID 3.17 on CIFAR-10 ([[DDPM]])
- **Slow sampling**: T=1000 steps required (addressed by DDIM, consistency models)

## Connection to Score Matching

The ε-prediction parameterization connects to Langevin dynamics sampling guided by the score function ∇_x log p(x). This connection proved theoretically important for subsequent work.

## Modern Applications

- **Stable Diffusion**: latent diffusion (compress to latent space first)
- **DALL·E 2, Imagen**: text-conditioned diffusion
- **Sora**: video generation via diffusion

## Related Wiki Pages

- [[DDPM (Denoising Diffusion Probabilistic Models)]]
- [[Generative Models]]
- [[GANs (Generative Adversarial Nets)]]
