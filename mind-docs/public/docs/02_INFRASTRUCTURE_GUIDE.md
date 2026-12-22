# MIND Infrastructure Guide

**Document Version:** 1.1  
**Last Updated:** December 2026  
**Repository:** [mind-infra-pipeline](https://github.com/who-sam/mind-infra-pipeline)

> MIND is a DEPI DevOps team capstone (Jul–Dec 2025), not a production system. Code blocks in this guide are excerpts of the real Terraform in mind-infra-pipeline unless they are explicitly labeled as examples.

---

## Table of Contents

1. [Infrastructure Overview](#infrastructure-overview)
2. [AWS Architecture](#aws-architecture)
3. [Terraform Structure](#terraform-structure)
4. [VPC and Networking](#vpc-and-networking)
5. [EKS Cluster Configuration](#eks-cluster-configuration)
6. [IAM and Security](#iam-and-security)
7. [Storage](#storage)
8. [Cost Estimate](#cost-estimate)
9. [Recovery](#recovery)
10. [Infrastructure Pipeline](#infrastructure-pipeline)
11. [Known Issues](#known-issues)

---

## Infrastructure Overview

### Design Goals

- **Infrastructure as Code**: AWS resources and the cluster add-ons (ArgoCD, monitoring) are defined in Terraform
- **Modules**: Separate modules for VPC, IAM, security groups, EKS, ArgoCD and monitoring
- **Multi-AZ worker nodes**: One managed node group per availability zone
- **Basic security**: Nodes in private subnets, KMS encryption for Kubernetes Secrets, control-plane logging

### Infrastructure Components

```
AWS Account (us-east-1)
│
├── VPC (10.0.0.0/16)
│   ├── Public Subnets (2 AZs)
│   ├── Private Subnets (2 AZs)
│   ├── Internet Gateway
│   ├── NAT Gateway (1 per AZ, single_nat_gateway = false)
│   └── Route Tables
│
├── EKS Cluster (Kubernetes 1.34)
│   ├── Control Plane (managed by AWS)
│   ├── Managed node groups: one per private subnet, t3.medium, ON_DEMAND
│   ├── KMS key for Secret encryption
│   ├── CloudWatch log group (7-day retention)
│   └── Add-ons
│       └── aws-ebs-csi-driver (managed add-on, IRSA role)
│           (CoreDNS, kube-proxy and VPC CNI are the EKS defaults, not managed by Terraform)
│
├── IAM
│   ├── Cluster role
│   ├── Node role
│   ├── OIDC provider (for IRSA)
│   └── EBS CSI driver role
│
├── Security Groups
│   ├── EKS cluster SG
│   └── Node SG
│
└── Helm releases (on the cluster)
    ├── ArgoCD (argo-cd chart)
    └── kube-prometheus-stack (Prometheus, Grafana, Alertmanager)
```

---

## AWS Architecture

### Region and Availability Zones

**Region:** us-east-1 (N. Virginia), configurable with `aws_region`.

**Availability Zones Used:** us-east-1a and us-east-1b.

The Terraform state bucket is in eu-west-1 (see `backend.tf`); only the state lives there.

### Multi-AZ Layout

```
┌────────────────────────────────────────────────────────────┐
│                    Availability Zone 1a                    │
├────────────────────────────────────────────────────────────┤
│ Public Subnet                  │ Private Subnet            │
│ 10.0.1.0/24                    │ 10.0.11.0/24              │
│                                │                           │
│ • NAT Gateway                  │ • Node group 1            │
│ • Classic ELB nodes            │ • App, ArgoCD and         │
│                                │   monitoring pods         │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                    Availability Zone 1b                    │
├────────────────────────────────────────────────────────────┤
│ Public Subnet                  │ Private Subnet            │
│ 10.0.2.0/24                    │ 10.0.12.0/24              │
│                                │                           │
│ • NAT Gateway                  │ • Node group 2            │
│ • Classic ELB nodes            │ • App, ArgoCD and         │
│                                │   monitoring pods         │
└────────────────────────────────────────────────────────────┘
```

There is a single PostgreSQL pod. Its EBS volume lives in one AZ, so the database is not replicated across zones.

### Network Traffic Flow

**Inbound user request (plain HTTP, no TLS):**
```
User → Classic ELB (frontend-service) → Frontend pod (Nginx)
                                        └─ /api → backend-service → Backend pod → postgres-service → PostgreSQL pod
```

The backend also has its own `LoadBalancer` Service (port 8080), so the API is reachable directly as well.

**Outbound internet access:**
```
Pod (private subnet) → NAT Gateway → Internet Gateway → Internet
```

---

## Terraform Structure

### Repository Layout

```
mind-infra-pipeline/
│
├── main.tf                     # Module wiring + aws-auth ConfigMap
├── variables.tf                # Input variables
├── outputs.tf                  # Output values
├── providers.tf                # AWS, Kubernetes and Helm providers
├── backend.tf                  # S3 backend for state
├── terraform.tfvars.example    # Sanitized variable template
├── .terraform.lock.hcl         # Provider lock file
├── Jenkinsfile                 # apply/destroy pipeline
│
└── modules/
    ├── vpc/                    # VPC, subnets, IGW, NAT, routes
    ├── iam/                    # Cluster and node roles
    ├── security-groups/        # Cluster and node SGs
    ├── eks/                    # Cluster, node groups, KMS, logs, EBS CSI add-on + IRSA
    ├── argocd/                 # ArgoCD Helm release
    └── monitoring/             # kube-prometheus-stack Helm release, dashboards
```

### Backend (backend.tf)

```hcl
terraform {
  backend "s3" {
    bucket       = "hello-devops-production-terraform-state-who"
    key          = "eks/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

State locking uses S3 native locking (`use_lockfile`), not DynamoDB.

### Variables

All inputs are set in `terraform.tfvars`, which is git-ignored. Copy `terraform.tfvars.example` to start. The relevant defaults from the example:

```hcl
project_name = "my-eks-project"
environment  = "dev"
aws_region   = "us-east-1"

# ============================================================================
# VPC CONFIGURATION
# ============================================================================
vpc_cidr             = "10.0.0.0/16"
availability_zones   = ["us-east-1a", "us-east-1b"]
public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24"]
private_subnet_cidrs = ["10.0.11.0/24", "10.0.12.0/24"]
enable_nat_gateway   = true
single_nat_gateway   = false
enable_dns_hostnames = true
enable_dns_support   = true

# ============================================================================
# EKS CONFIGURATION
# ============================================================================
cluster_version           = "1.34"
node_group_desired_size   = 3
node_group_min_size       = 3
node_group_max_size       = 6
node_instance_types       = ["t3.medium"]
node_disk_size            = 20
enable_cluster_encryption = true
```

---

## VPC and Networking

### VPC Configuration

**CIDR Block:** 10.0.0.0/16

| Subnet Type | CIDR | AZ | Purpose |
|-------------|------|----|---------|
| Public 1 | 10.0.1.0/24 | us-east-1a | NAT gateway, load balancers |
| Public 2 | 10.0.2.0/24 | us-east-1b | NAT gateway, load balancers |
| Private 1 | 10.0.11.0/24 | us-east-1a | Worker nodes |
| Private 2 | 10.0.12.0/24 | us-east-1b | Worker nodes |

Public subnets are tagged `kubernetes.io/role/elb = 1` and private subnets `kubernetes.io/role/internal-elb = 1`, so Kubernetes knows where to place load balancers.

### Subnets (modules/vpc/main.tf, excerpt)

```hcl
resource "aws_subnet" "public" {
  count                   = length(var.public_subnet_cidrs)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-${var.environment}-public-subnet-${count.index + 1}"
      "kubernetes.io/role/elb" = "1"
      "kubernetes.io/cluster/${var.project_name}-${var.environment}-cluster" = "shared"
    }
  )
}

resource "aws_subnet" "private" {
  count             = length(var.private_subnet_cidrs)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-${var.environment}-private-subnet-${count.index + 1}"
      "kubernetes.io/role/internal-elb" = "1"
      "kubernetes.io/cluster/${var.project_name}-${var.environment}-cluster" = "shared"
    }
  )
}
```

### NAT Gateways (excerpt)

```hcl
resource "aws_eip" "nat" {
  count  = var.enable_nat_gateway ? (var.single_nat_gateway ? 1 : length(var.availability_zones)) : 0
  domain = "vpc"

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-${var.environment}-nat-eip-${count.index + 1}"
    }
  )

  depends_on = [aws_internet_gateway.main]
}

resource "aws_nat_gateway" "main" {
  count         = var.enable_nat_gateway ? (var.single_nat_gateway ? 1 : length(var.availability_zones)) : 0
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-${var.environment}-nat-${count.index + 1}"
    }
  )

  depends_on = [aws_internet_gateway.main]
}
```

### Not configured

- VPC Flow Logs
- Custom Network ACLs (the default ACL is used)

---

## EKS Cluster Configuration

### Cluster Specifications

**Kubernetes Version:** 1.34 (`cluster_version`)  
**Control Plane:** Managed by AWS  
**Networking:** Amazon VPC CNI (EKS default)  
**Endpoint Access:** Public and private (public endpoint open to `0.0.0.0/0`)

### Cluster (modules/eks/main.tf, excerpt)

```hcl
# EKS Cluster
resource "aws_eks_cluster" "main" {
  name     = "${var.project_name}-${var.environment}-cluster"
  role_arn = var.cluster_role_arn
  version  = var.cluster_version

  vpc_config {
    subnet_ids              = concat(var.private_subnet_ids, var.public_subnet_ids)
    endpoint_private_access = true
    endpoint_public_access  = true
    security_group_ids      = [var.cluster_security_group_id]
  }

  dynamic "encryption_config" {
    for_each = var.enable_cluster_encryption ? [1] : []
    content {
      provider {
        key_arn = aws_kms_key.eks[0].arn
      }
      resources = ["secrets"]
    }
  }

  enabled_cluster_log_types = var.cluster_log_types

  depends_on = [
    aws_cloudwatch_log_group.eks_cluster
  ]

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-${var.environment}-cluster"
    }
  )
}

```

### Node Groups (excerpt)

```hcl
# EKS Node Groups - One per Availability Zone for HA
resource "aws_eks_node_group" "main" {
  count           = length(var.private_subnet_ids)
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.project_name}-${var.environment}-node-group-${count.index + 1}"
  node_role_arn   = var.node_role_arn
  subnet_ids      = [var.private_subnet_ids[count.index]]
  version         = var.cluster_version

  scaling_config {
    desired_size = ceil(var.node_group_desired_size / length(var.private_subnet_ids))
    max_size     = ceil(var.node_group_max_size / length(var.private_subnet_ids))
    min_size     = ceil(var.node_group_min_size / length(var.private_subnet_ids))
  }

  update_config {
    max_unavailable = 1
  }

  instance_types = var.node_instance_types
  disk_size      = var.node_disk_size
  capacity_type  = "ON_DEMAND"

  labels = {
    role        = "worker"
    environment = var.environment
    az          = element(split("/", var.private_subnet_ids[count.index]), 1)
  }

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-${var.environment}-node-group-${count.index + 1}"
      "kubernetes.io/cluster/${var.project_name}-${var.environment}-cluster" = "owned"
    }
  )

  depends_on = [
    aws_eks_cluster.main
  ]

  lifecycle {
    create_before_destroy = true
    ignore_changes        = [scaling_config[0].desired_size]
  }
}
```

### Node Group Sizing

Terraform creates **one node group per private subnet** and divides the sizes between them with `ceil(size / 2)`. With the example values (min 3, desired 3, max 6) each group gets min 2, desired 2, max 3, so the cluster runs **4 nodes** and can grow to 6.

`desired_size` is in `ignore_changes`, so after the first apply, changing `node_group_desired_size` has no effect; change it in the console/CLI or adjust `min_size`. There is **no Cluster Autoscaler**, so node counts never change on their own.

**Instance Type:** t3.medium (2 vCPU, 4 GiB RAM, up to 17 pods per node with the VPC CNI defaults), 20 GiB root disk.

### Add-ons

Only the EBS CSI driver is managed by Terraform. It uses an IRSA role bound to the `ebs-csi-controller-sa` service account:

```hcl
# Get the latest EBS CSI driver version
data "aws_eks_addon_version" "ebs_csi" {
  addon_name         = "aws-ebs-csi-driver"
  kubernetes_version = aws_eks_cluster.main.version
  most_recent        = true
}

# Install EBS CSI driver as EKS managed addon
resource "aws_eks_addon" "ebs_csi_driver" {
  cluster_name             = aws_eks_cluster.main.name
  addon_name               = "aws-ebs-csi-driver"
  addon_version            = data.aws_eks_addon_version.ebs_csi.version
  service_account_role_arn = aws_iam_role.ebs_csi_driver.arn

  # Resolve conflicts by overwriting existing resources
  resolve_conflicts_on_create = "OVERWRITE"
  resolve_conflicts_on_update = "OVERWRITE"

  # Preserve the addon on deletion (optional - change to false if you want to delete it)
  preserve = false
```

CoreDNS, kube-proxy and the VPC CNI are the defaults EKS installs; their versions are not pinned in Terraform.

### Cluster Access (aws-auth)

`main.tf` writes the `aws-auth` ConfigMap: the node role plus any `additional_iam_users` / `additional_iam_roles` from `terraform.tfvars` (the example grants one IAM user `system:masters`).

### Helm Releases

- **ArgoCD** (`modules/argocd`): `argo-cd` chart, `argocd-server` exposed as a `LoadBalancer`, run with `--insecure` (HTTP only). Server and repo-server have HPA enabled in the chart values (this is ArgoCD's own autoscaling, not the app's).
- **Monitoring** (`modules/monitoring`): `kube-prometheus-stack` chart, Grafana as a `LoadBalancer`, three custom dashboards, Grafana admin password from the `grafana_admin_password` variable (`set_sensitive`).

---

## IAM and Security

### IAM Roles (modules/iam)

| Role | Policies |
|------|----------|
| Cluster role | `AmazonEKSClusterPolicy`, `AmazonEKSVPCResourceController` |
| Node role | `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly`, `CloudWatchAgentServerPolicy` |
| EBS CSI driver role (IRSA) | `AmazonEBSCSIDriverPolicy` |

### Security Groups (modules/security-groups)

| Rule | Port(s) | Source |
|------|---------|--------|
| Cluster API from anywhere | 443 | `0.0.0.0/0` |
| Node ↔ node | all | node SG |
| Control plane → nodes | 1025-65535, 443 | cluster SG |
| SSH to nodes | 22 | `allowed_ssh_ips` (set your own IP; never `0.0.0.0/0`) |
| Egress | all | `0.0.0.0/0` |

### Encryption

- **Kubernetes Secrets:** envelope-encrypted with a customer-managed KMS key (`enable_key_rotation = true`) when `enable_cluster_encryption = true`
- **EBS volumes:** the `gp3` StorageClass has `encrypted: "true"` commented out, so app volumes are not encrypted unless account-level EBS default encryption is on
- **In transit:** no TLS for the app, ArgoCD or Grafana

---

## Storage

### StorageClass (mind-argocd-pipeline/sc-gp3-csi.yaml)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"  # Make it the default
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  # encrypted: "true"  # Enable encryption (recommended)
  # fsType: ext4
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Delete
allowVolumeExpansion: true
```

### PostgreSQL PVC (mind-argocd-pipeline/postgres-pvc.yaml)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: notes-app
  labels:
    app: postgres
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```

`reclaimPolicy: Delete` means the data is deleted with the PVC. There are no EBS snapshots or database backups.

Prometheus (50Gi), Grafana (10Gi) and Alertmanager (10Gi) also use `gp3` volumes.

---

## Cost Estimate

**Rough estimate** from us-east-1 on-demand list prices, not from an actual bill:

| Resource | Quantity | Approx. Monthly Cost |
|----------|----------|---------------------:|
| EKS control plane | 1 | ~$73 |
| t3.medium nodes | 4 (2 per AZ) | ~$122 |
| NAT gateways | 2 | ~$66 + data processing |
| Classic ELBs | 4 (frontend, backend, ArgoCD, Grafana) | ~$73 + data |
| EBS (node disks, PostgreSQL, Prometheus, Grafana, Alertmanager) | ~160 GiB | ~$12-15 |
| **Total** | | **roughly $350/month before data transfer** |

Everything is billed by the hour, so the team ran `terraform destroy` when the cluster was not in use.

### Ways to Reduce Cost

1. `single_nat_gateway = true` in non-production environments
2. One Ingress controller instead of four Classic ELBs
3. Spot capacity for the node groups
4. Fewer, smaller nodes for a demo workload this size

---

## Recovery

**Infrastructure:**
- Terraform state is stored in S3 (`encrypt = true`, S3 native locking)
- `terraform apply` recreates the whole stack, including ArgoCD and monitoring

**Data:**
- No automated database backups or snapshots. See the Operations Manual for manual `pg_dump` steps.

---

## Infrastructure Pipeline

The Jenkinsfile as committed in mind-infra-pipeline:

```groovy
pipeline {
    agent any

    parameters {
        choice(
            choices: ['apply', 'destroy'],
            description: 'Choose to create or destroy infrastructure',
            name: 'ACTION'
        )
    }

    // triggers {
    //     githubPush()
    // }

    stages {
        stage('Checkout Code') {
            steps {
                echo "🔹 Checking out repository..."
                git branch: 'main', url: 'https://github.com/who-sam/mind-infra-pipeline.git'
            }
        }

        stage('Terraform Init') {
            steps {
                echo "🔹 Initializing Terraform..."
                sh 'terraform init -reconfigure'
            }
        }

        stage('Terraform Plan') {
            when {
                expression { params.ACTION == 'apply' }
            }
            steps {
                echo "🔹 Creating Terraform plan..."
                sh 'terraform plan -out=tfplan'
            }
        }

        stage('Terraform Apply') {
            when {
                expression { params.ACTION == 'apply' }
            }
            steps {
                echo "🔹 Applying Terraform..."
                sh 'terraform apply -auto-approve tfplan'
                echo "✅ Infrastructure deployed successfully!"
            }
        }

        stage('Terraform Destroy') {
            when {
                expression { params.ACTION == 'destroy' }
            }
            steps {
                echo "🗑️ Destroying Terraform infrastructure..."
                sh 'terraform destroy -auto-approve'
                echo "🔥 Infrastructure destroyed successfully!"
            }
        }
    }

    post {
        success {
            echo "🎉 Pipeline completed successfully!"
        }
        failure {
            echo "❌ Pipeline failed!"
        }
    }
}
```

Notes:
- The job is started by hand and chooses `ACTION=apply` or `ACTION=destroy`. There is no approval step: apply runs with `-auto-approve` on the saved plan.
- The GitHub push trigger is commented out.
- `terraform.tfvars` is no longer in the repository, so the job must be given it separately (for example as a Jenkins secret file).

---

## Known Issues

The root module on `main` currently does not pass `terraform validate`: `main.tf` references `kubernetes.eks` / `helm.eks` provider aliases that are no longer declared, several variables passed to the ArgoCD and monitoring modules are not declared in the root `variables.tf`, and `outputs.tf` references `module.argocd[0]` and `var.region`. These were introduced in the last refactor and still need fixing.

---

**Next Document:** [Application Architecture](03_APPLICATION_ARCHITECTURE.md)
