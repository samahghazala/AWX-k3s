# Preparing a Single-Node K3s Cluster & Deploying AWX Operator

Before you can install the **AWX Operator** on a brand-new Virtual Machine (VM), you need to transform that blank-slate OS into a single-node Kubernetes cluster.

The quickest, most lightweight, and enterprise-ready way to do this on a single VM is using **K3s** (a lightweight Kubernetes distribution by Rancher) along with **Helm**.

This guide covers step-by-step preparation for **Ubuntu/Debian** or **RHEL/Rocky Linux** VMs.

---

## Step 1: System Update & Essential Tools

Log into your new VM, update all system packages, and install basic networking and utility tools.

### Ubuntu / Debian

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git software-properties-common apt-transport-https ca-certificates
```

### RHEL / Rocky Linux

```bash
sudo dnf update -y
sudo dnf install -y curl git epel-release
```

---

## Step 2: Install Kubernetes (via K3s)

AWX requires a Kubernetes cluster. **K3s** is ideal for a single VM because it bundles everything—including a local storage provisioner required by AWX's PostgreSQL database—into a single lightweight binary.

### 1. Run the K3s Installation Script

```bash
curl -sfL https://get.k3s.io | sh -
```

### 2. Configure `kubectl` Access for Your User

Give your user account permission to access the cluster without needing `sudo`:

```bash
mkdir -p $HOME/.kube
sudo cp /etc/rancher/k3s/k3s.yaml $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
chmod 600 $HOME/.kube/config
```

### 3. Persist `KUBECONFIG` & Verify the Cluster

```bash
# Force the KUBECONFIG environment variable to your local home directory copy
export KUBECONFIG=$HOME/.kube/config

# Make this change permanent across logins
echo "export KUBECONFIG=\$HOME/.kube/config" >> ~/.bashrc

# Verify that your single-node cluster is online and healthy
kubectl get nodes
```

You should see your VM's hostname listed with a status of `Ready`.

---

## Step 3: Install Helm & Prepare the AWX Namespace

The AWX Operator is packaged as a Helm chart, making installation and future upgrades much cleaner.

### 1. Install Helm 3

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh

# Verify installation
helm version
```

### 2. Create the `awx` Namespace, Add Helm Repo & Admin Secret

```bash
# Create the awx namespace
kubectl create ns awx

# Add and update the AWX Operator Helm repository
helm repo add awx-operator https://ansible-community.github.io/awx-operator-helm/
helm repo update

# Create the admin password secret
kubectl create secret generic awx-admin-password \
  --from-literal=password='awx123' \
  -n awx
```

> **Security Note:** Replace `awx123` with a strong password before deploying in any non-lab environment.

---

## Step 4: Validate the Default Storage Class

AWX spins up a PostgreSQL database that requires dynamic persistent volume allocation. K3s includes a built-in `local-path` storage provisioner out of the box.

Verify that a default storage class is available:

```bash
kubectl get storageclass
```

Expected output:

```text
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  5m
```

> **⚠️ Important Note:** Look for the `(default)` tag next to the storage class name. If your storage class does **not** say `(default)`, specify its exact name (e.g., `local-path`) under `postgres_storage_class` in your `awx-deploy.yaml` manifest.

---

## Step 5: Deploy the AWX Instance

Create a configuration file named `awx-deploy.yaml` that tells the operator to deploy AWX, connect it to your default `local-path` storage, and reference your `awx-admin-password` secret:

```bash
nano awx-deploy.yaml
kubectl apply -f awx-deploy.yaml
```

---

## Summary Checklist

- [x] Create the `awx` namespace
- [x] Install and update the AWX Operator Helm repository
- [x] Validate the default `local-path` storage class
- [x] Create the `awx-admin-password` secret and apply `awx-deploy.yaml`
