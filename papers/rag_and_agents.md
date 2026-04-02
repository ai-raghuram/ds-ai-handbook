# RAG and Agents Papers

---

## Retrieval-Augmented Generation

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | 2020 | Lewis et al. (Meta) | Original RAG paper: dense retrieval + seq2seq generation | [arxiv](https://arxiv.org/abs/2005.11401) |
| REALM: Retrieval-Enhanced Language Model Pre-Training | 2020 | Guu et al. (Google) | Pre-train with retrieval integrated into the model | [arxiv](https://arxiv.org/abs/2002.08909) |
| HyDE: Precise Zero-Shot Dense Retrieval | 2022 | Gao et al. | Generate hypothetical document → embed → retrieve | [arxiv](https://arxiv.org/abs/2212.10496) |
| RAGAS: Automated Evaluation of RAG | 2023 | Es et al. | Faithfulness + context precision + answer relevancy metrics | [arxiv](https://arxiv.org/abs/2309.15217) |
| Self-RAG: Learning to Retrieve, Generate, and Critique | 2023 | Asai et al. | Model decides when to retrieve + critiques its own output | [arxiv](https://arxiv.org/abs/2310.11511) |
| FLARE: Active Retrieval Augmented Generation | 2023 | Jiang et al. | Retrieve only when model is uncertain | [arxiv](https://arxiv.org/abs/2305.06983) |

---

## Tool Use and Function Calling

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ Toolformer: Language Models Can Teach Themselves to Use Tools | 2023 | Schick et al. (Meta) | Self-supervised learning of when and how to call APIs | [arxiv](https://arxiv.org/abs/2302.04761) |
| AnyTool: Self-Reflective Hierarchical Agents | 2024 | Du et al. | Hierarchical agent selects tools from a large toolset | [arxiv](https://arxiv.org/abs/2402.04253) |

---

## Agent Frameworks and Reasoning

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| ⭐ ReAct: Synergising Reasoning and Acting in LLMs | 2022 | Yao et al. (Google, Princeton) | Interleave Thought → Action → Observation loops | [arxiv](https://arxiv.org/abs/2210.03629) |
| ⭐ Generative Agents: Interactive Simulacra of Human Behaviour | 2023 | Park et al. (Stanford) | 25 LLM agents in a social simulation — memory + planning | [arxiv](https://arxiv.org/abs/2304.03442) |
| AutoGPT: Autonomous AI Agent | 2023 | Gravitas | Self-prompting agent with long-term memory (influential in practice) | [GitHub](https://github.com/Significant-Gravitas/AutoGPT) |
| LangGraph: Building Language Agents as Graphs | 2024 | LangChain | Stateful cyclic graphs for agent control flow | [GitHub](https://github.com/langchain-ai/langgraph) |
| CrewAI: Role-Playing Multi-Agent Collaboration | 2024 | Moura | Role-based agents with sequential + hierarchical processes | [GitHub](https://github.com/crewAIInc/crewAI) |

---

## Memory in Agents

| Paper | Year | Authors | Summary | Link |
|-------|------|---------|---------|------|
| MemGPT: Towards LLMs as Operating Systems | 2023 | Packer et al. | Hierarchical memory management for LLMs | [arxiv](https://arxiv.org/abs/2310.08560) |
| Cognitive Architectures for Language Agents (CoALA) | 2023 | Sumers et al. | Framework for agent memory, action, and decision-making | [arxiv](https://arxiv.org/abs/2309.02427) |
