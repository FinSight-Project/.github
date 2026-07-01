# FinSight

> An AI-powered platform that turns unstructured financial documents into trusted, queryable data — built end-to-end with a production-grade DevOps workflow (Terraform, EKS, Jenkins, ArgoCD, and full observability).

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [CI/CD Pipeline](#cicd-pipeline)
- [Observability](#observability)
- [Cost Controls](#cost-controls)
- [Contact](#contact)

## Overview

FinSight is a web application for small businesses and their accountants. Business owners upload receipts and invoices; an LLM extracts structured financial fields from each document; an accountant reviews the extracted data beside the original file, edits mistakes, and approves or rejects it. Approved records become available for filtering, financial summaries, and natural-language Q&A.

This is a portfolio project: the application itself is the vehicle for demonstrating a complete, GitOps-driven DevOps pipeline. The work spans five repositories that together cover application code, infrastructure as code, CI, continuous delivery, and observability.

Key features:

- **Three-tier app** — React SPA, FastAPI backend, PostgreSQL + object storage
- **LLM document extraction** via AWS Bedrock with a human-in-the-loop review step
- **Immutable image pipeline** — Jenkins builds, tests, scans, and publishes to ECR
- **GitOps delivery** — ArgoCD reconciles the cluster from a single Git repository
- **Infrastructure as code** — VPC, EKS, ECR, S3, and IAM provisioned with Terraform
- **Full observability** — EFK logging stack plus the kube-prometheus-stack for metrics and alerts

## Architecture

A monolithic FastAPI backend serves a React frontend, backed by PostgreSQL for structured data and S3/MinIO for document storage. Everything runs on Amazon EKS. Infrastructure is provisioned with Terraform, images are built by Jenkins and stored in ECR, and ArgoCD continuously deploys the declared state from the GitOps repository.

```
            Developer push
                  │
                  ▼
         ┌─────────────────┐      ┌──────────────┐
         │     Jenkins     │─────▶│     ECR      │
         │ test·build·scan │      │ (images)     │
         └────────┬────────┘      └──────┬───────┘
                  │ bump image tag       │ pull
                  ▼                      ▼
         ┌─────────────────┐      ┌──────────────────────────┐
         │ finsight-gitops │◀────▶│   ArgoCD  (in cluster)   │
         │  (Helm + Argo)  │ sync │                          │
         └─────────────────┘      └────────────┬─────────────┘
                                                │ helm upgrade
                                                ▼
                                   ┌──────────────────────────┐
                                   │   Amazon EKS (Terraform) │
                                   │  frontend · backend · db │
                                   │  EFK · Prometheus/Grafana│
                                   └──────────────────────────┘
```

## Technology Stack

| Category             | Technologies                                                        |
| -------------------- | ------------------------------------------------------------------- |
| **Infrastructure**   | AWS (EKS, ECR, S3, EBS, IAM/IRSA, Secrets Manager), Terraform        |
| **Containerization** | Docker (multi-stage builds), Helm, Kubernetes                        |
| **CI/CD**            | Jenkins (shared library), ArgoCD (GitOps), GitHub                    |
| **Security**         | External Secrets Operator, cert-manager, ECR image scanning, IRSA    |
| **Observability**    | EFK (Elasticsearch · Fluent Bit · Kibana), kube-prometheus-stack     |
| **Backend**          | Python 3.12, FastAPI, SQLAlchemy, Alembic, AWS Bedrock              |
| **Frontend**         | React 18, TypeScript, Vite, Tailwind CSS                            |
| **Database**         | PostgreSQL                                                          |

## Repository Layout

This project is split across five repositories under the [`FinSight-Project`](https://github.com/FinSight-Project) GitHub organization. Each has its own detailed README.

| Repository                                                                              | Purpose                                                              |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| [finsight-backend](https://github.com/FinSight-Project/finsight-backend)                | FastAPI service — auth, documents, LLM extraction, review, Q&A       |
| [finsight-frontend](https://github.com/FinSight-Project/finsight-frontend)              | React + TypeScript single-page application                          |
| [finsight-jenkins-library](https://github.com/FinSight-Project/finsight-jenkins-library)| Shared Jenkins pipeline library used by both app repos              |
| [finsight-infra](https://github.com/FinSight-Project/finsight-infra)                    | Terraform for AWS infrastructure (VPC, EKS, ECR, S3) + local compose |
| [finsight-gitops](https://github.com/FinSight-Project/finsight-gitops)                  | Helm charts and ArgoCD config — the cluster's source of truth        |

## Prerequisites

- AWS account with credentials configured, plus the AWS CLI
- Terraform >= 1.5
- Docker and Docker Compose
- `kubectl` and Helm 3
- A running Jenkins controller (for the CI pipelines)

## Getting Started

For local development you only need the `finsight-infra` compose file, which wires the backend, frontend, PostgreSQL, and MinIO together:

```bash
git clone https://github.com/FinSight-Project/finsight-backend.git
git clone https://github.com/FinSight-Project/finsight-frontend.git
git clone https://github.com/FinSight-Project/finsight-infra.git

cd finsight-infra
docker compose --profile db --profile storage up --build
```

- Frontend: http://localhost:5173
- Backend API + docs: http://localhost:8000/docs

To deploy to the cloud, provision infrastructure from `finsight-infra`, then bootstrap ArgoCD from `finsight-gitops`. See each repo's README for the full procedure.

## CI/CD Pipeline

Both application repos use a single `Jenkinsfile` that loads the shared library and calls `backendPipeline()` / `frontendPipeline()`. The pipeline tests, builds, scans, publishes, and triggers a GitOps deploy:

```mermaid
graph LR
    A[Push to GitHub] --> B[Jenkins: lint + test]
    B --> C[Build & smoke-test image]
    C --> D[Publish to ECR + git tag]
    D --> E[Bump tag in finsight-gitops]
    E --> F[ArgoCD syncs to EKS]
```

## Observability

- **Logs** — Fluent Bit ships container logs to Elasticsearch, explored in Kibana (the EFK stack).
- **Metrics & alerts** — the kube-prometheus-stack collects metrics (the backend exposes `/metrics` via the Prometheus instrumentator) and surfaces them in Grafana with Alertmanager rules.

## Cost Controls

EKS node groups can be scaled to zero outside working hours to avoid paying for idle EC2 capacity, while EBS-backed persistent volumes are retained. See `finsight-infra/scripts/` (`scale-up.sh`, `scale-down.sh`, `destroy-all.sh`).

## Contact

Maintained by the FinSight-Project author — butto.adan2@gmail.com

Organization: [github.com/FinSight-Project](https://github.com/FinSight-Project)
