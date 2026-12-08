# cert-manager

Issues Let's Encrypt certificates for ingresses (HTTP-01 through Traefik).

```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm upgrade --install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace \
  --version v1.21.3 \
  -f setup/cert-manager/values.yaml

kubectl apply -f setup/cert-manager/cluster-issuer.yaml
kubectl apply -f setup/cert-manager/fundipidy-clusterissuer.yaml
kubectl apply -f setup/cert-manager/traefik-https-redirect-middleware.yaml
```

* `letsencrypt-prod` is the default issuer (`ingressShim.defaultIssuerName`), so an ingress only needs a
  `tls:` block plus the `cert-manager.io/cluster-issuer: letsencrypt-prod` annotation.
* `traefik-https-redirect-middleware.yaml` creates the `default/redirect-https` Traefik middleware.
  Ingresses opt in with the annotation
  `traefik.ingress.kubernetes.io/router.middlewares: default-redirect-https@kubernetescrd`.
