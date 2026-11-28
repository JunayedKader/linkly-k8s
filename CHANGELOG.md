# Changelog

All notable changes to this project are documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-11-28

### Phase 1 — Raw Kubernetes manifests on a bare-metal cluster

#### Added
- `manifests/namespace.yaml` — `linkly` namespace; no workload runs in `default`
- `manifests/postgres/` — Secret `linkly-db`, init.sql ConfigMap mounted at
  `/docker-entrypoint-initdb.d`, 1Gi `local-path` PVC, Deployment pinned with
  `nodeSelector: workload=database` using `strategy: Recreate`, `pg_isready`
  readiness probe, ClusterIP Service
- `manifests/redis/` — cache-only Deployment (`--save ""`, `--appendonly no`,
  `--maxmemory 100mb`, `allkeys-lru`), `redis-cli ping` readiness probe,
  ClusterIP Service
- `manifests/app/` — ConfigMap matching the 7 env vars read by `app.py`,
  Deployment with 2 replicas spread across nodes via `topologySpreadConstraints`,
  `DB_PASS` from the Secret, readiness/liveness probes on `/`, ClusterIP Service
- `manifests/nginx/` — `nginx.conf` ConfigMap mounted via `subPath`, dedicated
  `/nginx-health` probe endpoint, NodePort Service on 30080
- Resource requests and memory limits on every container
- `README.md`, `CHANGELOG.md`, `.gitignore`

#### Fixed
- Nginx forwarded `Host` without the port (`$host`), so `short_url` pointed to
  port 80; changed to `$http_host`

#### Notes
- Probes check each component's own health, never a dependency, so a database
  outage does not restart every app pod
- `/health` is not a route in the app; it is caught by `/<short_code>`.
  The probe path is `/`, matching the Compose healthcheck
- Image pulls failed with `x509: certificate ... not yet valid` because worker
  node clocks were ~43 days behind; fixed with chrony on both workers
- Cluster prerequisites outside the repo: `local-path` StorageClass and the
  `workload=database` node label