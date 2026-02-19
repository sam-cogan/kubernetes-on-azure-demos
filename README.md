# AKS Beginner Course - Demo Materials

This repository contains hands-on demo materials for an Azure Kubernetes Service (AKS) beginner course.

## Prerequisites

- Azure subscription
- kubectl installed
- Azure CLI installed
- An AKS cluster already created and configured

## Demo Structure

### Demo #1: Deploy, Expose & Scale (20 mins)
**Location**: `demo1-deploy-expose-scale/`

Learn the fundamentals of deploying applications to Kubernetes, exposing them via services, and scaling.

**Topics covered:**
- Namespaces
- Deployments
- Pods and ReplicaSets
- LoadBalancer Services
- Manual and Horizontal Pod Autoscaling

### Demo #2: Ingress + Rolling Update (15 mins)
**Location**: `demo2-ingress-rolling-update/`

Explore Ingress controllers and zero-downtime rolling updates.

**Topics covered:**
- Ingress resources
- Rolling update strategy
- Zero-downtime deployments
- Version management

## Quick Start

Each demo folder contains:
- YAML manifest files for Kubernetes resources
- `demo-script.md` with step-by-step instructions
- Commands to run during the demo

Navigate to the specific demo folder and follow the demo script.
