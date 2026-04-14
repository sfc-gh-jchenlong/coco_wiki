---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 3
---

# Generative Models

Overview of the major paradigms for deep generative modeling, capturing the data distribution p_data(x) to generate novel samples.

## Paradigms in This Wiki

### GANs (Generative Adversarial Networks)
Source: [[GANs (Generative Adversarial Nets)]] (Goodfellow et al., 2014)
- Generator G vs Discriminator D in minimax game
- Fast sampling, sharp images, but training instability and mode collapse

### Diffusion Models
Source: [[DDPM (Denoising Diffusion Probabilistic Models)]] (Ho et al., 2020)
- Forward: add noise over T steps; Reverse: learned denoising
- Slow sampling (T=1000 steps), but stable training and excellent FID
- Now dominant for text-to-image (Stable Diffusion, DALL·E 2, Imagen)

### Autoregressive Language Models
Source: [[GPT-3 (Language Models are Few-Shot Learners)]] (Brown et al., 2020)
- Model p(x_t | x_{<t}); generate token by token
- Dominant for text generation

### VAEs (Variational Autoencoders)
- Not yet ingested; encode to latent, decode via reconstruction + KL loss

## Timeline

| Year | Milestone |
|------|-----------|
| 2014 | GANs introduced |
| 2018 | BigGAN, StyleGAN |
| 2020 | DDPM — diffusion models match GANs |
| 2021 | DALL·E, CLIP |
| 2022 | Stable Diffusion, DALL·E 2, Imagen |

## Related Wiki Pages

- [[GANs (Generative Adversarial Nets)]]
- [[DDPM (Denoising Diffusion Probabilistic Models)]]
- [[Diffusion Models]]
