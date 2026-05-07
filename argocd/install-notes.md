# Installing Argo CD

```bash
# Create the namespace and install Argo CD
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for rollout
kubectl -n argocd rollout status deploy/argocd-server --timeout=300s

# Get the bootstrap admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d ; echo

# Port-forward the dashboard
kubectl -n argocd port-forward svc/argocd-server 8080:443
# Open https://localhost:8080 — login with admin / <password from above>

# Apply the Application manifests so Argo CD starts managing our app
kubectl apply -f argocd/application-staging.yaml
kubectl apply -f argocd/application-production.yaml
```

## Repo URL placeholder

Both Application manifests reference `https://github.com/kingdrowjin/ai-task-platform-infra`.
Replace it with the URL of your fork before applying.

## Auto-sync

Both apps have `automated.prune=true` and `automated.selfHeal=true` so any change
pushed to this repo (or any drift in the cluster) is reconciled automatically.
