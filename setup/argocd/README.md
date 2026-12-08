# Argo CD

Installed by hand once; everything else in the cluster is then managed by Argo CD from `deploy/`.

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

The initial admin password:

```sh
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

The UI is served at https://argocd.mahoney.ltd through Traefik. cert-manager (see `setup/cert-manager`)
must be installed first so that the `argocd-server-tls` certificate can be issued.
