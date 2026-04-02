# GenAI Tools — Agents, Orchestration, and MCP

---

## Agent Frameworks

| Tool | Purpose | Install / Link |
|------|---------|---------------|
| ⭐ LangGraph | Stateful graph-based agents — nodes, edges, cycles, checkpointing | `pip install langgraph` |
| ⭐ CrewAI | Role-based multi-agent systems — agent, task, crew | `pip install crewai` |
| AutoGen (Microsoft) | Conversational multi-agent framework | `pip install pyautogen` |
| Swarm (OpenAI) | Lightweight agent handoffs | `pip install openai-swarm` |
| Agno (formerly phidata) | Agent framework with built-in tools | `pip install agno` |
| smolagents (HuggingFace) | Minimal, code-first agents | `pip install smolagents` |
| Pydantic AI | Type-safe agent framework | `pip install pydantic-ai` |

---

## MCP (Model Context Protocol)

| Tool | Purpose | Link |
|------|---------|------|
| ⭐ MCP Python SDK | Build MCP servers and clients | `pip install mcp` |
| MCP Inspector | Debug MCP servers | npm package |
| Awesome MCP Servers | Community list of MCP servers | GitHub |

> MCP is an open standard (Anthropic) that lets LLMs connect to external tools and data sources in a standardised way.

---

## Prompt Management

| Tool | Purpose | Install |
|------|---------|---------|
| LangSmith | Prompt versioning, tracing, evaluation (LangChain) | SaaS + `pip install langsmith` |
| PromptFlow (Microsoft) | Prompt engineering + evaluation | `pip install promptflow` |
| Helicone | LLM observability + cost tracking | SaaS |
| Braintrust | Prompt evaluation and experimentation | SaaS |

---

## LLMOps Observability

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ LangSmith | Trace LangChain runs, evaluate outputs | SaaS |
| ⭐ LangFuse | Open-source LLM observability, self-hostable | `pip install langfuse` |
| Arize Phoenix | LLM tracing + RAG evaluation | `pip install arize-phoenix` |
| Weave (W&B) | LLM experiment tracking | `pip install weave` |

---

## Guardrails and Safety

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ Guardrails AI | Define + enforce output schemas and safety rules | `pip install guardrails-ai` |
| NeMo Guardrails (NVIDIA) | Conversation rails for LLMs | `pip install nemoguardrails` |
| Llama Guard | Content moderation (Meta) | HuggingFace model |
| Rebuff | Prompt injection detection | `pip install rebuff` |

---

## Model Serving (LLMs)

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ Ollama | Local LLM server (CPU/GPU) | [ollama.com](https://ollama.com) |
| ⭐ vLLM | High-throughput LLM serving (PagedAttention) | `pip install vllm` |
| TGI (Text Generation Inference) | HuggingFace's production serving | Docker image |
| LiteLLM | Unified proxy for 100+ LLM providers | `pip install litellm` |
| LocalAI | OpenAI-compatible local API | Docker image |

---

## Vector Storage for GenAI

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ FAISS | Local vector search (Facebook) | `pip install faiss-cpu` |
| ⭐ ChromaDB | Persistent local vector store | `pip install chromadb` |
| Pinecone | Managed cloud vector database | `pip install pinecone-client` |
| Qdrant | Open-source + cloud, rich filtering | `pip install qdrant-client` |
| Weaviate | Open-source vector database | `pip install weaviate-client` |
| Milvus | Distributed vector database | `pip install pymilvus` |

---

## Image / Audio Generation

| Tool | Purpose | Access |
|------|---------|--------|
| DALL-E 3 (OpenAI) | Text-to-image | OpenAI API |
| Stable Diffusion | Open-source text-to-image | HuggingFace / ComfyUI |
| Flux | High-quality open-source image generation | HuggingFace |
| ElevenLabs | Text-to-speech, voice cloning | API |
| Suno | Music generation | Web |
| Kling / Runway | Text-to-video | Web |
