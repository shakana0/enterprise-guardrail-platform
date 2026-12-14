# Infrastructure as Code (IaC)

The EGP platform is defined in **Azure Bicep**, so the environment is version-controlled and reproducible. A few secrets still have to be created outside Bicep (see [Secret Handling](#secret-handling)).

---

## Infrastructure Hierarchy (Visualized)

> [!TIP]
> **Infrastructure Walkthrough:** The EGP is built from modular Bicep files, where each component is a reusable building block. Foundation layers like networking and logging are deployed alongside compute and messaging from a single subscription-scoped entry point.

<p align="center">
  <img src="../assets/infra.png" width="800" alt="Bicep Module Hierarchy" />
</p>

---

## Modular Design

The infrastructure is split into domain-specific modules.

### Core Modules

| Module | Deployed by `main.bicep` | Notes |
| :----- | :----------------------- | :---- |
| `network/vnet-hub.bicep` | Yes | Address space only |
| `network/vnet-spoke.bicep` | Yes | Subnets and service endpoints |
| `network/peering.bicep` | **No** (commented out) | Hub–spoke peering |
| `network/subnets.bicep` | **No** (fully commented out) | Subnets now live in `vnet-spoke.bicep` |
| `network/privatedns.bicep` | **No** (not referenced) | `privatelink.servicebus.windows.net` |
| `security/identities.bicep` | Yes | Two user-assigned identities for AKS |
| `security/keyvault.bicep` | Yes | RBAC authorization, `defaultAction: 'Allow'` |
| `security/roles.bicep` | Yes | AcrPull for AKS identity, Key Vault Secrets User for Function App |
| `registry/acr.bicep` | Yes | Basic SKU, admin user disabled |
| `compute/aks.bicep` | **No** (commented out) | See [ARCHITECTURE.md](ARCHITECTURE.md#compute-strategy) |
| `compute/app-service-plan.bicep` | Yes | Consumption (Y1), Linux |
| `compute/functionapp.bicep` | Yes | System-assigned identity, Key Vault references |
| `storage/storage-account.bicep` | Yes | Writes connection string to Key Vault |
| `messaging/servicebus.bicep` | Yes | Standard tier, queue `events` |
| `monitor/logging.bicep` | Yes | Log Analytics + Application Insights |
| `governance/policy.bicep` | Yes | Subscription-level SKU policy |
| `governance/budget.bicep` | Yes | Monthly budget with alerts |

---

## Deployment Orchestration

### 1. Subscription-Level Scope

`main.bicep` uses `targetScope = 'subscription'`. This allows the platform to:

- Create the Resource Group (`egp-platform-rg`).
- Assign the SKU policy across the whole subscription.

### 2. Dependency Management

Modules are ordered through output references and `dependsOn`:

- **Key Vault** must exist before the **Storage Account** module writes its connection string as a secret.
- The **Storage Account** is deployed before the **Function App**, which references that secret.
- The **Spoke VNet** outputs subnet IDs used by Key Vault (and, once enabled, by AKS).

---

## Key IaC Features

### Secret Handling

- When the Storage Account is deployed, Bicep reads the account key with `listKeys()`, builds a **storage connection string** and stores it in Key Vault as `StorageConnectionString`.
- The Function App references that secret (`AzureWebJobsStorage`) through a Key Vault reference, so the value is not stored in app settings or in the repository.
- This is still a key-based connection string, not an identity-based connection. The Function App also references `ServiceBusConnection` and `AppInsightsConnectionString` in Key Vault, and these two secrets are **not** created by Bicep; they must be added manually.

### Naming Convention

A `naming` variable in `main.bicep` keeps resource names consistent across the stack and makes resources easier to find in the Azure Portal.

---

## How to Deploy

The platform is deployed via the [GitHub Actions Workflow](../.github/workflows/deploy.yml), which is started manually (`workflow_dispatch`) and authenticates with OpenID Connect (OIDC).

```bash
# Manual deployment command (if needed)
az deployment sub create \
  --location swedencentral \
  --template-file infra/main.bicep \
  --parameters alertEmail="your-email@example.com"
```
