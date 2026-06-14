# 🚀 From Commit to Production

> A complete DevOps, GitOps, Kubernetes, and Observability platform built around a Machine Learning Sentiment Analysis service.

[![Python](https://img.shields.io/badge/Python-3.11-blue)]()
[![Docker](https://img.shields.io/badge/Docker-Containerized-blue)]()
[![Kubernetes](https://img.shields.io/badge/Kubernetes-k3d-326ce5)]()
[![GitOps](https://img.shields.io/badge/GitOps-ArgoCD-orange)]()
[![Monitoring](https://img.shields.io/badge/Prometheus-Grafana-red)]()

---

## 🎯 Project Overview

Most machine learning projects stop after training a model.

Production systems do not.

This project focuses on the **entire software delivery lifecycle**, demonstrating how a machine learning application can move safely and reliably from a developer's laptop to a monitored Kubernetes environment.

Rather than concentrating on model complexity, the goal was to build the engineering platform surrounding the application:

- Automated Continuous Integration
- Containerized Delivery
- GitOps-based Deployments
- Progressive Canary Releases
- Kubernetes Orchestration
- Monitoring & Observability
- Software Supply Chain Visibility

Every change follows the same journey:

```text
Code
  ↓
Validation
  ↓
Containerization
  ↓
GitOps Promotion
  ↓
Kubernetes Deployment
  ↓
Canary Release
  ↓
Monitoring & Observability
```

---

# 🏗 Architecture

The following diagram illustrates the complete platform architecture and deployment workflow.

<p align="center">
  <img src="docs/architecture.png" width="100%">
</p>

---

# 📖 The Story of a Deployment

Imagine a developer pushes a new feature, bug fix, or model improvement.

That change does not immediately reach production.

Instead, it travels through a controlled pipeline designed to guarantee quality, reliability, traceability, and operational visibility.

---

## 1️⃣ Continuous Integration

The journey begins with a Git push.

Every commit automatically triggers a CI pipeline running on **Gitea Actions**.

Before any deployment is possible, the application must pass several quality gates:

### Code Quality

- Ruff linting
- Coding standards enforcement
- Static code analysis

### Type Safety

- Mypy type checking
- Validation of type annotations
- Early bug detection

### Automated Testing

- Pytest test execution
- API validation
- Model and preprocessing verification

### Results

✅ 14/14 Tests Passing

✅ 95% Test Coverage

Only validated code is allowed to continue.

---

## 2️⃣ Building a Production Artifact

Once validation succeeds, the application is packaged into a Docker image.

The image is built using a multi-stage Docker build to keep the runtime lightweight and secure.

Key characteristics:

- Python 3.11 Slim
- Multi-stage build
- Non-root execution
- Reproducible image generation

Every image receives two tags:

```text
latest
<git-sha>
```

Example:

```text
ml-sentiment-app:latest
ml-sentiment-app:a4f9d72
```

This creates a direct relationship between source code and deployment artifacts.

---

## 3️⃣ Supply Chain Visibility

Before the image leaves the CI pipeline, an SBOM (Software Bill of Materials) is generated using Syft.

The generated SPDX report provides visibility into:

- Installed dependencies
- Package versions
- Software components
- Licensing information

This improves traceability and software supply chain transparency.

---

## 4️⃣ GitOps Promotion

Application code and deployment configuration are intentionally separated.

### Application Repository

Contains:

- Source code
- Tests
- Dockerfile
- CI workflows

### GitOps Repository

Contains:

- Kubernetes manifests
- Kustomize overlays
- ArgoCD configuration
- Monitoring resources

This separation creates a clear audit trail between development and deployment decisions.

---

## 5️⃣ Kubernetes Deployment

Deployment is managed through Kubernetes using a GitOps workflow.

ArgoCD continuously watches the GitOps repository and automatically synchronizes the cluster whenever a deployment change is approved.

The cluster state is never modified manually.

Git remains the single source of truth.

---

## 6️⃣ Progressive Delivery

Traditional deployments replace all application instances at once.

This project uses **Argo Rollouts** to deploy changes gradually.

Traffic is shifted using a Canary strategy:

| Step | Canary Traffic |
|--------|--------|
| 1 | 20% |
| 2 | 40% |
| 3 | 60% |
| 4 | 80% |
| 5 | 100% |

This approach allows new versions to be validated under real traffic before full promotion.

Benefits include:

- Reduced deployment risk
- Faster rollback decisions
- Safer production releases

---

## 7️⃣ Observability

Deployment is only half of the story.

The platform must also be observable.

The application exposes Prometheus metrics through a dedicated endpoint:

```http
GET /metrics
```

### Custom Metrics

#### Request Volume

```text
prediction_requests_total
```

Tracks request throughput across endpoints.

#### Prediction Distribution

```text
prediction_label_total
```

Tracks model prediction outcomes.

#### Request Latency

```text
prediction_request_duration_seconds
```

Measures application response times.

---

## 📊 Monitoring Dashboard

Prometheus continuously collects metrics while Grafana provides operational visibility.

The dashboard includes:

### Request Rate

Incoming prediction requests per second.

### Error Rate

Detection of failed requests and service instability.

### Prediction Latency

Performance monitoring using:

- p50
- p95
- p99

latency percentiles.

### Resource Consumption

Per-pod monitoring of:

- CPU Usage
- Memory Usage

This allows deployment health and performance to be monitored in real time.

---

# 🛠 Technology Stack

| Layer | Technology |
|---------|------------|
| API Service | FastAPI |
| ML Engine | TextBlob |
| Testing | Pytest |
| Linting | Ruff |
| Type Checking | Mypy |
| Containerization | Docker |
| CI Platform | Gitea Actions |
| Registry | Docker Registry |
| GitOps | ArgoCD |
| Progressive Delivery | Argo Rollouts |
| Orchestration | Kubernetes (k3d) |
| Configuration Management | Kustomize |
| Monitoring | Prometheus |
| Visualization | Grafana |
| SBOM Generation | Syft |

---

# 🎯 Engineering Practices Demonstrated

- Continuous Integration (CI)
- GitOps Workflows
- Infrastructure as Code (IaC)
- Kubernetes Operations
- Progressive Delivery
- Canary Deployments
- Container Security
- Supply Chain Visibility
- Automated Quality Gates
- Observability Engineering

---

# 📈 Project Outcomes

✅ Automated CI Pipeline

✅ 95% Test Coverage

✅ Multi-Stage Docker Build

✅ Git SHA Versioned Images

✅ Automated Artifact Generation

✅ SBOM Creation

✅ GitOps Continuous Delivery

✅ ArgoCD Automated Synchronization

✅ Canary Release Strategy

✅ Prometheus Metrics Collection

✅ Grafana Dashboards

✅ Kubernetes-Based Deployment

---

## 💡 Key Takeaway

This project demonstrates how a machine learning service can be operated using modern DevOps and MLOps practices, transforming a simple API into a production-ready platform with automated delivery, controlled releases, and full operational visibility.