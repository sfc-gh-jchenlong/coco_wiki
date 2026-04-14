---
tags: [concept, technique]
date_updated: 2026-04-14
source_count: 2
---

# Word Embeddings

**Word embeddings** are dense vector representations of words in a continuous vector space, where semantic similarity corresponds to geometric proximity.

## History

- **One-hot encoding** (pre-2013): sparse, no similarity information
- **[[Word2Vec]]** (Mikolov et al. 2013): CBOW + Skip-gram; first efficient large-scale embeddings
- **GloVe** (Pennington et al. 2014): global co-occurrence statistics
- **ELMo** (2018): contextual embeddings from biLSTM
- **BERT** (2018): contextual embeddings from [[Transformer]] — bidirectional
- **GPT** series: contextual embeddings as side-effect of autoregressive LM

## Key Properties of Word2Vec Embeddings

- Capture syntactic regularities: big → bigger :: small → smaller
- Capture semantic regularities: France → Paris :: Germany → Berlin
- Linear structure: `king - man + woman ≈ queen`

## Limitations of Static Embeddings

- Context-independent: "bank" (financial) = "bank" (river) same vector
- Addressed by contextual embeddings (ELMo, BERT, all [[Transformer]]-based LLMs)

## Related Wiki Pages

- [[Word2Vec (Efficient Estimation)]]
- [[Transformer]]
- [[Self-Attention]]
- [[GPT-3 (Language Models are Few-Shot Learners)]]
