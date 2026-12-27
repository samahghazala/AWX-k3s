# AWX Operator on Single-Node K3s

A lightweight, step-by-step guide for transforming a fresh Linux VM into a single-node **Kubernetes (K3s)** cluster and deploying the **Ansible AWX Operator** using **Helm**.

For the full walkthrough and step-by-step instructions, see [`awx-k3s-setup.md`](./awx-k3s-setup.md).

## Overview

| Component | Details |
| :--- | :--- |
| **OS Supported** | Ubuntu/Debian or RHEL/Rocky Linux |
| **Kubernetes** | K3s (single-node, lightweight) |
| **Package Manager** | Helm 3 |
| **Storage Class** | `local-path` (built-in default in K3s) |
| **Namespace** | `awx` |

## Prerequisites

* A fresh Ubuntu/Debian or RHEL/Rocky Linux VM
* `sudo` privileges and internet access to download K3s, Helm, and container images

## Quick Start

```bash
# 1. Install K3s and configure kubeconfig
curl -sfL https://get.k3s.io | sh -
mkdir -p $HOME/.kube
sudo cp /etc/rancher/k3s/k3s.yaml $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
chmod 600 $HOME/.kube/config
export KUBECONFIG=$HOME/.kube/config

# 2. Verify cluster and default storage class
kubectl get nodes
kubectl get storageclass

# 3. Install Helm 3
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh

# 4. Prepare namespace, Helm repo, and admin secret
kubectl create ns awx
helm repo add awx-operator https://ansible-community.github.io/awx-operator-helm/
helm repo update
kubectl create secret generic awx-admin-password \
  --from-literal=password='awx123' \
  -n awx

# 5. Apply your AWX deployment manifest
kubectl apply -f awx-deploy.yaml
```

## Important Notes

* **Storage Class:** Ensure `local-path` is marked `(default)` in `kubectl get storageclass`. If not, set `postgres_storage_class: local-path` explicitly in `awx-deploy.yaml`.
* **Security:** Replace the sample password (`awx123`) with a strong secret before deploying in any non-lab environment.

## References

* [K3s Documentation](https://docs.k3s.io/)
* [AWX Operator Helm Chart](https://github.com/ansible-community/awx-operator-helm)
