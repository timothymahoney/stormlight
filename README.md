# Homelab

## Synopsis

My goal is to run a small Kubernetes cluster for local use. This repository acts as the source of truth for what's deployed there.

I didn't want to utilize large pieces of hardware like legit rack servers, for a few reasons:

* space
* noise 
* power consumption

The naming of the homelab is based on [Brandon Sanderson's Stormlight Archive](https://www.brandonsanderson.com/books-and-art/) novels, mostly because I stumbled across a blog post and liked the idea, and also the books are great.

## Hardware
* bondsmith
  * [Raspberry Pi 4 4GB](https://www.amazon.com/CanaKit-Raspberry-4GB-Starter-Kit/dp/B07V5JTMV9)
* edgedancer
  * [Intel Nuc i7](https://www.newegg.com/intel-rnuc11pahi70001/p/N82E16856102275?Item=N82E16856102275) 
  * 64GB 3200Mhz RAM
  * 500GB NVME Drive
* lightweaver
  * [Intel Nuc i7](https://www.newegg.com/intel-rnuc11pahi70001/p/N82E16856102275?Item=N82E16856102275) 
  * 64GB 3200Mhz RAM
  * 500GB NVME Drive
* windrunner
  * [Intel Nuc i7](https://www.newegg.com/intel-rnuc11pahi70001/p/N82E16856102275?Item=N82E16856102275) 
  * 64GB 3200Mhz RAM
  * 500GB NVME Drive
* truthwatcher
  * [Synology DiskStation DS220+](https://www.newegg.com/synology-ds220/p/N82E16822108743?Item=N82E16822108743)
  * 2x 4TB NAS Drives
* Linksys 8 Port switch

## Network Map

All devices have static IPs (netplan on the nodes, reservations in the router).

| Host | IP | Role |
|---|---|---|
| bondsmith | 192.168.1.100 | k3s server (control plane only, tainted `NoSchedule`), arm64 |
| edgedancer | 192.168.1.101 | k3s agent, amd64 |
| lightweaver | 192.168.1.102 | k3s agent, amd64 |
| windrunner | 192.168.1.103 | k3s agent, amd64 |
| truthwatcher | 192.168.1.109 & .110 | NFS server (`volume1/stormlight`) |

I didn't want to use Raspberry Pis for the entire cluster because I don't want to have to go hunting ARM docker images all the time. `bondsmith` is tainted so it only acts as the control plane; the NUCs are x86_64, so they run normal images.

I recently got the itch to upgrade my network equipment. I saved up a bit and got a Ubiquiti Dream Machine Pro and a 16 Port switch, among a few other things.

## Software

| Layer | What | Version |
|---|---|---|
| OS | Ubuntu Server | 26.04.1 LTS |
| Kubernetes | k3s (stock: Traefik, flannel VXLAN, ServiceLB, local-path) | v1.37.3+k3s1 |
| Ingress | Traefik (bundled with k3s) | 3.7 |
| GitOps | Argo CD (`argo/argo-cd` chart) | 10.20.4 |
| Certificates | cert-manager, Let's Encrypt HTTP-01 | v1.21.3 |

### Ubuntu Server

The Pi was imaged with RPi-Imager; the NUCs were installed from a USB key (my router doesn't do UEFI PXE boot, so remote booting wasn't an option). Static IPs are set with netplan. Docker is installed from the snap on the NUCs for ad-hoc builds; Kubernetes itself uses k3s's bundled containerd.

### K3s

I originally ripped out Traefik and Flannel in favor of Calico and the NGINX ingress controller. On the current rebuild I've gone back to a **stock k3s install**: Traefik's standard `Ingress` support (plus `ingressClassName: traefik`) means Helm charts work without custom CRDs, and fewer moving parts is nicer on a homelab. See [`setup/k3s`](setup/k3s/README.md) for the exact install and join commands.

The agents need `nfs-common` installed for NFS volumes to mount.

### Bootstrapping

Everything after k3s is either a one-time `helm install` from `setup/` or managed by Argo CD from `deploy/`:

1. [`setup/k3s`](setup/k3s/README.md): install the server on bondsmith and join the agents.
2. [`setup/cert-manager`](setup/cert-manager/README.md): cert-manager, the `letsencrypt-prod` ClusterIssuer and the Traefik HTTPS redirect middleware.
3. [`setup/argocd`](setup/argocd/README.md): Argo CD, plus `argocd-apps`, which creates the two app-of-apps Applications below.

### What Argo CD deploys

`deploy/support` (project `support`):

| App | Source | Version | Namespace |
|---|---|---|---|
| csi-driver-nfs | kubernetes-csi/csi-driver-nfs | v4.13.6 | kube-system |
| `truthwatcher` StorageClass | this repo | n/a | n/a |
| vault | hashicorp/vault-helm | v0.35.0 | vault |
| external-secrets | external-secrets/external-secrets | 2.15.0 | external-secrets |
| docker-registry | `charts/docker-registry` (vendored) | 2.1.0 | support-docker-registry |

`deploy/applications` (project `applications`):

| App | Source | Version | Namespace |
|---|---|---|---|
| prometheus | prometheus-community/helm-charts | 31.0.2 | prometheus |
| grafana | grafana/helm-charts | 10.5.15 | grafana |
| pihole | MoJo2600/pihole-kubernetes | 2.39.0 | pihole |
| gitlab-runner | `charts/gitlab-runner` (vendored) | 0.73.3 | cicd |

Public endpoints (all `*.mahoney.ltd`, TLS from Let's Encrypt): `argocd`, `grafana`, `pihole`, `registry`, `vault`.

Pi-hole's DNS is exposed as a `LoadBalancer` service, so k3s ServiceLB answers on port 53 of every node IP.

### Storage

`truthwatcher` is a Synology NAS exporting `volume1/stormlight` over NFS 4.1. The `truthwatcher` StorageClass (csi-driver-nfs, `reclaimPolicy: Retain`) is used for persistent data. k3s's `local-path` is still the cluster default StorageClass for anything that doesn't ask for one.

### Secrets

Vault runs in-cluster with its data on the NAS. [External Secrets Operator](https://external-secrets.io) replaces the archived `kubernetes-external-secrets` project. It syncs Vault values into Kubernetes `Secret`s. The `ClusterSecretStore` for Vault (`http://vault.vault:8200`) still needs to be created once Vault is initialized and unsealed (TODO). Apps expect these secrets to exist: `grafana/grafana-mysql-database`, `pihole/pihole-admin`, `cicd/gitlab-runner`.

## Repo layout

```
setup/    one-time, hand-applied bootstrap (k3s, cert-manager, argocd) and test manifests (whoami, site)
deploy/   Helm charts of Argo CD Applications (app of apps): support/ and applications/
charts/   vendored third-party charts (docker-registry, gitlab-runner)
docker/   custom images (gitlab-runner job image)
```
