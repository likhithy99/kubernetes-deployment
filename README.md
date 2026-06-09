# Kubernetes Deployment

Deploys the todo app (React frontend, Node/Express API, MongoDB, Redis) to a local
[kind](https://kind.sigs.k8s.io/) cluster.

**Two deployment paths are available:**
- **Phase 2 — Helm (recommended):** single `helm install` command, templated, upgradeable → [jump to Helm section](#phase-2-helm-chart)
- **Phase 1 — Raw manifests:** `kubectl apply` of plain YAML files → [Phase 1 steps](#phase-1-raw-manifests)

## Prerequisites

| Tool | Purpose |
|------|---------|
| [Docker](https://docs.docker.com/get-docker/) | Build images, runs kind nodes |
| [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) | Local Kubernetes cluster |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | Interact with the cluster |
| [Helm v3+](https://helm.sh/docs/intro/install/) | Phase 2 chart install (v4.x works) |

Quick install on macOS:
```bash
brew install kind kubectl helm
```

---

## Project Layout

```
kubernetes-deployment/
├── kind-config.yaml              # kind cluster definition (1 control-plane + 1 worker)
├── frontend/                     # React/Vite app + Dockerfile
├── api/                          # Node/Express API + Dockerfile
├── charts/
│   └── todo-app/                 # ── Phase 2: Helm chart ──
│       ├── Chart.yaml            #   apiVersion v2, chart metadata
│       ├── values.yaml           #   all configurable defaults
│       └── templates/
│           ├── _helpers.tpl      #   name/label helpers
│           ├── configmap.yaml
│           ├── secret.yaml
│           ├── mongo-pvc.yaml
│           ├── mongo.yaml        #   Deployment + Service
│           ├── redis.yaml        #   Deployment + Service
│           ├── api.yaml          #   Deployment + Service
│           ├── frontend.yaml     #   Deployment + Service
│           ├── ingress.yaml
│           └── NOTES.txt
└── k8s/                          # ── Phase 1: Raw manifests ──
    ├── namespace.yaml
    ├── configmap.yaml
    ├── secret.yaml
    ├── mongo-pvc.yaml
    ├── mongo.yaml
    ├── redis.yaml
    ├── api.yaml
    ├── frontend.yaml
    └── ingress.yaml
```

---

## Phase 2: Helm Chart

> **Recommended path.** One command installs the entire stack. Resource names are
> prefixed with the release name, making multi-environment deploys easy.

### Prerequisites for Helm

Helm v3 or v4. The chart uses `apiVersion: v2` (Helm 3+ format, fully compatible with Helm v4).

```bash
helm version   # confirm v3.x or v4.x
```

### Lint the chart

```bash
helm lint ./charts/todo-app
```

### Install

```bash
helm install todo-app ./charts/todo-app \
  --namespace todo-app \
  --create-namespace
```

`--create-namespace` creates the `todo-app` namespace if it doesn't exist, eliminating
the namespace-first ordering problem that raw manifests require.

After install, Helm prints access instructions from `NOTES.txt`.

### Verify

```bash
helm list -n todo-app
helm status todo-app -n todo-app

kubectl get pods    -n todo-app
kubectl get svc     -n todo-app
kubectl get ingress -n todo-app
```

Expected pod names once stable (release = `todo-app`):

```
NAME                              READY   STATUS
todo-app-api-xxxx                 1/1     Running
todo-app-frontend-xxxx            1/1     Running
todo-app-mongo-xxxx               1/1     Running
todo-app-redis-xxxx               1/1     Running
```

### Access the app

```bash
# Ingress (primary) — port 80 via the kind extraPortMappings
echo "127.0.0.1 todo.local" | sudo tee -a /etc/hosts
open http://todo.local

# Port-forward fallback — useful when port 80 is already in use on the host
kubectl port-forward service/todo-app-frontend 8080:80 -n todo-app
open http://localhost:8080
```

### Override values at install time

```bash
# Scale the API to 2 replicas
helm install todo-app ./charts/todo-app -n todo-app --create-namespace \
  --set api.replicaCount=2

# Use a different ingress host
helm install todo-app ./charts/todo-app -n todo-app --create-namespace \
  --set ingress.host=myapp.local

# Pull from a remote registry instead of local kind images
helm install todo-app ./charts/todo-app -n todo-app --create-namespace \
  --set api.image.repository=ghcr.io/youruser/todo-api \
  --set api.image.tag=v1.2.3 \
  --set api.imagePullPolicy=Always \
  --set frontend.image.repository=ghcr.io/youruser/todo-frontend \
  --set frontend.image.tag=v1.2.3 \
  --set frontend.imagePullPolicy=Always
```

### Upgrade

Modify `values.yaml` or pass `--set` flags, then:

```bash
helm upgrade todo-app ./charts/todo-app -n todo-app

# Upgrade and set values in one shot
helm upgrade todo-app ./charts/todo-app -n todo-app --set api.replicaCount=2

# Idempotent install-or-upgrade
helm upgrade --install todo-app ./charts/todo-app -n todo-app --create-namespace
```

### Check release history

```bash
helm history todo-app -n todo-app
```

### Uninstall

```bash
helm uninstall todo-app -n todo-app
# Namespace and PVC are left behind — delete manually if desired:
kubectl delete namespace todo-app
```

---

## Complete Phase 2 Command Sequence

Assumes the kind cluster and NGINX ingress controller are already running
(Steps 1–4 from Phase 1). If starting fresh, run those first.

```bash
# ── If starting from scratch ──────────────────────────────────────────────────
kind create cluster --config kind-config.yaml

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

docker build -t todo-frontend:local frontend/
docker build -t todo-api:local api/
kind load docker-image todo-frontend:local --name todo-cluster
kind load docker-image todo-api:local --name todo-cluster

# ── Remove the old raw-manifest deployment (if it exists) ────────────────────
kubectl delete namespace todo-app --ignore-not-found

# ── Phase 2: install via Helm ─────────────────────────────────────────────────
# 1. Lint first
helm lint ./charts/todo-app

# 2. Install
helm install todo-app ./charts/todo-app \
  --namespace todo-app \
  --create-namespace

# 3. Wait for rollout
kubectl rollout status deployment/todo-app-mongo    -n todo-app
kubectl rollout status deployment/todo-app-redis    -n todo-app
kubectl rollout status deployment/todo-app-api      -n todo-app
kubectl rollout status deployment/todo-app-frontend -n todo-app

# 4. Verify pods
kubectl get pods -n todo-app

# 5. Add hosts entry and open the app
echo "127.0.0.1 todo.local" | sudo tee -a /etc/hosts
open http://todo.local          # ingress on port 80

# Fallback if port 80 is occupied:
kubectl port-forward service/todo-app-frontend 8080:80 -n todo-app &
open http://localhost:8080

# ── Tear down ─────────────────────────────────────────────────────────────────
helm uninstall todo-app -n todo-app
kubectl delete namespace todo-app --ignore-not-found
kind delete cluster --name todo-cluster
sudo sed -i '' '/todo.local/d' /etc/hosts
```

---

## Phase 1: Raw Manifests

### Step 1 — Create the kind cluster

```bash
kind create cluster --config kind-config.yaml
```

This creates a cluster named **todo-cluster** with one control-plane node (ports 80/443
mapped to localhost) and one worker node.

Verify:
```bash
kubectl cluster-info --context kind-todo-cluster
kubectl get nodes
```

---

### Step 2 — Install the NGINX Ingress Controller

kind requires the kind-specific NGINX deployment:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

Wait for the controller pod to be ready (takes ~30–60 s):

```bash
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

---

### Step 3 — Build the Docker images

Run from the **root of this repo**:

```bash
docker build -t todo-frontend:local frontend/
docker build -t todo-api:local api/
```

Confirm the images exist:
```bash
docker images | grep todo
```

---

### Step 4 — Load images into the kind cluster

kind nodes are Docker containers; they cannot pull from your local daemon automatically.
Use `kind load` to push the images in:

```bash
kind load docker-image todo-frontend:local --name todo-cluster
kind load docker-image todo-api:local --name todo-cluster
```

---

### Step 5 — Apply the Kubernetes manifests

Apply the namespace first (all other resources reference it), then everything else:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
```

The second command applies all files in alphabetical order. Because `kubectl apply` is
declarative and Kubernetes is eventually consistent, any ordering dependency (e.g.
ConfigMap before API pods) resolves itself within seconds.

---

### Step 6 — Verify the deployment

```bash
# Watch pods come up (Ctrl-C when all show Running/Ready)
kubectl get pods -n todo-app -w

# Or check rollout status per deployment
kubectl rollout status deployment/mongo    -n todo-app
kubectl rollout status deployment/redis    -n todo-app
kubectl rollout status deployment/api      -n todo-app
kubectl rollout status deployment/frontend -n todo-app

# Services and ingress
kubectl get svc     -n todo-app
kubectl get ingress -n todo-app
```

Expected pod states once stable:

```
NAME                        READY   STATUS    RESTARTS
frontend-xxxx               1/1     Running   0
api-xxxx                    1/1     Running   0
mongo-xxxx                  1/1     Running   0
redis-xxxx                  1/1     Running   0
```

---

### Step 7 — Access the app

#### Option A — Ingress (recommended)

Add `todo.local` to your `/etc/hosts` so your browser resolves it to localhost:

```bash
echo "127.0.0.1 todo.local" | sudo tee -a /etc/hosts
```

Then open: **http://todo.local**

The NGINX ingress routes:
- `http://todo.local/`    → frontend (React SPA)
- `http://todo.local/api` → API (Express, port 3000)

#### Option B — Port-forward (fallback, no /etc/hosts change needed)

```bash
# Frontend
kubectl port-forward service/frontend 8080:80 -n todo-app

# API (separate terminal)
kubectl port-forward service/api 3001:3000 -n todo-app
```

Access the frontend at **http://localhost:8080**
_(note: API calls from the UI will still route through `/api` — use the ingress path
for the full experience; port-forward the frontend alone is fine for quick checks)_

---

### Step 8 — Tear down

```bash
kind delete cluster --name todo-cluster
```

This removes the cluster and all its resources. The Docker images you built remain on
your local daemon; the `/etc/hosts` entry must be removed manually if desired:

```bash
sudo sed -i '' '/todo.local/d' /etc/hosts
```

---

## Complete Phase 1 Command Sequence (raw manifests)

Copy-paste the entire flow:

```bash
# 1. Create cluster
kind create cluster --config kind-config.yaml

# 2. Install NGINX ingress controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

# 3. Build images
docker build -t todo-frontend:local frontend/
docker build -t todo-api:local api/

# 4. Load images into kind
kind load docker-image todo-frontend:local --name todo-cluster
kind load docker-image todo-api:local --name todo-cluster

# 5. Apply manifests
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/

# 6. Wait for all deployments to roll out
kubectl rollout status deployment/mongo    -n todo-app
kubectl rollout status deployment/redis    -n todo-app
kubectl rollout status deployment/api      -n todo-app
kubectl rollout status deployment/frontend -n todo-app

# 7. Verify pods
kubectl get pods -n todo-app

# 8. Add hosts entry and open app
echo "127.0.0.1 todo.local" | sudo tee -a /etc/hosts
open http://todo.local        # macOS; use xdg-open on Linux

# --- Tear down ---
kind delete cluster --name todo-cluster
sudo sed -i '' '/todo.local/d' /etc/hosts
```

---

## Troubleshooting

**Pod stuck in `ImagePullBackOff`**
The image wasn't loaded into the cluster. Re-run `kind load docker-image … --name todo-cluster`.

**API pods in `CrashLoopBackOff`**
Check logs: `kubectl logs -n todo-app deploy/api`. MongoDB may still be starting —
the liveness probe has a 60 s grace period; wait a minute and check again.

**Ingress returns 404**
The ingress controller may not be fully ready. Re-run the `kubectl wait` from Step 2.
Also confirm the `/etc/hosts` entry exists: `grep todo.local /etc/hosts`.

**Port 80 already in use**
Something on your Mac is using port 80 (often `httpd` or another web server).
Stop it, or use port-forward (Option B in Step 7) instead.
