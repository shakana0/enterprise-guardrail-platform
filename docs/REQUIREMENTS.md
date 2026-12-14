# Platform Requirements

This document outlines the functional and non-functional requirements for the Enterprise Guardrail Platform (EGP) MVP, and how far the current code meets them.

---

## Functional Requirements (FR)

### 1. Ingress & API Management

- The platform must provide a RESTful API endpoint to receive incoming data payloads.
- The API must be containerized and orchestrated via a managed Kubernetes service (AKS).
- The API must expose a health endpoint (`/health`) that the orchestrator can use for liveness and readiness probes.

### 2. Asynchronous Messaging

- The system must decouple the API from the processing layer using a message broker.
- Messages must be persisted in a queue to ensure durability during traffic spikes.

### 3. Serverless Processing

- The platform must include a background worker that triggers automatically when a message arrives.
- The worker must run in a serverless environment to optimize resource utilization.

### 4. Automated Governance

- The platform must enforce resource constraints via subscription-level policies.
- A budget must be active, with automated alerts at 80% (actual) and 100% (forecasted).

---

## Non-Functional Requirements (NFR)

### 1. Security (identity-first)

- **Secrets**: No secret values shall be stored in application settings or code. Where a connection string cannot yet be avoided, it must be stored in Key Vault and referenced via a Key Vault reference.
- **Authorization**: Access to Key Vault and ACR must be managed via Managed Identities and RBAC. Identity-based access to Service Bus and Storage is a next step.
- **Network Segmentation**: Workloads must be placed in a Spoke VNet. Service endpoints are used on the workload subnets; for Service Bus Standard they do not restrict access to the namespace (VNet rules require Premium).

### 2. Cost Efficiency (FinOps)

- **Compute Optimization**: AKS should use Spot capacity for **user** node pools where workloads tolerate eviction. The system pool must run on regular priority, because a Spot pool cannot be a system pool and B-series VMs are not supported for Spot.
- **Automated Hibernation**: Non-production clusters must be stopped during off-hours via automation.
- **Scaling**: The processing layer must scale to zero when idle.

### 3. Scalability

- The API layer must support horizontal scaling via the orchestrator.
- The messaging layer uses Service Bus Standard for reliable message delivery.

### 4. Maintainability (IaC)

- The infrastructure must be defined as Bicep code.
- Deployment must be automated via a CI/CD pipeline using OIDC authentication.

---

## Compliance Summary

| Requirement Category | Implementation Strategy                                    | Status |
| :------------------- | :--------------------------------------------------------- | :----- |
| **Identity**         | Function App: system-assigned; AKS: user-assigned (module) | Partial: AKS not deployed, Workload Identity not enabled |
| **Secrets**          | Key Vault with RBAC + Key Vault references                 | Partial: connection strings still used |
| **Networking**       | Hub-and-Spoke Topology                                     | Partial: peering disabled, no egress control in hub |
| **Deployment**       | GitHub Actions with OIDC (manual trigger)                  | Done |
| **FinOps**           | Scheduled hibernation, SKU policy, budget                  | Done (Spot node pool not yet valid) |
