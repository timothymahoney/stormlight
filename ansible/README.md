# Ansible

Host configuration for the cluster nodes. Kubernetes workloads live in `deploy/`; this is only for the OS.

## Setup

```sh
uv tool install ansible --with-executables-from ansible-core --with kubernetes
ansible-galaxy collection install -r requirements.yml   # kubernetes.core (already bundled with the ansible package)
cd ansible
ansible all -m ping
```

`bootstrap.yml` also needs `helm` and a kubeconfig with the `stormlight` context on this machine.
If you installed Ansible with plain `pip3`, add the `kubernetes` library with `pip3 install kubernetes`.

`ansible.cfg` points at `inventory.yml` and uses `become` (the `tim` user has passwordless sudo on every node).

## Inventory

| Group | Hosts |
|---|---|
| `k3s_server` | bondsmith |
| `k3s_agents` | edgedancer, lightweaver, windrunner |
| `cluster` | both of the above |

## Playbooks

| Playbook | What it does |
|---|---|
| `packages.yml` | Installs `common_packages` on every node (including `nfs-common`), plus `server_packages` / `agent_packages` per group |
| `bootstrap.yml` | Installs everything in `setup/` on the cluster, from this machine via kubeconfig (see below) |

```sh
ansible-playbook packages.yml --check --diff   # dry run
ansible-playbook packages.yml
ansible-playbook packages.yml --limit windrunner
```

To add a package, edit the list in `group_vars/all.yml` (every node), `group_vars/k3s_agents.yml` (NUCs) or `group_vars/k3s_server.yml` (bondsmith).

## Bootstrapping the cluster (`bootstrap.yml`)

Runs on localhost against the cluster in `~/.kube/config` (context `stormlight`, set in `vars/bootstrap.yml` along with the chart versions).
Every step is idempotent, so it's safe to re-run.

| Tag | What |
|---|---|
| `traefik` | `setup/traefik`: Gateway API HelmChartConfig, waits for `kube-system/traefik-gateway`, HTTPS redirect route |
| `cert-manager` | cert-manager Helm chart, `letsencrypt-prod` issuer, Traefik redirect middleware |
| `external-secrets` | 1Password token secret from `$OP_SERVICE_ACCOUNT_TOKEN`, External Secrets Operator Helm chart, `onepassword` ClusterSecretStore (waits for Ready) |
| `gateway-cert` | Cloudflare token (ExternalSecret), DNS-01 issuer and `*.mahoney.ltd` certificate (waits for Ready) |
| `cloudflare-ddns` | The DDNS Deployment and its ExternalSecret |
| `argocd` | Argo CD and argocd-apps Helm charts |

The `external-secrets` and `argocd` stages first check that local `deploy/` matches GitHub `main`, which is what
Argo CD deploys (override with `-e allow_unpushed_deploy=true`).

External Secrets used to be deployed by Argo CD. On a cluster that still has that, the `external-secrets` stage
deletes the Argo CD Application (its resources stay) and the Helm release takes them over (`take_ownership`).

```sh
# first run on a new cluster (push the repo to GitHub first: Argo CD deploys from main)
OP_SERVICE_ACCOUNT_TOKEN='ops_...' ansible-playbook bootstrap.yml

# later runs: the token secret already exists, so the variable is optional
ansible-playbook bootstrap.yml
ansible-playbook bootstrap.yml --tags argocd
ansible-playbook bootstrap.yml --check          # dry run
```

The token only goes into the cluster secret; it isn't logged (`no_log`). In a `--check` run on a fresh cluster, steps that
need CRDs from earlier steps report errors and are ignored, which is expected.
