# MIND Security Guide

**Document Version:** 1.1  
**Last Updated:** December 2026

> MIND is a DEPI DevOps team capstone. This guide separates what is **actually implemented** from **recommended hardening** that was not done. Code blocks are excerpts of the real repositories unless labeled as examples.

---

## Table of Contents

1. [Security Overview](#security-overview)
2. [Authentication & Authorization](#authentication--authorization)
3. [Network Security](#network-security)
4. [Data Encryption](#data-encryption)
5. [Secrets Management](#secrets-management)
6. [Container Security](#container-security)
7. [Kubernetes Security](#kubernetes-security)
8. [Security Monitoring](#security-monitoring)
9. [Hardening Checklist](#hardening-checklist)

---

## Security Overview

### What Is in Place

| Layer | Implemented |
|-------|-------------|
| Application | JWT (HS256) auth, bcrypt password hashing, per-user filtering of notes, request binding (email format, password ≥ 6 chars, title required) |
| Container | Multi-stage images; Trivy scan in CI (report-only); CPU/memory limits on all app pods |
| Kubernetes | EKS default RBAC; Secrets encrypted at rest with KMS; Secret kept out of Git |
| Network | Worker nodes in private subnets; security groups for cluster and nodes |
| Infrastructure | Dedicated IAM roles; IRSA for the EBS CSI driver; EKS control-plane audit logs in CloudWatch |

### What Is Not

- No TLS anywhere (frontend, backend, ArgoCD and Grafana are plain HTTP behind Classic ELBs)
- No rate limiting, account lockout or password complexity rules
- No NetworkPolicies, Pod Security Standards labels or `securityContext` settings
- Containers run as root (no `USER` in the backend image)
- No CloudTrail/GuardDuty configuration, alarms or security alerting in the repositories
- No external secrets manager

---

## Authentication & Authorization

### JWT Authentication

Tokens are created in `internal/models/auth.go`:

```go
// GenerateJWT generates a JWT token for a user
func GenerateJWT(user User) (string, error) {
	secret := []byte(os.Getenv("JWT_SECRET"))
	
	token := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
		"user_id": user.ID,
		"email":   user.Email,
		"exp":     time.Now().Add(time.Hour * 24 * 7).Unix(), // 7 days
		"iat":     time.Now().Unix(),
	})

	tokenString, err := token.SignedString(secret)
	if err != nil {
		return "", err
	}

	return tokenString, nil
}
```

- **Algorithm:** HS256; `ValidateJWT` rejects tokens that are not signed with an HMAC method
- **Expiration:** 7 days; no refresh tokens and no server-side revocation
- **Secret:** `JWT_SECRET` env var, from the `postgres-secrets` Secret in Kubernetes or `.env` locally. If it is empty the backend still signs tokens with an empty key, so always set it.
- **Validation:** `AuthMiddleware` checks the `Bearer` token on every `/api` route except signup/login/health, then loads the user from the database

### Password Security

```go

// HashPassword hashes a password using bcrypt
func HashPassword(password string) (string, error) {
	bytes, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
	return string(bytes), err
}

// CheckPasswordHash compares a password with a hash
func CheckPasswordHash(password, hash string) bool {
	err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(password))
	return err == nil
}
```

- bcrypt with `DefaultCost` (10), per-password salt
- Stored in the `users.password` column; never returned in API responses (`json:"-"`)
- Only rule enforced: minimum 6 characters (`binding:"min=6"`)
- No lockout or throttling after failed logins

### Authorization

There are no roles. Every authenticated user can only read and modify their own notes: all queries filter on `user_id` from the token, and other users' notes return 404.

---

## Network Security

### VPC Layout

```
┌─────────────────────────────────────────────────────────────┐
│                    VPC (10.0.0.0/16)                        │
│                                                             │
│  ┌──────────────────┐           ┌──────────────────┐        │
│  │  Public Subnets  │           │ Private Subnets  │        │
│  │  10.0.1.0/24     │           │  10.0.11.0/24    │        │
│  │  10.0.2.0/24     │           │  10.0.12.0/24    │        │
│  │                  │           │                  │        │
│  │  • NAT Gateways  │───────────│  • EKS nodes     │        │
│  │  • Classic ELBs  │           │  • All pods      │        │
│  │                  │           │    (incl. DB)    │        │
│  └──────────────────┘           └──────────────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Security Groups (modules/security-groups)

| Rule | Port(s) | Source |
|------|---------|--------|
| Cluster API | 443 | `0.0.0.0/0` (public endpoint is open) |
| Node ↔ node | all | node SG |
| Control plane → nodes | 1025-65535, 443 | cluster SG |
| SSH to nodes | 22 | `allowed_ssh_ips` (the example uses `203.0.113.0/32`; set your own IP) |
| Egress | all | `0.0.0.0/0` |

There is no separate database security group: PostgreSQL is a pod, reachable only through the `postgres-service` ClusterIP inside the cluster.

### Exposure

Four Services of type `LoadBalancer` are reachable from the internet over HTTP: `frontend-service` (80), `backend-service` (8080), `argocd-server` and the Grafana service. The backend does not need its own public load balancer since Nginx already proxies `/api`; switching it to `ClusterIP` would reduce exposure.

### Network Policies (example, not deployed)

No NetworkPolicies exist, and the VPC CNI's network policy enforcement is not enabled. An example set for this app:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-to-database
  namespace: notes-app
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 5432
```

---

## Data Encryption

### At Rest

- **Kubernetes Secrets:** envelope encryption with a customer-managed KMS key (rotation enabled):

```hcl
# KMS key for EKS encryption
resource "aws_kms_key" "eks" {
  count                   = var.enable_cluster_encryption ? 1 : 0
  description             = "KMS key for EKS cluster encryption"
  deletion_window_in_days = 10
  enable_key_rotation     = true

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-${var.environment}-eks-kms"
    }
  )
}
```

- **EBS volumes:** the `gp3` StorageClass has `encrypted: "true"` commented out, so the PostgreSQL volume is only encrypted if EBS encryption-by-default is enabled on the AWS account
- **Terraform state:** S3 backend with `encrypt = true`

### In Transit

Not encrypted. The frontend Nginx listens on port 80 only, the backend serves plain HTTP, and the backend connects to PostgreSQL with `sslmode=disable` (inside the cluster). Adding TLS would mean an Ingress controller (or the AWS Load Balancer Controller) with certificates from ACM or cert-manager.

---

## Secrets Management

### Current Approach

| Secret | Where it lives |
|--------|----------------|
| DB credentials, `JWT_SECRET` | Kubernetes Secret `postgres-secrets`, created by hand from `postgres-secrets.yaml.example` (the real file is git-ignored) |
| Grafana admin password | `grafana_admin_password` Terraform variable, passed with `set_sensitive` |
| ArgoCD admin password | Generated by ArgoCD (`argocd-initial-admin-secret`) |
| AWS account ID, IAM ARNs, SSH CIDR | `terraform.tfvars` (git-ignored; `terraform.tfvars.example` is committed) |
| Docker Hub and GitHub tokens | Jenkins credentials |
| Local development | `.env` / `backend/.env` (git-ignored; `.env.example` files are committed) |

**History note:** earlier commits contained a real Kubernetes Secret manifest and a `terraform.tfvars` with an AWS account ID. They were removed from the current tree in December 2026, but they remain in Git history; any values from them should be treated as exposed and rotated.

### How the Backend Reads Them (backend-deployment.yaml, excerpt)

```yaml
        env:
        - name: DB_HOST
          value: "postgres-service"
        - name: DB_PORT
          value: "5432"
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: postgres-secrets
              key: DB_USER
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secrets
              key: DB_PASSWORD
        - name: DB_NAME
          valueFrom:
            secretKeyRef:
              name: postgres-secrets
              key: DB_NAME
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: postgres-secrets
              key: JWT_SECRET
```

### Rotating the JWT Secret

```bash
# Edit JWT_SECRET in your local postgres-secrets.yaml, then:
kubectl apply -f postgres-secrets.yaml
kubectl rollout restart deployment/backend -n notes-app
```

All existing tokens become invalid and users must log in again.

### Rotating the Database Password

```bash
NEW_PASSWORD=$(openssl rand -base64 32)
kubectl exec -n notes-app deploy/postgres -- psql -U postgres -c \
    "ALTER USER postgres WITH PASSWORD '${NEW_PASSWORD}';"
# Update POSTGRES_PASSWORD and DB_PASSWORD in postgres-secrets.yaml, then:
kubectl apply -f postgres-secrets.yaml
kubectl rollout restart deployment/backend -n notes-app
```

### Recommended Next Step (not implemented)

External Secrets Operator with AWS Secrets Manager, or Sealed Secrets, so the Secret can live in Git safely and be synced by ArgoCD.

---

## Container Security

### Image Scanning with Trivy

The CI pipeline scans both images for HIGH/CRITICAL vulnerabilities but does **not** fail the build (`|| true`, no `--exit-code`). To scan by hand:

```bash
trivy image --severity HIGH,CRITICAL whosam1/notes-app-backend:latest
trivy image --severity HIGH,CRITICAL whosam1/notes-app-frontend:latest
```

### Dockerfiles

- Both images are multi-stage builds on Alpine-based images
- The backend runs as root (no `USER` instruction); the frontend uses the stock `nginx:alpine` image, whose master process runs as root
- `alpine:latest` / `nginx:alpine` / `aquasec/trivy:latest` are unpinned tags, so builds are not reproducible

### Pod Security (example, not deployed)

No `securityContext` is set on any pod and the namespace has no Pod Security Standards labels. A hardened backend container would look like:

```yaml
# Example only
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

This requires adding a non-root `USER` to the backend Dockerfile first.

---

## Kubernetes Security

### RBAC

- The app pods use the namespace's `default` ServiceAccount and do not call the Kubernetes API
- Cluster access is granted through the `aws-auth` ConfigMap written by Terraform; the example `terraform.tfvars` maps one IAM user to `system:masters` (full admin)
- ArgoCD runs with its chart's default RBAC

### Audit Logging

All control-plane log types, including `audit`, are sent to CloudWatch (7-day retention):

```bash
aws logs tail /aws/eks/my-eks-project-dev-cluster/cluster --follow \
    --log-stream-name-prefix kube-apiserver-audit

# Failed requests
aws logs filter-log-events \
    --log-group-name /aws/eks/my-eks-project-dev-cluster/cluster \
    --log-stream-name-prefix kube-apiserver-audit \
    --filter-pattern '{ $.responseStatus.code = 401 }'
```

---

## Security Monitoring

No security alerting is configured: there are no CloudWatch alarms, metric filters, SNS topics, GuardDuty or scheduled scans in the repositories. kube-prometheus-stack's default alert rules run, but Alertmanager has no receivers. Security-relevant events can only be found by querying the audit logs above.

---

## Hardening Checklist

| Item | Status |
|------|--------|
| Secrets kept out of Git (current tree) | ✅ |
| KMS encryption for Kubernetes Secrets | ✅ |
| Nodes in private subnets | ✅ |
| Resource limits on app pods | ✅ |
| Image scanning | ⚠️ Report-only |
| SSH CIDR restricted | ⚠️ Depends on your `terraform.tfvars` |
| TLS for all public endpoints | ❌ |
| Backend Service as ClusterIP (not public) | ❌ |
| NetworkPolicies | ❌ |
| Non-root containers, Pod Security Standards | ❌ |
| EBS encryption in the StorageClass | ❌ |
| Login rate limiting / lockout | ❌ |
| External secrets manager | ❌ |
| Security alerting | ❌ |
| Rotate values exposed in Git history | ❌ To do |

---

**Next Document:** [API Reference](08_API_REFERENCE.md)
