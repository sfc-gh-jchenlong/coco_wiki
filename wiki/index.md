# Wiki Index

> Auto-maintained by LLM. Updated on every ingest.

## Sources

| Page | Summary | Year |
|------|---------|------|
| [[computing-machinery-and-intelligence]] | Turing's 1950 paper introducing the Imitation Game / Turing Test; foundational paper of AI | 1950 |
| [[backpropagation-rumelhart-1986]] | Rumelhart, Hinton, Williams 1986 — efficient gradient computation via chain rule; makes deep network training practical | 1986 |
| [[alexnet]] | Krizhevsky, Sutskever, Hinton 2012 — deep CNN + GPU + ReLU + Dropout; ILSVRC-2012 15.3% top-5 error; sparked DL revolution | 2012 |
| [[dqn]] | Mnih et al. (DeepMind) 2013 — CNN + Q-learning + experience replay; raw pixels → Atari policies | 2013 |
| [[word2vec]] | Mikolov et al. (Google) 2013 — CBOW + Skip-gram; `king - man + woman = queen` | 2013 |
| [[gans]] | Goodfellow, Bengio et al. 2014 — Generator vs Discriminator minimax game; Nash equilibrium: p_g = p_data | 2014 |
| [[resnet]] | He et al. (Microsoft) 2015 — residual skip connections F(x)+x; 152-layer; ILSVRC 2015 winner: 3.57% error | 2015 |
| [[alphago]] | Silver et al. (DeepMind) 2016 — policy/value CNNs + MCTS; first program to defeat professional Go player | 2016 |
| [[attention-is-all-you-need]] | Vaswani et al. (Google Brain) 2017 — Transformer; self-attention replaces RNN; 28.4 BLEU EN→DE | 2017 |
| [[ddpm]] | Ho, Jain, Abbeel (UC Berkeley) 2020 — forward noise + reverse denoising; FID 3.17 CIFAR-10 | 2020 |
| [[gpt3]] | Brown et al. (OpenAI) 2020 — 175B params; in-context learning; zero/one/few-shot without fine-tuning | 2020 |
| [[instructgpt]] | Ouyang et al. (OpenAI) 2022 — RLHF; SFT → reward model → PPO; 1.3B preferred over 175B GPT-3 | 2022 |

## Entities

### Researchers
| Page | Summary |
|------|---------|
| [[alan-turing]] | Mathematician and father of AI and computer science; proposed the Turing Test |
| [[geoffrey-hinton]] | Deep learning pioneer; co-invented backpropagation and supervised AlexNet; Turing Award 2018 |
| [[ilya-sutskever]] | Co-author of AlexNet; co-founder/Chief Scientist of OpenAI; led GPT series |
| [[yoshua-bengio]] | Co-author of GANs; Mila founder; deep learning pioneer; Turing Award 2018 |
| [[david-silver]] | DeepMind; lead author AlphaGo and DQN; pioneered deep RL |

### Labs & Organizations
| Page | Summary |
|------|---------|
| [[openai]] | AI safety company; GPT-3, InstructGPT, ChatGPT, GPT-4 |
| [[deepmind]] | Google-owned AI lab; DQN, AlphaGo, AlphaFold |
| [[google-brain]] | Google research division; invented Transformer; merged with DeepMind 2023 |

## Concepts

### Architectures
| Page | Summary |
|------|---------|
| [[transformer]] | Self-attention-based encoder-decoder; foundation of all modern LLMs |
| [[convolutional-neural-networks]] | Shared-weight spatial feature extractors; dominated vision 2012-2020 |

### Techniques & Algorithms
| Page | Summary |
|------|---------|
| [[self-attention]] | Mechanism for sequences to attend to themselves; O(n²) but O(1) path length |
| [[residual-connections]] | Skip connections F(x)+x; enable training of 100+ layer networks |
| [[backpropagation]] | Chain rule for gradients; enables training all deep networks |
| [[word-embeddings]] | Dense word vectors capturing semantic/syntactic regularities |
| [[reinforcement-learning]] | Learning via reward signal; deep RL: DQN, AlphaGo, RLHF |
| [[rlhf]] | Reinforcement Learning from Human Feedback; 3-stage: SFT → RM → PPO |
| [[diffusion-models]] | Forward noise + learned reverse denoising; foundation of Stable Diffusion etc. |

### Ideas & Paradigms
| Page | Summary |
|------|---------|
| [[in-context-learning]] | LLMs perform tasks via few examples in prompt, no weight updates; scaling laws |
| [[generative-models]] | Overview: GANs, diffusion, autoregressive |
| [[machine-intelligence]] | The question of whether/how machines can exhibit intelligent behavior |
| [[learning-machines]] | Turing's proposal to train a "child machine"; precursor to modern ML/RL |

### Benchmarks & Tests
| Page | Summary |
|------|---------|
| [[turing-test]] | Behavioral test for machine intelligence via text-only conversation |

## Analyses
<!-- filed syntheses and comparisons -->
