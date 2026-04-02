# NLP and LLM Libraries

---

## Classic NLP

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ spaCy | Industrial NLP: tokenisation, NER, POS, dependency parsing | `pip install spacy` |
| NLTK | Classic NLP utilities, corpora, VADER sentiment | `pip install nltk` |
| Gensim | Word2Vec, Doc2Vec, LDA topic modelling | `pip install gensim` |
| TextBlob | Simple NLP: sentiment, translation | `pip install textblob` |
| flashtext | Fast keyword extraction/replacement | `pip install flashtext` |

---

## Transformers and Embeddings

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ transformers (HuggingFace) | BERT, GPT, T5, LLaMA and 500k+ models | `pip install transformers` |
| ⭐ sentence-transformers | Sentence embeddings, semantic search, bi-encoders | `pip install sentence-transformers` |
| ⭐ datasets (HuggingFace) | Load and process any HuggingFace dataset | `pip install datasets` |
| tokenizers | Fast tokenisation (used by transformers) | `pip install tokenizers` |
| evaluate | Model evaluation metrics (BLEU, ROUGE, accuracy) | `pip install evaluate` |
| accelerate | Multi-GPU training, mixed precision | `pip install accelerate` |

---

## Fine-tuning

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ PEFT | LoRA, QLoRA, prompt tuning — parameter-efficient fine-tuning | `pip install peft` |
| ⭐ TRL | SFTTrainer, DPO, RLHF — LLM training with reinforcement | `pip install trl` |
| bitsandbytes | 4-bit / 8-bit quantisation for QLoRA | `pip install bitsandbytes` |
| unsloth | 2x faster fine-tuning, memory efficient | `pip install unsloth` |

---

## LLM Application Frameworks

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ LangChain | LLM chains, agents, RAG, memory, document loaders | `pip install langchain` |
| ⭐ LlamaIndex | Document indexing, complex RAG, query engines | `pip install llama-index` |
| instructor | Structured output from LLMs using Pydantic | `pip install instructor` |
| outlines | Structured generation (JSON, regex) | `pip install outlines` |
| Haystack | NLP pipelines, RAG (Deepset) | `pip install haystack-ai` |

---

## LLM APIs (Client Libraries)

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ anthropic | Anthropic Claude API (messages, streaming, tools) | `pip install anthropic` |
| openai | OpenAI GPT, DALL-E, Whisper | `pip install openai` |
| google-generativeai | Google Gemini API | `pip install google-generativeai` |
| litellm | Unified API for 100+ LLM providers | `pip install litellm` |
| ollama | Local LLM API (LLaMA, Mistral, Phi) | `pip install ollama` |
| mistralai | Mistral AI API | `pip install mistralai` |
| cohere | Cohere API (embed, generate, rerank) | `pip install cohere` |

---

## RAG Evaluation

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ ragas | RAG evaluation: faithfulness, context precision, answer relevancy | `pip install ragas` |
| deepeval | LLM evaluation metrics + testing framework | `pip install deepeval` |
| trulens | LLM app evaluation and tracing | `pip install trulens-eval` |

---

## Text Processing Utilities

| Library | Purpose | Install |
|---------|---------|---------|
| tiktoken | OpenAI's fast BPE tokenizer | `pip install tiktoken` |
| PyPDF2 / pypdf | PDF text extraction | `pip install pypdf` |
| pdfplumber | PDF table + text extraction | `pip install pdfplumber` |
| unstructured | Parse PDFs, DOCX, HTML, images | `pip install unstructured` |
| beautifulsoup4 | HTML/XML parsing | `pip install beautifulsoup4` |
| langdetect | Language detection | `pip install langdetect` |
