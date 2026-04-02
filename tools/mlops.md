# MLOps Tools

---

## Experiment Tracking

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ MLflow | Experiment tracking, model registry, serving | `pip install mlflow` |
| Weights & Biases | Experiment tracking + visualisation + reports | `pip install wandb` |
| Neptune.ai | Experiment tracking for large teams | `pip install neptune` |
| ClearML | Open-source MLOps platform | `pip install clearml` |

---

## Data Versioning

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ DVC | Version datasets and models with Git | `pip install dvc` |
| LakeFS | Git-like versioning for data lakes | Docker / SaaS |
| Delta Lake | ACID transactions on data lakes | Apache Spark |

---

## Model Monitoring

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ Evidently AI | Data drift + model performance reports | `pip install evidently` |
| Arize AI | Production ML monitoring | SaaS |
| Whylogs | Statistical profiling for monitoring | `pip install whylogs` |
| Prometheus + Grafana | Metrics collection and dashboards | Docker images |
| Seldon Alibi Detect | Drift detection library | `pip install alibi-detect` |

---

## Model Serving

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ FastAPI | Build REST APIs for model serving | `pip install fastapi uvicorn` |
| BentoML | Package + serve ML models | `pip install bentoml` |
| Seldon Core | Kubernetes-native model serving | Helm chart |
| Triton Inference Server | NVIDIA, multi-framework GPU serving | Docker image |
| TorchServe | PyTorch model serving | `pip install torchserve` |

---

## Containerisation

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ Docker | Container build and run | [docker.com](https://docker.com) |
| Docker Compose | Multi-container orchestration | bundled with Docker |
| Kubernetes (K8s) | Container orchestration at scale | [kubernetes.io](https://kubernetes.io) |
| Podman | Daemonless Docker alternative | [podman.io](https://podman.io) |

---

## Pipeline Orchestration

| Tool | Purpose | Install |
|------|---------|---------|
| ⭐ Prefect | Python-native workflow orchestration | `pip install prefect` |
| Apache Airflow | DAG-based workflow scheduler | `pip install apache-airflow` |
| Kubeflow Pipelines | Kubernetes ML pipeline platform | Helm chart |
| ZenML | MLOps pipeline framework | `pip install zenml` |
| Metaflow (Netflix) | Data science workflow tool | `pip install metaflow` |

---

## Feature Stores

| Tool | Purpose |
|------|---------|
| ⭐ Feast | Open-source feature store | `pip install feast` |
| Hopsworks | Managed feature store + model registry | SaaS |
| Tecton | Enterprise feature platform | SaaS |

---

## CI/CD for ML

| Tool | Purpose |
|------|---------|
| ⭐ GitHub Actions | Automate test → train → deploy pipelines | Built into GitHub |
| CML (Continuous ML) | ML-specific CI/CD reports in PRs (Iterative.ai) | `pip install cml` |
| Jenkins | General CI/CD (older, enterprise) | docker pull jenkins |
