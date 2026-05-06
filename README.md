# AWS EKS Platform Delivery

Production-style EKS deployment repository demonstrating managed Kubernetes operations, cluster provisioning automation, and CI/CD delivery patterns.

## Scope
- Provision Amazon EKS clusters with `eksctl`
- Compare Managed Node Groups and Fargate scheduling models
- Deploy workloads using Kubernetes manifests and Kustomize
- Integrate Jenkins pipelines for continuous deployment to EKS
- Support private registry image delivery (Docker Hub and ECR)

## Repository Layout
- `docs`: step-by-step implementation, troubleshooting, and cleanup guides
- `eksctl`: cluster definitions for node group and Fargate profiles
- `k8s`: namespace, deployment, service, and kustomization manifests
- `jenkins`: Jenkins pipeline definitions for EKS CD
- `scripts`: cluster lifecycle and kubeconfig helper scripts
- `docker`: container build assets used by pipelines

## Tooling
- AWS EKS, IAM, VPC networking
- Kubernetes (`kubectl`, `kustomize`)
- `eksctl`
- Jenkins
- Docker / ECR

## Quick Start
```bash
cd eksctl
eksctl create cluster -f cluster-nodegroup.yaml

cd ../k8s
kubectl apply -k .
kubectl get pods -n demo
```

## Reviewer Notes
- Scripts and configs are separated for clarity between provisioning and deployment concerns
- CI/CD artifacts are included for real-world deployment workflow demonstration
- This repo assumes AWS credentials and IAM permissions are configured externally
