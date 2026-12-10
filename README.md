# AKS GitOps Microservices Platform with Helm, NGINX Ingress & ArgoCD

This repository houses the Kubernetes manifests, Helm configuration overrides, NGINX Ingress routing, Azure Key Vault secret integration, and ArgoCD GitOps application definitions for a multi-tier microservices workload on **Azure Kubernetes Service (AKS)**.

## GitOps & Traffic Architecture

```text
Git Push (helm/ & k8s/) ──► ArgoCD Controller (Auto-Sync & Self-Heal)
                                   │
                                   ▼
                     AKS Cluster (Namespace: robot-shop)
                       ├── NGINX Ingress Controller (TLS & Path Routing)
                       ├── Microservices Pods + HPA (CPU Autoscaling)
                       └── Azure Key Vault CSI Driver ──► SecretProviderClass
```

## Repository Structure

```text
├── argocd/
│   └── application.yaml              # ArgoCD Application manifest with automated prune & self-heal
├── helm/robot-shop/
│   └── values.yaml                   # Production Helm values (ACR registry, HPA, CPU/memory limits)
└── k8s/
    ├── ingress.yaml                  # NGINX Ingress routing & TLS termination
    └── secret-provider-class.yaml    # Azure Key Vault Secrets Store CSI Driver integration
```

## Key Engineering Highlights
- **GitOps Continuous Delivery:** ArgoCD continuously reconciles desired Git state against the live AKS cluster with `selfHeal: true` and `prune: true` enabled.
- **Zero Hardcoded Secrets:** Mounts secrets directly from Azure Key Vault into Kubernetes `Secret` objects at runtime via the Secrets Store CSI Driver and Managed Identity.
- **Production Readiness:** Configures pod resource requests/limits, Horizontal Pod Autoscaler (HPA), and NGINX Ingress TLS termination.
