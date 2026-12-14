<div align="center">

# The Enterprise Guardrail Platform (EGP)

> **A cost-aware, identity-first Azure foundation for cloud workloads (MVP).**

The Enterprise Guardrail Platform is an MVP of a secure, FinOps-aware cloud foundation on Azure. It explores how to reduce the friction between developer velocity and governance by defining networking, identity, cost guardrails and compute in modular Bicep.

[![Azure](https://img.shields.io/badge/Azure-Cloud--Native-0089D6?logo=microsoftazure)](https://azure.microsoft.com)
[![Bicep](https://img.shields.io/badge/Infrastructure-Bicep%20(IaC)-B15DA1)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/)
[![FinOps](https://img.shields.io/badge/FinOps-Optimized-brightgreen)](https://www.finops.org/)

---

### Platform Navigation

[📋 Requirements](docs/REQUIREMENTS.md) • [🏗️ Architecture](docs/ARCHITECTURE.md) • [🔐 Security](docs/SECURITY.md) • [🎯 FinOps](docs/FINOPS.md) • [🛠️ Infrastructure](docs/INFRASTRUCTURE.md) • [🚀 CI/CD](docs/WORKFLOW.md)

---

</div>

## Executive Summary

Organizations struggle to balance innovation speed with cloud governance. This MVP demonstrates a **Platform Engineering** approach to Azure, focusing on three pillars:

- **Security & Governance:** An identity-first foundation with a Hub-and-Spoke network layout, managed identities and Key Vault with RBAC.
- **Compute:** A hybrid model with **AKS** (for the API) and **Azure Functions** (for event-driven processing).
- **Cost Control (FinOps):** Scheduled AKS hibernation, a subscription-level VM SKU policy and a budget with alerts.

> [!NOTE]
> **Current state of the MVP:** `infra/main.bicep` currently deploys the network, Key Vault, ACR, Storage, Function App, Service Bus, monitoring and governance. The AKS module (`infra/compute/aks.bicep`) and the hub–spoke peering (`infra/network/peering.bicep`) exist but are **commented out** in `main.bicep`, so they are not deployed today. See [Known limitations & next steps](#known-limitations--next-steps).

---

## Architectural Blueprint & Topology

> [!TIP]
> **Architecture Walkthrough:** The EGP uses a Hub-and-Spoke layout to separate platform concerns (hub) from application workloads (spoke). The hub is prepared for shared services, but has no firewall, route table or NSG yet, so it does not control egress today.

<p align="center">
  <img src="./assets/architecture.png" width="800" alt="Hub-and-Spoke Architecture Diagram" />
</p>

---

- **Hub VNet (`10.0.0.0/16`):** Prepared for centralized shared services and egress control. It currently contains only the address space (no subnets, firewall, route table or NSG).
- **Spoke VNet (`10.3.0.0/16`):** Workload network with subnets for AKS, Functions and private endpoints. Service endpoints for Key Vault and Service Bus are enabled on the AKS subnet.
- **Peering:** Defined in `peering.bicep` but disabled in `main.bicep`, so hub and spoke are not connected yet.
- **Event Pipeline:** .NET 10 API (AKS) → Azure Service Bus (Standard) → QueueProcessor (Azure Functions).
- **External access to the API:** The AKS module uses the default `loadBalancer` outbound type with a Standard Load Balancer. The repository contains no Kubernetes manifests (Service/Ingress), so no public endpoint for the API is defined in code yet. Traffic would not pass through the hub either way, since there is no peering or routing to it.

---

## Architectural Core Principles

### 1. Identity over Secrets (identity-first)

Identities are used wherever the MVP supports it, and the remaining secrets are kept in Key Vault:

- **AKS** (module, not deployed yet) uses a **user-assigned** managed identity for the cluster and a second user-assigned identity as the kubelet identity. The `AcrPull` role is assigned to the cluster identity.
- **Functions** use a **system-assigned** managed identity with the **Key Vault Secrets User** role and read their settings through Key Vault references.
- **Connection strings are not eliminated:** Bicep reads the storage account key (`listKeys()`) and writes a storage connection string to Key Vault. The Function App also expects `ServiceBusConnection` and `AppInsightsConnectionString` secrets in Key Vault, and these are not created by Bicep. The app settings contain only Key Vault references, not the values themselves.
- **CI/CD** logs in to Azure with OIDC (federated credentials), so no client secret is stored in GitHub.

### 2. FinOps: The "Hibernation" Strategy

- **Daily Hibernation:** GitHub Actions run `az aks stop` at 20:00 UTC and `az aks start` at 09:00 UTC. The cluster is stopped 13 of 24 hours, which cuts node compute hours by **~54%**.
- **Serverless:** The Function App runs on the Consumption (Y1) plan and costs nothing when idle.
- **Guardrails:** An Azure Policy limits VM sizes to `Standard_B2s` and `Standard_B2ms`, and a monthly budget alerts at 80% actual and 100% forecasted spend.

### 3. Infrastructure as Code (IaC)

The platform is defined in **modular Bicep** with a subscription-scoped entry point (`infra/main.bicep`). Some secrets (see above) still have to be created outside of Bicep.

---

## Decisions & trade-offs

- **AKS instead of Azure Container Apps:** AKS was chosen mainly to learn AKS and Workload Identity hands-on; Container Apps would have been simpler and cheaper for a single API and was deselected for that reason only.
- **Service Bus Standard instead of Premium:** Standard costs a fraction of Premium; what was given up is network isolation, since VNet rules and private endpoints for Service Bus require Premium.
- **Service endpoints instead of private endpoints:** Service endpoints are free and need no DNS setup; private endpoints (private IPs and full isolation from the public endpoint) were deselected for now for cost and complexity. Because Service Bus runs on Standard, the `Microsoft.ServiceBus` service endpoint on the AKS subnet does **not** restrict access to the namespace: it only routes the traffic over the Azure backbone. This is a deliberate cost trade-off.
- **Spot node pool (as written in the module):** The AKS module defines a single `System` pool on `Standard_B2s` with `scaleSetPriority: 'Spot'` to minimize cost. This combination is not valid in Azure (B-series VMs are not supported for Spot, and a Spot pool cannot be a system/default pool), so a regular-priority system pool is the alternative that has to be used when the module is enabled.

---

## Known limitations & next steps

- **AKS is not deployed:** The AKS module is commented out in `main.bicep`, and its node pool configuration (Spot + B-series + System mode) must be fixed first, for example by making the system pool regular priority and adding a separate Spot user pool on a Spot-supported VM size (the SKU policy then needs to allow it).
- **Workload Identity is not enabled:** The cluster has no OIDC issuer or `securityProfile.workloadIdentity`, and there are no federated credentials. The identity named `egp-workload-identity` is currently used as the kubelet identity.
- **Egress control in the hub:** Add Azure Firewall (or an NVA), a route table on the spoke subnets (`0.0.0.0/0` → firewall) and NSGs, and enable the hub–spoke peering.
- **Private endpoints:** Move Key Vault, Storage and Service Bus (Premium) to private endpoints in the existing `private-endpoints` subnet, with the private DNS zones linked to the VNets. Key Vault currently has `defaultAction: 'Allow'`.
- **Fewer connection strings:** Use identity-based connections for `AzureWebJobsStorage` and the Service Bus trigger instead of connection strings.
- **Deploy pipeline:** Add `az deployment sub what-if` and a manual approval step (GitHub environment protection) before `create`.
- **Policy-as-code for IaC:** Add PSRule for Azure to validate the Bicep templates in CI.
- **API delivery:** Add the Docker build/push to ACR (currently a placeholder in `build.yml`), Kubernetes manifests and an ingress path.
- **PR environments:** `pr-env.yml` is a placeholder; ephemeral PR environments are planned.

---

## Documentation Deep-Dives

- [📋 **Platform Requirements**](docs/REQUIREMENTS.md) - Functional and non-functional requirements and their current status.
- [🏗️ **Architecture**](docs/ARCHITECTURE.md) - Hub-and-Spoke & VNet Peering.
- [🔐 **Security & Identity**](docs/SECURITY.md) - RBAC, Managed Identities, and Key Vault.
- [🎯 **FinOps & Governance**](docs/FINOPS.md) - Budgeting, Policies, and Automation.
- [🛠️ **Infrastructure**](docs/INFRASTRUCTURE.md) - Bicep modules and resource definitions.
- [🚀 **CI/CD**](docs/WORKFLOW.md) - GitHub Actions workflows and deployment triggers.
