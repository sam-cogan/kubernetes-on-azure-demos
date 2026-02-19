# AKS Cluster Setup Guide

This guide helps you set up an AKS cluster for the demo course.

## Prerequisites

- Azure subscription
- Azure CLI installed (`az --version`)
- kubectl installed (`kubectl version --client`)

## Quick Setup

### 1. Login to Azure

```bash
az login
az account set --subscription "<your-subscription-id>"
```

### 2. Create Resource Group

```bash
# Set variables
RESOURCE_GROUP="aks-demo-rg"
LOCATION="eastus"
CLUSTER_NAME="aks-demo-cluster"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION
```

### 3. Create AKS Cluster

**Option A: Basic cluster for demos (faster, cheaper)**

```bash
az aks create \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --node-count 2 \
  --node-vm-size Standard_B2s \
  --enable-managed-identity \
  --generate-ssh-keys \
  --network-plugin azure
```

**Option B: Production-like cluster (recommended for full demos)**

```bash
az aks create \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --node-count 3 \
  --node-vm-size Standard_DS2_v2 \
  --enable-managed-identity \
  --generate-ssh-keys \
  --network-plugin azure \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 5 \
  --enable-addons monitoring
```

This takes 5-10 minutes to create.

### 4. Connect to Cluster

```bash
# Get credentials
az aks get-credentials --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME

# Verify connection
kubectl get nodes

# Check cluster info
kubectl cluster-info
```

### 5. Enable Metrics Server (for HPA demo)

Metrics server should be enabled by default on newer AKS clusters. Verify:

```bash
kubectl get deployment metrics-server -n kube-system
```

If not present:

```bash
az aks update \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 5
```

### 6. Install NGINX Ingress Controller (for Demo #2)

```bash
# Add Helm repo
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install ingress controller
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --create-namespace \
  --namespace ingress-nginx \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz

# Wait for external IP (takes 1-2 minutes)
kubectl get service ingress-nginx-controller -n ingress-nginx --watch
```

## Verification Checklist

Before starting demos, verify:

- [ ] Cluster is running: `kubectl get nodes`
- [ ] All nodes are Ready
- [ ] Metrics server is running: `kubectl get deployment metrics-server -n kube-system`
- [ ] Ingress controller is running: `kubectl get pods -n ingress-nginx`
- [ ] Ingress controller has external IP: `kubectl get svc -n ingress-nginx`

## Cost Management

### Check Current Costs

```bash
# View cluster resources
kubectl top nodes
kubectl get pods --all-namespaces
```

### Stop Cluster (to save costs when not in use)

```bash
# Stop the cluster
az aks stop --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME

# Start when needed again
az aks start --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME
```

### Delete Everything

When completely done with demos:

```bash
# Delete the entire resource group
az group delete --name $RESOURCE_GROUP --yes --no-wait
```

## Troubleshooting

### Cannot connect to cluster

```bash
# Re-get credentials
az aks get-credentials --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME --overwrite-existing

# Check context
kubectl config current-context

# List all contexts
kubectl config get-contexts
```

### Nodes not ready

```bash
# Check node status
kubectl describe nodes

# Check system pods
kubectl get pods -n kube-system
```

### Permissions issues

```bash
# Check your Azure role
az role assignment list --assignee $(az account show --query user.name -o tsv) --resource-group $RESOURCE_GROUP

# You need at least "Azure Kubernetes Service Cluster User Role"
```

## Quick Reference Commands

```bash
# View cluster info
kubectl cluster-info
kubectl get nodes -o wide

# View all resources in cluster
kubectl get all --all-namespaces

# Get cluster version
kubectl version
az aks show --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME --query kubernetesVersion

# Scale node pool
az aks scale --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME --node-count 3

# Upgrade cluster
az aks upgrade --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME --kubernetes-version <version>
```

## Additional Configuration (Optional)

### Enable Container Insights

```bash
az aks enable-addons \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --addons monitoring
```

### Enable Azure Policy

```bash
az aks enable-addons \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --addons azure-policy
```

### Configure kubectl aliases (productivity)

```bash
# Add to ~/.bashrc or ~/.zshrc
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get services'
alias kgd='kubectl get deployments'
alias kga='kubectl get all'
alias kd='kubectl describe'
alias kdp='kubectl describe pod'
alias kl='kubectl logs'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'

# Source the file
source ~/.bashrc  # or source ~/.zshrc
```
