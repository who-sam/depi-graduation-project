# MIND Operations Manual

**Document Version:** 1.1  
**Last Updated:** December 2026  
**Target Audience:** Anyone operating the MIND capstone deployment

> **Scope note:** MIND is a DEPI DevOps team capstone, not a production service. This manual mixes commands that work against the deployed stack with procedures that were **not** set up (backups, custom alerts, HPA). Each of those sections says so explicitly.

---

## Table of Contents

1. [Daily Operations](#daily-operations)
2. [Monitoring and Alerting](#monitoring-and-alerting)
3. [Backup and Recovery](#backup-and-recovery)
4. [Scaling Operations](#scaling-operations)
5. [Incident Response](#incident-response)
6. [Maintenance Procedures](#maintenance-procedures)
7. [Performance Tuning](#performance-tuning)
8. [Common Issues and Solutions](#common-issues-and-solutions)

---

## Daily Operations

### Morning Health Check (10 minutes)

```bash
#!/bin/bash
# daily-health-check.sh

echo "=== MIND Application Health Check ==="
echo "Date: $(date)"
echo

# 1. Check Cluster Status
echo "1. Cluster Nodes:"
kubectl get nodes
echo

# 2. Check Application Pods
echo "2. Application Pods:"
kubectl get pods -n notes-app
echo

# 3. Check Services
echo "3. Services Status:"
kubectl get svc -n notes-app
echo

# 4. Check Persistent Volumes
echo "4. Persistent Volumes:"
kubectl get pvc -n notes-app
echo

# 5. Check Recent Events
echo "5. Recent Events (Last 1 hour):"
kubectl get events -n notes-app --sort-by='.lastTimestamp' | head -20
echo

# 6. Test Application Endpoint (frontend Nginx proxies /api to the backend)
echo "6. Application Health:"
FRONTEND_URL=$(kubectl get svc frontend-service -n notes-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -sf http://${FRONTEND_URL}/api/health && echo " ✅ Frontend + backend reachable" || echo " ❌ Health check failed"
echo

# 7. Check Resource Usage (requires metrics-server, which is not installed by default on EKS)
echo "7. Resource Usage:"
kubectl top nodes
kubectl top pods -n notes-app
echo

echo "=== Health Check Complete ==="
```

### Running the Health Check

```bash
# Make script executable
chmod +x daily-health-check.sh

# Run manually
./daily-health-check.sh

# Or schedule with cron (daily at 9 AM)
crontab -e
0 9 * * * /path/to/daily-health-check.sh > /var/log/mind-health-check.log 2>&1
```

### Key Metrics to Review

| Metric | Threshold | Action if Exceeded |
|--------|-----------|-------------------|
| Pod Restart Count | > 5 in 24h | Investigate logs |
| Node CPU Usage | > 80% | Consider scaling |
| Node Memory Usage | > 85% | Consider scaling |
| Disk Usage | > 80% | Clean up or expand |

These are suggested thresholds, not configured alerts. Request error rates and latency cannot be tracked yet because the backend does not expose application metrics.

---

## Monitoring and Alerting

### CloudWatch Logs

**View EKS Control Plane Logs:**

All control-plane log types (api, audit, authenticator, controllerManager, scheduler) go to one log group, split into log streams:
```bash
# All control-plane logs
aws logs tail /aws/eks/my-eks-project-dev-cluster/cluster --follow

# Audit logs only
aws logs tail /aws/eks/my-eks-project-dev-cluster/cluster --follow \
    --log-stream-name-prefix kube-apiserver-audit
```

**View Application Logs:**
```bash
# Backend logs
kubectl logs -f deployment/backend -n notes-app

# Frontend logs
kubectl logs -f deployment/frontend -n notes-app

# Database logs
kubectl logs -f deployment/postgres -n notes-app

# All logs from a specific pod
kubectl logs <POD_NAME> -n notes-app --tail=100
```

### Prometheus Metrics

Prometheus, Grafana, Alertmanager, node-exporter and kube-state-metrics are installed by Terraform (`modules/monitoring` in mind-infra-pipeline) as the Helm release `kube-prometheus-stack` in the `monitoring` namespace.

**Access Prometheus:**
```bash
# Port forward to access UI (the Service is ClusterIP)
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
# Open: http://localhost:9090
```

**Useful Queries:**

```promql
# Pod CPU usage
sum(rate(container_cpu_usage_seconds_total{namespace="notes-app"}[5m])) by (pod)

# Pod memory usage
sum(container_memory_working_set_bytes{namespace="notes-app"}) by (pod)

# Container restarts
sum(kube_pod_container_status_restarts_total{namespace="notes-app"}) by (pod)
```

HTTP request rate and error rate queries are not possible yet: the backend has no `/metrics` endpoint, so the ServiceMonitor for it finds nothing to scrape.

### Grafana Dashboards

Grafana is exposed through a `LoadBalancer` Service. The admin password is the `grafana_admin_password` Terraform variable (it is not hardcoded anywhere).

```bash
# Grafana URL
kubectl get svc kube-prometheus-stack-grafana -n monitoring \
    -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Or port forward
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
# Open: http://localhost:3000
# Username: admin
# Password: the value you set for grafana_admin_password
```

**Dashboards:**
- The default kube-prometheus-stack dashboards (cluster, nodes, pods, workloads)
- Three custom dashboards shipped by Terraform: `mind-app`, `mind-notes`, `mind-auth`. Panels that rely on application metrics stay empty until the backend exposes them.
- A PostgreSQL dashboard would need a postgres-exporter, which is not deployed.

### Alerts

kube-prometheus-stack's **default** alert rules are enabled (node, Kubernetes, kube-state-metrics, etc.). No custom rules for the app exist, and Alertmanager has no notification receivers configured, so alerts are only visible in the Prometheus/Alertmanager UIs.

**Example custom rule (not deployed).** With kube-prometheus-stack, rules are added as `PrometheusRule` objects labeled with the Helm release:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: mind-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
  - name: mind-alerts
    rules:
    - alert: HighPodRestarts
      expr: increase(kube_pod_container_status_restarts_total{namespace="notes-app"}[15m]) > 3
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.pod }} is restarting frequently"
    - alert: NotesAppPodNotReady
      expr: kube_pod_status_ready{namespace="notes-app", condition="true"} == 0
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Pod {{ $labels.pod }} has not been ready for 5 minutes"
```

---

## Backup and Recovery

> **Current state:** there are **no automated database backups**. PostgreSQL is a single replica on one EBS volume. The StorageClass uses `reclaimPolicy: Delete`, so deleting the PVC (or running `terraform destroy`) deletes the data.

### Manual Backup

```bash
# Dump the database (user/db from the postgres-secrets Secret: postgres / notes_app)
kubectl exec -n notes-app deploy/postgres -- pg_dump -U postgres notes_app > backup-$(date +%Y%m%d).sql

# Compress
gzip backup-$(date +%Y%m%d).sql
```

### Database Recovery

```bash
# 1. Scale down the backend so nothing writes during the restore
kubectl scale deployment backend --replicas=0 -n notes-app

# 2. Drop and recreate the database
kubectl exec -n notes-app deploy/postgres -- psql -U postgres -c "DROP DATABASE notes_app;"
kubectl exec -n notes-app deploy/postgres -- psql -U postgres -c "CREATE DATABASE notes_app;"

# 3. Restore
gunzip -c backup-YYYYMMDD.sql.gz | kubectl exec -i -n notes-app deploy/postgres -- psql -U postgres notes_app

# 4. Scale the backend back up
kubectl scale deployment backend --replicas=2 -n notes-app
kubectl get pods -n notes-app
```

Note: ArgoCD will scale the backend back to 2 replicas on its own if self-heal is enabled; pause auto-sync during a restore.

### Suggested Automated Backups (not implemented)

A production setup would add one of:
- A `CronJob` running `pg_dump` and uploading to S3 (with IRSA for S3 access)
- EBS snapshots of the PostgreSQL volume (e.g. Velero or AWS Backup)
- Moving the database to Amazon RDS with automated backups and Multi-AZ

### Kubernetes Configuration

All application manifests are in Git (mind-argocd-pipeline) and the infrastructure is in Terraform, so the cluster configuration can be recreated from the repositories. The one exception is the `postgres-secrets` Secret, which is created by hand from `postgres-secrets.yaml.example` and has to be recreated the same way.

### Disaster Recovery

No RTO/RPO targets were defined or tested. Recreating the environment means:
1. `terraform apply` in mind-infra-pipeline (cluster, ArgoCD, monitoring)
2. Create the `postgres-secrets` Secret
3. Create the ArgoCD application (it syncs the manifests)
4. Restore the database from a manual dump, if you have one

---

## Scaling Operations

### Horizontal Pod Autoscaling (not deployed)

The app currently runs with fixed replica counts. The manifests below are an example of how HPA could be added; they are not in the repositories. HPA needs metrics-server, which is not installed on the cluster.

**Enable metrics server:**
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

**Create HPA for Backend:**
```yaml
# backend-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
  namespace: notes-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

**Create HPA for Frontend:**
```yaml
# frontend-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-hpa
  namespace: notes-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Apply HPAs:**
```bash
kubectl apply -f backend-hpa.yaml
kubectl apply -f frontend-hpa.yaml

# Monitor HPA
kubectl get hpa -n notes-app -w
```

### Node Group Sizing

There is no Cluster Autoscaler: node counts only change when you change them. Terraform creates one managed node group per private subnet (AZ) and divides the sizes between them (`ceil(size / number_of_AZs)` each).

```bash
# In terraform.tfvars, update the limits:
node_group_min_size = 3
node_group_max_size = 10

# Apply
terraform apply
```

The node groups have `ignore_changes = [scaling_config[0].desired_size]`, so `node_group_desired_size` only matters at creation. To change the running node count, use the AWS CLI (Terraform will not revert the desired size, but it does enforce min/max):

```bash
aws eks update-nodegroup-config \
    --cluster-name my-eks-project-dev-cluster \
    --nodegroup-name my-eks-project-dev-node-group-1 \
    --scaling-config desiredSize=3
# repeat for my-eks-project-dev-node-group-2
```

### Manual Scaling

**Scale deployments:**
```bash
# Scale backend
kubectl scale deployment backend --replicas=5 -n notes-app

# Scale frontend
kubectl scale deployment frontend --replicas=5 -n notes-app

# Verify
kubectl get pods -n notes-app
```

**Scale nodes:** use `aws eks update-nodegroup-config` on each node group (see above).

Note: if ArgoCD auto-sync with self-heal is enabled, `kubectl scale` on the app Deployments is reverted to the replica counts in Git. Change the manifests in mind-argocd-pipeline instead.

---

## Incident Response

### Incident Severity Levels (suggested)

This is a suggested process for a real service; no on-call rotation or SLAs existed for the capstone.

| Level | Description | Response Time | Example |
|-------|-------------|---------------|---------|
| **P1 (Critical)** | Complete outage | 15 minutes | Application down |
| **P2 (High)** | Major degradation | 1 hour | High error rate |
| **P3 (Medium)** | Minor degradation | 4 hours | Slow response |
| **P4 (Low)** | Minimal impact | 24 hours | UI glitch |

### Incident Response Playbook

**Step 1: Assess (5 minutes)**
```bash
# Quick assessment
./daily-health-check.sh

# Check recent changes
kubectl rollout history deployment/backend -n notes-app
kubectl rollout history deployment/frontend -n notes-app
```

**Step 2: Communicate (2 minutes)**
- Create an incident ticket / issue
- Notify the team

**Step 3: Mitigate (varies)**
```bash
# Rollback if recent deployment
kubectl rollout undo deployment/backend -n notes-app

# Scale up if resource issue
kubectl scale deployment backend --replicas=5 -n notes-app

# Restart if hung
kubectl rollout restart deployment/backend -n notes-app
```

**Step 4: Investigate**
```bash
# Check logs
kubectl logs -n notes-app deployment/backend --tail=1000 | grep -i error

# Check events
kubectl get events -n notes-app --sort-by='.lastTimestamp'

# Check resource usage
kubectl top pods -n notes-app
```

**Step 5: Resolve**
- Apply fix
- Verify resolution
- Monitor stability

**Step 6: Document**
- Write post-mortem
- Update runbooks
- Implement preventions

---

## Maintenance Procedures

### Kubernetes Upgrade

```bash
# 1. Check current version
kubectl version

# 2. Bump cluster_version in terraform.tfvars (one minor version at a time, e.g. 1.34 -> 1.35)
#    The node groups use the same variable, so Terraform upgrades the control plane and then the nodes
terraform plan
terraform apply

# 3. Verify upgrade
kubectl get nodes
```

### Application Update

```bash
# 1. Update source code
cd ~/mind-project/MIND
git pull

# 2. Make changes
# ... edit files ...

# 3. Commit and push (triggers CI/CD)
git add .
git commit -m "Update: description"
git push

# 4. Monitor deployment
kubectl get pods -n notes-app -w
```

### Certificate Renewal

Not applicable: the app is served over plain HTTP through Classic ELBs. There is no TLS, Ingress or cert-manager. Adding them (for example AWS Load Balancer Controller + ACM certificates, or ingress-nginx + cert-manager) is on the roadmap.

---

## Performance Tuning

### Database Optimization (suggestions)

```sql
-- Add an index for the per-user notes listing
CREATE INDEX idx_notes_user_created ON notes(user_id, created_at DESC);

-- Vacuum and analyze
VACUUM ANALYZE;
```

`pg_stat_statements` is not enabled in the stock `postgres:15-alpine` image configuration used here; enable it (`shared_preload_libraries`) before relying on it for slow-query analysis.

### Backend Optimization

**Current backend resources** (from `backend-deployment.yaml`): requests `100m` CPU / `128Mi`, limits `200m` CPU / `256Mi`. Raise them in the manifest if the backend is CPU-throttled or OOM-killed:
```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

### Frontend Optimization

**Enable caching:**
```nginx
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

---

## Common Issues and Solutions

### Issue: ImagePullBackOff

**Diagnosis:**
```bash
kubectl describe pod <POD_NAME> -n notes-app
```

**Solutions:**
- Verify image exists in Docker Hub
- Check image tag is correct
- Verify Docker Hub credentials

### Issue: CrashLoopBackOff

**Diagnosis:**
```bash
kubectl logs <POD_NAME> -n notes-app --previous
```

**Solutions:**
- Check application logs for errors
- Verify environment variables
- Check database connectivity

### Issue: High Memory Usage

**Diagnosis:**
```bash
kubectl top pods -n notes-app
```

**Solutions:**
- Increase memory limits
- Check for memory leaks
- Add an HPA (needs metrics-server; see Scaling Operations)

### Issue: Slow Response Times

**Diagnosis:**
# Check active database queries
kubectl exec -n notes-app deploy/postgres -- psql -U postgres -d notes_app -c "SELECT * FROM pg_stat_activity;"
```

**Solutions:**
- Add database indexes
- Enable query caching
- Scale up replicas

---

**Next Document:** [Security Guide](07_SECURITY_GUIDE.md)
