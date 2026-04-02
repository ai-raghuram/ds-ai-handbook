# MLOps and Infrastructure Papers

---

## MLOps Foundations

| Paper / Post | Year | Authors | Summary | Link |
|-------------|------|---------|---------|------|
| ⭐ Hidden Technical Debt in ML Systems | 2015 | Sculley et al. (Google) | ML systems are mostly glue code + maintenance debt | [link](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) |
| ⭐ Machine Learning: The High-Interest Credit Card of Technical Debt | 2014 | Sculley et al. | Continuation: entanglement, correction cascades, data dependencies | [link](https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/) |
| Towards ML Engineering (Practitioners Guide) | 2020 | Sato, Wider, Windheuser | Rules for ML engineering maturity levels | [link](https://martinfowler.com/articles/cd4ml.html) |
| Rules of Machine Learning (Google) | 2018 | Martin Zinkevich | 43 rules for production ML at Google | [link](https://martin.zinkevich.org/rules_of_ml/rules_of_ml.pdf) |

---

## Model Serving and Efficiency

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Efficient Memory Management for LLMs (vLLM / PagedAttention) | 2023 | Kwon et al. (UC Berkeley) | PagedAttention: manage KV cache like OS paging → 24x throughput | [arxiv](https://arxiv.org/abs/2309.06180) |
| Orca: Continuous Batching for LLM Serving | 2022 | Yu et al. | Iteration-level scheduling → better GPU utilisation | [OSDI](https://www.usenix.org/conference/osdi22/presentation/yu) |
| Distilling the Knowledge in a Neural Network | 2015 | Hinton, Vinyals, Dean | Knowledge distillation: small student learns from large teacher | [arxiv](https://arxiv.org/abs/1503.02531) |
| TensorRT: Deep Learning Inference Framework | 2017 | NVIDIA | Model optimisation + quantisation for fast GPU inference | [NVIDIA](https://developer.nvidia.com/tensorrt) |

---

## Data Management

| Paper / Post | Year | Authors | Summary | Link |
|-------------|------|---------|---------|------|
| ⭐ Data Management Challenges in Production ML | 2019 | Polyzotis et al. (Google) | TFX data pipeline: validation, transformation, statistics | [link](https://dl.acm.org/doi/10.1145/3299869.3314033) |
| The Data Linter (data quality) | 2017 | Hynes et al. | Automated detection of potential data issues in ML datasets | [link](https://research.google/pubs/the-data-linter-lightweight-automated-sanity-checking-for-ml-data-sets/) |

---

## Industry Engineering Blog Posts (Must-Read)

| Post | Company | Summary |
|------|---------|---------|
| ⭐ [Netflix: System Architectures for Personalisation and Recommendation](https://netflixtechblog.com/system-architectures-for-personalization-and-recommendation-e081aa94b5d8) | Netflix | Two-stage retrieval + ranking architecture |
| ⭐ [Uber: Michelangelo: Uber's ML Platform](https://www.uber.com/blog/michelangelo-machine-learning-platform/) | Uber | Full-stack ML platform: data, training, evaluation, serving |
| [Airbnb: Applying Deep Learning To Airbnb Search](https://arxiv.org/abs/1810.09591) | Airbnb | Embedding-based retrieval for search ranking |
| [Pinterest: Unifying Visual Embeddings for Visual Search](https://medium.com/pinterest-engineering/unifying-visual-embeddings-for-visual-search-at-pinterest-74ea7ea103f0) | Pinterest | Visual embeddings for search and recommendation |
| [Spotify: The Rise of the ML Platform](https://engineering.atspotify.com/2019/12/the-winding-road-to-better-machine-learning-infrastructure-through-tensorflow-extended-and-apache-beam/) | Spotify | ML infra evolution |
