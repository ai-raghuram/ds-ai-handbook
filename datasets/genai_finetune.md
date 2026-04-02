# GenAI Fine-tuning Datasets

---

## Instruction-Following

| Dataset | Format | Size | Use Case | Link |
|---------|--------|------|----------|------|
| ⭐ Alpaca (Stanford) | instruction / input / output | 52K | SFT baseline | HuggingFace `tatsu-lab/alpaca` |
| ⭐ Alpaca-cleaned | Cleaned version of Alpaca | 52K | Better SFT | HuggingFace |
| FLAN | 62 NLP tasks as instructions | 1.8M | Instruction diversity | HuggingFace `google/flan` |
| Dolly 15K (Databricks) | Human-written instruction pairs | 15K | Commercial use OK | HuggingFace `databricks/databricks-dolly-15k` |
| OpenAssistant (OASST1) | Multi-turn conversation trees | 84K messages | Conversational SFT | HuggingFace `OpenAssistant/oasst1` |
| ShareGPT | Real ChatGPT conversations | 90K+ | Multi-turn SFT | HuggingFace |
| UltraChat | Large-scale dialogue | 1.5M | High-quality multi-turn | HuggingFace |

---

## Preference / Alignment (RLHF / DPO)

| Dataset | Format | Size | Use Case | Link |
|---------|--------|------|----------|------|
| ⭐ Anthropic HH-RLHF | chosen / rejected pairs | 161K | DPO / reward model training | HuggingFace `Anthropic/hh-rlhf` |
| OpenAI Summarise from Feedback | preference pairs | 93K | RLHF summarisation | HuggingFace |
| UltraFeedback | 4-model comparison scores | 64K | DPO | HuggingFace |
| Orca DPO Pairs | chosen / rejected pairs | 12K | High-quality DPO | HuggingFace |

---

## Domain-Specific

| Dataset | Domain | Format | Link |
|---------|--------|--------|------|
| MedAlpaca | Medical Q&A | instruction | HuggingFace |
| CodeAlpaca | Code generation | instruction | HuggingFace |
| Evol-Instruct (WizardLM) | Complex evolved instructions | instruction | HuggingFace |
| MetaMathQA | Math reasoning | instruction | HuggingFace |
| SlimOrca | High-quality OpenOrca subset | ChatML | HuggingFace |

---

## RAG and Document QA

| Dataset | Task | Link |
|---------|------|------|
| ⭐ SQuAD (v1.1 / v2.0) | Extractive QA from Wikipedia | HuggingFace `squad` |
| Natural Questions | Open-domain QA | HuggingFace |
| HotpotQA | Multi-hop reasoning QA | HuggingFace |
| MS MARCO | Passage ranking / QA | [microsoft.com/en-us/research/project/ms-marco](https://microsoft.com/en-us/research/project/ms-marco/) |
| BEIR | RAG retrieval benchmark (18 datasets) | HuggingFace |
| RAGAS Benchmark | RAG evaluation | GitHub ragas |

---

## Key HuggingFace Collections

| Collection | Description | Link |
|------------|-------------|------|
| ⭐ HuggingFace Hub Datasets | 100K+ datasets across all domains | [huggingface.co/datasets](https://huggingface.co/datasets) |
| LMSYS | LLM evaluation + conversation data | HuggingFace |
| AI2 Datasets | Reasoning, science QA | HuggingFace |
