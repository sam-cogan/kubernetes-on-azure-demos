# Demo #1: Deploy, Expose & Scale

**Duration**: 20 minutes  
**Level**: Beginner

## Learning Objectives

By the end of this demo, participants will understand:
- How to create and use namespaces
- How to deploy applications using Deployments
- The relationship between Deployments, ReplicaSets, and Pods
- How to expose applications using LoadBalancer services
- How to manually scale applications

## Prerequisites

- AKS cluster running and accessible
- kubectl configured to connect to your cluster
- Basic understanding of Kubernetes concepts

## Demo Steps

### Step 1: Create a Namespace (2 mins)

**Explain**: Namespaces provide logical separation of resources in Kubernetes. They're useful for organizing applications, teams, or environments.

```bash
# Create the namespace
kubectl apply -f namespace.yaml

# Verify namespace creation
kubectl apply -f namespace.yaml

# Show details
kubectl describe namespace demo-app
```

**Key Points to Highlight:**
- Namespaces help organize resources
- Resource quotas and RBAC can be applied at namespace level
- Default namespace exists but it's better to create specific ones

---

### Step 2: Deploy the Sample Application (5 mins)

**Explain**: A Deployment manages a set of identical Pods and ensures the desired state is maintained. It uses a ReplicaSet under the hood.

```bash
# Deploy the application
kubectl apply -f deployment.yaml

# Watch the deployment rollout
kubectl rollout status deployment/nginx-demo -n demo-app

# View the deployment
kubectl get deployment -n demo-app

# View ReplicaSets created by the deployment
kubectl get replicaset -n demo-app

# View the Pods
kubectl get pods -n demo-app

# Get detailed information with labels
kubectl get pods -n demo-app --show-labels
```

**Key Points to Highlight:**
- Deployment creates and manages a ReplicaSet
- ReplicaSet manages the Pods
- Current hierarchy: Deployment → ReplicaSet → Pods
- Labels are used to link resources together

**Interactive Elements:**
```bash
# Describe the deployment to show events
kubectl describe deployment nginx-demo -n demo-app

# Show one pod's details
kubectl describe pod <pod-name> -n demo-app

# Show the logs from a pod
kubectl logs <pod-name> -n demo-app
```

**Test Pod Directly with Port-Forward:**
```bash
# Forward local port 8080 to the pod's port 80
kubectl port-forward <pod-name> -n demo-app 8080:80

# In another terminal or browser, access the pod directly
curl http://localhost:8080
# Or open http://localhost:8080 in your browser

# Press Ctrl+C to stop port-forwarding when done
```

**Key Points:**
- Port-forward creates a direct tunnel to a specific pod
- Useful for testing/debugging without creating a service
- Traffic goes through kubectl, not through Kubernetes networking
- Only accessible from your local machine
- Not suitable for production - use Services instead

---

### Step 3: Explore the Resource Hierarchy (3 mins)

**Explain**: Understanding the relationship between Deployment, ReplicaSet, and Pods is crucial.

```bash
# Show deployment with wider output
kubectl get deployment nginx-demo -n demo-app -o wide

# Show the replica set (note the hash in the name)
kubectl get replicaset -n demo-app -o wide

# Show pods (note they include both deployment and replicaset hashes)
kubectl get pods -n demo-app -o wide
```

**Visual Aid**: Draw or show diagram:
```
Deployment (nginx-demo)
    └── ReplicaSet (nginx-demo-xxxxxxxxx)
        ├── Pod (nginx-demo-xxxxxxxxx-yyyyy)
        └── Pod (nginx-demo-xxxxxxxxx-zzzzz)
```

**Key Points:**
- Deployment manages desired state
- ReplicaSet ensures the right number of pods
- Pods are the actual running containers
- If a pod fails, the ReplicaSet creates a new one

---

### Step 4: Expose via LoadBalancer Service (4 mins)

**Explain**: Services provide stable networking endpoints for Pods. LoadBalancer type creates an Azure Load Balancer with a public IP.

```bash
# Create the service
kubectl apply -f service.yaml

# Watch the service until EXTERNAL-IP is assigned (this takes 1-2 minutes)
kubectl get service nginx-demo-service -n demo-app --watch

# Once you have the EXTERNAL-IP, stop the watch (Ctrl+C)
# Show service details
kubectl describe service nginx-demo-service -n demo-app

# Get the external IP
EXTERNAL_IP=$(kubectl get service nginx-demo-service -n demo-app -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "Access the application at: http://$EXTERNAL_IP"

# Test the service
curl http://$EXTERNAL_IP
```

**Key Points to Highlight:**
- Service provides a stable endpoint (ClusterIP doesn't change)
- LoadBalancer type provisions Azure Load Balancer
- Service uses selectors to find Pods
- Traffic is distributed across all matching Pods

**Browser Demo**: Open the EXTERNAL_IP in a browser to show the nginx welcome page.

---

### Step 5: Scale the Application Manually (4 mins)

**Explain**: Scaling changes the number of replicas. Kubernetes ensures the desired state is achieved.

```bash
# Scale up to 5 replicas
kubectl scale deployment nginx-demo --replicas=5 -n demo-app

# Watch the pods being created
kubectl get pods -n demo-app --watch

# After pods are running, stop watch (Ctrl+C)
# Show the current state
kubectl get deployment nginx-demo -n demo-app
kubectl get pods -n demo-app

# Scale down to 3 replicas
kubectl scale deployment nginx-demo --replicas=3 -n demo-app

# Watch pods being terminated
kubectl get pods -n demo-app --watch
```

**Key Points:**
- Scaling is declarative - you specify desired state
- Kubernetes reconciles current state to desired state
- Scaling up: new Pods are created
- Scaling down: excess Pods are terminated gracefully
- Load Balancer automatically includes/excludes Pods

**Alternative Method:**
```bash
# You can also edit the deployment directly
kubectl edit deployment nginx-demo -n demo-app
# (Change replicas value, save, and exit)
```

---

## Cleanup (Optional)

If you want to clean up resources after the demo:

```bash
# Delete all resources in the namespace
kubectl delete namespace demo-app

# Verify deletion
kubectl get namespace demo-app
```

---

## Troubleshooting Tips

**If pods don't start:**
```bash
kubectl describe pod <pod-name> -n demo-app
kubectl logs <pod-name> -n demo-app
```

**If LoadBalancer IP stays in `<pending>`:**
- Check Azure portal for load balancer creation
- Verify AKS cluster has proper permissions
- Check NSG rules

**If HPA shows `<unknown>` for targets:**
- Wait 1-2 minutes for metrics to be collected
- Verify metrics-server is running
- Check pod resource requests are defined

---

## Summary

In this demo, we covered:
✅ Creating namespaces for resource organization  
✅ Deploying applications with Deployments  
✅ Understanding the Deployment → ReplicaSet → Pod hierarchy  
✅ Exposing applications with LoadBalancer services  
✅ Manual scaling of applications

## Next Steps

- Explore ClusterIP and NodePort service types
- Learn about StatefulSets for stateful applications
- Implement resource quotas on namespaces
- Configure liveness and readiness probes
- **Move on to Demo #3** to learn about autoscaling with HPA and Cluster Autoscaler
