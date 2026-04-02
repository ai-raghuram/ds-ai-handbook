# Vector Databases

> Used to store and search high-dimensional embeddings. Core component of RAG pipelines and semantic search.

---

## Comparison at a Glance

| Database | Type | Persistence | Best For | Scale |
|----------|------|------------|----------|-------|
| ⭐ FAISS | Local library | Optional | Prototyping, local RAG | Millions |
| ⭐ ChromaDB | Local + cloud | Yes | Local dev, persistent RAG | Thousands–Millions |
| Pinecone | Cloud-managed | Yes | Production, zero-ops | Billions |
| Qdrant | Open-source + cloud | Yes | Production with filtering | Billions |
| Weaviate | Open-source + cloud | Yes | Hybrid search + GraphQL | Billions |
| Milvus | Open-source + cloud | Yes | High-throughput production | Billions |
| pgvector | PostgreSQL extension | Yes | Already using PostgreSQL | Millions |
| Redis Vector | Redis extension | Yes | Low-latency, existing Redis | Millions |

---

## FAISS (Facebook AI Similarity Search)

- **Type:** In-memory library (not a database)
- **Strength:** Extremely fast, no setup
- **Weakness:** No persistence by default, no metadata filtering
- **Index types:** `IndexFlatL2`, `IndexFlatIP` (cosine), `IndexIVFFlat` (approximate)
- **Install:** `pip install faiss-cpu` or `pip install faiss-gpu`
- **Docs:** [github.com/facebookresearch/faiss](https://github.com/facebookresearch/faiss)

---

## ChromaDB

- **Type:** Local persistent store (also has cloud)
- **Strength:** Simple API, metadata filtering, good DX
- **Use case:** Local development, teaching, small-to-medium RAG apps
- **Install:** `pip install chromadb`
- **Docs:** [docs.trychroma.com](https://docs.trychroma.com/)

---

## Pinecone

- **Type:** Fully managed cloud
- **Strength:** Zero infrastructure, extremely scalable, free tier available
- **Use case:** Production RAG, enterprise semantic search
- **Install:** `pip install pinecone-client`
- **Docs:** [docs.pinecone.io](https://docs.pinecone.io/)

---

## Qdrant

- **Type:** Open-source (self-host or cloud)
- **Strength:** Rich payload filtering, Rust-based performance, HNSW indexing
- **Use case:** Production with complex metadata filtering needs
- **Install:** `pip install qdrant-client` (connect to Docker or cloud)
- **Docs:** [qdrant.tech/documentation](https://qdrant.tech/documentation/)

---

## pgvector

- **Type:** PostgreSQL extension
- **Strength:** No new infrastructure if you already use PostgreSQL, SQL familiar
- **Use case:** Add vector search to existing Postgres applications
- **Install:** `pip install pgvector` + enable extension in Postgres
- **Docs:** [github.com/pgvector/pgvector](https://github.com/pgvector/pgvector)

---

## Key Concepts

| Concept | Description |
|---------|-------------|
| Embedding | Dense vector representation of text/image/audio |
| Cosine similarity | Angle between vectors — measures semantic similarity |
| L2 distance | Euclidean distance — measures magnitude difference |
| HNSW | Hierarchical Navigable Small World — fast approximate nearest neighbour index |
| IVF | Inverted File Index — clusters vectors for faster search (approximate) |
| Flat index | Exact search — accurate but slow for large datasets |
| Metadata filtering | Filter results by additional attributes (date, category, author) |
| Hybrid search | Combine dense (semantic) + sparse (BM25 keyword) search |
