# Demo #2: Ingress + Rolling Update

**Duration**: 15 minutes  
**Level**: Beginner

## Learning Objectives

By the end of this demo, participants will understand:
- What Ingress controllers do and how they differ from LoadBalancer services
- How to configure Ingress resources to route traffic
- How rolling updates work in Kubernetes
- How Kubernetes achieves zero-downtime deployments
- The role of readiness probes in rolling updates

## Prerequisites

- AKS cluster running and accessible
- kubectl configured to connect to your cluster
- Traefik Ingress Controller installed (see setup instructions below)
- Basic understanding of Deployments and Services

## Setup: Install Traefik Ingress Controller

**Note**: Run this before the demo starts (takes 2-3 minutes).

```bash
# Add the Traefik repository
helm repo add traefik https://traefik.github.io/charts
helm repo update

# Install Traefik ingress controller
helm install traefik traefik/traefik \
  --create-namespace \
  --namespace traefik \
  --set service.type=LoadBalancer

# Wait for the ingress controller to get an external IP
kubectl get service traefik -n traefik --watch
```

**Key Point**: The Ingress Controller is a single LoadBalancer that can route to multiple services, unlike creating separate LoadBalancers for each service.

---

## Demo Steps

### Step 1: Create Namespace and Deploy v1 (3 mins)

**Explain**: We'll start by deploying version 1 of our application with a ClusterIP service (internal only).

```bash
# Create namespace
kubectl apply -f namespace.yaml

# Deploy version 1
kubectl apply -f deployment-v1.yaml

# Create the ClusterIP service
kubectl apply -f service.yaml

# Verify deployment
kubectl get deployment,pods,service -n demo-ingress

# Watch the rollout complete
kubectl rollout status deployment/web-app -n demo-ingress
```

**Key Points:**
- ClusterIP service (no external IP) - only accessible within cluster
- Application uses `whoami` which shows request details
- Deployment has 3 replicas for demonstration
- RollingUpdate strategy is configured (show in YAML)

**Show the Deployment Strategy:**
```bash
kubectl describe deployment web-app -n demo-ingress | grep -A 5 "RollingUpdateStrategy"
```

---

### Step 2: Configure and Test Ingress (4 mins)

**Explain**: Ingress provides HTTP routing to services. Unlike LoadBalancer, one Ingress Controller can handle multiple applications with path or host-based routing.

```bash
# Apply the Ingress resource
kubectl apply -f ingress.yaml

# View the Ingress
kubectl get ingress -n demo-ingress

# Get detailed information
kubectl describe ingress web-app-ingress -n demo-ingress

# Get the Ingress Controller's external IP
INGRESS_IP=$(kubectl get service traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "Application accessible at: http://$INGRESS_IP"

# Test the application
curl http://$INGRESS_IP

# Make multiple requests to see load balancing across pods
for i in {1..10}; do
  curl -s http://$INGRESS_IP | grep Hostname
done
```

**Key Points to Highlight:**
- Ingress Controller (LoadBalancer) handles external traffic
- Ingress resource defines routing rules
- Traffic flows: Internet → Ingress Controller → Service → Pods
- One Ingress Controller can serve many applications
- Supports advanced routing (paths, hosts, TLS, etc.)

**Visual Aid**: Explain the traffic flow:
```
Internet
   ↓
Azure Load Balancer (Ingress Controller)
   ↓
Ingress Resource (routing rules)
   ↓
Service (web-app-service)
   ↓
Pods (web-app-xxx-yyy)
```

---

### Step 3: Demonstrate Rolling Update to v2 (6 mins)

**Explain**: Rolling updates gradually replace old pods with new ones, ensuring zero downtime. The strategy controls how many pods can be unavailable and how many extra pods can be created during the update.

**Open multiple terminal windows for this step (recommended):**

**Terminal 1 - Apply the update:**
```bash
# Apply version 2 deployment (this updates the existing deployment)
kubectl apply -f deployment-v2.yaml
```

**Terminal 2 - Watch pods being replaced:**
```bash
# Watch the pods in real-time
kubectl get pods -n demo-ingress --watch
```

**Terminal 3 - Monitor rollout status:**
```bash
# Watch rollout progress
kubectl rollout status deployment/web-app -n demo-ingress
```

**Terminal 4 - Continuous traffic generation:**
```bash
# Continuously call the application
INGRESS_IP=$(kubectl get service traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

while true; do
  curl -s http://$INGRESS_IP
  echo ""
  sleep 1
done
```

**Key Points to Observe:**
1. **New pods created first** (maxSurge: 1 allows 1 extra pod)
2. **New pods must pass readiness probe** before receiving traffic
3. **Old pods terminated gradually** (maxUnavailable: 1)
4. **Service continues routing** to all ready pods (v1 and v2 simultaneously)
5. **No downtime** - continuous traffic succeeds
6. **New ReplicaSet created**, old ReplicaSet scaled to 0

**After rollout completes:**
```bash
# Show the new pods with updated version label
kubectl get pods -n demo-ingress --show-labels

# Show both ReplicaSets (old and new)
kubectl get replicaset -n demo-ingress

# Show rollout history
kubectl rollout history deployment/web-app -n demo-ingress

# Verify all requests now go to v2
for i in {1..5}; do
  curl http://$INGRESS_IP
  echo "---"
done
```

---

### Step 4: Show Zero Downtime and Rollback (2 mins)

**Explain**: Kubernetes tracks rollout history, allowing easy rollbacks if issues are detected.

```bash
# View rollout history with details
kubectl rollout history deployment/web-app -n demo-ingress

# See specific revision details
kubectl rollout history deployment/web-app -n demo-ingress --revision=1
kubectl rollout history deployment/web-app -n demo-ingress --revision=2

# Rollback to previous version (v1)
kubectl rollout undo deployment/web-app -n demo-ingress

# Watch the rollback (same rolling update process in reverse)
kubectl rollout status deployment/web-app -n demo-ingress

# Verify we're back to v1
curl http://$INGRESS_IP
```

**Key Points:**
- Rollbacks use the same rolling update mechanism
- Previous ReplicaSets are kept for quick rollback
- Default history limit is 10 revisions
- Rollback can be to any previous revision: `--to-revision=1`

---

## Deep Dive: Rolling Update Parameters

**Explain** (show in deployment YAML):

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1        # Max extra pods during update (can be number or %)
    maxUnavailable: 1  # Max pods unavailable during update (can be number or %)
```

**Examples:**
- `maxSurge: 1, maxUnavailable: 0` - Always maintain full capacity (safer, uses more resources)
- `maxSurge: 0, maxUnavailable: 1` - Never exceed desired replicas (more resource efficient)
- `maxSurge: 50%, maxUnavailable: 50%` - Faster updates for large deployments

**Show the impact:**
```bash
# Edit the deployment to change strategy
kubectl edit deployment web-app -n demo-ingress

# Change maxSurge to 2 and maxUnavailable to 0
# Save and watch a faster rollout with more pods temporarily
```

---

## Advanced: Canary Deployment (Optional)

If time permits, show a simple canary pattern:

```bash
# Instead of updating the deployment, create a second deployment with v2
# Scale it to 1 replica while v1 has 3 replicas
# Service will load balance across all pods (25% v2, 75% v1)

# This gives you control over traffic distribution before full rollout
```

---

## Cleanup (Optional)

```bash
# Delete the demo namespace
kubectl delete namespace demo-ingress

# If you want to remove the Ingress Controller (not recommended if doing multiple demos):
# helm uninstall traefik -n traefik
# kubectl delete namespace traefik
```

---

## Troubleshooting Tips

**If Ingress doesn't work:**
```bash
# Check ingress controller is running
kubectl get pods -n traefik

# Check ingress resource
kubectl describe ingress web-app-ingress -n demo-ingress

# Check ingress controller logs
kubectl logs -n traefik -l app.kubernetes.io/name=traefik
```

**If rolling update fails:**
```bash
# Check deployment status
kubectl describe deployment web-app -n demo-ingress

# Check pod events
kubectl describe pods -n demo-ingress

# If pods don't become ready, check readiness probes
kubectl get pods -n demo-ingress -o yaml | grep -A 5 readinessProbe
```

**If you see downtime during update:**
- Verify readiness probes are configured correctly
- Check if pods are being terminated too quickly (grace period)
- Ensure maxUnavailable isn't too high

---

## Summary

In this demo, we covered:
✅ Installing and configuring Traefik Ingress Controller  
✅ Creating Ingress resources for HTTP routing  
✅ Understanding Ingress vs LoadBalancer services  
✅ Performing zero-downtime rolling updates  
✅ Monitoring pod replacement during updates  
✅ Rolling back to previous versions  
✅ The role of readiness probes in safe deployments

## Key Takeaways

1. **Ingress provides intelligent routing** - One LoadBalancer serves multiple apps
2. **Rolling updates are gradual** - Old and new versions coexist temporarily
3. **Readiness probes are critical** - Pods must be ready before receiving traffic
4. **Kubernetes maintains history** - Easy rollbacks when needed
5. **Zero downtime is achievable** - With proper configuration and health checks

## Next Steps

- Explore Blue-Green deployments
- Implement Canary deployments with traffic splitting
- Configure TLS/SSL with cert-manager
- Set up path-based and host-based routing
- Integrate with external load balancers (Application Gateway)
