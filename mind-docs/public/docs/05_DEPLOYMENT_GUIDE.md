# MIND Deployment Guide

**Document Version:** 1.1  
**Last Updated:** December 2026  
**Target Audience:** Anyone reproducing the MIND capstone deployment

> This guide follows what the repositories actually contain. Where a step is not automated by the repositories (Jenkins server, ArgoCD Application, the Kubernetes Secret), it says so.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Infrastructure Deployment](#infrastructure-deployment)
4. [ArgoCD Setup](#argocd-setup)
5. [Application Deployment](#application-deployment)
6. [Jenkins Configuration](#jenkins-configuration)
7. [Verification](#verification)
8. [Post-Deployment Tasks](#post-deployment-tasks)
9. [Teardown](#teardown)
10. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Tools

```bash
# AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Terraform (1.10+ is required: backend.tf uses S3 native locking, use_lockfile)
# See https://developer.hashicorp.com/terraform/install

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# ArgoCD CLI (optional)
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
```

Helm is not needed on your machine: Terraform installs the ArgoCD and monitoring charts through the Helm provider.

### AWS Account

- Permissions to create VPC, EC2, EKS, IAM roles/OIDC providers, KMS keys, CloudWatch log groups and ELBs
- An S3 bucket for Terraform state

```bash
aws configure
aws sts get-caller-identity
```

### Other Accounts

- Docker Hub account (the CI pipeline pushes `whosam1/notes-app-frontend` and `whosam1/notes-app-backend`; change the image names in the Jenkinsfile and manifests if you use your own account)
- GitHub personal access token with push access to the manifests repository

---

## Initial Setup

### Step 1: Clone Repositories

```bash
git clone --recurse-submodules https://github.com/who-sam/depi-graduation-project.git
cd depi-graduation-project
ls
# MIND  mind-argocd-pipeline  mind-docs  mind-infra-pipeline  mind-jenkins-ci-pipeline  monitoring  ...
```

If you fork the project, update the repository URLs in `mind-jenkins-ci-pipeline/Jenkinsfile` (MIND checkout and manifests push) and in your ArgoCD Application.

### Step 2: Terraform State Bucket

`backend.tf` points at the team's bucket (`hello-devops-production-terraform-state-who`, eu-west-1). Create your own and change `bucket`/`region` in `backend.tf`:

```bash
BUCKET=<your-state-bucket>
aws s3api create-bucket --bucket $BUCKET --region us-east-1
aws s3api put-bucket-versioning --bucket $BUCKET \
    --versioning-configuration Status=Enabled
```

No DynamoDB table is needed (`use_lockfile = true`).

---

## Infrastructure Deployment

> **Known issue:** the root module on `main` currently fails `terraform validate` (undeclared provider aliases `kubernetes.eks`/`helm.eks`, several undeclared variables, and `module.argocd[0]` / `var.region` references in `outputs.tf`). Those need fixing before the steps below will work. See the [Infrastructure Guide](02_INFRASTRUCTURE_GUIDE.md#known-issues).

### Step 1: Configure Variables

```bash
cd mind-infra-pipeline
cp terraform.tfvars.example terraform.tfvars   # git-ignored
```

Edit at least:
- `additional_iam_users` – your IAM user ARN (from `aws sts get-caller-identity`)
- `allowed_ssh_ips` – your own IP as a /32
- `grafana_admin_password` – required, no default

### Step 2: Initialize, Plan, Apply

```bash
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

This creates the VPC, IAM roles, security groups, the EKS cluster and node groups, KMS key, CloudWatch log group, EBS CSI add-on, and installs ArgoCD and kube-prometheus-stack with Helm. EKS cluster creation alone usually takes 10-15 minutes.

### Step 3: Configure kubectl

```bash
aws eks update-kubeconfig \
    --region us-east-1 \
    --name my-eks-project-dev-cluster

kubectl get nodes
# With the example sizes you should see 4 nodes (2 node groups x 2)
```

---

## ArgoCD Setup

ArgoCD is already installed by Terraform (`argocd` namespace, `argocd-server` Service of type `LoadBalancer`, HTTP only because of `--insecure`).

```bash
# ArgoCD URL
kubectl get svc argocd-server -n argocd \
    -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
    -o jsonpath="{.data.password}" | base64 -d && echo

# CLI login
argocd login <ARGOCD-LB-HOSTNAME> --username admin --password <PASSWORD> --plaintext
argocd account update-password
```

---

## Application Deployment

### Step 1: Create the Secret (not stored in Git)

```bash
cd ../mind-argocd-pipeline
cp postgres-secrets.yaml.example postgres-secrets.yaml   # git-ignored
# Set POSTGRES_PASSWORD and DB_PASSWORD to the same strong value,
# and JWT_SECRET to: openssl rand -base64 32

kubectl apply -f namespace.yaml
kubectl apply -f postgres-secrets.yaml
```

### Step 2: Create the ArgoCD Application

The Application object is not committed to any repository. Create it with the CLI:

```bash
argocd app create notes-app \
  --repo https://github.com/who-sam/mind-argocd-pipeline.git \
  --path . \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace notes-app \
  --sync-policy automated \
  --self-heal \
  --sync-option CreateNamespace=true
```

ArgoCD then applies the manifests: StorageClass, PVC, PostgreSQL, backend and frontend Deployments and their Services. The manifests already reference the last images built by CI, so the app comes up without running the pipeline first.

### Step 3: Wait for Pods

```bash
kubectl get pods -n notes-app -w

# Expected:
# NAME                        READY   STATUS    RESTARTS   AGE
# backend-xxxxx-xxxxx         1/1     Running   0          2m
# backend-xxxxx-xxxxx         1/1     Running   0          2m
# frontend-xxxxx-xxxxx        1/1     Running   0          2m
# frontend-xxxxx-xxxxx        1/1     Running   0          2m
# postgres-xxxxx-xxxxx        1/1     Running   0          3m
```

---

## Jenkins Configuration

The Jenkins server itself is **not** provisioned by any of the repositories. The CI Jenkinsfile runs `docker build`, `docker run aquasec/trivy` and `docker push` directly, so the Jenkins agent needs Docker and Git installed and access to the Docker socket.

### Step 1: Credentials

Manage Jenkins → Credentials → System → Global credentials:

| ID | Kind | Value |
|----|------|-------|
| `dockerhub-credentials` | Username with password | Docker Hub username + password/access token |
| `github-token` | Username with password | GitHub username + personal access token (used for checkout and for pushing to the manifests repo) |

### Step 2: Pipeline Job

1. New Item → Pipeline
2. Pipeline script from SCM → Git → `https://github.com/who-sam/mind-jenkins-ci-pipeline.git`, branch `*/main`, script path `Jenkinsfile`
3. Save

### Step 3: GitHub Webhook

The Jenkinsfile uses `triggers { githubPush() }`. On the MIND repository: Settings → Webhooks → Add webhook

- Payload URL: `http://<JENKINS-URL>/github-webhook/`
- Content type: `application/json`
- Events: push

### Step 4: Run It

Push a commit to MIND (or click Build Now). The pipeline builds both images, scans them with Trivy (report-only), pushes them to Docker Hub and commits the new tags to mind-argocd-pipeline. ArgoCD picks up the change on its next poll.

### Optional: Infrastructure Job

mind-infra-pipeline has its own Jenkinsfile with an `ACTION` parameter (`apply` / `destroy`). It needs Terraform and AWS credentials on the agent, and a `terraform.tfvars` provided to the workspace (for example from a Jenkins secret file), since that file is not in the repository.

---

## Verification

### Step 1: Check Services

```bash
kubectl get svc -n notes-app

# Expected:
# NAME               TYPE           EXTERNAL-IP                        PORT(S)
# backend-service    LoadBalancer   b456...us-east-1.elb.amazonaws.com 8080:3xxxx/TCP
# frontend-service   LoadBalancer   a123...us-east-1.elb.amazonaws.com 80:3xxxx/TCP
# postgres-service   ClusterIP      10.100.x.x                         5432/TCP
```

### Step 2: Test the API Through the Frontend

```bash
FRONTEND_URL=$(kubectl get svc frontend-service -n notes-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

# Nginx proxies /api to the backend
curl http://${FRONTEND_URL}/api/health
# {"message":"Notes API is running","status":"ok"}
```

New ELB hostnames can take a few minutes to resolve.

### Step 3: Use the Application

Open `http://<FRONTEND_URL>` in a browser.

1. Log in with the seeded demo account `demo@example.com` / `demo123456`, or sign up (password at least 6 characters)
2. Create a note (title, content, color, status)
3. Check that it appears in the list, star it, and see it on the Starred page

---

## Post-Deployment Tasks

### Monitoring

Prometheus and Grafana are already installed by Terraform:

```bash
kubectl get svc kube-prometheus-stack-grafana -n monitoring \
    -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
# Log in as admin with your grafana_admin_password
```

### Restrict Load Balancer Access (optional)

All four load balancers (frontend, backend, ArgoCD, Grafana) are open to the internet over HTTP. For a demo, you can limit them to your IP:

```yaml
# Example (not in the repo): add to a Service spec
spec:
  loadBalancerSourceRanges:
    - <YOUR_IP>/32
```

### Backups

No backups are configured. See the [Operations Manual](06_OPERATIONS_MANUAL.md#backup-and-recovery) for a manual `pg_dump`.

---

## Teardown

```bash
# Delete the ArgoCD application first so Kubernetes removes the app's ELBs and EBS volume
argocd app delete notes-app

cd mind-infra-pipeline
terraform destroy
```

Load balancers created by Kubernetes Services are not tracked by Terraform. If they still exist when the VPC is destroyed, `terraform destroy` can hang on the subnets/VPC; delete the Services (or the ELBs in the console) and run it again.

---

## Troubleshooting

### Pods Not Starting

```bash
kubectl get pods -n notes-app
kubectl describe pod <POD_NAME> -n notes-app
```

- `ImagePullBackOff`: the image tag in the manifest does not exist on Docker Hub
- `CreateContainerConfigError`: the `postgres-secrets` Secret is missing or lacks a key
- `Pending` (postgres): the PVC is not bound; check the EBS CSI add-on and the `gp3` StorageClass
- Backend stuck in `Init`: the init container waits for PostgreSQL

### Can't Access the Application

```bash
kubectl describe svc frontend-service -n notes-app
```

Check the Service events for ELB errors and that the public subnets carry the `kubernetes.io/role/elb = 1` tag.

### Database Connection Failed

```bash
kubectl logs deployment/postgres -n notes-app
kubectl logs deployment/backend -n notes-app
kubectl get secret postgres-secrets -n notes-app -o jsonpath='{.data}' | jq 'keys'
```

`DB_PASSWORD` must match `POSTGRES_PASSWORD`, and must have been set before the PostgreSQL volume was first initialized.

### Jenkins Build Fails

- `docker: command not found` / permission denied: the agent needs Docker and access to `/var/run/docker.sock`
- Push to Docker Hub denied: check `dockerhub-credentials` and the image names
- Push to mind-argocd-pipeline fails: check that `github-token` has write access

---

## Summary

At this point you have:
- ✅ EKS cluster with ArgoCD and Prometheus/Grafana, provisioned by Terraform
- ✅ The MIND app deployed by ArgoCD from mind-argocd-pipeline
- ✅ A Jenkins job that builds, scans, pushes and updates the manifests on every push to MIND

Not included: TLS, autoscaling, backups, and alert notifications.

**Next Steps:**
- [Operations Manual](06_OPERATIONS_MANUAL.md)
- [Security Guide](07_SECURITY_GUIDE.md)
- [API Reference](08_API_REFERENCE.md)
