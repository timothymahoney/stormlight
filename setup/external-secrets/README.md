# Secrets: 1Password + External Secrets Operator

Secrets live in the **`stormlight`** vault in 1Password. External Secrets Operator (deployed by Argo CD from
`deploy/support`) reads them through the `onepassword` ClusterSecretStore and writes regular Kubernetes `Secret`s.
Nothing secret is committed to this repo.

## One-time 1Password setup

1. Create a vault named `stormlight` (or change `onepassword.vault` in `deploy/support/values.yaml`).
2. Create a [service account](https://developer.1password.com/docs/service-accounts/get-started/) with
   **read** access to that vault only, and save its token (`ops_...`) in your personal vault. You can't view it again later.

## Per-cluster bootstrap

The service account token is the only secret applied by hand. Do this after installing Argo CD (or before;
the namespace is shared):

```sh
kubectl create namespace external-secrets
kubectl -n external-secrets create secret generic onepassword-service-account \
  --from-literal=token='ops_...'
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
| `grafana/grafana-mysql-database` | `grafana-mysql-database` | `GF_DATABASE_TYPE`, `GF_DATABASE_HOST`, `GF_DATABASE_NAME`, `GF_DATABASE_USER`, `GF_DATABASE_PASSWORD` (become env vars) |
