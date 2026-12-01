# Azure Cloud Learning

Learn Azure from the beginning in eight weeks at about 4–6 hours per week. Weeks 1–6 cover the Azure Fundamentals (AZ-900) domains. Weeks 7–8 apply them in a small deployment you can reproduce. The certification exam is optional.

**Start here:** Complete [Lab 01: Cloud concepts](labs/01-cloud-concepts.md). It takes about 45–60 minutes and requires only a browser and a text editor. [Microsoft Learn AZ-900 study guide](https://learn.microsoft.com/certifications/resources/study-guides/az-900)

## Roadmap

For each week, study the topic, do the practice, and save a short Markdown note that answers the checkpoint. Mark progress after you can explain the result in your own words. See the [Git and GitHub guide](CONTRIBUTING.md) before committing your notes.

| Done | Week | Learn and practice | Checkpoint |
| --- | --- | --- | --- |
| ☐ | 1 | Cloud models, shared responsibility, consumption pricing, IaaS/PaaS/SaaS. Do [Lab 01](labs/01-cloud-concepts.md). | Choose a service model for a sample app and explain who patches the operating system. |
| ☐ | 2 | Regions, availability zones, management groups, subscriptions, resource groups, and Azure CLI. Do [Lab 02](labs/02-resource-groups.md). | Draw the resource hierarchy and verify that your practice group was deleted. |
| ☐ | 3 | Compare VMs, App Service, containers, and Functions. Sketch a VNet with two subnets, label where network security groups apply, and explain public versus private endpoints. | Recommend a compute option for a small website and explain how traffic reaches it. |
| ☐ | 4 | Compare Blob, Files, Queues, and Tables. Review storage tiers, redundancy, Microsoft Entra ID, RBAC, and least privilege. Do [Lab 03](labs/03-blob-storage.md). | Explain which role lets you upload a blob and why management permissions alone do not grant data access. |
| ☐ | 5 | Cost estimates, budget alerts, tags, Azure Policy, and resource locks. Estimate a hypothetical workload and compare what a budget, a policy, and a lock each do. | Explain which tools alert you, enforce deployment rules, and protect resources from deletion. |
| ☐ | 6 | Azure Monitor, Activity Log, Service Health, and Advisor. Review AZ-900 objectives, then take the optional practice assessment from the certification page. | Explain where to look for a management action, a service incident, and a recommendation. |
| ☐ | 7 | Learn Bicep and Azure Resource Manager. Model the Lab 03 storage account and private container in Bicep, then build the template and preview it with `what-if`. | Explain what `what-if` would create and which settings block anonymous access. |
| ☐ | 8 | Deploy your Bicep template to a dedicated lab group. Upload a synthetic file with Entra authentication, verify it, and delete the group. | Document the architecture, setup, verification, estimated costs, and cleanup in a PR. |

## Microsoft Learn

- Week 1 [Cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/)
- Weeks 2–4 [Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)
- Weeks 5–6 [Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/) and [Azure Fundamentals certification and practice assessment](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/)
- Weeks 7–8 [Deploy Bicep with Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli) and [Preview changes with what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if)

## Before deploying to Azure

Use a personal learning subscription or a sandbox you have permission to use. Check the selected subscription and region, estimate costs, and create a budget with alerts if your subscription supports it. Budget alerts report spending and resources can continue to incur charges after an alert. Use a dedicated resource group for each lab and verify its deletion at the end. If you lack a subscription or permission to deploy, complete the planning checkpoints and record what you would verify in Azure. [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) · [Microsoft Cost Management budgets](https://learn.microsoft.com/en-us/azure/cost-management/tutorial-acm-create-budgets)
