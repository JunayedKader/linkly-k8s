# linkly-k8s

Linkly (Flask URL shortener + PostgreSQL + Redis + Nginx) deployed to a bare-metal
Kubernetes cluster, built phase by phase toward Helm, Terraform, CI/CD, GitOps and AWS.

## Architecture (Phase 1)

```
Client → NodePort :30080 → Nginx → app Service :5000 → Flask (2 replicas)
                                                        ├→ postgres Service :5432 → PostgreSQL (PVC)
                                                        └→ redis Service :6379   → Redis (in-memory)
```

## Cluster prerequisites

| Requirement | Command |
|---|---|
| Kubernetes v1.37.1, 1 control plane + 2 workers, Flannel CNI | `kubectl get nodes -o wide` |
| `local-path` StorageClass as default | `kubectl get storageclass` |
| Node label for PostgreSQL | `kubectl label node k8s-worker2 workload=database` |
| NTP synced on every node (image pulls fail on clock skew) | `timedatectl status` |

## Repository layout

```
manifests/
├── namespace.yaml                      # linkly namespace
├── postgres/
│   ├── postgres-secret.yaml            # DB password (base64, not encrypted)
│   ├── postgres-initdb-configmap.yaml  # init.sql — creates the links table on first start
│   ├── postgres-pvc.yaml               # 1Gi local-path volume
│   ├── postgres-deployment.yaml        # pinned to workload=database, Recreate strategy
│   └── postgres-service.yaml           # ClusterIP
├── redis/
│   ├── redis-deployment.yaml           # cache only: no persistence, 100mb LRU
│   └── redis-service.yaml              # ClusterIP
├── app/
│   ├── app-configmap.yaml              # non-secret env vars
│   ├── app-deployment.yaml             # 2 replicas spread across nodes, probes on /
│   └── app-service.yaml                # ClusterIP
└── nginx/
    ├── nginx-configmap.yaml            # nginx.conf (reverse proxy + /nginx-health)
    ├── nginx-deployment.yaml           # config mounted via subPath
    └── nginx-service.yaml              # NodePort 30080
```

## Deploy

Order matters: each layer depends on the Services created before it.

```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/postgres/
kubectl apply -f manifests/redis/
kubectl apply -f manifests/app/
kubectl apply -f manifests/nginx/
kubectl get pods -n linkly -o wide
```

## Verify

```bash
curl http://<node-ip>:30080/              # {"env":"production","status":"ok"}
curl http://<node-ip>:30080/db            # {"db":"connected"}
curl http://<node-ip>:30080/cache         # {"cache":"connected","hit_count":N}
curl -X POST http://<node-ip>:30080/shorten -H "Content-Type: application/json" \
     -d '{"url":"https://kubernetes.io"}'
curl -I http://<node-ip>:30080/<short_code>   # 302 redirect
```

## Known limitations (addressed in later phases)

| Limitation | Phase |
|---|---|
| Secret is base64 only and committed to Git | 6 (Sealed Secrets), 9 (AWS Secrets Manager) |
| NodePort exposure, no TLS | 3 (Ingress, MetalLB, cert-manager) |
| Client IP is replaced by the node (SNAT) before reaching Nginx | 3 |
| Image tag `:latest` | 5 (git SHA tags) |
| Flask development server | 5 (image rebuild with gunicorn) |
| ConfigMap changes need a manual `rollout restart` | 2 (Helm checksum annotation) |
| Single-replica Postgres on a Deployment | Out of scope (operator / StatefulSet) |

## Roadmap

| Phase | Topic | Tag |
|---|---|---|
| 1 | Raw Kubernetes manifests | v0.1.0 |
| 2 | Helm chart | v0.2.0 |
| 3 | Ingress + TLS (MetalLB, cert-manager) | v0.3.0 |
| 4 | Terraform (kubernetes/helm providers) | v0.4.0 |
| 5 | GitHub Actions CI | v0.5.0 |
| 6 | Argo CD GitOps | v0.6.0 |
| 7 | Observability (kube-prometheus-stack) | v0.7.0 |
| 8 | AWS (Terraform VPC + EKS) | v0.8.0 |
| 9 | External Secrets + AWS Secrets Manager | v0.9.0 |
| 10 | Autoscaling and resilience | v1.0.0 |