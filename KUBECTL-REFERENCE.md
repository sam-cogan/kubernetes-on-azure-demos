# Kubectl Quick Reference for Demos

Essential kubectl commands for the AKS beginner course demos.

## Basic Commands

### Cluster Info

```bash
kubectl cluster-info                    # Display cluster info
kubectl version                         # Show kubectl and cluster versions
kubectl get nodes                       # List all nodes
kubectl get nodes -o wide              # List nodes with more details
kubectl top nodes                       # Show node resource usage
```

### Namespaces

```bash
kubectl get namespaces                 # List all namespaces
kubectl get ns                         # Short form
kubectl create namespace <name>        # Create namespace
kubectl delete namespace <name>        # Delete namespace
```

### Pods

```bash
kubectl get pods                       # List pods in default namespace
kubectl get pods -n <namespace>        # List pods in specific namespace
kubectl get pods --all-namespaces     # List all pods in all namespaces
kubectl get pods -o wide              # Show more details (node, IP)
kubectl get pods --show-labels        # Show pod labels
kubectl get pods -w                    # Watch pods (live updates)

kubectl describe pod <pod-name> -n <namespace>    # Detailed pod info
kubectl logs <pod-name> -n <namespace>            # View pod logs
kubectl logs <pod-name> -n <namespace> -f         # Follow logs
kubectl logs <pod-name> -c <container> -n <ns>    # Logs from specific container

kubectl exec -it <pod-name> -n <namespace> -- /bin/sh   # Shell into pod
kubectl delete pod <pod-name> -n <namespace>            # Delete pod
```

### Deployments

```bash
kubectl get deployments                              # List deployments
kubectl get deploy -n <namespace>                    # Short form, specific namespace
kubectl describe deployment <name> -n <namespace>    # Detailed deployment info

kubectl create deployment <name> --image=<image>     # Create deployment
kubectl apply -f deployment.yaml                     # Apply from file
kubectl delete deployment <name> -n <namespace>      # Delete deployment

# Scaling
kubectl scale deployment <name> --replicas=5 -n <namespace>

# Rolling updates
kubectl set image deployment/<name> <container>=<new-image> -n <namespace>
kubectl rollout status deployment/<name> -n <namespace>
kubectl rollout history deployment/<name> -n <namespace>
kubectl rollout undo deployment/<name> -n <namespace>
kubectl rollout undo deployment/<name> --to-revision=2 -n <namespace>

# Edit deployment directly
kubectl edit deployment <name> -n <namespace>
```

### ReplicaSets

```bash
kubectl get replicasets -n <namespace>           # List replica sets
kubectl get rs -n <namespace>                    # Short form
kubectl describe rs <name> -n <namespace>        # Detailed info
```

### Services

```bash
kubectl get services                             # List services
kubectl get svc -n <namespace>                   # Short form
kubectl describe service <name> -n <namespace>   # Detailed info

kubectl expose deployment <name> --type=LoadBalancer --port=80 -n <namespace>
kubectl delete service <name> -n <namespace>

# Get external IP
kubectl get service <name> -n <namespace> -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

### Ingress

```bash
kubectl get ingress -n <namespace>               # List ingress resources
kubectl describe ingress <name> -n <namespace>   # Detailed info
kubectl apply -f ingress.yaml                    # Apply ingress
kubectl delete ingress <name> -n <namespace>     # Delete ingress
```

### Horizontal Pod Autoscaler (HPA)

```bash
kubectl get hpa -n <namespace>                   # List HPAs
kubectl describe hpa <name> -n <namespace>       # Detailed info
kubectl apply -f hpa.yaml                        # Apply HPA
kubectl delete hpa <name> -n <namespace>         # Delete HPA

# Watch HPA in action
kubectl get hpa <name> -n <namespace> -w
```

## Working with YAML Files

```bash
# Apply resources
kubectl apply -f <file.yaml>                     # Single file
kubectl apply -f <directory>/                    # All files in directory
kubectl apply -f <file1.yaml> -f <file2.yaml>   # Multiple files

# Delete resources
kubectl delete -f <file.yaml>                    # Delete from file
kubectl delete -f <directory>/                   # All files in directory

# View YAML of existing resources
kubectl get pod <name> -n <namespace> -o yaml    # Pod YAML
kubectl get deployment <name> -n <namespace> -o yaml   # Deployment YAML

# Dry run (validate without applying)
kubectl apply -f <file.yaml> --dry-run=client    # Client-side validation
kubectl apply -f <file.yaml> --dry-run=server    # Server-side validation
```

## Useful Output Formats

```bash
kubectl get pods -o wide                         # More columns
kubectl get pods -o yaml                         # Full YAML
kubectl get pods -o json                         # JSON format
kubectl get pods -o name                         # Just names

# JSONPath (extract specific fields)
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get service <name> -o jsonpath='{.spec.clusterIP}'

# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,IP:.status.podIP
```

## Debugging Commands

```bash
# Get events
kubectl get events -n <namespace>                        # All events
kubectl get events -n <namespace> --sort-by='.lastTimestamp'   # Sorted
kubectl describe pod <name> -n <namespace>               # Events in describe output

# Resource usage
kubectl top nodes                                        # Node resource usage
kubectl top pods -n <namespace>                          # Pod resource usage
kubectl top pod <pod-name> -n <namespace>                # Specific pod

# Check pod status
kubectl get pods -n <namespace> --field-selector=status.phase=Pending
kubectl get pods -n <namespace> --field-selector=status.phase=Failed

# Port forwarding (test service locally)
kubectl port-forward service/<svc-name> 8080:80 -n <namespace>
kubectl port-forward pod/<pod-name> 8080:80 -n <namespace>

# Copy files
kubectl cp <pod-name>:/path/to/file ./local-file -n <namespace>
kubectl cp ./local-file <pod-name>:/path/to/file -n <namespace>
```

## Context and Configuration

```bash
# View current context
kubectl config current-context

# List all contexts
kubectl config get-contexts

# Switch context
kubectl config use-context <context-name>

# Set default namespace for context
kubectl config set-context --current --namespace=<namespace>

# View kubeconfig
kubectl config view
```

## Batch Operations

```bash
# Get all resources in namespace
kubectl get all -n <namespace>

# Delete all resources in namespace
kubectl delete all --all -n <namespace>

# Delete specific types
kubectl delete deployments,services -l app=myapp -n <namespace>

# Label resources
kubectl label pods -l app=myapp version=v1 -n <namespace>

# Annotate resources
kubectl annotate pods <pod-name> description="demo pod" -n <namespace>
```

## Demo-Specific Commands

### Demo #1: Deploy, Expose & Scale

```bash
# Quick deployment flow
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get all -n demo-app

# Scale demo
kubectl scale deployment nginx-demo --replicas=5 -n demo-app
kubectl get pods -n demo-app -w

# HPA demo
kubectl apply -f hpa.yaml
kubectl get hpa -n demo-app -w
```

### Demo #2: Ingress + Rolling Update

```bash
# Setup flow
kubectl apply -f namespace.yaml
kubectl apply -f deployment-v1.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml

# Get ingress IP
INGRESS_IP=$(kubectl get service ingress-nginx-controller -n ingress-nginx -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo $INGRESS_IP

# Rolling update
kubectl apply -f deployment-v2.yaml
kubectl rollout status deployment/web-app -n demo-ingress
kubectl rollout history deployment/web-app -n demo-ingress

# Watch update in multiple terminals
# Terminal 1:
kubectl get pods -n demo-ingress -w
# Terminal 2:
kubectl rollout status deployment/web-app -n demo-ingress
# Terminal 3:
while true; do curl -s http://$INGRESS_IP; echo ""; sleep 1; done
```

## Watch Multiple Resources

```bash
# Watch multiple resource types
watch kubectl get pods,deployments,services -n <namespace>

# Watch with custom refresh interval (2 seconds)
watch -n 2 kubectl get pods -n <namespace>

# Use kubectl's watch (follows changes)
kubectl get pods -n <namespace> -w
```

## Tips and Tricks

### Shell Aliases

Add to `~/.bashrc` or `~/.zshrc`:

```bash
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get services'
alias kgd='kubectl get deployments'
alias kga='kubectl get all'
alias kgn='kubectl get nodes'
alias kd='kubectl describe'
alias kl='kubectl logs'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
alias kex='kubectl exec -it'
```

### Bash Completion

```bash
# Enable kubectl completion
source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc

# If using alias 'k'
complete -F __start_kubectl k
```

### Show all resources with labels

```bash
kubectl get all --show-labels -n <namespace>
```

### JSON formatting for readability

```bash
kubectl get pod <name> -n <namespace> -o json | jq .
```

## Emergency Commands

```bash
# Force delete stuck pod
kubectl delete pod <pod-name> -n <namespace> --grace-period=0 --force

# Restart deployment (recreate all pods)
kubectl rollout restart deployment/<name> -n <namespace>

# View cluster resources
kubectl api-resources

# Check API server
kubectl cluster-info dump
```
