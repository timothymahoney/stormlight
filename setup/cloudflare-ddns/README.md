# Cloudflare DDNS

Verizon Fios hands out a dynamic IP. [favonia/cloudflare-ddns](https://github.com/favonia/cloudflare-ddns)
checks the public IP every 5 minutes and updates these Cloudflare records when it changes:

| Record | Proxied |
|---|---|
| `mahoney.ltd` | yes |
| `*.mahoney.ltd` | yes |
| `registry.mahoney.ltd` | no (DNS only: Cloudflare caps proxied request bodies at 100 MB) |

```sh
kubectl apply -f setup/cloudflare-ddns/deployment.yaml
kubectl apply -f setup/cloudflare-ddns/externalsecret.yaml
kubectl -n cloudflare-ddns logs deploy/cloudflare-ddns -f
```

Needs External Secrets Operator and the `onepassword` ClusterSecretStore (both from `setup/external-secrets`), plus the
`cloudflare-api-token` item in 1Password (see `setup/cert-manager/README.md`).

With proxied records, set Cloudflare **SSL/TLS → Full (strict)**: Traefik serves a valid Let's Encrypt
wildcard certificate.
