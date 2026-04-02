# ML System Design

> Common design questions with structured answers. Each follows: Requirements → High-Level Design → Key Components → Challenges → Scale.

---

## How to Answer ML System Design Questions

**Structure your answer in 5 steps:**
1. **Clarify requirements** — scale, latency, accuracy tradeoff, data availability
2. **Frame the ML problem** — task type, input/output, success metrics
3. **Data pipeline** — collection, labelling, preprocessing, storage
4. **Model design** — algorithm choice, features, training strategy
5. **Serving + monitoring** — API design, latency, drift detection, retraining

---

## Question 1: Design a Recommendation System

**Use case:** E-commerce (like Amazon) or streaming (like Netflix)

**Clarify:**
- How many users/items? (millions/millions)
- Real-time or batch recommendations?
- Cold start: new user, new item?

**Two-Stage Architecture:**

```
User request
     ↓
Stage 1: Candidate Generation (fast, approximate)
  - Collaborative filtering (matrix factorisation, ALS)
  - Two-tower model: user embedding + item embedding → cosine similarity
  - Output: top-200 candidates from millions
     ↓
Stage 2: Ranking (accurate, slower)
  - Gradient boosted trees (LightGBM) or neural ranker
  - Features: user history, item metadata, context (time, device)
  - Output: top-10 ranked recommendations
     ↓
Business rules layer (filter out-of-stock, enforce diversity)
```

**Cold Start:**
- New user: popularity-based + onboarding survey
- New item: content-based using item features

**Metrics:** CTR, conversion rate, time-on-platform, diversity

---

## Question 2: Design a Fraud Detection System

**Clarify:**
- Real-time (card swipe) or batch (end-of-day review)?
- False positive tolerance (blocking real transactions is costly)?

**Architecture:**

```
Transaction event (real-time stream: Kafka)
     ↓
Feature engineering
  - Transaction features: amount, merchant category, time
  - Velocity features: transactions in last 1min / 1hr / 24hr
  - Behavioural: deviation from user's usual pattern
     ↓
Model scoring (< 100ms latency)
  - LightGBM or neural network
  - Risk score → threshold → approve / flag / decline
     ↓
Flagged → manual review queue
     ↓
Analyst labels → feedback loop for retraining
```

**Key Challenges:**
- Extreme imbalance (< 0.1% fraud): SMOTE, class weights, anomaly detection
- Adversarial: fraudsters adapt → model drift, need frequent retraining
- Latency: feature store (Redis) for low-latency feature serving

**Metrics:** Precision, Recall, F1, $ value of prevented fraud

---

## Question 3: Design a RAG Chatbot for Enterprise Documents

**Clarify:**
- Document types: PDF, Word, HTML, Email?
- Multi-tenant (different users see different docs)?
- Latency requirement: < 2s?

**Architecture:**

```
Offline (Indexing Pipeline):
  Documents → Load (unstructured) → Chunk (RecursiveTextSplitter)
  → Embed (text-embedding-3-small) → Store (Pinecone/Qdrant with metadata)

Online (Query Pipeline):
  User query
  → Rephrase query (HyDE or multi-query rewriting)
  → Hybrid retrieval: dense (cosine) + sparse (BM25) → reranker
  → Top-5 chunks → build prompt
  → LLM (Claude Sonnet) → stream response to user
  → Log to LangFuse (trace, evaluate, monitor)
```

**Key Design Decisions:**
- Chunking: ~512 tokens, 50 token overlap, include document title in each chunk
- Metadata filtering: user_id, document_id, date for tenant isolation
- Evaluation: RAGAS on ground truth QA pairs, A/B test new retrieval approaches

**Metrics:** RAGAS faithfulness > 0.85, latency p95 < 2.5s, user thumbs up rate

---

## Question 4: Design a Real-Time Sentiment Analysis System

**Use case:** Monitor social media mentions for a brand

**Architecture:**

```
Data ingestion: Twitter/Reddit API → Kafka topic
     ↓
Stream processing: Kafka consumer → preprocessing (normalise, deduplicate)
     ↓
Model inference: DistilBERT sentiment model
  - Batch 32 tweets together for throughput
  - GPU inference server (vLLM or TorchServe)
     ↓
Results → Elasticsearch (search + aggregate)
     ↓
Dashboard: Grafana real-time sentiment chart
     ↓
Alerts: Slack notification if negative spike > threshold
```

**Monitoring:**
- Model: drift detection on input text distribution
- Infrastructure: latency, throughput, queue depth (Kafka lag)

---

## Question 5: Scale an ML Model to 1 Million Users

**Starting point:** Flask app + sklearn model on a single server

**Step 1 — Containerise:** Docker → deploy on Kubernetes  
**Step 2 — Scale API:** Load balancer + horizontal pod autoscaler (HPA on CPU/RPS)  
**Step 3 — Cache:** Redis cache for identical or near-identical requests  
**Step 4 — Model optimisation:** ONNX export + quantisation (int8) → 2–4x faster inference  
**Step 5 — Async processing:** Queue heavy requests (Celery + Redis), return job ID, poll for result  
**Step 6 — CDN:** Cache static assets (feature definitions, model metadata) at edge  
**Step 7 — Feature store:** Pre-compute expensive features (Feast/Redis), serve at low latency  
**Step 8 — Monitor:** p99 latency, error budget, auto-alert

---

## Question 6: Design a Search Ranking System

**Clarify:** Web search? Internal enterprise search? E-commerce product search?

**Learning-to-Rank Architecture:**

```
Query → Query understanding (spell correction, expansion, intent classification)
     ↓
Candidate retrieval (inverted index — Elasticsearch / BM25)
  → Top-1000 candidates in < 50ms
     ↓
Feature engineering
  - Query-doc features: BM25 score, TF-IDF, query term coverage
  - Document features: PageRank, recency, engagement metrics
  - User features: click history, location, device
     ↓
Learning-to-Rank model (LambdaMART / LightGBM Ranker)
  → Top-10 results
     ↓
Served to user + log clicks for future training labels
```

**Online Evaluation:** A/B test → compare CTR, MRR@10, NDCG@10
