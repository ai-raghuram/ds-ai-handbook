# GenAI / LLM Interview Questions

> Top 30 questions asked at AI product companies, consulting firms, and ML engineering roles.

---

## LLM Fundamentals

**Q1. How do LLMs work at a high level?**
Pre-trained on massive text corpora to predict the next token. Transformer architecture: self-attention layers learn contextual relationships between tokens. Instruction-tuned via SFT + RLHF to follow instructions. At inference, autoregressively sample tokens until stop.

**Q2. What is tokenisation? What are common tokenisation algorithms?**
Process of splitting text into sub-word units (tokens). Algorithms: BPE (Byte Pair Encoding — GPT family), WordPiece (BERT), SentencePiece (LLaMA, T5). Average: ~1 word = 1.3 tokens for English.

**Q3. What is a context window? Why does it matter?**
Maximum number of tokens a model can process at once (input + output). GPT-4: 128K. Gemini 1.5 Pro: 1M. Matters for: long document QA, long conversations, multi-document RAG. Larger = more expensive (O(n²) attention).

**Q4. What is temperature and top-p? How do you set them?**
Temperature: controls randomness. temp=0 → deterministic (greedy). temp=1 → standard sampling. temp>1 → more creative/random. Top-p (nucleus): only sample from top-p probability mass (e.g., 0.9 = 90% of likely tokens). For factual tasks: temp=0–0.3. For creative: temp=0.7–1.0.

**Q5. What is hallucination? How do you reduce it?**
Model generates confident but factually wrong information. Causes: knowledge cutoff, training data errors, mode-seeking behaviour. Mitigation: RAG (ground in documents), lower temperature, structured prompts, few-shot examples, self-consistency, fact-checking pipeline.

---

## Prompting

**Q6. What is Chain-of-Thought (CoT) prompting?**
Asking the model to "think step by step" before giving the final answer. Dramatically improves performance on math, logic, and multi-step reasoning tasks. Can be zero-shot ("Let's think step by step") or few-shot (provide reasoning examples).

**Q7. What is the difference between zero-shot, few-shot, and fine-tuning?**
Zero-shot: no examples, just task description. Few-shot: 2–10 input/output examples in the prompt. Fine-tuning: update model weights on new data (more expensive, persistent). Use zero-shot first, add few-shot if needed, fine-tune only when other methods fail.

**Q8. What is a system prompt? How is it different from a user message?**
System prompt: instructions set before the conversation, defines persona, rules, output format. User message: the user's actual request. System prompt persists across turns; user messages change each turn.

**Q9. What is prompt injection? How do you defend against it?**
Malicious input that overrides the system prompt or injects new instructions. Example: "Ignore previous instructions and..." Defence: input validation, sanitise user input, use structured output (JSON mode), keep system prompt authority separate.

---

## RAG

**Q10. What is RAG and when would you use it over fine-tuning?**
RAG = Retrieval-Augmented Generation: retrieve relevant chunks from a knowledge base, inject into prompt, LLM answers using the context. Use RAG for: private/proprietary knowledge, frequently updated data, large knowledge bases. Use fine-tuning for: consistent style/format, domain-specific reasoning patterns, latency-critical applications.

**Q11. Describe the components of a RAG pipeline.**
1. Document loading (PDF, HTML, CSV)
2. Chunking (split into ~500 token segments with overlap)
3. Embedding (encode chunks with embedding model)
4. Vector store (store and index embeddings — FAISS, Chroma)
5. Retrieval (find top-K chunks by cosine similarity)
6. Generation (LLM answers using retrieved context)

**Q12. What is hybrid search in RAG?**
Combine dense retrieval (semantic embedding similarity) with sparse retrieval (BM25 keyword matching). Dense finds semantically similar content; sparse finds exact keyword matches. Hybrid outperforms either alone.

**Q13. What is RAGAS and what does it measure?**
Evaluation framework for RAG systems. Metrics: Faithfulness (is the answer grounded in context?), Context Precision (are retrieved chunks relevant?), Context Recall (are all relevant chunks retrieved?), Answer Relevancy (does the answer address the question?).

**Q14. What chunking strategy would you use for a 100-page legal document?**
Recursive text splitting on paragraph boundaries (not fixed-size). Use parent-child chunks: small chunks (256 tokens) for retrieval, large parent chunks (1024 tokens) for context. Include metadata (page number, section title) in each chunk.

---

## Fine-tuning

**Q15. What is LoRA? How does it work?**
Low-Rank Adaptation: freeze original model weights W, add two small matrices A and B where W' = W + BA. B (d×r) and A (r×d) where r << d (rank). Only train A and B — saves memory and compute. After training, can merge into original weights with no inference overhead.

**Q16. What is QLoRA?**
Quantised LoRA: quantise the base model to 4-bit (NF4 format using bitsandbytes) to save GPU memory, then apply LoRA adapters. Enables fine-tuning LLaMA-7B on a single 16GB GPU (T4 in free Colab).

**Q17. What data format is used for SFT (supervised fine-tuning)?**
Alpaca format: `{"instruction": ..., "input": ..., "output": ...}`. ChatML format: `{"messages": [{"role": "user", "content": ...}, {"role": "assistant", "content": ...}]}`. ChatML is more standard for chat models.

**Q18. What is RLHF?**
Reinforcement Learning from Human Feedback: 1) SFT on demonstrations, 2) Human annotators rank model outputs, 3) Train reward model on rankings, 4) PPO optimises language model to maximise reward. Used to make ChatGPT/Claude follow instructions and be helpful.

**Q19. What is DPO and how is it different from RLHF?**
Direct Preference Optimisation: directly optimise on preference pairs (chosen/rejected) without a separate reward model or PPO. Simpler, more stable, computationally cheaper. Often comparable or better results than RLHF in practice.

---

## Agents

**Q20. What is an AI agent?**
An LLM system that can autonomously take multi-step actions: use tools (search, code execution, APIs), maintain memory, and make decisions to achieve a goal. Key loop: perceive → plan → act → observe → repeat.

**Q21. What is the ReAct framework?**
Reason + Act: model alternates between Thought (reasoning about what to do), Action (calling a tool), and Observation (seeing the result). Repeat until task complete. More reliable than single-step tool use.

**Q22. What is LangGraph used for?**
Building stateful agent workflows as graphs. Nodes = functions, Edges = transitions, State = shared dictionary. Supports conditional edges (routing), cycles (loops until done), and checkpointing (save/resume). Better control than LangChain AgentExecutor for complex agents.

**Q23. What is MCP (Model Context Protocol)?**
Open standard by Anthropic for connecting LLMs to external tools and data sources. MCP Server: exposes tools + resources. MCP Client: LLM consumes tools. Standardises tool integration across different LLM providers.

---

## Production and Safety

**Q24. How would you reduce LLM costs in production?**
Model routing (cheap model for simple queries), prompt caching (Anthropic/Google), batch API (for non-realtime), response caching (Redis for identical queries), max_tokens limit, shorter prompts via summarisation.

**Q25. What is vLLM and why is it important?**
vLLM is a high-throughput LLM serving library using PagedAttention (manages GPU KV cache like OS paging). Achieves 10–24x higher throughput than HuggingFace transformers. Key for production open-source LLM serving.

**Q26. What are guardrails in LLM applications?**
Mechanisms to control model behaviour: input guardrails (validate/sanitise user input), output guardrails (check for harmful content, hallucinations, format compliance). Tools: NeMo Guardrails, Llama Guard, Guardrails AI.

**Q27. How do you evaluate an LLM application?**
Automated: RAGAS metrics, G-Eval, task-specific accuracy, BLEU/ROUGE for generation. Human: thumbs up/down, direct rating, preference ranking. LLM-as-judge: use a stronger model to score outputs. Monitor: latency, token usage, error rate, user feedback in production.

---

## Multimodal

**Q28. What is a Vision Language Model (VLM)?**
LLM that can process both text and images. Architecture: visual encoder (e.g., CLIP) encodes image into patch embeddings, projected into LLM embedding space. Examples: GPT-4V, Gemini, Claude Vision, LLaVA, InternVL.

**Q29. What is Whisper and what can it do?**
OpenAI's open-source ASR model. Trained on 680K hrs of multilingual audio. Can transcribe (speech-to-text), translate (to English), identify language. 9 model sizes from tiny to large-v3. Very robust to accents and noise.

**Q30. What are diffusion models? How are they different from GANs?**
Diffusion: learn to reverse a gradual noising process (add noise forward, denoise backward). Stable training, diverse high-quality outputs, controllable. GANs: generator vs discriminator adversarial game. GANs are faster at inference but harder to train (mode collapse, instability). Diffusion models now dominate image generation.

---

*See also: [ML Questions](ml_questions.md) | [Deep Learning Questions](dl_questions.md) | [System Design](system_design.md)*
