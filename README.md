# ArgoCD GitOps Platform Engineering Demo

This repository demonstrates a **production-grade, multi-tenant GitOps architecture** built on Kubernetes and ArgoCD. It is designed to showcase modular infrastructure provisioning, secure multi-tenancy, and automated compliance.

## 🏗️ Architecture

This project utilizes the **App-of-Apps pattern** to bootstrap the entire cluster, combined with a custom **Team-Namespace Helm Chart** that acts as a secure landing zone for application teams.

```mermaid
graph TD
    subgraph Git_Repo[Public GitHub Repository]
        AppOfApps[ArgoCD App-of-Apps]
        HelmChart[argo-team-namespace Chart]
    end

    subgraph K8s_Cluster[Kubernetes Cluster]
        ArgoCD[ArgoCD Controller]
        subgraph Tenant_Namespace[Team Namespace]
            RBAC[RBAC / ServiceAccounts]
            NetPol[Network Policies]
            Limits[Resource Quotas / LimitRanges]
            App[Application Workload]
        end
    end

    AppOfApps -->|Syncs| ArgoCD
    ArgoCD -->|Deploys| Tenant_Namespace
    HelmChart -->|Configures| Tenant_Namespace
```

## 🚀 Key Features

*   **App-of-Apps Pattern**: A single source of truth for cluster-level bootstrapping.
*   **Secure Multi-Tenancy**: Automated provisioning of namespaces with pre-applied `NetworkPolicies` (default-deny), `ResourceQuotas`, and `LimitRanges`.
*   **GitOps Secret Management**: Demonstrates secure GitOps workflows using `SealedSecrets` to prevent credential leakage.
*   **RBAC Management**: Automated creation of namespace-specific ServiceAccounts and role bindings using reactiveops/rbac-manager.

## 🛠️ How it Works

1.  **`argo-cd/`**: Contains the root applications that define the environment states.
2.  **`argo-team-namespace/`**: A self-contained, reusable Helm chart to provision new tenant namespaces with all required security and operational guardrails.

## ⚙️ Local Setup (for demonstration)

1.  Ensure you have a Kubernetes cluster (e.g., [Kind](https://kind.sigs.k8s.io/) or [Minikube](https://minikube.sigs.k8s.io/)).
2.  Install [ArgoCD](https://argo-cd.readthedocs.io/en/stable/getting_started/).
3.  Apply the bootstrap application:
    ```bash
    kubectl apply -f argo-cd/infrastructure/demo/application.yaml
    ```
4.  ArgoCD will automatically discover the cluster configurations and begin synchronizing the defined infrastructure.
