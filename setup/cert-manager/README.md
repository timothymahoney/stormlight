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
kubectl apply -f setup/cert-manager/traefik-https-redirect-middleware.yaml
```

## Wildcard certificate for the Gateway (DNS-01 through Cloudflare)

1. In Cloudflare (**My Profile → API Tokens → Create Token → Custom token**), create a token with:
   * Permissions: **Zone → DNS → Edit** and **Zone → Zone → Read**
   * Zone Resources: **Include → Specific zone → `mahoney.ltd`**
   * No client IP filtering (the WAN IP is dynamic)
2. Save it in 1Password, in the `stormlight` vault, as an item named `cloudflare-api-token` with the token in a field labelled `token`.
   The DDNS updater (`setup/cloudflare-ddns`) uses the same item.
3. Once External Secrets Operator and the `onepassword` ClusterSecretStore are installed (`setup/external-secrets`):

```sh
kubectl apply -f setup/cert-manager/cloudflare-api-token-externalsecret.yaml
kubectl apply -f setup/cert-manager/cloudflare-clusterissuer.yaml
kubectl apply -f setup/cert-manager/wildcard-certificate.yaml
kubectl -n kube-system get certificate wildcard-mahoney-ltd -w
```

* `letsencrypt-cloudflare` solves DNS-01 in Cloudflare, so it doesn't need port 80 reachable from the internet.
* `wildcard-mahoney-ltd` (`*.mahoney.ltd` and `mahoney.ltd`) goes into `kube-system/wildcard-mahoney-ltd-tls`, which the
  Gateway's `websecure` listener serves for every HTTPRoute.
* `values.yaml` sets `config.gatewayAPI.enabled: true` so cert-manager can work with Gateway API resources.

* `letsencrypt-prod` is the default issuer (`ingressShim.defaultIssuerName`), so an ingress only needs a
  `tls:` block plus the `cert-manager.io/cluster-issuer: letsencrypt-prod` annotation.
* `traefik-https-redirect-middleware.yaml` creates the `default/redirect-https` Traefik middleware.
  Ingresses opt in with the annotation
  `traefik.ingress.kubernetes.io/router.middlewares: default-redirect-https@kubernetescrd`.
