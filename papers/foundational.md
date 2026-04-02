# Foundational Papers

> Every serious ML practitioner should read these. Summaries included.

---

## Machine Learning

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ A Training Algorithm for Optimal Margin Classifiers | 1992 | Boser, Guyon, Vapnik | Introduced SVMs | [link](https://dl.acm.org/doi/10.1145/130385.130401) |
| ⭐ Random Forests | 2001 | Leo Breiman | Bagging + feature randomness = robust ensembles | [link](https://link.springer.com/article/10.1023/A:1010933404324) |
| XGBoost: A Scalable Tree Boosting System | 2016 | Chen & Guestrin | XGBoost algorithm: regularisation, shrinkage, parallelism | [arxiv](https://arxiv.org/abs/1603.02754) |
| ⭐ Dropout: A Simple Way to Prevent NNs from Overfitting | 2014 | Srivastava et al. | Randomly drop neurons during training to regularise | [link](https://jmlr.org/papers/v15/srivastava14a.html) |
| Batch Normalisation | 2015 | Ioffe & Szegedy | Normalise layer inputs → faster training, better generalisation | [arxiv](https://arxiv.org/abs/1502.03167) |

---

## Deep Learning Architectures

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ ImageNet Classification with Deep CNNs (AlexNet) | 2012 | Krizhevsky, Sutskever, Hinton | Deep CNNs + GPU + ReLU + Dropout — ignited DL revolution | [link](https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) |
| ⭐ Deep Residual Learning (ResNet) | 2015 | He et al. | Residual connections allow training 100+ layer networks | [arxiv](https://arxiv.org/abs/1512.03385) |
| Generative Adversarial Networks (GANs) | 2014 | Goodfellow et al. | Generator + discriminator minimax game → image generation | [arxiv](https://arxiv.org/abs/1406.2661) |
| Auto-Encoding Variational Bayes (VAE) | 2013 | Kingma & Welling | Encode to distribution → reparameterisation trick → generative model | [arxiv](https://arxiv.org/abs/1312.6114) |
| EfficientNet | 2019 | Tan & Le | Compound scaling of depth+width+resolution | [arxiv](https://arxiv.org/abs/1905.11946) |
| U-Net | 2015 | Ronneberger et al. | Encoder-decoder with skip connections for semantic segmentation | [arxiv](https://arxiv.org/abs/1505.04597) |

---

## NLP

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Attention Is All You Need (Transformer) | 2017 | Vaswani et al. | Multi-head self-attention + positional encoding → replaced RNNs | [arxiv](https://arxiv.org/abs/1706.03762) |
| ⭐ BERT: Pre-training of Deep Bidirectional Transformers | 2018 | Devlin et al. | Masked LM + NSP pre-training → fine-tune for any NLP task | [arxiv](https://arxiv.org/abs/1810.04805) |
| Efficient Estimation of Word Representations (Word2Vec) | 2013 | Mikolov et al. | CBOW and Skip-gram models for dense word vectors | [arxiv](https://arxiv.org/abs/1301.3781) |
| GloVe: Global Vectors for Word Representation | 2014 | Pennington et al. | Factorised co-occurrence matrix → pre-trained word vectors | [link](https://nlp.stanford.edu/pubs/glove.pdf) |
| Neural Machine Translation by Jointly Learning to Align (Attention) | 2014 | Bahdanau et al. | Additive attention mechanism for seq2seq alignment | [arxiv](https://arxiv.org/abs/1409.0473) |
| RoBERTa | 2019 | Liu et al. | BERT trained longer + no NSP + larger batches = better | [arxiv](https://arxiv.org/abs/1907.11692) |
| Sentence-BERT | 2019 | Reimers & Gurevych | Siamese BERT for fast semantic similarity | [arxiv](https://arxiv.org/abs/1908.10084) |

---

## Reinforcement Learning

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Playing Atari with Deep Reinforcement Learning (DQN) | 2013 | Mnih et al. | Deep Q-Network with experience replay + target network | [arxiv](https://arxiv.org/abs/1312.5602) |
| Proximal Policy Optimization (PPO) | 2017 | Schulman et al. | Stable policy gradient — most widely used RL algorithm | [arxiv](https://arxiv.org/abs/1707.06347) |
| AlphaGo: Mastering Go with Deep Neural Networks and Tree Search | 2016 | Silver et al. | Policy + value networks + MCTS beat world champion | [Nature](https://www.nature.com/articles/nature16961) |
