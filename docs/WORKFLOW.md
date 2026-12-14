# Workflow & CI/CD Automation

This document describes the GitHub Actions workflows of the Enterprise Guardrail Platform (EGP), from infrastructure deployment to cost-saving lifecycle management.

---

## Lifecycle & Automation (Visualized)

> [!TIP]
> **Automation Walkthrough:** Builds run on pushes and pull requests, infrastructure is deployed on demand from Bicep, and scheduled workflows hibernate the AKS cluster outside working hours.

<p align="center">
  <img src="../assets/workflow.png" width="800" alt="CI/CD and Automation Pipelines" />
</p>

---

## Secure Authentication (OIDC)

The workflows that talk to Azure (`deploy.yml`, `aks-start.yml`, `aks-stop.yml`) log in with `azure/login` using **OpenID Connect (OIDC)**.

- **Keyless**: Only the Client, Tenant and Subscription IDs are stored as GitHub secrets; no client secret is used.
- **Token permission**: `deploy.yml` sets `permissions: id-token: write`, which OIDC login requires. `aks-start.yml` and `aks-stop.yml` do not set it yet.

---

## Deployment Workflow (`deploy.yml`)

- **Trigger**: Manual only (`workflow_dispatch`). It does not run on push to `main`.
- **Subscription-Level Deployment**: Runs `az deployment sub create` with `infra/main.bicep`, which deploys the resource group, policy and all enabled modules.
- **Concurrency Control**: A `concurrency` group cancels an in-progress run for the same ref when a new one starts.
- **Not yet included**: `what-if` preview and a manual approval step before deployment.

---

## FinOps: Lifecycle Automation

Scheduled workflows stop and start the AKS cluster `egp-aks`. The AKS module is currently commented out in `main.bicep`, so these workflows only have an effect once the cluster is deployed.

### 1. AKS Stop Workflow (`aks-stop.yml`)

- **Schedule**: **20:00 UTC** every day.
- **Action**: Runs `az aks stop`, which deallocates the nodes while keeping the cluster configuration.

### 2. AKS Start Workflow (`aks-start.yml`)

- **Schedule**: **09:00 UTC** every day.
- **Action**: Runs `az aks start`.
- **Manual Override**: Both workflows also support `workflow_dispatch`.

The cluster is stopped 13 of 24 hours, which reduces node compute hours by ~54%.

---

## Build (`build.yml`)

- **Trigger**: `push` to `main` and `pull_request`.
- **SDK**: Sets up **.NET 10.0.x**.
- **Validation**: Runs `dotnet restore` and `dotnet build --configuration Release`.
- **Docker**: The image build is a placeholder (`echo`); no image is built or pushed to ACR yet.

---

## PR Environments (`pr-env.yml`) - planned

- **Trigger**: When a pull request is opened or reopened.
- **Current state**: The workflow only prints a placeholder message. It does **not** create any environment or namespace yet.
- **Plan**: Create a temporary namespace or environment per pull request for isolated testing.

---

## Workflow Summary

| Workflow      | Trigger                       | Responsibility                          |
| :------------ | :---------------------------- | :-------------------------------------- |
| **Deploy**    | Manual (`workflow_dispatch`)  | Infrastructure deployment (Bicep)       |
| **Build**     | Push to main / PR             | .NET 10 restore and build               |
| **AKS Stop**  | Schedule (20:00 UTC) / manual | FinOps: nightly hibernation             |
| **AKS Start** | Schedule (09:00 UTC) / manual | Environment availability                |
| **PR Env**    | PR opened/reopened            | Placeholder; PR environments planned    |
