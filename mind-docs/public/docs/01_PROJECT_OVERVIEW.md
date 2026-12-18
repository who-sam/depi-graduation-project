# MIND Project - Complete Overview

**Document Version:** 1.1  
**Last Updated:** December 2026  
**Author:** Hossam Rashed  
**Project:** DEPI DevOps team capstone (Jul–Dec 2025)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Background](#project-background)
3. [Business Objectives](#business-objectives)
4. [System Architecture Overview](#system-architecture-overview)
5. [Technology Stack Justification](#technology-stack-justification)
6. [Key Features and Capabilities](#key-features-and-capabilities)
7. [Project Structure](#project-structure)
8. [Team and Roles](#team-and-roles)
9. [Project Outcomes](#project-outcomes)
10. [Future Roadmap](#future-roadmap)

---

## Executive Summary

**MIND** is a small notes application used as the workload for the DEPI DevOps team capstone (Jul–Dec 2025). The goal of the project was to practice the full DevOps lifecycle: Terraform for AWS infrastructure, Jenkins for CI, ArgoCD for GitOps delivery to AWS Elastic Kubernetes Service (EKS), and Prometheus/Grafana for monitoring.

It is a learning project, not a production system. The sections below describe what is actually implemented and call out what is not.

### Key Highlights

- **Full-Stack Application**: React frontend talking to a Go (Gin) REST API backed by PostgreSQL
- **Containerized**: Three components (frontend, backend, database) running as Kubernetes Deployments
- **Infrastructure as Code**: VPC, IAM, security groups, EKS and Helm releases (ArgoCD, kube-prometheus-stack) managed by Terraform
- **CI/CD**: Jenkins builds and pushes images and updates the manifests repo; ArgoCD syncs the manifests to the cluster
- **Multi-AZ nodes**: Worker nodes spread over two availability zones (the database itself is a single replica)

### Project Scale

| Metric | Value |
|--------|-------|
| **Repositories** | 4 Git repositories (plus an umbrella repo with submodules) |
| **Infrastructure Components** | VPC, EKS, EC2 worker nodes, Classic ELBs, EBS volumes, KMS, S3 state |
| **Application Components** | 3 (frontend, backend, PostgreSQL) |
| **Application Pods** | 5 (2 frontend, 2 backend, 1 PostgreSQL) |
| **Pipelines** | Terraform (Jenkins, manual), CI (Jenkins, on push), CD (ArgoCD) |

---

## Project Background

### Genesis

The MIND project was created as a comprehensive demonstration of DevOps engineering capabilities, combining cloud infrastructure management, containerization, orchestration, and automation practices. It serves multiple purposes:

1. **Capstone Project**: Team project for the DEPI DevOps track
2. **Learning Exercise**: Hands-on practice with Terraform, Jenkins, Docker, Kubernetes and ArgoCD
3. **Portfolio Project**: A concrete, inspectable example of the toolchain working end to end

### Problem Statement

Modern software development requires seamless integration between development, infrastructure, and operations. Organizations need:

- Rapid, reliable deployment capabilities
- Infrastructure that scales automatically with demand
- Security built into every layer
- Observable, maintainable systems
- Cost-effective cloud resource utilization

MIND works through these concerns end to end at small scale. Several production concerns (TLS, autoscaling, database HA and backups) are deliberately out of scope and listed under [Future Roadmap](#future-roadmap).

### Target Audience

This project and its documentation serve:

- **DevOps Engineers**: Reference architecture for Kubernetes deployments
- **Cloud Architects**: AWS infrastructure design patterns
- **Developers**: Full-stack application development with modern frameworks
- **Technical Recruiters**: Comprehensive skill demonstration
- **Students**: Learning resource for cloud-native development

---

## Business Objectives

### Primary Objectives

**1. Practice the DevOps Toolchain**
- Provision AWS infrastructure with Terraform modules
- Build, scan and publish container images from a Jenkins pipeline
- Deliver to Kubernetes with a GitOps workflow (ArgoCD)

**2. Automate the Path from Commit to Cluster**
- A push to the application repo builds new images and updates the manifests automatically
- ArgoCD picks up manifest changes without manual `kubectl apply`

**3. Learn Operational Basics**
- Monitoring with Prometheus and Grafana
- Handling secrets without committing them to Git
- Tearing infrastructure down to control cost

### Secondary Objectives

- **Documentation**: Written guides for each part of the system
- **Modularity**: Separate Terraform modules and separate repositories per concern
- **Teamwork**: Splitting work across a team using several repositories

---

## System Architecture Overview

### High-Level Architecture

The MIND system follows a three-tier architecture deployed on AWS:

```
┌─────────────────────────────────────────────────────────────────┐
│                     AWS Cloud (us-east-1)                       │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │           Amazon EKS Cluster (Kubernetes 1.34)            │  │
│  │                                                           │  │
│  │   ┌──────────────┐    ┌──────────────┐    ┌───────────┐   │  │
│  │   │  Presentation│    │   Business   │    │    Data   │   │  │
│  │   │     Layer    │───▶│     Logic    │───▶│   Layer   │   │  │
│  │   │              │    │              │    │           │   │  │
│  │   │ React + Nginx│    │   Go + Gin   │    │PostgreSQL │   │  │
│  │   │  2 Replicas  │    │  2 Replicas  │    │Deployment │   │  │
│  │   │              │    │              │    │1 rep + PVC│   │  │
│  │   └──────────────┘    └──────────────┘    └───────────┘   │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              Network Layer (VPC 10.0.0.0/16)              │  │
│  │                                                           │  │
│  │  • Public Subnets (us-east-1a, us-east-1b)                │  │
│  │  • Private Subnets (us-east-1a, us-east-1b)               │  │
│  │  • Internet Gateway                                       │  │
│  │  • NAT Gateway (one per AZ)                               │  │
│  │  • Route Tables & Security Groups                         │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Architecture Principles

**1. Separation of Concerns**
- Frontend handles presentation logic only
- Backend manages business logic and data validation
- Database layer focuses on data persistence

**2. Scalability (Partial)**
- Frontend and backend run 2 replicas each behind a Service; replica counts are fixed (no HPA)
- The node groups have min/max sizes, but no Cluster Autoscaler is installed
- PostgreSQL uses a PersistentVolumeClaim (10Gi gp3 EBS)

**3. Security Basics**
- Worker nodes in private subnets
- Kubernetes Secrets encrypted at rest with KMS (EKS envelope encryption)
- JWT-based authentication, bcrypt password hashing
- Dedicated IAM roles for the cluster and node group
- Not in place: TLS (traffic is plain HTTP), NetworkPolicies, a secrets manager

**4. Availability (Partial)**
- Worker nodes in two availability zones
- Rolling updates for the frontend and backend Deployments
- Liveness/readiness probes on PostgreSQL; Kubernetes restarts failed pods
- PostgreSQL is a single replica with a ReadWriteOnce volume, so it is a single point of failure

**5. Observability**
- EKS control-plane logs in CloudWatch
- Prometheus and Grafana (kube-prometheus-stack, installed by Terraform) for cluster and node metrics
- No application-level metrics yet (the backend does not expose `/metrics`); no tracing

---

## Technology Stack Justification

### Frontend: React 18.2 + Vite

**Why React?**
- Industry-standard frontend framework with massive ecosystem
- Component-based architecture promotes reusability
- Virtual DOM provides excellent performance
- Strong TypeScript support for type safety

**Why Vite?**
- Lightning-fast hot module replacement during development
- Optimized production builds with tree-shaking
- Native ES modules support
- Significantly faster than webpack-based alternatives

**Alternatives Considered:**
- Vue.js: Excellent but smaller ecosystem
- Angular: More opinionated, steeper learning curve
- Next.js: Adds unnecessary complexity for this use case

### Backend: Go 1.23 + Gin Framework

**Why Go?**
- Exceptional performance with low memory footprint
- Built-in concurrency support (goroutines)
- Fast compilation and excellent for containerization
- Strong standard library
- Statically typed with great tooling

**Why Gin?**
- High-performance HTTP framework
- Express-like API familiar to developers
- Extensive middleware ecosystem
- JSON validation and binding
- Excellent documentation

**Alternatives Considered:**
- Node.js + Express: Higher memory usage, callback complexity
- Python + FastAPI: Slower performance, larger container images
- Java + Spring Boot: Heavier runtime, longer startup times

### Database: PostgreSQL 15

**Why PostgreSQL?**
- Production-proven relational database
- ACID compliance for data integrity
- Rich feature set (JSON, full-text search, extensions)
- Excellent performance and scalability
- Strong community and tooling support

**Alternatives Considered:**
- MySQL: Less advanced features
- MongoDB: Document model unnecessary for this schema
- Amazon RDS: Higher cost, less control for learning purposes

### Container Orchestration: Kubernetes (EKS 1.34)

**Why Kubernetes?**
- Industry standard for container orchestration
- Declarative configuration
- Built-in service discovery and load balancing
- Self-healing capabilities
- Horizontal and vertical scaling
- Cloud-agnostic (portable)

**Why AWS EKS?**
- Managed Kubernetes control plane
- Integrated with AWS services (IAM, VPC, ELB)
- Automatic upgrades and patching
- High availability out of the box
- Cost-effective for production workloads

**Alternatives Considered:**
- Docker Swarm: Limited features, declining adoption
- Nomad: Smaller ecosystem, less enterprise support
- ECS: AWS-specific, less portable

### Infrastructure as Code: Terraform

**Why Terraform?**
- Cloud-agnostic declarative syntax
- Massive provider ecosystem
- State management for infrastructure tracking
- Plan/apply workflow prevents accidents
- Reusable modules

**Alternatives Considered:**
- CloudFormation: AWS-specific, verbose YAML
- Pulumi: Less mature, programming language dependency
- CDK: More complex, tighter AWS coupling

### CI/CD: Jenkins + ArgoCD

**Why Jenkins?**
- Highly extensible with plugins
- Self-hosted for complete control
- Familiar to most teams
- Pipeline-as-code (Jenkinsfile)
- Free and open-source

**Why ArgoCD?**
- GitOps-native deployment model
- Declarative continuous delivery
- Automatic synchronization with Git
- Web UI for deployment visualization
- Kubernetes-native

**Alternatives Considered:**
- GitHub Actions: Less control, cost at scale
- GitLab CI: Requires GitLab infrastructure
- Spinnaker: Overly complex for this scale
- Flux: Less mature UI and features

---

## Key Features and Capabilities

### Application Features

**User Authentication**
- JWT-based stateless authentication (HS256)
- bcrypt password hashing (`bcrypt.DefaultCost`, i.e. 10)
- Token stored in the browser's localStorage
- Demo account seeded on backend startup

**Note Management**
- Create, read, update, delete (CRUD) operations
- Plain-text note content
- 5 note colors
- Status values: note, In Progress, Done, No Status
- Star/favorite notes and a starred-notes page
- Search by note title (client-side)
- Created/updated timestamps

**User Interface**
- Dark theme
- Responsive layout

### Infrastructure Capabilities

**Scaling**
- Fixed replica counts: 2 frontend, 2 backend, 1 PostgreSQL
- Node group per AZ with min/max sizes (no Cluster Autoscaler, no HPA)
- Kubernetes Services load-balance across the replicas

**Availability**
- Worker nodes in us-east-1a and us-east-1b
- Rolling updates for the frontend and backend
- PostgreSQL uses the `Recreate` strategy and a single EBS volume

**Security**
- KMS-encrypted Kubernetes Secrets
- Private subnets for worker nodes
- Security groups for the cluster and nodes
- Container image scanning with Trivy (report-only; it does not block the build)
- Secrets are created in the cluster by hand from a template, not stored in Git
- Not in place: TLS, NetworkPolicies, encrypted gp3 StorageClass (the option is commented out)

**Observability**
- CloudWatch control-plane logs
- Prometheus + Grafana with three custom dashboards
- No application metrics or tracing yet

**Recovery**
- Terraform state in S3, so the infrastructure can be recreated
- All Kubernetes configuration is in Git (ArgoCD can resync it)
- No automated database backups

---

## Project Structure

### Repository Organization

The MIND project uses a **multi-repository** approach for clear separation of concerns:

```
MIND Project Ecosystem
│
├── 1. MIND (Source Code)
│   ├── frontend/          # React application
│   ├── backend/           # Go API server
│   └── docker-compose.yml # Local development
│
├── 2. mind-infra-pipeline (Infrastructure)
│   ├── modules/           # Terraform modules
│   │   ├── vpc/
│   │   ├── eks/
│   │   ├── iam/
│   │   ├── security-groups/
│   │   ├── argocd/        # ArgoCD Helm release
│   │   └── monitoring/    # kube-prometheus-stack Helm release + dashboards
│   ├── main.tf
│   ├── variables.tf
│   ├── terraform.tfvars.example
│   └── Jenkinsfile
│
├── 3. mind-jenkins-ci-pipeline (Continuous Integration)
│   └── Jenkinsfile        # Build, scan, push, update manifests
│
└── 4. mind-argocd-pipeline (Continuous Deployment)
    ├── namespace.yaml
    ├── sc-gp3-csi.yaml
    ├── postgres-deployment.yaml, postgres-pvc.yaml, postgres-service.yaml
    ├── backend-deployment.yaml, backend-service.yaml
    ├── frontend-deployment.yaml, frontend-service.yaml
    └── postgres-secrets.yaml.example   # template; the real Secret is not in Git
```

### Why Multi-Repository?

**Advantages:**
- **Separation of Concerns**: Clear boundaries between code, infrastructure, and deployment
- **Access Control**: Different teams can have different permissions
- **Independent Versioning**: Each component evolves at its own pace
- **Smaller Repositories**: Faster clones, easier CI/CD
- **Clear Ownership**: Each repo has a specific purpose

**Trade-offs:**
- More complex dependency management
- Requires coordination between repositories
- More Git administration overhead

---

## Team and Roles

MIND was built as a **team capstone** for the DEPI DevOps track (Jul–Dec 2025), with the work split across the four repositories.

**My part (Hossam Rashed):** most of the Jenkins CI pipeline and the ArgoCD manifests, and about half of the Terraform, including the ArgoCD and monitoring Helm releases.

### External Services

- **AWS**: Cloud infrastructure provider
- **Docker Hub**: Container registry
- **GitHub**: Source control
- **Open Source Community**: Tool and framework providers

---

## Project Outcomes

No load tests, uptime measurements or cost reports were produced, so this section lists what was demonstrated rather than performance numbers.

**Demonstrated**
- `terraform apply` creates the VPC, EKS cluster, node groups, ArgoCD and monitoring stack; `terraform destroy` removes them
- A push to the MIND repo triggers Jenkins, which builds both images, scans them, pushes them to Docker Hub and commits the new tags to the manifests repo
- ArgoCD syncs the new tags to the cluster and the app is reachable through the frontend load balancer
- Grafana dashboards show cluster and node metrics

**Not measured**
- Response times, throughput and concurrent users
- Uptime / MTTR
- Test coverage (there is no automated test suite)

---

## Future Roadmap

### Done
✅ Full-stack application (auth, notes CRUD, starring, search)  
✅ Terraform for VPC, IAM, security groups, EKS, EBS CSI driver  
✅ Jenkins CI pipeline with Trivy scan (report-only)  
✅ ArgoCD GitOps delivery  
✅ Prometheus and Grafana via kube-prometheus-stack  

### Not Done Yet (production gaps)
📋 TLS and an Ingress controller instead of one Classic ELB per Service  
📋 HPA for the frontend/backend and a Cluster Autoscaler  
📋 Database HA and automated backups (or a managed database such as RDS)  
📋 Liveness/readiness probes for the frontend and backend  
📋 Application metrics (`/metrics`), alerting rules and tracing  
📋 Secrets from AWS Secrets Manager (External Secrets) or Sealed Secrets  
📋 Trivy as a blocking gate; automated tests in CI  

### App Ideas
📋 Tags and categories, sorting, export  
📋 Rich text editor and attachments  
📋 Note sharing  

---

## Conclusion

MIND is a small but complete example of the DevOps lifecycle, from code commit to a running deployment on EKS, built by a team as a learning capstone. It is not production-ready; the gaps are listed in the roadmap above.

This documentation suite provides detailed insights into every aspect of the system, enabling stakeholders to understand, operate, and extend the platform effectively.

### Next Steps

- Review [Infrastructure Guide](02_INFRASTRUCTURE_GUIDE.md) for AWS and Terraform details
- Explore [Application Architecture](03_APPLICATION_ARCHITECTURE.md) for code structure
- Follow [Deployment Guide](05_DEPLOYMENT_GUIDE.md) to set up your own instance
- Consult [Operations Manual](06_OPERATIONS_MANUAL.md) for day-to-day management

<!-- --- -->
<!---->
<!-- **Document Information** -->
<!-- - **Version:** 1.0 -->
<!-- - **Last Updated:** December 2025 -->
<!-- - **Next Review:** March 2025 -->
<!-- - **Maintainer:** Hossam Rashed -->
<!-- - **License:** MIT -->
