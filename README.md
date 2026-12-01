# Azure Cloud Learning

Learn Azure from the beginning in eight weeks at about 4–6 hours per week. Weeks 1–6 cover the Azure Fundamentals (AZ-900) domains. Weeks 7–8 apply them in a small deployment you can reproduce. The certification exam is optional.

**Start with [Cloud concepts](labs/01-cloud-concepts.md).** Each chapter explains the concepts, shows how they apply to a student club website or its storage, and pairs each topic with Microsoft documentation and a YouTube video. You can read every chapter without an Azure subscription.

Use the videos for explanations and the Microsoft documentation for current portal steps and settings.

## Roadmap

| Week | Chapter | What it covers |
| --- | --- | --- |
| 1 | [Cloud concepts](labs/01-cloud-concepts.md) | Cloud models, shared responsibility, IaaS/PaaS/SaaS, scaling, and cloud charges. |
| 2–3 | [Module 2 · Azure architecture, compute, and networking](docs/02-azure-architecture.md) | Resource hierarchy, regions and zones, compute choices, and a worked example tracing HTTPS and private storage traffic. |
| 4 | [Module 3 · Storage, identity, and access](docs/03-storage-and-identity.md) | Blob, Files, Queues, Tables, access tiers, redundancy, and a worked example using Microsoft Entra ID, RBAC, and managed identity. |
| 5–6 | [Module 4 · Costs, governance, and monitoring](docs/04-cost-governance-and-monitoring.md) | Worked examples for estimating spending, applying governance, and investigating a slow website. |
| 7–8 | [Module 5 · Infrastructure as code and Bicep deployment](docs/05-bicep-and-deployment.md) | Build, preview, and deploy the included Bicep template for a storage account and private container. |

## Optional hands-on walkthroughs

- [Create and delete an Azure resource group](labs/02-resource-groups.md)
- [Create and inspect a virtual network with two subnets](labs/04-virtual-network.md)
- [Upload a blob with Microsoft Entra ID](labs/03-blob-storage.md)
- [Follow a budget alert and investigate a slowdown](labs/05-cost-and-monitoring.md)
- [Preview and deploy a Bicep template](labs/06-bicep-deployment.md)

If you save your own notes or code in this repository, follow the [Git and GitHub guide](CONTRIBUTING.md).

## Microsoft Learn

- Week 1 [Cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/)
- Weeks 2–4 [Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)
- Weeks 5–6 [Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/)
- Weeks 7–8 [Deploy Bicep with Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli) and [Preview changes with what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if)

## Before deploying to Azure

Use a personal learning subscription or a sandbox you have permission to use. Check the selected subscription and region, estimate costs, and create a budget with alerts if your subscription supports it. Budget alerts report spending and resources can continue to incur charges after an alert. Use a dedicated resource group for each lab and verify its deletion at the end. [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) · [Microsoft Cost Management budgets](https://learn.microsoft.com/en-us/azure/cost-management/tutorial-acm-create-budgets)
