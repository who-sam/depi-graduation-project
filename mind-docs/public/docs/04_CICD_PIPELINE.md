# MIND CI/CD Pipeline Documentation

**Document Version:** 1.1  
**Last Updated:** December 2026  
**Repositories:**  
- [mind-jenkins-ci-pipeline](https://github.com/who-sam/mind-jenkins-ci-pipeline)
- [mind-argocd-pipeline](https://github.com/who-sam/mind-argocd-pipeline)

---

## Table of Contents

1. [Pipeline Overview](#pipeline-overview)
2. [CI Pipeline (Jenkins)](#ci-pipeline-jenkins)
3. [CD Pipeline (ArgoCD)](#cd-pipeline-argocd)
4. [Docker Build Process](#docker-build-process)
5. [Security Scanning](#security-scanning)
6. [Deployment Strategies](#deployment-strategies)
7. [Rollback Procedures](#rollback-procedures)
8. [Pipeline Monitoring](#pipeline-monitoring)

---

## Pipeline Overview

### CI/CD Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        Developer Workflow                        │
└──────────────────────────────────────────────────────────────────┘
                                │
                     Code Push to GitHub
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│                    CI Pipeline (Jenkins)                         │
├──────────────────────────────────────────────────────────────────┤
│  1. GitHub Webhook Trigger                                       │
│  2. Checkout Source Code                                         │
│  3. Build Docker Images                                          │
│     ├─ Frontend (React → Nginx)                                  │
│     └─ Backend (Go → Alpine)        (both built in parallel)     │
│  4. Security Scan (Trivy, report-only, never fails the build)    │
│  5. Push to Docker Hub                                           │
│     ├─ whosam1/notes-app-frontend:latest                         │
│     ├─ whosam1/notes-app-frontend:<git-sha>                      │
│     ├─ whosam1/notes-app-backend:latest                          │
│     └─ whosam1/notes-app-backend:<git-sha>                       │
│  6. Update Kubernetes Manifests                                  │
│  7. Commit & Push to ArgoCD Repo                                 │
└──────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│                   CD Pipeline (ArgoCD)                           │
├──────────────────────────────────────────────────────────────────┤
│  1. Detect Manifest Changes                                      │
│  2. Sync with EKS Cluster                                        │
│  3. Apply Kubernetes Resources                                   │
│     ├─ Namespace, gp3 StorageClass                               │
│     ├─ PersistentVolumeClaim (PostgreSQL)                        │
│     ├─ Deployments (PostgreSQL x1, Frontend x2, Backend x2)      │
│     └─ Services (frontend/backend LoadBalancer, DB ClusterIP)    │
│  4. Pods become Ready                                            │
│  5. Application Running ✅                                       │
│                                                                  │
│  The postgres-secrets Secret is created by hand (not in Git).    │
└──────────────────────────────────────────────────────────────────┘
```

### Pipeline Stages Summary

| Stage | Tool | Trigger |
|-------|------|---------|
| **Source Control** | GitHub | Git push to MIND |
| **Build** | Jenkins (Docker) | `githubPush()` webhook |
| **Security Scan** | Trivy | After build (report-only) |
| **Image Push** | Docker Hub | After scan (runs even if vulnerabilities are found) |
| **Manifest Update** | Jenkins | After push |
| **Deployment** | ArgoCD | Manifest change in Git |

Stage durations were not measured systematically, so none are listed here. Jenkins shows per-stage timings for each build.

There are no automated tests in the pipeline.

---

## CI Pipeline (Jenkins)

### Jenkins Configuration

**System Requirements:**
- Jenkins 2.400+
- Docker installed on Jenkins agent
- GitHub plugin
- Docker Pipeline plugin
- Git plugin

**Required Credentials:**
```
ID                      Type                   Description
dockerhub-credentials   Username/Password      Docker Hub login
github-token            Username/Password      GitHub user + personal access token
                                               (checkout and push to the manifests repo)
```

### Jenkinsfile (mind-jenkins-ci-pipeline)

This is the Jenkinsfile as committed in the repository:

```groovy
pipeline {
    agent any
    
    triggers {

      githubPush()

    }

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
        FRONTEND_IMAGE = 'whosam1/notes-app-frontend'
        BACKEND_IMAGE = 'whosam1/notes-app-backend'
        GITHUB_TOKEN = credentials('github-token')
        IMAGE_TAG = "${env.GIT_COMMIT.take(7)}"
        BUILD_DATE = new Date().format('yyyyMMdd-HHmmss')
    }
    
    stages {
        stage('Checkout Notes App Code') {
            steps {
                git branch: 'main', url: 'https://github.com/who-sam/MIND.git'
            }
        }

        stage('Checkout Manifests Repo') {
            steps {
                dir('manifests-repo') {
                    git branch: 'main', 
                        credentialsId: 'github-token',
                        url: 'https://github.com/who-sam/mind-argocd-pipeline.git'
                }
            }
        }

        stage('Build Docker Images') {
            parallel {
                stage('Build Frontend') {
                    steps {
                        script {
                            sh """
                            docker build \
                                -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                                -t ${FRONTEND_IMAGE}:latest \
                                --build-arg BUILD_DATE=${BUILD_DATE} \
                                -f frontend/Dockerfile ./frontend
                            """
                        }
                    }
                }
                stage('Build Backend') {
                    steps {
                        script {
                            sh """
                            docker build \
                                -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                                -t ${BACKEND_IMAGE}:latest \
                                --build-arg BUILD_DATE=${BUILD_DATE} \
                                -f backend/Dockerfile ./backend
                            """
                        }
                    }
                }
            }
        }

        stage('Security Scan') {
            parallel {
                stage('Scan Frontend Image') {
                    steps {
                        script {
                            sh """
                            echo "Running Trivy scan on frontend image..."
                            docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                                aquasec/trivy:latest image --severity HIGH,CRITICAL \
                                ${FRONTEND_IMAGE}:${IMAGE_TAG} || true
                            """
                        }
                    }
                }
                stage('Scan Backend Image') {
                    steps {
                        script {
                            sh """
                            echo "Running Trivy scan on backend image..."
                            docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                                aquasec/trivy:latest image --severity HIGH,CRITICAL \
                                ${BACKEND_IMAGE}:${IMAGE_TAG} || true
                            """
                        }
                    }
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    sh """
                    echo \$DOCKERHUB_CREDENTIALS_PSW | docker login -u \$DOCKERHUB_CREDENTIALS_USR --password-stdin
                    
                    # Push frontend images
                    docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                    docker push ${FRONTEND_IMAGE}:latest
                    
                    # Push backend images
                    docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                    docker push ${BACKEND_IMAGE}:latest
                    
                    docker logout
                    """
                }
            }
        }

        stage('Update K8s Manifests') {
            steps {
                script {
                    dir('manifests-repo') {
                        sh """
                        # Update frontend deployment with new image
                        sed -i 's|image: whosam1/notes-app-frontend:.*|image: ${FRONTEND_IMAGE}:${IMAGE_TAG}|' frontend-deployment.yaml

                        # Update backend deployment with new image
                        sed -i 's|image: whosam1/notes-app-backend:.*|image: ${BACKEND_IMAGE}:${IMAGE_TAG}|' backend-deployment.yaml
                        
                        # Verify the changes
                        echo "=== Updated Frontend Deployment ==="
                        grep "image:" frontend-deployment.yaml
                        echo "=== Updated Backend Deployment ==="
                        grep "image:" backend-deployment.yaml
                        """
                    }
                }
            }
        }

        stage('Commit and Push Manifests') {
            steps {
                script {
                    dir('manifests-repo') {
                        sh """
                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@ci.example.com"
                        git add frontend-deployment.yaml backend-deployment.yaml
                        
                        if git diff --staged --quiet; then
                            echo "No changes to commit"
                        else
                            git commit -m "CI: Update Notes App images to ${IMAGE_TAG}
                            
                            Frontend: ${FRONTEND_IMAGE}:${IMAGE_TAG}
                            Backend: ${BACKEND_IMAGE}:${IMAGE_TAG}
                            Build: ${BUILD_DATE}
                            Commit: ${env.GIT_COMMIT}"
                            
                            git push https://${GITHUB_TOKEN}@github.com/who-sam/mind-argocd-pipeline.git main
                        fi
                        """
                    }
                }
            }
        }

        stage('Trigger ArgoCD Sync') {
            steps {
                script {
                    sh """
                    echo "ArgoCD will automatically sync the changes"
                    echo "Application: notes-app"
                    echo "Image Tags: ${IMAGE_TAG}"
                    """
                }
            }
        }
    }

    post {
        always {
            script {
                // Clean up Docker images to free up space
                sh """
                docker rmi ${FRONTEND_IMAGE}:${IMAGE_TAG} || true
                docker rmi ${FRONTEND_IMAGE}:latest || true
                docker rmi ${BACKEND_IMAGE}:${IMAGE_TAG} || true
                docker rmi ${BACKEND_IMAGE}:latest || true
                docker system prune -f || true
                """
                // Clean workspace
                deleteDir()
            }
        }
        success {
            echo """
            ================================================
            Pipeline completed successfully!
            ================================================
            Frontend Image: ${FRONTEND_IMAGE}:${IMAGE_TAG}
            Backend Image: ${BACKEND_IMAGE}:${IMAGE_TAG}
            Build Date: ${BUILD_DATE}
            
            ArgoCD should sync automatically.
            Monitor deployment at: ArgoCD Dashboard
            ================================================
            """
        }
        failure {
            echo """
            ================================================
            Pipeline failed!
            ================================================
            Check the logs above for details.
            Stage: ${env.STAGE_NAME}
            ================================================
            """
        }
    }
}
```

### Jenkins Pipeline Stages Explained

**1. Checkout Notes App Code / Checkout Manifests Repo**
- Clones the MIND repository (main branch)
- Clones mind-argocd-pipeline into `manifests-repo/` with the `github-token` credential
- The image tag is the first 7 characters of `GIT_COMMIT`

**2. Build Docker Images (parallel)**
- Builds the frontend and backend images from their multi-stage Dockerfiles
- Tags each with the short commit SHA and `latest`

**3. Security Scan (parallel)**
- Runs `aquasec/trivy:latest` in a container against each image
- Reports HIGH and CRITICAL vulnerabilities in the build log
- Report-only: `|| true` and no `--exit-code`, so the stage never fails the build

**4. Push to Docker Hub**
- Logs in with `dockerhub-credentials`
- Pushes the SHA and `latest` tags for both images, then logs out

**5. Update K8s Manifests / Commit and Push Manifests**
- `sed` replaces the image tags in `frontend-deployment.yaml` and `backend-deployment.yaml`
- Commits as "Jenkins CI" and pushes to mind-argocd-pipeline (skipped if nothing changed)

**6. Trigger ArgoCD Sync**
- Only prints a message. ArgoCD picks up the change on its own by polling the repo

**Post**
- Removes the local images, runs `docker system prune -f` and deletes the workspace

### GitHub Webhook Configuration

**Webhook URL:**
```
http://your-jenkins-url/github-webhook/
```

**Events to trigger:**
- ✅ Push events (main branch)
- ❌ Pull request events (disabled)

**Payload example:**
```json
{
  "ref": "refs/heads/main",
  "repository": {
    "name": "MIND",
    "url": "https://github.com/who-sam/MIND"
  },
  "commits": [
    {
      "id": "abc123def456",
      "message": "Update frontend styling"
    }
  ]
}
```

---

## CD Pipeline (ArgoCD)

### ArgoCD Application Configuration

The Application object is **not** committed to any repository; it was created with `argocd app create` / the ArgoCD UI. The YAML below is an equivalent example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: notes-app
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: https://github.com/who-sam/mind-argocd-pipeline.git
    targetRevision: main
    path: .
  
  destination:
    server: https://kubernetes.default.svc
    namespace: notes-app
  
  syncPolicy:
    automated:
      prune: true      # Remove resources not in Git
      selfHeal: true   # Automatically sync on drift
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  
  revisionHistoryLimit: 10
```

### ArgoCD Sync Behavior

**Automatic Sync Enabled:**
- ArgoCD polls Git repository every 3 minutes
- Detects changes in Kubernetes manifests
- Automatically applies changes to cluster
- Self-heals if manual changes are made

**Sync Phases:**
1. **PreSync**: Execute pre-sync hooks (if any)
2. **Sync**: Apply all Kubernetes resources
3. **PostSync**: Execute post-sync hooks (if any)
4. **SyncFail**: Handle sync failures

**Health Status:**
- **Healthy**: All resources running correctly
- **Progressing**: Deployment in progress
- **Degraded**: Some resources failing
- **Suspended**: Application paused
- **Missing**: Resources not found in cluster

### ArgoCD Web UI

**Access URL:** the ArgoCD server is exposed through a `LoadBalancer` Service (`argocd_service_type` in Terraform). Get the hostname with `kubectl get svc argocd-server -n argocd`.

**Dashboard Features:**
- Application topology visualization
- Real-time sync status
- Manual sync trigger
- Rollback to previous version
- Diff view (Git vs. Live)
- Pod logs viewer
- Resource tree

---

## Docker Build Process

### Frontend Dockerfile

```dockerfile
# Build stage
FROM node:18-alpine as build

WORKDIR /app

# Copy package files
COPY package*.json ./
# RUN npm ci --only=production
RUN npm ci

# Copy source code
COPY . .

# Build the app
RUN npm run build

# Production stage
FROM nginx:alpine

# Copy built app to nginx
COPY --from=build /app/dist /usr/share/nginx/html

# Copy nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**Notes:**
- Multi-stage build: Node is only used to build; the final image is `nginx:alpine` plus the static bundle
- Image size was not tracked

### Backend Dockerfile

```dockerfile
# Build stage
FROM golang:1.23-alpine as build

WORKDIR /app

# Download dependencies
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Create migrations directory if it doesn't exist
RUN mkdir -p migrations

# Build the application
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main ./cmd

# Production stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates

WORKDIR /root/

# Copy the binary
COPY --from=build /app/main .
COPY --from=build /app/migrations ./migrations

# Expose port
EXPOSE 8080

# Run the binary
CMD ["./main"]
```

**Notes:**
- Multi-stage build with a statically linked binary (`CGO_ENABLED=0`) on `alpine:latest`
- The container runs as root (no `USER` instruction), which is worth fixing

### Database

There is no custom database image. The cluster runs the stock `postgres:15-alpine` image, configured through environment variables from the `postgres-secrets` Secret.

---

## Security Scanning

### Trivy Scanner Configuration

**Scan Command (as run by the Jenkinsfile):**
```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:latest image --severity HIGH,CRITICAL \
  whosam1/notes-app-frontend:<sha> || true
```

**Behavior:** report-only. Trivy exits 0 by default (no `--exit-code`), and `|| true` also swallows errors, so images are pushed whatever the findings. Results are printed in the Jenkins console log.

### Vulnerability Response

There is no automated gate. Findings have to be reviewed in the build log and fixed by hand (update the base image or dependency and push again).

To make the scan a gate, remove `|| true` and add `--exit-code 1`; the pipeline would then stop before the push stage on HIGH/CRITICAL findings.

---

## Deployment Strategies

### Rolling Update (Kubernetes default)

The frontend and backend Deployments do not set a `strategy`, so Kubernetes uses its default:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 25%
    maxSurge: 25%
```

**Process:**
1. Create new pods with the new image
2. Once they are running, terminate old pods
3. Repeat until all replicas are updated

**Caveat:** the frontend and backend have no readiness probes, so Kubernetes treats a pod as ready as soon as its container starts. Zero downtime is therefore not guaranteed.

The PostgreSQL Deployment uses `strategy: Recreate`, because its ReadWriteOnce volume can only be mounted by one pod at a time. A database update means a short outage.

### Blue-Green and Canary

Not implemented. Argo Rollouts would be the natural next step.

---

## Rollback Procedures

### Rollback with kubectl (temporary)

```bash
# View deployment history
kubectl rollout history deployment/backend -n notes-app

# Rollback to previous version
kubectl rollout undo deployment/backend -n notes-app

# Rollback to specific revision
kubectl rollout undo deployment/backend --to-revision=2 -n notes-app
```

Manual `kubectl` changes drift from Git. With self-heal enabled, ArgoCD reverts them almost immediately; without it, the app shows OutOfSync and the next sync overwrites them. The GitOps way to roll back is to `git revert` the Jenkins commit in mind-argocd-pipeline.

### ArgoCD Rollback

**Via UI:**
1. Navigate to Application
2. Click "History and Rollback"
3. Select previous version
4. Click "Rollback"

**Via CLI:**
```bash
# List sync history
argocd app history notes-app

# Rollback to specific sync (auto-sync must be disabled first)
argocd app rollback notes-app 5
```

### Manual Image Rollback

```bash
# Update deployment to previous image
kubectl set image deployment/backend \
  backend=whosam1/notes-app-backend:abc123 \
  -n notes-app
```

---

## Pipeline Monitoring

### Jenkins

Jenkins' own build history and stage view show success/failure and per-stage duration. No Prometheus plugin or Grafana dashboard was set up for Jenkins.

### ArgoCD Monitoring

**Sync Metrics:**
- Sync duration
- Sync frequency
- Failed syncs
- Out-of-sync resources

**Health Metrics:**
- Application health status
- Resource count
- Degraded resources

### Kubernetes Monitoring

**Deployment Metrics:**
- Pod restart count
- Ready replicas
- Update strategy progress
- Rollout status

**Example Queries:**
```bash
# Check deployment status
kubectl rollout status deployment/backend -n notes-app

# View pod events
kubectl get events -n notes-app --sort-by='.lastTimestamp'

# Check pod logs
kubectl logs -f deployment/backend -n notes-app
```

---

## Troubleshooting

### Common Issues

**1. Docker Build Fails**
```
Error: npm install failed
Solution: Clear npm cache, verify package.json
```

**2. Image Push Fails**
```
Error: denied: requested access to the resource is denied
Solution: Verify Docker Hub credentials in Jenkins
```

**3. ArgoCD Won't Sync**
```
Error: cluster credentials not found
Solution: Re-authenticate ArgoCD with cluster
```

**4. Deployment Stuck**
```
Error: ImagePullBackOff
Solution: Verify image tag exists in Docker Hub
```

---

**Next Document:** [Deployment Guide](05_DEPLOYMENT_GUIDE.md)
