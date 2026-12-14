# FinOps & Cost Governance

In the Enterprise Guardrail Platform (EGP), cost management is treated as a technical requirement on par with security. This document describes the cost controls that are defined in the code.

---

## Consumption-Based Strategy

- **Serverless Scaling**: The Azure Function App uses the **Consumption (Y1) plan**, which scales to zero when no messages are being processed.
- **Service Bus Standard**: Standard tier is used instead of Premium to keep messaging costs low. The trade-off is that Service Bus has no network isolation (VNet rules and private endpoints require Premium).
- **Spot instances (planned)**: The AKS module sets `scaleSetPriority: 'Spot'` on its only node pool, but that pool is a `System` pool on `Standard_B2s`. B-series VMs are not supported for Spot and a Spot pool cannot be a system pool, so this does not deploy as written. Spot savings require a separate user pool on a Spot-supported VM size (which also has to be added to the SKU policy).
- **Minimal API Design**: The API is a .NET 10 Minimal API with a small footprint.

---

## Automated Hibernation

To reduce cost outside working hours, scheduled workflows stop and start the AKS cluster (`egp-aks`). Note that the AKS module is currently commented out in `main.bicep`, so these workflows only have an effect once the cluster is deployed.

### 1. Nightly Shutdown (`aks-stop.yml`)

- **Schedule**: Runs at **20:00 UTC** every night.
- **Mechanism**: Runs `az aks stop`, which deallocates the nodes while keeping the cluster configuration.
- **Saving**: The cluster is stopped from 20:00 to 09:00 UTC, which is 13 of 24 hours, so node compute hours are reduced by **~54%**.

### 2. Morning Startup (`aks-start.yml`)

- **Schedule**: Runs at **09:00 UTC** every morning.
- **Mechanism**: Runs `az aks start` to bring the cluster back.

---

## Governance & Guardrails

- **Budget**: A monthly budget (`Monthly-MVP-Budget`) of **100** (in the billing currency) is deployed via Bicep on the resource group.
  - **Alerting**: Email notifications when actual spend exceeds 80% and when forecasted spend exceeds 100%.
- **Azure Policy SKU Control**: A subscription-level policy assignment ("Allowed virtual machine size SKUs") restricts VM sizes.
  - **Permitted SKUs**: `Standard_B2s` and `Standard_B2ms`.

---

## Observability & Optimization

- **Log Ingestion Sampling**: Application Insights sampling is enabled in the Functions `host.json` (requests excluded), reducing ingestion volume.
- **Shared Log Analytics**: A single Log Analytics Workspace with 30-day retention backs Application Insights.

---

## Financial Impact Summary

| Feature             | Cost Impact                           | Implementation              |
| :------------------ | :------------------------------------ | :-------------------------- |
| **AKS Hibernation** | ~54% fewer node hours (13 of 24 h)    | GitHub Actions + Azure CLI  |
| **Spot Instances**  | Planned (not valid as currently written) | AKS Bicep Module         |
| **Budgeting**       | Early warning on spend                | Resource-group Budget       |
| **Serverless**      | Zero compute cost when idle           | Azure Functions Consumption |
| **Service Bus Std** | Lower cost than Premium               | Service Bus Bicep Module    |
