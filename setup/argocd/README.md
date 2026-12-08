# Argo CD

Installed by hand once; everything else in the cluster is then managed by Argo CD from `deploy/`.

`argocd-secret` (admin password, session signing key) is not created by the chart (`configs.secret.createSecret: false`).
External Secrets builds it from the 1Password item `argocd-secret` (see `setup/external-secrets`), so apply that
first and wait for it to sync, otherwise the server has no admin password or signing key:

```sh
kubectl create namespace argocd
kubectl apply -f setup/argocd/argocd-secret-externalsecret.yaml
kubectl -n argocd wait externalsecret/argocd-secret --for=condition=Ready --timeout=5m
```

Then the charts:

```sh
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm upgrade --install argocd argo/argo-cd \
  -n argocd --create-namespace \
  --version 10.20.4 \
  -f setup/argocd/argocd-values.yaml

helm upgrade --install argocd-apps argo/argocd-apps \
  -n argocd \
  --version 2.0.10 \
  -f setup/argocd/argocd-apps.yaml
```

## Admin password

Log in as `admin` with the password stored in 1Password. Argo CD doesn't generate an `argocd-initial-admin-secret`
when `admin.password` is already set.

The 1Password item `argocd-secret` (vault `stormlight`) needs these fields:

| Field | Value |
|---|---|
| `admin.password` | bcrypt hash of the password: `argocd account bcrypt --password '...'` |
| `admin.passwordMtime` | RFC 3339 time, e.g. `date -u +%Y-%m-%dT%H:%M:%SZ`. Bump it when the password changes to log out existing sessions |
| `server.secretKey` | random signing key: `openssl rand -base64 32`. Written to the Kubernetes key `server.secretkey` |

To change the password, update the item in 1Password, not `argocd account update-password`. External Secrets
puts back whatever is in 1Password at the next refresh (hourly). To apply a change immediately:

```sh
kubectl -n argocd annotate externalsecret argocd-secret force-sync=$(date +%s) --overwrite
```

The UI is served at https://argocd.mahoney.ltd by an HTTPRoute on the Traefik Gateway (`setup/traefik`).
HTTPS uses the wildcard certificate, which the bootstrap issues before Argo CD is installed. If it isn't Ready
yet (`kubectl -n kube-system get certificate`), use a port-forward:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:80   # http://localhost:8080
```
