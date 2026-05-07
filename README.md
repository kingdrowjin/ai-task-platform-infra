# AI Task Platform — Infrastructure Repo

Kubernetes manifests for the AI Task Platform, managed by Argo CD (GitOps).

The application code lives in [`ai-task-platform`](https://github.com/kingdrowjin/ai-task-platform).

## Layout

```
base/                  # Shared manifests (Kustomize base)
  namespace.yaml
  configmap.yaml
  secret.example.yaml  # template only — apply real secret out-of-band
  mongo.yaml           # StatefulSet + headless Service
  redis.yaml           # StatefulSet + Service
  backend.yaml         # Deployment + Service
  worker.yaml          # Deployment + HPA (autoscale 2-10 replicas)
  frontend.yaml        # Deployment + Service (nginx)
  ingress.yaml         # NGINX ingress, TLS
  kustomization.yaml

overlays/
  staging/             # Smaller replicas, debug logs, staging.* host
  production/          # Default replicas, info logs, ai-tasks.* host

argocd/
  install-notes.md
  application-staging.yaml
  application-production.yaml
```

## Bringing up a cluster from scratch (k3s)

```bash
# 1. Install k3s on a Linux box (skip if you already have a cluster)
curl -sfL https://get.k3s.io | sh -
sudo cat /etc/rancher/k3s/k3s.yaml > ~/.kube/config

# 2. Install Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server --timeout=300s

# 3. Get the admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d ; echo

# 4. Create the JWT secret (NEVER commit this file)
kubectl create namespace ai-tasks
kubectl -n ai-tasks create secret generic app-secrets \
  --from-literal=JWT_SECRET="$(openssl rand -hex 32)"

# 5. Hand the cluster to Argo CD
kubectl apply -f argocd/application-production.yaml

# 6. Open the dashboard
kubectl -n argocd port-forward svc/argocd-server 8080:443
# https://localhost:8080  — login admin / <password from step 3>
```

## Sanity-checking the manifests

Render before applying:

```bash
kustomize build overlays/production
kustomize build overlays/staging
```

## Image tag flow

Image tags are bumped by CI (see `.github/workflows/ci.yml` in the app repo),
which runs `kustomize edit set image` and pushes back to this repo. Argo CD's
auto-sync picks up the commit and rolls out the new image.

The `REPLACE_REGISTRY/ai-task-*` placeholders in `base/` are rewritten by each
overlay's `images:` section, so the base never needs to know the registry.

## Argo CD screenshot

`docs/argocd-screenshot.png` — after applying both Application manifests, the
dashboard should look something like:

- `ai-tasks-production` — Synced ✓ Healthy ✓
- `ai-tasks-staging` — Synced ✓ Healthy ✓

(Capture this once your cluster is live.)

## Secrets in production

The `secret.example.yaml` is a placeholder. In real environments use one of:

- **SealedSecrets** (bitnami-labs) — encrypt the secret with a controller
  public key, commit the sealed version, the controller decrypts in-cluster.
- **External Secrets Operator** — fetch from AWS Secrets Manager / GCP / Vault.
- Manual `kubectl create secret` (acceptable for this assignment).

## Resource budget

| Component | Requests (cpu/mem) | Limits (cpu/mem) | Replicas (prod) |
| --------- | ------------------ | ---------------- | --------------- |
| frontend  | 50m / 32Mi         | 200m / 128Mi     | 3               |
| backend   | 100m / 128Mi       | 500m / 384Mi     | 3               |
| worker    | 100m / 128Mi       | 500m / 256Mi     | 4 (HPA: 2-10)   |
| mongo     | 100m / 256Mi       | 1000m / 1Gi      | 1 (StatefulSet) |
| redis     | 50m / 64Mi         | 500m / 256Mi     | 1 (StatefulSet) |
