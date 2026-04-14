---
tags: [source]
date_updated: 2026-04-14
source_count: 1
---

# Generative Adversarial Nets (GANs)

**Authors:** Ian Goodfellow, Jean Pouget-Abadie, Mehdi Mirza, Bing Xu, David Warde-Farley, Sherjil Ozair, Aaron Courville, [[Yoshua Bengio]]
**Venue:** NeurIPS 2014
**Date:** 2014
**Org:** Université de Montréal (Mila)

## Summary

Introduced the **GAN framework** — two competing neural networks (Generator G and Discriminator D) trained simultaneously in a minimax game, enabling generative models to produce realistic samples without explicit density estimation.

## Key Contributions

- **Minimax adversarial framework**: min_G max_D V(D,G)
- Proved global optimum: at equilibrium, G recovers p_data and D = 1/2 everywhere
- No Markov chains, no approximate inference — end-to-end backpropagation
- Counterfeit analogy: G = counterfeiter, D = police

## Core Objective

```
min_G max_D V(D,G) = E[log D(x)] + E[log(1 - D(G(z)))]
```

Optimal discriminator: D*_G(x) = p_data(x) / (p_data(x) + p_g(x))

At optimum: C(G) = -log(4) + 2·JSD(p_data || p_g) — minimized when p_g = p_data.

## Why It Matters

GANs enabled a new paradigm for generative modeling. Spawned StyleGAN, BigGAN, CycleGAN, pix2pix, and influenced the text-to-image era (though largely superseded by [[Diffusion Models]]).

## Limitations

- **Training instability**: mode collapse, oscillation, non-convergence
- No explicit likelihood — cannot evaluate density
- Evaluation metrics (FID, IS) are proxies
- > **Conflict with DDPM**: By 2020, diffusion models surpassed GANs on FID for unconditional image generation (DDPM FID 3.17 vs. StyleGAN2+ADA 2.67 conditional). GANs remain competitive in speed and conditional generation.

## Related Wiki Pages

- [[Yoshua Bengio]]
- [[Generative Models]]
- [[Diffusion Models]]
- [[DDPM (Denoising Diffusion Probabilistic Models)]]
- [[Backpropagation]]
