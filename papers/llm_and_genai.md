# LLMs and Generative AI Papers

---

## Foundation Models

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Language Models are Few-Shot Learners (GPT-3) | 2020 | Brown et al. (OpenAI) | 175B parameter model — in-context learning without fine-tuning | [arxiv](https://arxiv.org/abs/2005.14165) |
| ⭐ LLaMA: Open and Efficient Foundation Language Models | 2023 | Touvron et al. (Meta) | Open-weight foundation models 7B–65B — democratised LLMs | [arxiv](https://arxiv.org/abs/2302.13971) |
| LLaMA 2 | 2023 | Touvron et al. (Meta) | LLaMA + RLHF fine-tuning + commercial license | [arxiv](https://arxiv.org/abs/2307.09288) |
| Mistral 7B | 2023 | Jiang et al. (Mistral AI) | 7B model beating LLaMA 2 13B via sliding window attention | [arxiv](https://arxiv.org/abs/2310.06825) |
| Gemini: A Family of Highly Capable Multimodal Models | 2023 | Anil et al. (Google) | Natively multimodal (text+image+video+audio+code) | [arxiv](https://arxiv.org/abs/2312.11805) |
| GPT-4 Technical Report | 2023 | OpenAI | Multimodal GPT-4, alignment techniques (sparse details) | [arxiv](https://arxiv.org/abs/2303.08774) |
| Phi-3 Technical Report | 2024 | Abdin et al. (Microsoft) | Small models (3.8B) with strong performance via data quality | [arxiv](https://arxiv.org/abs/2404.14219) |

---

## Instruction Tuning and Alignment

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Training Language Models to Follow Instructions (InstructGPT) | 2022 | Ouyang et al. (OpenAI) | SFT + reward model + PPO = RLHF → ChatGPT predecessor | [arxiv](https://arxiv.org/abs/2203.02155) |
| ⭐ Direct Preference Optimization (DPO) | 2023 | Rafailov et al. | Simpler RLHF: directly optimise on preference pairs, no reward model | [arxiv](https://arxiv.org/abs/2305.18290) |
| Constitutional AI (Claude) | 2022 | Bai et al. (Anthropic) | AI self-critique + revision using a set of principles | [arxiv](https://arxiv.org/abs/2212.08073) |
| FLAN: Finetuned Language Models Are Zero-Shot Learners | 2021 | Wei et al. | Instruction tuning on 60+ tasks improves zero-shot | [arxiv](https://arxiv.org/abs/2109.01652) |

---

## Efficient Training and Inference

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ LoRA: Low-Rank Adaptation of LLMs | 2021 | Hu et al. (Microsoft) | Add low-rank matrices → fine-tune 0.1% of params, same quality | [arxiv](https://arxiv.org/abs/2106.09685) |
| QLoRA: Efficient Finetuning of Quantised LLMs | 2023 | Dettmers et al. | 4-bit NF4 quantisation + LoRA → fine-tune LLaMA-7B on 1 GPU | [arxiv](https://arxiv.org/abs/2305.14314) |
| FlashAttention | 2022 | Dao et al. | IO-aware attention — 3–5x faster, memory efficient | [arxiv](https://arxiv.org/abs/2205.14135) |
| Scaling Laws for Neural Language Models | 2020 | Kaplan et al. (OpenAI) | Model loss predictably improves with scale (params, data, compute) | [arxiv](https://arxiv.org/abs/2001.08361) |
| Training Compute-Optimal LLMs (Chinchilla) | 2022 | Hoffmann et al. (DeepMind) | Optimal: scale data and model equally — GPT-3 was undertrained | [arxiv](https://arxiv.org/abs/2203.15556) |

---

## Reasoning and Prompting

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Chain-of-Thought Prompting (CoT) | 2022 | Wei et al. (Google) | "Think step by step" → dramatic improvement on reasoning tasks | [arxiv](https://arxiv.org/abs/2201.11903) |
| Self-Consistency | 2022 | Wang et al. | Sample multiple CoT paths, take majority vote — more accurate | [arxiv](https://arxiv.org/abs/2203.11171) |
| Tree of Thoughts (ToT) | 2023 | Yao et al. | Explore multiple reasoning paths like a tree, backtrack | [arxiv](https://arxiv.org/abs/2305.10601) |
