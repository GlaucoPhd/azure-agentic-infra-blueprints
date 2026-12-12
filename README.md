# azure-agentic-infra-blueprints
Secure Microsoft Azure reference architecture, PowerShell/Azure CLI automation, and network isolation blueprints for enterprise AI bots and contact-center handoffs.
> **Headline Result:** Automated the provisioning of a network-isolated Azure environment (VNet, NSGs, Key Vault, and middleware VM) via **Azure CLI & PowerShell**, cutting environment setup time from **~3 hours of manual portal clicks to <8 minutes** with zero public secret exposure.

---

## 1. The Business Problem & Context

Enterprise AI agents rarely live in isolation—they require secure middleware to broker authentication tokens, handle webhook events, and execute real-time handoffs to external contact centers and ITSM platforms.

Manual deployments often lead to misconfigured Network Security Groups (NSGs), hardcoded secrets in application configs, and inconsistent staging vs. production topologies. **This repository provides repeatable Infrastructure-as-Code scripts (Azure CLI / PowerShell) and security baselines for hosting AI middleware on Azure.**

---

## 2. Architecture & Design Decisions

The blueprint implements hub-and-spoke network segmentation, Managed Identities for secretless authentication, and process-managed middleware hosting:

```mermaid
flowchart TB
    subgraph External["External SaaS Layer"]
        CS[Conversational AI Agent / Copilot]
        CC[Contact Center / Escalation API]
    end

    subgraph VNet["Azure Virtual Network (10.10.0.0/16)"]
        subgraph SubGW["Gateway / Ingress Subnet (10.10.1.0/24)"]
            AGW[Reverse Proxy / TLS Termination]
        end
        subgraph SubApp["Middleware Subnet (10.10.2.0/24)"]
            VM[Middleware VM + Process Manager]
        end
        subgraph SubSec["Private Endpoints Subnet (10.10.3.0/24)"]
            KV[(Azure Key Vault)]
            MON[Azure Monitor & Log Analytics]
        end
    end

    CS -->|HTTPS / OAuth2| AGW
    AGW -->|NSG Restricted Port| VM
    VM <-->|Managed Identity + Private Link| KV
    VM -->|Token Broker & Handoff API| CC
    VM --> MON
```

Key Architectural Decisions
- System-Assigned Managed Identity + Key Vault: Eliminates .env credential sprawl on the VM; the middleware runtime fetches secrets and signing keys dynamically at startup.

- Strict NSG Micro-Segmentation: Inbound traffic to the middleware subnet is restricted strictly to the ingress gateway and Azure Bastion—no public SSH/RDP ports exposed to the internet.

- Process Resilience & Health Probes: Ensures automatic service recovery and zero-downtime restarts for token-brokering and webhook services.

---

## 3. Manual Portal Setup vs. Scripted Blueprint
## Operational Efficiency Comparison

| Operational Metric | Manual Azure Portal Setup | Automated CLI / PowerShell Blueprint |
|---|---|---|
| **Provisioning Time** | ~180 minutes | ~7.5 minutes |
| **Secret Management** | Local config files / manual copy | Azure Key Vault + Managed Identity |
| **Network Exposure** | Risk of open management ports | Zero public SSH/RDP (Bastion + NSG rules) |
| **Environment Parity** | High configuration drift | 100% deterministic resource tagging & naming |

---

## 4. Where It Fails (Limitations & Edge Cases)
1. **Single-VM Bottleneck Under High Concurrency:** While resilient via process supervision, a single VM architecture has vertical scaling limits; high-volume enterprise traffic requires migrating the middleware tier to Azure Container Apps or VM Scale Sets behind an Application Gateway.

2. **Token Expiration Race Conditions:** If external contact-center tokens expire mid-handoff without proactive caching/refresh buffers, transient 401 errors can occur.

3. **Subscription Quota & RBAC Constraints:** Running deployment scripts in restricted corporate subscriptions requires Contributor + User Access Administrator permissions to assign Key Vault RBAC roles.

---

## 5. Production Readiness & Governance
* **Resource Governance:** Enforces standardized naming conventions (rg-ai-prod-eastus, kv-ai-prod-01) and mandatory cost-center/environment tags across all deployed resources.

* **Observability:**  Configures diagnostic settings to stream NSG flow logs, Key Vault audit events, and VM performance counters into Azure Monitor / Log Analytics.

* **Disaster Recovery:** Includes automated teardown and redeployment scripts to validate Recovery Time Objective (RTO) in sandbox resource groups.

---

6. How to Run Locally
# 1. Clone the repository
git clone [https://github.com/GlaucoPhd/azure-agentic-infra-blueprints.git](https://github.com/GlaucoPhd/azure-agentic-infra-blueprints.git)
cd azure-agentic-infra-blueprints

# 2. Authenticate to Azure and select target subscription
az login
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"

# 3. Review variables and deploy sandbox Resource Group
./scripts/deploy-infra.ps1 -Environment "dev" -Location "eastus"

# 4. Validate NSG rules and Key Vault RBAC assignment
./scripts/validate-security.ps1 -ResourceGroupName "rg-agentic-ai-dev"

# 5. Clean up lab resources when finished
az group delete --name "rg-agentic-ai-dev" --yes --no-wait


