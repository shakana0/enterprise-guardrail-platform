# System Architecture

This document describes the architectural patterns and network topology of the Enterprise Guardrail Platform (EGP) MVP, as defined in the Bicep code.

---

## Architectural Topology (Visualized)

> [!TIP]
> **Architecture Walkthrough:** The EGP uses a Hub-and-Spoke layout to separate platform concerns (hub) from application workloads (spoke). The hub is prepared for shared services, but has no firewall, route table or NSG yet, so it does not control egress today.

<p align="center">
  <img src="../assets/architecture.png" width="800" alt="Hub-and-Spoke Architecture Diagram" />
</p>

---

## Network Topology: Hub-and-Spoke

The platform follows the Hub-and-Spoke model from the Microsoft Cloud Adoption Framework (CAF): workloads live in a spoke, and shared services are meant to live in the hub.

### Hub Virtual Network

- **Purpose:** Prepared as the central connectivity point for shared services.
- **Address Space:** `10.0.0.0/16`.
- **Current state:** Only the address space is defined. There are no subnets, no Azure Firewall, no route table and no NSG, so the hub does **not** control egress or ingress yet.

### Spoke Virtual Network

- **Address Space:** `10.3.0.0/16`.
- **Subnet Segmentation:**
  - `aks-subnet` (`10.3.1.0/24`): For the AKS node pool. Service endpoints: `Microsoft.KeyVault`, `Microsoft.ServiceBus`.
  - `snet-function` (`10.3.3.0/24`): Reserved for Functions VNet integration. Service endpoint: `Microsoft.KeyVault`. The subnet is not delegated, and the Function App is not VNet-integrated (the Consumption plan does not support it).
  - `private-endpoints` (`10.3.2.0/24`): Reserved for future private endpoints. No private endpoints are deployed yet.

### Peering

`infra/network/peering.bicep` defines hub-to-spoke and spoke-to-hub peering, but the module is commented out in `main.bicep`. Hub and spoke are not connected today.

### How the API is reached from outside

The AKS module uses `outboundType: 'loadBalancer'` with a Standard Load Balancer, and no route table sends traffic through the hub. The repository has no Kubernetes manifests (Service of type `LoadBalancer` or Ingress), so no public API endpoint is defined in code yet. When one is added, it will be exposed directly from the spoke through the AKS load balancer, not through the hub.

---

## The Event-Driven Pipeline

The MVP implements an asynchronous message flow that decouples the API from processing.

1.  **Producer (AKS):** A **.NET 10 Minimal API** exposes `POST /queue/send` and publishes messages to an **Azure Service Bus** queue.
2.  **Transport (Service Bus, Standard tier):** Buffers messages and persists them until they are processed.
3.  **Consumer (Azure Functions):** A **dotnet-isolated** function (`QueueProcessor`) triggers on new messages and logs them to Application Insights.

> [!NOTE]
> Bicep creates a queue named `events`, while the API and the function use `demo-queue`. The queue names must be aligned before the pipeline works end to end.

---

## Compute Strategy

- **Azure Kubernetes Service (AKS):** Intended for the API layer. The module (`infra/compute/aks.bicep`) is currently commented out in `main.bicep`.
  - **Node pool as written:** a single pool `systempool` with `mode: 'System'`, `vmSize: 'Standard_B2s'`, `count: 1` and `scaleSetPriority: 'Spot'`.
  - **Why this does not work yet:** B-series VMs are not supported for Spot, and a Spot pool cannot be the system/default pool. The system pool must be regular priority; Spot can only be used in an additional user pool on a Spot-supported VM size.
- **Azure Functions:** Used for background processing.
  - **Hosting:** Consumption (Y1) plan, so you only pay when messages are processed.

---

## Observability

Monitoring is centralized in a **Log Analytics Workspace** (30-day retention) with a workspace-based **Application Insights** resource.

- **Application Insights:** The Function App sends telemetry via `APPLICATIONINSIGHTS_CONNECTION_STRING` (a Key Vault reference). The API has no Application Insights instrumentation yet.
- **Sampling:** Enabled in the Functions `host.json` (requests excluded) to balance visibility with ingestion costs.
