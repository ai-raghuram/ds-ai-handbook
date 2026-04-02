# Roadmap: GenAI Specialist — LLMs, RAG, Agents, Fine-tuning
> Prerequisite: Intermediate roadmap or equivalent. Timeline: 2–4 months.

---

## Phase 1: LLM Foundations

- [ ] How LLMs work: pre-training, tokenisation, context window, scaling laws
- [ ] Instruction tuning and alignment: SFT, RLHF, DPO
- [ ] Prompt engineering: zero-shot, few-shot, Chain-of-Thought, ReAct, structured output
- [ ] Working with APIs: OpenAI, Anthropic Claude, Google Gemini, HuggingFace Inference
- [ ] Local LLMs: Ollama (LLaMA 3, Mistral, Phi-3)
- **Resources:** [LLM Papers](../papers/llm_and_genai.md) | [GenAI Courses](../resources/courses.md#generative-ai)

---

## Phase 2: RAG (Retrieval-Augmented Generation)

- [ ] RAG pipeline: load → chunk → embed → store → retrieve → generate
- [ ] Embedding models: Sentence-Transformers, OpenAI text-embedding-3-small
- [ ] Vector databases: FAISS, ChromaDB, Pinecone, Qdrant
- [ ] Chunking strategies: fixed-size, recursive, semantic, sliding window
- [ ] Retrieval methods: dense, sparse (BM25), hybrid
- [ ] Re-ranking: cross-encoder re-ranker
- [ ] Advanced RAG: HyDE, multi-query, self-query, agentic RAG
- [ ] RAG evaluation: RAGAS framework (faithfulness, context precision, answer relevancy)
- **Resources:** [RAG & Agents Papers](../papers/rag_and_agents.md) | [Vector Databases](../tools/vector_databases.md)

---

## Phase 3: LangChain and LlamaIndex

- [ ] LangChain Expression Language (LCEL): prompt | llm | parser
- [ ] Chains: sequential, router, MapReduce
- [ ] Memory: buffer, summary, window
- [ ] Document loaders and text splitters
- [ ] Output parsers: JSON, Pydantic
- [ ] LlamaIndex: VectorStoreIndex, QueryEngine, RetrieverQueryEngine
- **Resources:** [NLP & LLMs Tools](../tools/nlp_and_llms.md)

---

## Phase 4: Fine-tuning LLMs

- [ ] When to fine-tune vs RAG vs prompting (decision matrix)
- [ ] LoRA (Low-Rank Adaptation): rank, alpha, target modules
- [ ] QLoRA: 4-bit quantisation + LoRA (runs on single GPU)
- [ ] SFT with TRL: SFTTrainer, dataset formats (Alpaca, ChatML)
- [ ] DPO: direct preference optimisation
- [ ] Push fine-tuned model to HuggingFace Hub with model card
- **Resources:** [GenAI Fine-tuning Datasets](../datasets/genai_finetune.md) | [LLM Papers](../papers/llm_and_genai.md)

---

## Phase 5: AI Agents

- [ ] Agent fundamentals: tool use, memory, planning, ReAct loop
- [ ] Function calling: define tools, model decides when to call them
- [ ] LangGraph: stateful graph agents, conditional edges, checkpointing
- [ ] CrewAI: multi-agent systems (role, goal, backstory, task)
- [ ] MCP (Model Context Protocol): connect LLMs to local tools and data
- [ ] Memory systems: short-term (context window) + long-term (vector store)
- **Resources:** [GenAI Tools](../tools/genai_tools.md) | [RAG & Agents Papers](../papers/rag_and_agents.md)

---

## Phase 6: LLMOps

- [ ] Model serving: Ollama, vLLM, TGI (Text Generation Inference), LiteLLM
- [ ] Observability: LangSmith, LangFuse
- [ ] Guardrails: NeMo Guardrails, Llama Guard, prompt injection defences
- [ ] Cost optimisation: model routing, prompt caching, batch API
- [ ] Cloud: AWS Bedrock, GCP Vertex AI, Azure OpenAI
- **Resources:** [MLOps Tools](../tools/mlops.md) | [MLOps & Infra Papers](../papers/mlops_and_infra.md)

---

## Phase 7: Multimodal

- [ ] Vision Language Models (VLMs): Gemini Vision, Claude Vision, LLaVA, InternVL
- [ ] Text-to-image: DALL-E 3, Stable Diffusion, Flux
- [ ] Speech: Whisper (ASR), ElevenLabs (TTS)
- [ ] Audio LLMs: Gemini Audio, Whisper large-v3

---

## Milestone Checklist

- [ ] Has built a working RAG chatbot on custom documents with RAGAS evaluation
- [ ] Has fine-tuned a model with QLoRA and pushed to HuggingFace
- [ ] Has built an agent that uses at least 3 tools
- [ ] Understands the RAG vs fine-tuning decision and can argue both sides
- [ ] Can explain attention mechanism, LoRA, and RLHF clearly

---

## Project Ideas
→ [Advanced Project Ideas](../projects/advanced_ideas.md)
