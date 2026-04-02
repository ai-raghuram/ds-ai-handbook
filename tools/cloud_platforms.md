# Cloud Platforms for ML

---

## Google Cloud Platform (GCP)

| Service | Purpose | Free Tier |
|---------|---------|-----------|
| ⭐ Vertex AI | Managed ML training, prediction, pipelines | $300 credit (new accounts) |
| Cloud Run | Deploy Docker containers (serverless) | 2M req/month free |
| Google Colab | Jupyter notebooks with free GPU/TPU | Free tier + Pro |
| Google Colab Pro | Better GPUs, longer runtimes | $10/month |
| GCS (Cloud Storage) | Object storage for datasets and models | 5GB free |
| Artifact Registry | Docker image registry | 0.5GB free |
| BigQuery | Analytical warehouse | 10GB storage + 1TB queries free |
| Vertex AI Workbench | Managed Jupyter notebooks | Paid |

**Why GCP for learning:** Best free tier ($300), Colab integration, Vertex AI is mature.

---

## Amazon Web Services (AWS)

| Service | Purpose | Free Tier |
|---------|---------|-----------|
| ⭐ SageMaker | Managed ML training + endpoints | 250 hrs t2.medium/month (12 mo) |
| ⭐ Bedrock | Managed LLM APIs (Claude, LLaMA, Titan) | Pay-per-token |
| S3 | Object storage | 5GB (12 months) |
| ECR | Docker container registry | 500MB (always free) |
| Lambda | Serverless functions | 1M req/month free |
| EC2 | Virtual machines (GPU instances) | t2.micro free (12 months) |

**Why AWS for jobs:** Most enterprise job postings require AWS skills.

---

## Microsoft Azure

| Service | Purpose | Free Tier |
|---------|---------|-----------|
| Azure Machine Learning | Managed ML platform | $200 credit (new accounts) |
| Azure OpenAI Service | GPT-4, DALL-E with enterprise compliance | Pay-per-token |
| Azure Container Registry | Docker registry | 10GB (12 months) |
| Azure Functions | Serverless | 1M executions/month |
| Blob Storage | Object storage | 5GB (12 months) |

**Why Azure:** Enterprise focus, compliance, Microsoft ecosystem.

---

## Specialised ML Cloud Platforms

| Platform | Focus | Free Tier |
|----------|-------|-----------|
| ⭐ HuggingFace Hub | Model hosting, datasets, Spaces (Gradio/Streamlit demos) | Free tier |
| Replicate | Run ML models via API | Pay-per-second |
| Modal | Serverless GPU functions | $30/month credit |
| Lambda Labs | GPU cloud (cheaper than AWS) | Pay-per-hour |
| RunPod | GPU cloud for training | Pay-per-hour |
| CoreWeave | High-end GPU infrastructure | Pay-per-hour |
| Kaggle | Notebooks + GPU + competitions | Free (30 hrs GPU/week) |

---

## Cost Comparison (Rough, 2025–2026)

| Instance | Cloud | $/hr | GPU | Use Case |
|----------|-------|------|-----|----------|
| T4 | GCP / Colab | $0.35–0.50 | 16GB VRAM | QLoRA fine-tuning |
| A100 40GB | AWS / Lambda | $3–4 | 40GB VRAM | Full fine-tuning |
| A100 80GB | RunPod / CoreWeave | $2–3 | 80GB VRAM | Large model training |
| H100 80GB | RunPod / Lambda | $3.50–5 | 80GB VRAM | Fastest training |

---

## When to Use Which

| Scenario | Recommendation |
|----------|---------------|
| Learning + prototyping | Google Colab Free / Kaggle |
| Deploying a Streamlit/FastAPI app | GCP Cloud Run (free tier generous) |
| Enterprise ML job requirement | AWS SageMaker |
| Publishing and sharing models | HuggingFace Hub |
| LLM API access | AWS Bedrock (Claude) or direct API |
| Cheap GPU for training | RunPod or Lambda Labs |
