# Demo #3: Autoscaling (HPA & Cluster Autoscaler)

**Duration**: 20-25 minutes  
**Level**: Intermediate

## Learning Objectives

By the end of this demo, participants will understand:
- How Horizontal Pod Autoscaler (HPA) works
- How to configure CPU-based autoscaling
- How to test and observe HPA in action
- How Cluster Autoscaler provisions nodes automatically
- The relationship between HPA (pod scaling) and Cluster Autoscaler (node scaling)

## Prerequisites

- AKS cluster running and accessible
- kubectl configured to connect to your cluster
- **metrics-server enabled** on your AKS cluster
- **Cluster Autoscaler enabled** on your AKS cluster
- Basic understanding of Kubernetes Deployments and Pods

## Important Setup Notes

### Verify Metrics Server

```bash
# Check if metrics-server is running
kubectl get deployment metrics-server -n kube-system

# If not running, metrics-server is typically enabled by default on AKS
# You can verify with:
kubectl top nodes
```

### Verify/Enable Cluster Autoscaler

```bash
# Check current nodepool configuration
az aks nodepool list --resource-group <rg-name> --cluster-name <cluster-name> -o table

# If cluster autoscaler is not enabled, enable it:
az aks update \
  --resource-group <rg-name> \
  --name <cluster-name> \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 5

# Or update an existing nodepool:
az aks nodepool update \
  --resource-group <rg-name> \
  --cluster-name <cluster-name> \
  --name <nodepool-name> \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 5
```

---

## Demo Steps

### Step 1: Create Namespace and Deploy Application (3 mins)

**Explain**: We'll deploy a CPU-intensive PHP application that's perfect for demonstrating autoscaling behavior.

```bash
# Create the namespace
kubectl apply -f namespace.yaml

# Verify namespace creation
kubectl get namespaces | grep autoscaling

# Deploy the application
kubectl apply -f deployment.yaml

# Wait for deployment to be ready
kubectl rollout status deployment/php-apache -n demo-autoscaling

# View the running pod
kubectl get pods -n demo-autoscaling
kubectl get deployment -n demo-autoscaling
```

**Key Points to Highlight:**
- This deployment starts with 1 replica
- The container has CPU requests (200m) and limits (500m) defined
- Resource requests are **required** for HPA to work properly
- The php-apache image is designed to consume CPU under load

---

### Step 2: Expose the Application (2 mins)

**Explain**: We'll expose the application with a LoadBalancer for testing purposes.

```bash
# Create the service
kubectl apply -f service.yaml

# Wait for external IP (this takes 1-2 minutes)
kubectl get service php-apache-service -n demo-autoscaling --watch

# Once EXTERNAL-IP is assigned, press Ctrl+C
# Get the external IP
EXTERNAL_IP=$(kubectl get service php-apache-service -n demo-autoscaling -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "Application URL: http://$EXTERNAL_IP"

# Test the application
curl http://$EXTERNAL_IP
```

**Expected Output**: You should see "OK!" response from the PHP application.

---

### Step 3: Configure Horizontal Pod Autoscaler (3 mins)

**Explain**: HPA automatically scales the number of pods based on observed metrics like CPU or memory utilization.

```bash
# Apply the HPA configuration
kubectl apply -f hpa.yaml

# View the HPA
kubectl get hpa -n demo-autoscaling

# Describe the HPA to see configuration details
kubectl describe hpa php-apache-hpa -n demo-autoscaling
```

**Key Points to Highlight:**
- HPA targets 50% average CPU utilization
- Min replicas: 1, Max replicas: 10
- Scale-up behavior: aggressive (can double pods or add 4 pods per 15 seconds)
- Scale-down behavior: conservative (300 second stabilization window)
- HPA needs a few minutes to gather initial metrics

**Wait for Metrics:**
```bash
# Monitor HPA status (wait until you see CPU percentage instead of <unknown>)
kubectl get hpa php-apache-hpa -n demo-autoscaling --watch

# This may take 1-2 minutes for metrics to populate
# Once you see actual CPU values (e.g., 0%/50%), press Ctrl+C
```

---

### Step 4: Generate Load and Observe HPA Scaling (8 mins)

**Explain**: We'll generate artificial load to trigger the HPA to scale up pods.

**Setup Multi-Terminal View:**
- Terminal 1: Load generator
- Terminal 2: Watch pods and HPA
- Terminal 3: Watch nodes (for cluster autoscaler)

**Terminal 1 - Start Load Generator:**
```bash
# Run a load generator that makes continuous requests
kubectl run load-generator \
  --image=busybox \
  --restart=Never \
  -n demo-autoscaling \
  -- /bin/sh -c "while true; do wget -q -O- http://php-apache-service.demo-autoscaling.svc.cluster.local; done"
```

**Terminal 2 - Watch HPA and Pods:**
```bash
# Watch HPA and pods in real-time
watch -n 2 'kubectl get hpa,pods -n demo-autoscaling'

# Alternative: Use kubectl directly
kubectl get hpa -n demo-autoscaling --watch
```

**Terminal 3 - Watch Nodes:**
```bash
# Monitor nodes and their resource usage
watch -n 5 'kubectl top nodes && echo "" && kubectl get nodes'
```

**What to Observe:**

1. **Initial response (0-60 seconds):**
   - CPU utilization starts climbing above 50%
   - HPA detects the increase

2. **First scale-up (1-2 minutes):**
   - HPA increases replicas (typically to 2-4 pods)
   - New pods are created and start running
   - Load is distributed across pods
   - CPU per pod decreases

3. **Continued scaling (2-4 minutes):**
   - If CPU remains high, HPA continues scaling
   - May reach max replicas (10) if load persists
   - Watch pod distribution across nodes

4. **Node pressure (if applicable):**
   - If node resources are exhausted, pods may be Pending
   - This is where Cluster Autoscaler comes in!

**Key Points:**
- HPA evaluates metrics every 15 seconds
- Scale-up decisions happen quickly when needed
- Multiple pods share the load more efficiently
- Each pod should trend toward 50% CPU target

---

### Step 5: Observe Cluster Autoscaler (5 mins)

**Explain**: When HPA scales pods beyond node capacity, the Cluster Autoscaler adds nodes automatically.

```bash
# Check current node count
kubectl get nodes

# View cluster autoscaler logs (to see scaling decisions)
kubectl logs -n kube-system -l app=cluster-autoscaler --tail=50

# Check pod distribution across nodes
kubectl get pods -n demo-autoscaling -o wide

# Check for pending pods (trigger for node scaling)
kubectl get pods -n demo-autoscaling | grep Pending
```

**What to Look For:**

If you see **Pending pods**:
```bash
# Describe a pending pod to see why
kubectl describe pod <pending-pod-name> -n demo-autoscaling

# You should see an event like:
# "0/X nodes are available: X Insufficient cpu"
```

**Watch for New Nodes:**
```bash
# Monitor nodes - you should see new nodes appearing
kubectl get nodes --watch

# Check node age to identify new nodes
kubectl get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,AGE:.metadata.creationTimestamp
```

**Cluster Autoscaler Process:**
1. Detects pods in Pending state
2. Evaluates if a new node would help
3. Requests new VM from Azure
4. New node joins cluster (2-4 minutes)
5. Pending pods get scheduled to new node

**Key Points:**
- Cluster Autoscaler works at the **node level**
- HPA works at the **pod level**
- Together they provide complete autoscaling
- Node provisioning takes longer than pod creation (minutes vs seconds)
- Azure VM SKU and availability affect scale-up time

---

### Step 6: Stop Load and Observe Scale-Down (4 mins)

**Explain**: When load decreases, HPA scales down pods gradually. Cluster Autoscaler eventually removes unused nodes.

```bash
# Delete the load generator
kubectl delete pod load-generator -n demo-autoscaling

# Continue watching HPA and pods
kubectl get hpa,pods -n demo-autoscaling --watch
```

**What to Observe:**

1. **Immediate effect:**
   - CPU utilization drops quickly
   - HPA detects low CPU (<50% target)

2. **Pod scale-down (5-10 minutes):**
   - HPA waits for stabilization window (300 seconds = 5 minutes)
   - Gradually reduces replicas
   - Eventually returns to minimum (1 replica)

3. **Node scale-down (10-20 minutes):**
   - Cluster Autoscaler identifies underutilized nodes
   - Waits to ensure they're not needed (typically 10 minutes)
   - Cordons and drains the node
   - Removes the VM from the node pool

```bash
# Watch nodes for scale-down (this is slower)
kubectl get nodes --watch

# Check cluster autoscaler status
kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml
```

**Key Points:**
- Scale-down is intentionally slower than scale-up (stability)
- HPA has a 5-minute stabilization window before scaling down
- Cluster Autoscaler waits ~10 minutes before removing nodes
- This prevents "flapping" (rapid scale up/down)
- Conservative scale-down protects against sudden load spikes

---

## Interactive Elements

### Check Current Resource Usage
```bash
# View current CPU/Memory usage of pods
kubectl top pods -n demo-autoscaling

# View node resource usage
kubectl top nodes

# Get detailed HPA metrics
kubectl get hpa php-apache-hpa -n demo-autoscaling -o yaml
```

### Manual HPA Testing
```bash
# Alternatively, generate load with multiple clients
for i in {1..5}; do
  kubectl run load-generator-$i \
    --image=busybox \
    --restart=Never \
    -n demo-autoscaling \
    -- /bin/sh -c "while true; do wget -q -O- http://php-apache-service; done"
done

# Stop all load generators
kubectl delete pod -l run=load-generator -n demo-autoscaling
```

---

## Cleanup

```bash
# Delete all resources in the namespace
kubectl delete namespace demo-autoscaling

# Verify deletion
kubectl get namespace demo-autoscaling
```

**Note**: Cluster Autoscaler will eventually scale down nodes as they become unused, but this may take 10-20 minutes.

---

## Troubleshooting Tips

### HPA Shows `<unknown>` for Metrics
```bash
# Check metrics-server is running
kubectl get deployment metrics-server -n kube-system

# Check if pods have resource requests defined
kubectl get pod <pod-name> -n demo-autoscaling -o jsonpath='{.spec.containers[0].resources}'

# View metrics-server logs
kubectl logs -n kube-system -l k8s-app=metrics-server
```

### HPA Not Scaling
- Wait 2-3 minutes for metrics collection
- Verify CPU load is actually above threshold: `kubectl top pods -n demo-autoscaling`
- Check HPA events: `kubectl describe hpa php-apache-hpa -n demo-autoscaling`
- Ensure metrics-server is functioning: `kubectl top nodes`

### Pods Pending but No New Nodes
```bash
# Check cluster autoscaler logs
kubectl logs -n kube-system -l app=cluster-autoscaler

# Verify autoscaler is enabled
az aks nodepool show --resource-group <rg-name> --cluster-name <cluster-name> --name <nodepool-name> | grep enableAutoScaling

# Check if node pool has reached max count
az aks nodepool list --resource-group <rg-name> --cluster-name <cluster-name> -o table
```

### Nodes Not Scaling Down
- Check if pods can be evicted (PodDisruptionBudgets)
- Verify nodes are actually underutilized: `kubectl top nodes`
- Check cluster autoscaler status: `kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml`
- System pods (kube-proxy, etc.) may prevent node scale-down

---

## Summary

In this demo, we covered:
✅ Configuring Horizontal Pod Autoscaler (HPA) for CPU-based scaling  
✅ Generating load to trigger HPA scaling behavior  
✅ Observing automatic pod scaling (both up and down)  
✅ Understanding Cluster Autoscaler and node-level scaling  
✅ The relationship between pod-level and node-level autoscaling  
✅ Scale-up and scale-down timing and behaviors  
✅ Monitoring and troubleshooting autoscaling issues  

## Key Takeaways

**Horizontal Pod Autoscaler (HPA):**
- Scales **pods** based on metrics (CPU, memory, custom)
- Fast scaling (seconds to minutes)
- Requires resource requests to be defined
- Conservative scale-down prevents flapping

**Cluster Autoscaler:**
- Scales **nodes** based on pod scheduling needs
- Slower scaling (minutes for new VMs)
- Works automatically when pods are Pending
- Very conservative scale-down (10+ minutes)

**Together**: Provide complete infrastructure autoscaling for cost optimization and performance.

## Next Steps

- Configure memory-based HPA metrics
- Implement custom metrics (e.g., request rate, queue length)
- Use Vertical Pod Autoscaler (VPA) for automatic resource request tuning
- Implement PodDisruptionBudgets for safe node draining
- Configure multiple node pools with different VM sizes
- Explore KEDA (Kubernetes Event-Driven Autoscaling) for event-based scaling
