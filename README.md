# nrmr — Helm Chart

Helm chart for deploying the full [node-react-mongo-redis](https://github.com/sany2k8/node-react-mongo-redis) stack to Kubernetes in one release: Express + React app, MongoDB, Redis, credentials, database seeding, health probes, and optional autoscaling.

## What gets deployed

| Component | Kind | Notes |
|-----------|------|-------|
| **App** | Deployment + Service | Express API + React frontend (`ghcr.io/sany2k8/node-react-mongo-redis`) |
| **MongoDB** | Deployment + Service + PVC | Optional; can be disabled for an external database |
| **Redis** | Deployment + Service + PVC | Optional; can be disabled for an external cache |
| **Config** | ConfigMap | Non-sensitive env (hosts, ports, `NODE_ENV`) |
| **Credentials** | Secret | MongoDB and Redis passwords (or reference an existing Secret) |
| **Seed** | Job (Helm hook) | Seeds MongoDB on install/upgrade |
| **HPA** | HorizontalPodAutoscaler | Optional CPU/memory autoscaling for the app |
| **Tests** | Pod (Helm test) | Smoke test for health, MongoDB, and Redis |

## Prerequisites

- Kubernetes cluster (1.24+)
- [Helm 3](https://helm.sh/docs/intro/install/) or Helm 4
- `kubectl` configured for your cluster
- **metrics-server** (only if `autoscaling.enabled: true`)

## Quick start

```bash
# Clone this chart repo (or use it from a local path)
git clone https://github.com/sany2k8/nrmr-chart.git
cd nrmr-chart

# Create a namespace (optional)
kubectl create namespace nrmr

# Install with defaults
helm install nrmr . -n nrmr

# Wait for the app rollout
kubectl rollout status deploy/nrmr-app -n nrmr

# Reach the app (ClusterIP default)
kubectl port-forward -n nrmr svc/nrmr-app 8080:80

# Verify
curl http://localhost:8080/api/health
curl http://localhost:8080/api/items
curl http://localhost:8080/api/counter

# Run bundled smoke tests
helm test nrmr -n nrmr
```

After install, Helm prints post-install notes (`helm get notes nrmr -n nrmr`) with environment-specific access instructions.

## Environment profiles

Two value overlays ship with the chart:

| Profile | File | Use case |
|---------|------|----------|
| **Development** | `values-dev.yaml` | Single replica, ephemeral MongoDB/Redis, no HPA |
| **Production** | `values-prod.yaml` | 3 replicas, persistent storage, HPA, pod anti-affinity, NodePort |

```bash
# Development
helm upgrade --install nrmr . -n nrmr-dev -f values-dev.yaml --create-namespace

# Production
helm upgrade --install nrmr-prod . -n nrmr-prod -f values-prod.yaml --create-namespace --wait
```

## Configuration

All defaults live in [`values.yaml`](values.yaml). Override with `-f myvalues.yaml` or `--set key=value`.

```bash
# Inspect the full values API
helm show values .
```

### Common overrides

```yaml
app:
  replicaCount: 3
  image:
    repository: ghcr.io/sany2k8/node-react-mongo-redis
    tag: v2                    # empty = Chart.appVersion
  service:
    type: ClusterIP            # ClusterIP | NodePort | LoadBalancer
    port: 80

mongodb:
  enabled: true
  persistence:
    enabled: true
    size: 1Gi

redis:
  enabled: true
  persistence:
    enabled: true
    size: 512Mi

autoscaling:
  enabled: false               # requires metrics-server
  minReplicas: 2
  maxReplicas: 8

auth:
  existingSecret: ""           # set to use a pre-created Secret
  mongoUser: appuser
  mongoPassword: "change-me"
  redisPassword: "change-me"

seedJob:
  enabled: true                # Helm hook: seeds MongoDB on install/upgrade
```

### Image tags

The app image tag defaults to `Chart.appVersion` when `app.image.tag` is empty. Bump `appVersion` in [`Chart.yaml`](Chart.yaml) to pin the default app version, or set `app.image.tag` explicitly (as in `values-dev.yaml` and `values-prod.yaml`).

## Operations

### Upgrade

```bash
helm upgrade nrmr . -n nrmr -f values-prod.yaml --wait
```

Config and Secret changes trigger a rolling update via checksum annotations on the pod template, so pods pick up new env vars without manual restarts.

### Test

```bash
helm test nrmr -n nrmr
```

The test pod checks `/api/health`, version reporting, MongoDB writes, and Redis counter access.

### Uninstall

```bash
helm uninstall nrmr -n nrmr
```

The auth Secret is retained on uninstall (`helm.sh/resource-policy: keep`) so a reinstall against existing PVCs does not mismatch credentials. Delete it manually if you want a clean slate:

```bash
kubectl delete secret nrmr-auth -n nrmr
```

### Status and notes

```bash
helm status nrmr -n nrmr
helm get notes nrmr -n nrmr
helm get values nrmr -n nrmr
```

## Accessing the app

| Service type | How to reach it |
|--------------|-----------------|
| **ClusterIP** (default) | `kubectl port-forward svc/<release>-app 8080:80` |
| **NodePort** | `http://<node-ip>:<nodePort>` — on kind clusters, port-forward or a socat bridge may be needed (see post-install notes) |
| **LoadBalancer** | Wait for `EXTERNAL-IP`: `kubectl get svc -w` |

Useful endpoints once connected:

- `GET /api/health` — liveness/readiness probe target
- `GET /api/` — app version info
- `GET /api/items` — MongoDB-backed data (seeded on install)
- `GET /api/counter` — Redis-backed counter

## Security

**Do not commit real credentials.** The default `values.yaml` uses plaintext passwords suitable for local labs only.

For production:

1. Create a Kubernetes Secret out-of-band (SOPS, External Secrets Operator, Vault, etc.).
2. Set `auth.existingSecret` to its name — the chart will stop templating a Secret and only reference yours.

```yaml
auth:
  existingSecret: nrmr-credentials
```

## Architecture

```mermaid
flowchart TB
    subgraph release["Helm release (nrmr)"]
        subgraph appTier["App tier"]
            SVC["Service<br/>:80 → :3000"]
            APP["App Deployment ×N<br/>Express + React :3000"]
            HPA["HPA (optional)"]
        end

        subgraph dataTier["Data tier"]
            MONGO["MongoDB<br/>:27017 + PVC"]
            REDIS["Redis<br/>:6379 + PVC"]
        end

        subgraph support["Config & hooks"]
            CM["ConfigMap<br/>NODE_ENV, MONGO_HOST, REDIS_HOST"]
            SEC["Secret<br/>MONGO_USER, passwords"]
            SEED["Seed Job<br/>post-install / post-upgrade hook"]
            TEST["Test Pod<br/>helm test smoke check"]
        end
    end

    USER["User / port-forward / NodePort / LB"] --> SVC
    SVC --> APP
    HPA -.->|scales| APP
    CM --> APP
    SEC --> APP
    APP -->|reads/writes| MONGO
    APP -->|cache| REDIS
    SEED -->|seed data| MONGO
    TEST -->|curl /api/*| SVC
```

Service discovery is wired automatically: the ConfigMap sets `MONGO_HOST` and `REDIS_HOST` to in-cluster DNS names derived from the release name.

### Install lifecycle

The seed Job runs as a **post-install / post-upgrade** Helm hook so MongoDB and the auth Secret exist before seeding begins.

```mermaid
sequenceDiagram
    actor User
    participant Helm
    participant K8s as Kubernetes
    participant Seed as Seed Job
    participant App as App Pods

    User->>Helm: helm install / upgrade
    Helm->>K8s: Apply ConfigMap, Secret, MongoDB, Redis
    Helm->>K8s: Apply App Deployment, Service, HPA
    Helm->>K8s: Run post-install Seed Job
    Seed->>K8s: Seed MongoDB
    Seed-->>Helm: hook succeeded
    Helm-->>User: release ready
    App->>K8s: /api/health probes pass
    User->>Helm: helm test
    Helm->>K8s: Run test Pod
```

## Chart structure

```
.
├── Chart.yaml              # Chart metadata (name, version, appVersion)
├── values.yaml             # Default values
├── values-dev.yaml         # Dev overlay
├── values-prod.yaml        # Prod overlay
└── templates/
    ├── app-deployment.yaml
    ├── app-service.yaml
    ├── app-hpa.yaml
    ├── mongodb.yaml
    ├── redis.yaml
    ├── configmap.yaml
    ├── secret.yaml
    ├── seed-job.yaml
    ├── tests/test-connection.yaml
    ├── _helpers.tpl
    └── NOTES.txt
```

## Related links

- **Application source:** [github.com/sany2k8/node-react-mongo-redis](https://github.com/sany2k8/node-react-mongo-redis)
- **Container image:** `ghcr.io/sany2k8/node-react-mongo-redis`
- **Helm docs:** [helm.sh/docs](https://helm.sh/docs/)

## License

See the application repository for license details.
