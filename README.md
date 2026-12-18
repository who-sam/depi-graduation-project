# MIND - Notes App on AWS EKS (DEPI DevOps Capstone)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Kubernetes](https://img.shields.io/badge/EKS-1.34-blue.svg)](https://aws.amazon.com/eks/)
[![Go](https://img.shields.io/badge/Go-1.23-00ADD8.svg)](https://golang.org/)
[![React](https://img.shields.io/badge/React-18.2-61DAFB.svg)](https://reactjs.org/)

> DEPI DevOps team capstone (Jul–Dec 2025): a small React + Go + PostgreSQL notes app, deployed to AWS EKS with Terraform, a Jenkins CI pipeline and ArgoCD GitOps.

This is a learning project, not a production system. The sections below describe what is actually in the repositories, including the parts that are still missing.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Team & My Role](#team--my-role)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Pipeline Flow](#pipeline-flow)
- [Quick Start](#quick-start)
- [Security](#security)
- [Monitoring](#monitoring)
- [Known Limitations](#known-limitations)
- [License](#license)

---

## 🎯 Project Overview

**MIND** is a notes application used as the workload for an end-to-end DevOps pipeline:

- **Application**: React frontend + Go (Gin) backend + PostgreSQL
- **Infrastructure as Code**: Terraform for the VPC, IAM, security groups and EKS cluster, plus Helm releases for ArgoCD and kube-prometheus-stack
- **CI**: Jenkins builds both images, runs a Trivy scan (report-only), pushes to Docker Hub and bumps the image tags in the manifests repo
- **CD**: ArgoCD syncs the plain Kubernetes manifests from the manifests repo to the cluster

### App Features

- JWT authentication with bcrypt password hashing
- Create, edit, delete, star and search notes
- 5 note colors and 4 status types
- Multi-stage Docker builds for both images

---

## 👥 Team & My Role

Team capstone. My part: most of the Jenkins CI pipeline and the ArgoCD manifests, and about half of the Terraform, including the ArgoCD and monitoring Helm releases.

---

## 🏗️ Architecture

### What runs on the cluster

```
┌───────────────────────────────────────────────────────────────┐
│                      AWS (us-east-1)                          │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │        Amazon EKS cluster (Kubernetes 1.34)             │  │
│  │        Managed node groups: t3.medium, one per AZ       │  │
│  │                                                         │  │
│  │  namespace: notes-app                                   │  │
│  │  ┌──────────────────┐   ┌──────────────────┐            │  │
│  │  │ frontend         │   │ backend          │            │  │
│  │  │ Deployment (x2)  │   │ Deployment (x2)  │            │  │
│  │  │ React + Nginx    │   │ Go + Gin         │            │  │
│  │  └────────┬─────────┘   └────────┬─────────┘            │  │
│  │   Service type LoadBalancer   Service type LoadBalancer │  │
│  │   (Classic ELB, HTTP)         (Classic ELB, HTTP :8080) │  │
│  │                                  │                      │  │
│  │                         ┌────────▼─────────┐            │  │
│  │                         │ postgres         │            │  │
│  │                         │ Deployment (x1)  │            │  │
│  │                         │ + 10Gi gp3 PVC   │            │  │
│  │                         │ (EBS CSI driver) │            │  │
│  │                         └──────────────────┘            │  │
│  │                                                         │  │
│  │  namespace: argocd      ArgoCD (Helm, via Terraform)    │  │
│  │  namespace: monitoring  kube-prometheus-stack (Helm)    │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  VPC (10.0.0.0/16)                                      │  │
│  │  ├─ Public subnets  (us-east-1a, us-east-1b)            │  │
│  │  ├─ Private subnets (us-east-1a, us-east-1b) - nodes    │  │
│  │  ├─ NAT gateway per AZ                                  │  │
│  │  └─ Internet gateway                                    │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### Application

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│   Frontend   │──────▶│   Backend    │──────▶│  PostgreSQL  │
│  React 18.2  │ HTTP  │  Go 1.23     │  SQL  │     15       │
│  Vite build  │       │  Gin REST    │       │              │
│  Port: 80    │       │  Port: 8080  │       │  Port: 5432  │
└──────────────┘       └──────────────┘       └──────────────┘
```

---

## 🛠️ Technology Stack

### Infrastructure & DevOps
| Tool | Purpose |
|------|---------|
| **Terraform** | VPC, IAM, security groups, EKS, EBS CSI add-on, ArgoCD and monitoring Helm releases |
| **AWS EKS 1.34** | Managed Kubernetes |
| **Jenkins** | CI (app images) and a separate Terraform pipeline (apply/destroy) |
| **Trivy** | Image vulnerability scan (report-only) |
| **Docker Hub** | Image registry |
| **ArgoCD** | GitOps sync of the Kubernetes manifests |
| **kube-prometheus-stack** | Prometheus + Grafana |

### Application
| Component | Technology |
|-----------|------------|
| **Frontend** | React 18.2 + Vite, served by Nginx |
| **Backend** | Go 1.23 + Gin + GORM |
| **Database** | PostgreSQL 15 |
| **Auth** | JWT (HS256) + bcrypt |
| **Styling** | Tailwind CSS |

### AWS Services
- **EKS** - Kubernetes control plane, control-plane logs to CloudWatch
- **VPC / EC2** - Network and t3.medium worker nodes
- **EBS (gp3)** - Persistent volumes via the EBS CSI driver
- **ELB** - Classic load balancers created by `LoadBalancer` Services
- **KMS** - Envelope encryption for Kubernetes Secrets in etcd
- **S3** - Terraform remote state

---

## 📁 Repository Structure

This umbrella repo pulls the four project repositories in as git submodules:

```
depi-graduation-project/
├── MIND/                      # App source: frontend/, backend/, docker-compose
├── mind-infra-pipeline/       # Terraform (VPC, IAM, SGs, EKS, ArgoCD, monitoring) + Jenkinsfile
├── mind-jenkins-ci-pipeline/  # Jenkinsfile: build, scan, push, bump manifests
├── mind-argocd-pipeline/      # Kubernetes manifests synced by ArgoCD
├── mind-docs/                 # React/Vite site that renders the project docs
└── monitoring/                # Standalone kube-prometheus-stack values and ServiceMonitors
                               # (manual Helm install; Terraform installs the same chart)
```

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/who-sam/depi-graduation-project.git
```

| Repository | Description |
|------------|-------------|
| [MIND](https://github.com/who-sam/MIND) | Frontend + backend source |
| [mind-infra-pipeline](https://github.com/who-sam/mind-infra-pipeline) | Terraform EKS provisioning |
| [mind-jenkins-ci-pipeline](https://github.com/who-sam/mind-jenkins-ci-pipeline) | Jenkins CI |
| [mind-argocd-pipeline](https://github.com/who-sam/mind-argocd-pipeline) | Kubernetes manifests (GitOps) |

---

## 🔄 Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     INFRASTRUCTURE (mind-infra-pipeline)                │
├─────────────────────────────────────────────────────────────────────────┤
│  Jenkins job, run manually with ACTION=apply or ACTION=destroy          │
│  1. terraform init → plan → apply                                       │
│  2. Creates: VPC, IAM roles, security groups, EKS cluster, node groups, │
│     KMS key, CloudWatch control-plane logs, EBS CSI add-on              │
│  3. Installs ArgoCD and kube-prometheus-stack with Helm                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     CI (mind-jenkins-ci-pipeline)                       │
├─────────────────────────────────────────────────────────────────────────┤
│  Triggered by a GitHub push webhook                                     │
│  1. Checkout MIND source                                                │
│  2. Build frontend and backend images (in parallel)                     │
│  3. Trivy scan, HIGH/CRITICAL, report-only (does not fail the build)    │
│  4. Push to Docker Hub:                                                 │
│     whosam1/notes-app-frontend:<git-sha> and :latest                    │
│     whosam1/notes-app-backend:<git-sha>  and :latest                    │
│  5. sed the new tag into the manifests and push to mind-argocd-pipeline │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     CD (mind-argocd-pipeline)                           │
├─────────────────────────────────────────────────────────────────────────┤
│  ArgoCD watches the repo and syncs:                                     │
│  - Namespace notes-app, gp3 StorageClass                                │
│  - PostgreSQL Deployment (1 replica) + 10Gi PVC                         │
│  - Backend and frontend Deployments (2 replicas each)                   │
│  - Services (frontend and backend as LoadBalancer)                      │
│  The postgres-secrets Secret is created by hand from the .example file  │
│  (it is deliberately not stored in Git).                                │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

- AWS account and AWS CLI configured
- Terraform 1.0+, kubectl, Docker
- Docker Hub account
- Jenkins server (for the CI pipeline)

### Step 1: Deploy infrastructure

```bash
git clone https://github.com/who-sam/mind-infra-pipeline.git
cd mind-infra-pipeline

# Fill in your own values (account ID, your IP, Grafana password)
cp terraform.tfvars.example terraform.tfvars

terraform init
terraform plan
terraform apply

aws eks update-kubeconfig --region us-east-1 --name my-eks-project-dev-cluster
```

### Step 2: Set up the CI pipeline

```bash
# 1. Jenkins credentials:
#    - dockerhub-credentials (username + password)
#    - github-token (to push manifest updates)
# 2. Create a pipeline job from https://github.com/who-sam/mind-jenkins-ci-pipeline
# 3. Add a GitHub webhook on the MIND repository
```

### Step 3: Deploy with ArgoCD

```bash
git clone https://github.com/who-sam/mind-argocd-pipeline.git
cd mind-argocd-pipeline

# Create the app secret (not stored in Git)
cp postgres-secrets.yaml.example postgres-secrets.yaml   # fill in values
kubectl apply -f namespace.yaml -f postgres-secrets.yaml

argocd app create notes-app \
  --repo https://github.com/who-sam/mind-argocd-pipeline.git \
  --path . \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace notes-app \
  --sync-policy automated
```

### Step 4: Access the application

```bash
kubectl get svc -n notes-app frontend-service
# Open http://<EXTERNAL-IP>
# Demo login: demo@example.com / demo123456
```

### Step 5: Tear down

```bash
cd mind-infra-pipeline
terraform destroy
```

EKS, the NAT gateways and the load balancers are billed by the hour, so destroy the stack when you are done.

---

## 🔒 Security

What is in place:

- JWT authentication with bcrypt password hashing
- KMS envelope encryption for Kubernetes Secrets (EKS)
- Worker nodes in private subnets, egress through NAT
- Dedicated IAM roles for the cluster and node group
- No secrets in the current tree: Terraform variables, the Kubernetes Secret and the app `.env` all use committed `*.example` templates
- Trivy image scan in CI (report-only)

Not in place yet (see [Known Limitations](#known-limitations)): TLS, an Ingress, NetworkPolicies, and a secrets manager.

---

## 📊 Monitoring

- **CloudWatch Logs** - EKS control-plane logs (api, audit, authenticator, controllerManager, scheduler)
- **Prometheus + Grafana** - kube-prometheus-stack installed by Terraform, with cluster and node metrics and three custom Grafana dashboards
- **Probes** - liveness and readiness probes on PostgreSQL (`pg_isready`)

The backend does not expose a `/metrics` endpoint yet, so there are no application-level metrics.

---

## ⚠️ Known Limitations

Things a production setup would need that this project does not have:

- **No TLS / Ingress.** The frontend and backend are each exposed over plain HTTP through their own Classic ELB. There is no Ingress controller and no cert-manager.
- **No autoscaling for the app.** Replica counts are fixed (2 frontend, 2 backend, 1 database). There is no HPA for the app and no Cluster Autoscaler for the node group.
- **Single-instance database.** PostgreSQL runs as a 1-replica Deployment with a ReadWriteOnce EBS volume: no replication, no automated backups, and the volume is tied to one AZ.
- **Health probes** exist only for PostgreSQL, not for the frontend or backend.
- **Secrets** are created by hand with `kubectl`. Sealed Secrets or External Secrets with AWS Secrets Manager would be the next step.
- **Trivy is report-only.** It does not block vulnerable images.

---

## 🧪 Local Development

```bash
cd MIND
cp .env.example .env   # optional: set JWT_SECRET
docker compose -f docker-compose.dev.yml up
# http://localhost:3000
```

---

## 📝 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
