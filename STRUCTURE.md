# Repository Structure

```
kubernetes-on-azure-demos/
│
├── README.md                          # Main repository overview
├── SETUP.md                           # AKS cluster setup instructions
├── KUBECTL-REFERENCE.md               # Quick reference for kubectl commands
├── TROUBLESHOOTING.md                 # Common issues and solutions
├── PRESENTER-GUIDE.md                 # Tips for delivering the demos
│
├── demo1-deploy-expose-scale/         # Demo #1: Fundamentals (20 mins)
│   ├── namespace.yaml                 # Namespace definition
│   ├── deployment.yaml                # Nginx deployment with 2 replicas
│   ├── service.yaml                   # LoadBalancer service
│   └── demo-script.md                 # Step-by-step demo instructions
│
├── demo2-ingress-rolling-update/      # Demo #2: Ingress + Updates (15 mins)
│   ├── namespace.yaml                 # Namespace definition
│   ├── deployment-v1.yaml             # Initial deployment (whoami)
│   ├── deployment-v2.yaml             # Updated deployment (http-echo)
│   ├── service.yaml                   # ClusterIP service
│   ├── ingress.yaml                   # Ingress resource
│   └── demo-script.md                 # Step-by-step demo instructions
│
└── demo3-autoscaling/                  # Demo #3: Autoscaling (20-25 mins)
    ├── namespace.yaml                 # Namespace definition
    ├── deployment.yaml                # PHP-Apache deployment for HPA testing
    ├── service.yaml                   # LoadBalancer service
    ├── hpa.yaml                       # Horizontal Pod Autoscaler
    └── demo-script.md                 # Step-by-step demo instructions
```

## File Descriptions

### Core Documentation

| File | Purpose | Audience |
|------|---------|----------|
| [README.md](README.md) | Overview of the demos and quick start | All users |
| [SETUP.md](SETUP.md) | Complete AKS cluster setup guide | Presenter |
| [KUBECTL-REFERENCE.md](KUBECTL-REFERENCE.md) | kubectl command reference | Presenter & Students |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Solutions to common problems | Presenter |
| [PRESENTER-GUIDE.md](PRESENTER-GUIDE.md) | Presentation tips and best practices | Presenter |

### Demo #1: Deploy, Expose & Scale

**Learning outcomes:**
- Create Kubernetes namespaces
- Deploy applications with Deployments
- Understand Pods, ReplicaSets, and Deployments relationship
- Expose services with LoadBalancer
- Scale applications manually

**YAML manifests:**
- `namespace.yaml` - Creates `demo-app` namespace
- `deployment.yaml` - Deploys nginx with 2 replicas, resource limits, health probes
- `service.yaml` - LoadBalancer service exposing the application

**Demo script:** [demo1-deploy-expose-scale/demo-script.md](demo1-deploy-expose-scale/demo-script.md)
- 5 main steps with detailed explanations
- Commands for each step
- Expected outputs and what to highlight
- Troubleshooting tips

### Demo #2: Ingress + Rolling Update

**Learning outcomes:**
- Configure Ingress resources
- Understand Ingress Controllers
- Perform zero-downtime rolling updates
- Observe pod replacement strategy
- Rollback deployments

**YAML manifests:**
- `namespace.yaml` - Creates `demo-ingress` namespace
- `deployment-v1.yaml` - Version 1 using whoami image
- `deployment-v2.yaml` - Version 2 using http-echo image
- `service.yaml` - ClusterIP service for internal routing
- `ingress.yaml` - Ingress resource with NGINX controller

**Demo script:** [demo2-ingress-rolling-update/demo-script.md](demo2-ingress-rolling-update/demo-script.md)
- 4 main steps with detailed explanations
- Multi-terminal setup for visual impact
- Rolling update watch commands
- Rollback procedures

### Demo #3: Autoscaling (HPA & Cluster Autoscaler)

**Learning outcomes:**
- Configure Horizontal Pod Autoscaler (HPA)
- Understand CPU-based autoscaling
- Generate load and observe HPA behavior
- Configure and observe Cluster Autoscaler
- Understand pod-level vs node-level scaling

**YAML manifests:**
- `namespace.yaml` - Creates `demo-autoscaling` namespace
- `deployment.yaml` - PHP-Apache deployment with CPU-intensive workload
- `service.yaml` - LoadBalancer service for testing
- `hpa.yaml` - HorizontalPodAutoscaler with CPU metrics and scaling behaviors

**Demo script:** [demo3-autoscaling/demo-script.md](demo3-autoscaling/demo-script.md)
- 6 main steps with detailed explanations
- Multi-terminal monitoring setup
- Load generation and observation
- Node autoscaling demonstration
- Scale-up and scale-down behaviors
- Comprehensive troubleshooting section

## Quick Start

1. **Set up AKS cluster**: Follow [SETUP.md](SETUP.md)
2. **Review presenter guide**: Read [PRESENTER-GUIDE.md](PRESENTER-GUIDE.md)
3. **Practice Demo #1**: Run through [demo1-deploy-expose-scale/demo-script.md](demo1-deploy-expose-scale/demo-script.md)
4. **Practice Demo #2**: Run through [demo2-ingress-rolling-update/demo-script.md](demo2-ingress-rolling-update/demo-script.md)
5. **Practice Demo #3**: Run through [demo3-autoscaling/demo-script.md](demo3-autoscaling/demo-script.md)

## Key Features

✅ **Complete demo scripts** with timing and explanations  
✅ **Production-ready YAML** manifests with best practices  
✅ **Troubleshooting guide** for common issues  
✅ **kubectl reference** for quick command lookup  
✅ **Presenter tips** for effective delivery  
✅ **Beginner-friendly** with clear explanations  
✅ **Time-boxed** (20 mins + 15 mins + 20-25 mins)  
✅ **Interactive** with multiple observation points  

## Prerequisites

- Azure subscription
- Azure CLI installed
- kubectl installed
- Helm installed (for Demo #2)
- Basic understanding of containers
- AKS cluster (see [SETUP.md](SETUP.md))
- **Cluster Autoscaler enabled** (for Demo #3)
- **metrics-server enabled** (for Demo #3)

## Cost Estimate

Running these demos on Azure:
- **Basic cluster** (2x B2s nodes): ~$0.15/hour
- **Standard cluster** (3x DS2_v2 nodes): ~$0.40/hour
- **LoadBalancers**: ~$0.025/hour each (2 total)

**Tip**: Use `az aks stop` between demo sessions to save costs.

## Support

For issues or questions:
1. Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
2. Review [AKS documentation](https://docs.microsoft.com/azure/aks/)
3. Check [Kubernetes docs](https://kubernetes.io/docs/)

## Contributing

To improve these demos:
- Test in your environment and provide feedback
- Suggest additional scenarios
- Report issues or unclear instructions
- Share your presentation experiences

## License

These materials are provided for educational purposes.
