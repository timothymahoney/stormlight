# Traefik / Gateway API

k3s bundles Traefik and the Gateway API CRDs. These files turn on Traefik's Gateway API provider.

```sh
kubectl apply -f setup/traefik/helmchartconfig.yaml
# k3s re-runs the Traefik Helm install; wait for the new pod
kubectl -n kube-system rollout status deploy/traefik
kubectl get gatewayclass,gateway -A

kubectl apply -f setup/traefik/https-redirect-httproute.yaml
```

* **Gateway:** `kube-system/traefik-gateway`
  * `web` listener (port 80): only serves the HTTP → HTTPS redirect.
  * `websecure` listener (port 443): `*.mahoney.ltd`, terminating TLS with the `wildcard-mahoney-ltd-tls`
    secret from `setup/cert-manager/wildcard-certificate.yaml`. Until that certificate is issued, this listener
    reports `ResolvedRefs: False`. Ingress-based apps are unaffected.
* Routes from any namespace may attach (`namespacePolicy.from: All`). An app attaches with:

```yaml
parentRefs:
  - name: traefik-gateway
    namespace: kube-system
    sectionName: websecure
hostnames:
  - myapp.mahoney.ltd
```

Existing `Ingress` resources keep working alongside the Gateway, so apps can move over one at a time.
