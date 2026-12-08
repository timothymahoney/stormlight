# k3s

The cluster runs a stock k3s install: Traefik ingress, flannel (VXLAN), ServiceLB (klipper-lb),
local-path storage, CoreDNS and metrics-server are all the bundled defaults.

Current version: **v1.37.3+k3s1** on Ubuntu 26.04.1 LTS.

## Node prerequisites

Install the base packages, including `nfs-common` so the `truthwatcher` StorageClass (csi-driver-nfs)
can mount volumes from the NAS. This is done with Ansible; see [`ansible/`](../../ansible/README.md):

```sh
cd ansible && ansible-playbook packages.yml
```

## Control plane: bondsmith

`bondsmith` is the only server and is tainted so that it runs no workloads.

```sh
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.37.3+k3s1 sh -s - server \
  --write-kubeconfig-mode 644 \
  --node-taint node-role.kubernetes.io/control-plane=true:NoSchedule
```

On the Raspberry Pi, the kernel command line must include `cgroup_enable=memory cgroup_memory=1`
(check with `cat /proc/cmdline`) before installing.

Grab the join token:

```sh
sudo cat /var/lib/rancher/k3s/server/node-token
```

## Agents: edgedancer, lightweaver, windrunner

```sh
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.37.3+k3s1 \
  K3S_URL=https://192.168.1.100:6443 \
  K3S_TOKEN=<node-token> \
  sh -s - agent
```

## Kubeconfig

```sh
scp bondsmith:/etc/rancher/k3s/k3s.yaml ~/.kube/stormlight.yaml
sed -i '' 's/127.0.0.1/192.168.1.100/' ~/.kube/stormlight.yaml
export KUBECONFIG=~/.kube/stormlight.yaml
```

## Upgrading

Re-run the same install command with a newer `INSTALL_K3S_VERSION`, server first, then each agent.
