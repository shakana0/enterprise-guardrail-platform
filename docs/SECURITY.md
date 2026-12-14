# Security & Identity Strategy

The Enterprise Guardrail Platform (EGP) follows an **identity-first** approach: services authenticate with managed identities and RBAC wherever the MVP supports it, and the remaining secrets are kept in Key Vault. This document describes what is in place today and what is still open.

---

## Identity & Access Flow (Visualized)

> [!TIP]
> **Security Walkthrough:** The model moves the focus from sharing secrets to validating identities. OpenID Connect (OIDC) is used for deployments and managed identities for runtime access, with every role assignment made explicitly via RBAC.

<p align="center">
  <img src="../assets/security.png" width="800" alt="Security and Identity Access Flow" />
</p>

---

## Identity-Driven Access

- **Function App**: Uses a **system-assigned** managed identity, granted **Key Vault Secrets User** on the Key Vault.
- **AKS** (module defined, not yet deployed): Uses a **user-assigned** managed identity (`egp-aks-identity`) for the cluster, granted **AcrPull** on ACR. A second user-assigned identity (`egp-workload-identity`) is configured as the **kubelet identity**.
- **Workload Identity (planned)**: AKS Workload Identity is not enabled yet: the cluster has no OIDC issuer, `securityProfile.workloadIdentity` is not set and no federated credentials exist.
- **OIDC for CI/CD**: GitHub Actions authenticates to Azure with **OpenID Connect (OIDC)**, so no long-lived client secret is stored in GitHub.

---

## Secret Management & RBAC

Connection strings are **not** eliminated in the MVP. They are kept out of code and app settings by storing them in **Azure Key Vault**.

- **RBAC Authorization**: Key Vault uses RBAC authorization instead of access policies.
- **Least Privilege**:
  - The Function App has the **Key Vault Secrets User** role.
  - The AKS cluster identity has the **AcrPull** role on the registry.
- **Connection strings in use**:
  - `StorageConnectionString`: created by Bicep from the storage account key (`listKeys()`).
  - `ServiceBusConnection` and `AppInsightsConnectionString`: referenced by the Function App, but not created by Bicep (added manually).
  - The Function App reads all three through **Key Vault references**; the API reads `ServiceBusConnection` from configuration.
- **Next step**: Switch `AzureWebJobsStorage` and the Service Bus trigger/client to identity-based connections, and disable shared key access on the storage account.

---

## Network Security

- **Hub-and-Spoke**: Workloads are placed in a **Spoke VNet**. The **Hub VNet** is prepared for shared services but has no firewall, route table or NSG, so there is no egress control yet, and the hub–spoke peering is currently disabled.
- **Service Endpoints**: `Microsoft.KeyVault` and `Microsoft.ServiceBus` are enabled on `aks-subnet`, and `Microsoft.KeyVault` on `snet-function`. Traffic from those subnets to the services stays on the Azure backbone, but:
  - Key Vault has `defaultAction: 'Allow'` and no VNet rules, so it is still reachable from public networks (access is protected by RBAC).
  - Service Bus runs on the **Standard** tier, where VNet rules are not available. The service endpoint therefore does **not** restrict access to the namespace. This is a deliberate trade-off for cost; Premium would be required for VNet rules or private endpoints.
  - The Function App is not VNet-integrated (Consumption plan), so its traffic does not use these service endpoints.
- **Private DNS**: A module for the `privatelink.servicebus.windows.net` zone exists but is not deployed. Private endpoints are a next step.

---

## Container Security

- **Private Registry**: **Azure Container Registry (ACR)**, Basic SKU, with the admin user disabled; pulls are authorized via RBAC (AcrPull).
- **Multi-Stage Builds**: The API Dockerfile uses a multi-stage build, so the runtime image contains only the published output.

---

## Security Guardrails (Policy)

- **SKU Enforcement**: A subscription-level Azure Policy allows only `Standard_B2s` and `Standard_B2ms` VM sizes.
- **HTTPS Only**: The Function App is configured with `httpsOnly: true`.

---

## Security Summary

| Layer        | Strategy        | Implementation                                                        |
| :----------- | :-------------- | :-------------------------------------------------------------------- |
| **Identity** | Identity-first  | System-assigned (Function App), user-assigned (AKS module), OIDC      |
| **Secrets**  | Centralized     | Key Vault with RBAC; connection strings via Key Vault references      |
| **Network**  | Segmented       | Hub-and-Spoke (no egress control yet), service endpoints              |
| **Compute**  | Hardened images | Multi-stage Docker; Workload Identity planned                          |
