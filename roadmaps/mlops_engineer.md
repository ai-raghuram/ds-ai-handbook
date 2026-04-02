# Roadmap: MLOps Engineer — Deploying and Operating ML in Production
> Prerequisite: Intermediate roadmap or equivalent. Timeline: 2–3 months.

---

## Phase 1: Experiment Tracking and Reproducibility

- [ ] MLflow: log params, metrics, artifacts; model registry; compare runs
- [ ] DVC: version datasets and models alongside git
- [ ] Hydra: manage complex experiment configs
- [ ] Reproducible environments: conda, pip, Docker
- **Resources:** [MLOps Tools](../tools/mlops.md)

---

## Phase 2: Containerisation and Orchestration

- [ ] Docker: Dockerfile, build, run, compose, registries (Hub, ECR, GCR)
- [ ] Docker Compose: multi-container ML apps (API + DB + model)
- [ ] Kubernetes basics: pods, deployments, services, scaling (concept)
- [ ] Helm charts for ML deployments (concept)

---

## Phase 3: Model Serving

- [ ] FastAPI: REST endpoint, Pydantic validation, async, middleware
- [ ] Model serving frameworks: vLLM (LLMs), TorchServe (PyTorch), Triton Inference Server
- [ ] Batch vs online inference: tradeoffs
- [ ] Model optimisation: ONNX export, quantisation, TensorRT
- [ ] Load balancing and horizontal scaling

---

## Phase 4: CI/CD for ML

- [ ] GitHub Actions: build → test → push Docker image → deploy
- [ ] Automated testing: unit tests, integration tests, model performance tests
- [ ] Pre-commit hooks: linting, formatting, type checking
- [ ] Feature stores: Feast (concept — centralised feature management)
- [ ] ML pipelines: Prefect, Airflow, or Kubeflow Pipelines (one deep dive)

---

## Phase 5: Model Monitoring

- [ ] Types of drift: data drift, concept drift, label drift
- [ ] Drift detection: PSI, KS test, Chi-square
- [ ] Monitoring tools: Evidently AI, Arize, Whylogs
- [ ] Retraining strategies: scheduled, triggered, champion-challenger pattern
- [ ] A/B testing and shadow mode deployment
- [ ] SLAs: p50/p95/p99 latency, uptime, error budgets
- **Resources:** [MLOps & Infra Papers](../papers/mlops_and_infra.md)

---

## Phase 6: Cloud Platforms

- [ ] GCP: Cloud Run, Vertex AI (training + prediction + pipelines), GCS, Artifact Registry
- [ ] AWS: SageMaker (training + endpoints), S3, ECR, Lambda
- [ ] Azure: Azure ML, Azure Container Registry
- [ ] Managed ML platforms comparison: when to use what
- **Resources:** [Cloud Platforms](../tools/cloud_platforms.md)

---

## Phase 7: Advanced Topics

- [ ] Feature stores: Feast, Tecton, Hopsworks
- [ ] Data quality: Great Expectations, Soda
- [ ] Cost monitoring: cloud cost dashboards, auto-scaling policies
- [ ] Multi-region deployment and disaster recovery (concept)
- [ ] Green ML: carbon footprint of training, efficient hardware choices

---

## Milestone Checklist

- [ ] Has containerised and deployed an ML model as a REST API
- [ ] Has set up MLflow tracking for at least one experiment
- [ ] Has written a GitHub Actions workflow that trains and deploys a model
- [ ] Can explain p99 latency and why it matters more than p50
- [ ] Has generated a drift report with Evidently AI on real data

---

## Project Ideas
→ [Intermediate Project Ideas](../projects/intermediate_ideas.md) | [Advanced Project Ideas](../projects/advanced_ideas.md)
