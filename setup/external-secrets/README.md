# Secrets: 1Password + External Secrets Operator

Secrets live in the **`stormlight`** vault in 1Password. External Secrets Operator reads them through the
`onepassword` ClusterSecretStore and writes regular Kubernetes `Secret`s. Nothing secret is committed to this repo.

External Secrets is part of the bootstrap, installed **before Argo CD** so that secrets (the Cloudflare token for
the wildcard certificate, app credentials) exist from the first sync. It is not managed by Argo CD.

| File | What |
|---|---|
| `values.yaml` | Values for the `external-secrets` Helm chart (2.15.x, https://charts.external-secrets.io) |
| `onepassword-secret-store.yaml` | The `onepassword` ClusterSecretStore (1Password SDK provider, vault `stormlight`) |

## One-time 1Password setup

1. Create a vault named `stormlight` (or change `vault:` in `onepassword-secret-store.yaml`).
2. Create a [service account](https://developer.1password.com/docs/service-accounts/get-started/) with
   **read** access to that vault only, and save its token (`ops_...`) in your personal vault. You can't view it again later.

## Per-cluster bootstrap

`ansible/bootstrap.yml` (tag `external-secrets`) does all of this:

```sh
cd ansible && OP_SERVICE_ACCOUNT_TOKEN='ops_...' ansible-playbook bootstrap.yml --tags external-secrets
```

By hand: the service account token is the only secret applied manually, then the chart and the store:

```sh
kubectl create namespace external-secrets
kubectl -n external-secrets create secret generic onepassword-service-account \
  --from-literal=token='ops_...'

helm upgrade --install external-secrets external-secrets \
  --repo https://charts.external-secrets.io --version 2.15.0 \
  -n external-secrets -f setup/external-secrets/values.yaml --wait

kubectl apply -f setup/external-secrets/onepassword-secret-store.yaml
```

With the 1Password CLI you can avoid pasting it:

```sh
kubectl -n external-secrets create secret generic onepassword-service-account \
  --from-literal=token="$(op read 'op://Private/stormlight service account/credential')"
```

Check the store is healthy:

```sh
kubectl get clustersecretstore onepassword
```

## Adding a secret

1. Create an item in the `stormlight` vault. Field labels become the keys of the Kubernetes secret and must be unique within the item.
2. Add an `ExternalSecret` next to the app that uses it (for charts, the `extraObjects` value is handy):

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: my-app
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: onepassword
  target:
    name: my-app
  dataFrom:
  - extract:
      key: my-app          # 1Password item title: every field becomes a key
  # or pick single fields:
  # data:
  # - secretKey: password
  #   remoteRef:
  #     key: my-app/password   # <item>/[section/]<field>
```

## Current secrets

| Kubernetes secret | 1Password item | Fields |
|---|---|---|
| `cert-manager/cloudflare-api-token`, `cloudflare-ddns/cloudflare-api-token` | `cloudflare-api-token` | `token` (Cloudflare API token: Zone → DNS → Edit + Zone → Zone → Read on `mahoney.ltd`) |
| `argocd/argocd-secret` | `argocd-secret` | `admin.password` (bcrypt hash), `admin.passwordMtime`, `server.secretKey` (see `setup/argocd/README.md`) |
| `support-docker-registry/docker-registry-secret` | `docker-registry-secret` | `haSharedSecret` (random string, `openssl rand -hex 32`), `htpasswd` (registry logins, bcrypt: `htpasswd -nB <user>`, one per line) |
| `grafana/grafana-mysql-database` | `grafana-mysql-database` | `GF_DATABASE_TYPE`, `GF_DATABASE_HOST`, `GF_DATABASE_NAME`, `GF_DATABASE_USER`, `GF_DATABASE_PASSWORD` (become env vars) |
