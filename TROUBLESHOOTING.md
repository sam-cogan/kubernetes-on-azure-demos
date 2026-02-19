# Troubleshooting Guide

Common issues you might encounter during the AKS demos and how to resolve them.

## General Troubleshooting Approach

1. **Check the resource status**: `kubectl get <resource> -n <namespace>`
2. **Describe the resource**: `kubectl describe <resource> <name> -n <namespace>`
3. **Check logs**: `kubectl logs <pod-name> -n <namespace>`
4. **Check events**: `kubectl get events -n <namespace> --sort-by='.lastTimestamp'`

---

## Demo #1 Issues

### Issue: Pods Not Starting

**Symptoms:**
- Pods stuck in `Pending`, `ContainerCreating`, or `ImagePullBackOff` state

**Diagnosis:**
```bash
kubectl get pods -n demo-app
kubectl describe pod <pod-name> -n demo-app
kubectl get events -n demo-app
```

**Common Causes & Solutions:**

**1. Insufficient cluster resources:**
```bash
# Check node resources
kubectl describe nodes
kubectl top nodes

# Solution: Scale up nodes or reduce resource requests
az aks scale --resource-group <rg> --name <cluster> --node-count 3
```

**2. Image pull errors:**
```bash
# Check image name and tag in deployment
kubectl get deployment nginx-demo -n demo-app -o yaml | grep image:

# Verify the image exists
docker pull nginx:1.25  # Test locally

# Solution: Fix image name/tag in deployment.yaml
```

**3. Network issues:**
```bash
# Check if nodes can pull images
kubectl describe node <node-name> | grep -i network

# Check CNI plugin
kubectl get pods -n kube-system | grep azure-cni
```

---

### Issue: LoadBalancer Service Stuck in `<pending>`

**Symptoms:**
- External IP shows `<pending>` for more than 5 minutes

**Diagnosis:**
```bash
kubectl get service nginx-demo-service -n demo-app
kubectl describe service nginx-demo-service -n demo-app
```

**Solutions:**

**1. Check Azure Load Balancer creation:**
```bash
# In Azure Portal: Navigate to resource group
# Look for Load Balancer resource being created

# Or use Azure CLI:
az network lb list --resource-group <cluster-rg> --output table
```

**2. Check service controller logs:**
```bash
kubectl logs -n kube-system -l component=cloud-controller-manager
```

**3. Verify cluster has permissions:**
```bash
# Check managed identity has Network Contributor role
az aks show --resource-group <rg> --name <cluster> --query identity
```

**4. NSG rules might be blocking:**
```bash
# Check NSG rules in Azure Portal
# Ensure rules allow traffic on port 80
```

**Workaround:** Use `ClusterIP` with port-forward for demo:
```bash
kubectl port-forward service/nginx-demo-service 8080:80 -n demo-app
# Access at localhost:8080
```

---

### Issue: HPA Shows `<unknown>` for Metrics

**Symptoms:**
- HPA displays `<unknown>/70%` for CPU utilization

**Diagnosis:**
```bash
kubectl get hpa -n demo-app
kubectl describe hpa nginx-demo-hpa -n demo-app
kubectl top pods -n demo-app
```

**Solutions:**

**1. Wait for metrics collection (1-2 minutes):**
```bash
# Metrics take time to populate
watch kubectl get hpa -n demo-app
```

**2. Verify metrics-server is running:**
```bash
kubectl get deployment metrics-server -n kube-system

# If not running:
kubectl get pods -n kube-system | grep metrics-server
```

**3. Check pods have resource requests defined:**
```bash
kubectl get deployment nginx-demo -n demo-app -o yaml | grep -A 3 resources:

# HPA requires resource requests to calculate percentages
```

**4. Restart metrics-server:**
```bash
kubectl rollout restart deployment metrics-server -n kube-system
```

---

### Issue: Scaling Doesn't Work

**Symptoms:**
- `kubectl scale` command succeeds but pod count doesn't change

**Diagnosis:**
```bash
kubectl get deployment nginx-demo -n demo-app
kubectl describe deployment nginx-demo -n demo-app
```

**Solutions:**

**1. Check if HPA is controlling the deployment:**
```bash
kubectl get hpa -n demo-app

# HPA will override manual scaling
# Delete HPA to allow manual scaling:
kubectl delete hpa nginx-demo-hpa -n demo-app
```

**2. Check deployment spec:**
```bash
kubectl get deployment nginx-demo -n demo-app -o yaml | grep replicas:
```

**3. Check controller-manager logs:**
```bash
kubectl logs -n kube-system -l component=kube-controller-manager
```

---

## Demo #2 Issues

### Issue: Ingress Controller Not Installing

**Symptoms:**
- Helm install fails or times out

**Diagnosis:**
```bash
helm list -n ingress-nginx
kubectl get pods -n ingress-nginx
```

**Solutions:**

**1. Check Helm is installed:**
```bash
helm version

# Install Helm if missing:
# https://helm.sh/docs/intro/install/
```

**2. Add repo and update:**
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

**3. Uninstall and reinstall:**
```bash
helm uninstall ingress-nginx -n ingress-nginx
kubectl delete namespace ingress-nginx

# Wait a minute, then reinstall:
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --create-namespace \
  --namespace ingress-nginx \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz
```

---

### Issue: Ingress Not Working (404 or No Response)

**Symptoms:**
- Curl to ingress IP returns 404 or times out

**Diagnosis:**
```bash
kubectl get ingress -n demo-ingress
kubectl describe ingress web-app-ingress -n demo-ingress
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

**Solutions:**

**1. Verify ingress has an address:**
```bash
kubectl get ingress -n demo-ingress

# Should show an IP address
```

**2. Check ingress controller is running:**
```bash
kubectl get pods -n ingress-nginx

# All pods should be Running
```

**3. Verify service exists and has endpoints:**
```bash
kubectl get service web-app-service -n demo-ingress
kubectl get endpoints web-app-service -n demo-ingress

# Endpoints should list pod IPs
```

**4. Check ingress class:**
```bash
kubectl get ingressclass

# Ensure "nginx" exists
# Your ingress should reference it: ingressClassName: nginx
```

**5. Test service directly:**
```bash
# Port forward to service
kubectl port-forward service/web-app-service 8080:80 -n demo-ingress

# Test locally
curl localhost:8080

# If this works, issue is with ingress routing
```

**6. Check ingress controller logs:**
```bash
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller --tail=50
```

---

### Issue: Rolling Update Causes Downtime

**Symptoms:**
- HTTP requests fail during rolling update

**Diagnosis:**
```bash
kubectl describe deployment web-app -n demo-ingress
kubectl get pods -n demo-ingress --watch
```

**Solutions:**

**1. Verify readiness probes are configured:**
```bash
kubectl get deployment web-app -n demo-ingress -o yaml | grep -A 5 readinessProbe

# Readiness probes MUST be defined for zero-downtime updates
```

**2. Check probe configuration:**
```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 5    # Wait before first probe
  periodSeconds: 5           # Frequency of probes
  failureThreshold: 3        # Failures before marked unready
```

**3. Adjust rolling update strategy:**
```bash
kubectl edit deployment web-app -n demo-ingress

# Update to safer strategy:
# maxSurge: 1
# maxUnavailable: 0  # Never take down running pods until new ones are ready
```

**4. Increase grace period:**
```yaml
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 60  # Give pods time to finish requests
```

---

### Issue: Rollback Not Working

**Symptoms:**
- `kubectl rollout undo` completes but deployment doesn't change

**Diagnosis:**
```bash
kubectl rollout history deployment/web-app -n demo-ingress
kubectl get replicasets -n demo-ingress
```

**Solutions:**

**1. Check revision history limit:**
```bash
kubectl get deployment web-app -n demo-ingress -o yaml | grep revisionHistoryLimit

# Default is 10. If you've done more updates, old revisions are gone
```

**2. Verify ReplicaSets exist:**
```bash
kubectl get replicasets -n demo-ingress

# You should see at least 2 ReplicaSets (new and old)
```

**3. Rollback to specific revision:**
```bash
kubectl rollout history deployment/web-app -n demo-ingress
kubectl rollout undo deployment/web-app --to-revision=1 -n demo-ingress
```

---

## General Kubernetes Issues

### Issue: kubectl Commands Fail (Unauthorized/Connection Refused)

**Diagnosis:**
```bash
kubectl config current-context
kubectl config view
```

**Solutions:**

**1. Re-authenticate to AKS:**
```bash
az aks get-credentials \
  --resource-group <rg> \
  --name <cluster> \
  --overwrite-existing
```

**2. Check cluster is running:**
```bash
az aks show --resource-group <rg> --name <cluster> --query powerState
```

**3. Verify Azure login:**
```bash
az login
az account show
```

---

### Issue: Cluster Nodes Not Ready

**Diagnosis:**
```bash
kubectl get nodes
kubectl describe node <node-name>
```

**Solutions:**

**1. Check system pods:**
```bash
kubectl get pods -n kube-system

# Look for failing pods
```

**2. Restart AKS:**
```bash
az aks stop --resource-group <rg> --name <cluster>
az aks start --resource-group <rg> --name <cluster>
```

**3. Check Azure resource health:**
- Go to Azure Portal
- Navigate to cluster
- Check "Resource health" section

---

### Issue: Namespace Stuck in Terminating

**Diagnosis:**
```bash
kubectl get namespace demo-app -o yaml
```

**Solutions:**

**1. Force delete namespace:**
```bash
kubectl delete namespace demo-app --grace-period=0 --force
```

**2. Remove finalizers:**
```bash
kubectl get namespace demo-app -o json > namespace.json

# Edit namespace.json and remove "finalizers" section

kubectl replace --raw "/api/v1/namespaces/demo-app/finalize" -f ./namespace.json
```

---

## Quick Diagnostic Commands

```bash
# All-in-one cluster health check
kubectl get nodes
kubectl get pods --all-namespaces
kubectl get svc --all-namespaces
kubectl cluster-info

# Check cluster events
kubectl get events --all-namespaces --sort-by='.lastTimestamp' | tail -20

# Check resource usage
kubectl top nodes
kubectl top pods --all-namespaces

# Check component health
kubectl get componentstatuses

# View cluster logs (if enabled)
az aks show --resource-group <rg> --name <cluster> --query addonProfiles
```

---

## Getting Help

### Documentation
- [Kubernetes Official Docs](https://kubernetes.io/docs/)
- [AKS Documentation](https://docs.microsoft.com/azure/aks/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

### Logs and Diagnostics
```bash
# Export all logs for support
kubectl cluster-info dump > cluster-dump.log

# Get specific resource YAML
kubectl get <resource> <name> -n <namespace> -o yaml > resource.yaml
```

### Community
- [Kubernetes Slack](https://kubernetes.slack.com/)
- [AKS GitHub Issues](https://github.com/Azure/AKS/issues)
- Stack Overflow: Tag `azure-aks` or `kubernetes`
