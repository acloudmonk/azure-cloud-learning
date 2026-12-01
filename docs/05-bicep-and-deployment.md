# Module 5 · Infrastructure as code and Bicep deployment

In weeks 7–8, revisit the Blob Storage account and private container from [Module 3](03-storage-and-identity.md). This time, describe them in Bicep so you can review the configuration in Git and deploy the same design to a dedicated Azure resource group. The worked example can be read and compiled without an Azure subscription.

## How a Bicep deployment works

**Infrastructure as code (IaC)** puts resource definitions into versioned files. With **declarative** infrastructure, the file specifies the resources and their desired properties. **Bicep** compiles those definitions to a JSON template for **Azure Resource Manager (ARM)**, Azure's deployment and management service. ARM uses the relationships in the template to order the operations. [What is Bicep?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)

```text
Edit Bicep → Build ARM template → Preview with what-if → Deploy with Azure Resource Manager
```

## Worked example · A storage account and private container

Open the [runnable Bicep template](../infra/module-05/main.bicep). It deploys at resource group scope and uses the group's location by default.

| Part of the template | What it does |
| --- | --- |
| `location` parameter | Lets the learner choose a region while using the resource group's location as a default. |
| `account` resource | Creates a `StorageV2` account with `Standard_LRS`. The name uses `uniqueString(resourceGroup().id)` so the same group produces the same account name on repeat deployments. Azure storage account names must be globally unique. |
| `blobService` and `samples` resources | Declare the account's `default` blob service and its `samples` container. Each `parent` reference tells Bicep which resource must exist first. |
| `storageAccountName` output | Returns the name of the deployed account for verification. |

The template disables anonymous blob access and Shared Key authorization, defaults the portal to Microsoft Entra authorization, and requires HTTPS and TLS 1.2 or later. The `samples` container is private. This lab uses a public network endpoint subject to authentication, authorization, and network rules. A private endpoint is a separate network design, explained in [Module 2](02-azure-architecture.md). [Storage account template reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/2025-06-01/storageaccounts) · [Blob container template reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/2025-06-01/storageaccounts/blobservices/containers)

## Read the build and deployment results

| Step | What to look for |
| --- | --- |
| **Build** | The Bicep compiler checks the syntax and types and emits an ARM template. This can run locally without Azure sign-in. |
| **What-if** | Azure compares the desired configuration with the selected resource group. In a new group, look for the new storage account and container in the preview. The preview requires Azure permissions and makes no resource changes. |
| **Deploy** | ARM applies the template. The account name in the deployment output helps you find the resources. In the same group, the template addresses the same resources on a repeat deployment. |
| **Verify** | Inspect the account and container settings, then upload and download a synthetic file after receiving a container-scoped blob data role. This confirms working data access in addition to successful resource creation. |

The [optional deployment walkthrough](../labs/06-bicep-deployment.md) gives the exact PowerShell commands to build, preview, deploy, and clean up. Week 7 can stop after the local build. Use week 8 for the Azure portion if you have an authorized learning subscription. [Deploy Bicep with Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli) · [Preview changes with what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if)

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Infrastructure as code, ARM, and Bicep | [What is Bicep?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) | [Microsoft Learn Live · Introduction to infrastructure as code using Bicep](https://www.youtube.com/watch?v=MP60ND7Upn4) |
| Write and deploy a template | [Deploy Bicep files with Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli) · [Storage account template reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/2025-06-01/storageaccounts) | [Microsoft Learn Live · Build your first Bicep template](https://www.youtube.com/watch?v=jncLNpZzDz0) |
| Preview changes before deployment | [Bicep what-if reference](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if) | [Microsoft Learn Live · Preview Azure deployment changes using what-if](https://www.youtube.com/watch?v=njcJM6Rb5Qk) |

This module completes the eight-week [learning roadmap](../README.md#roadmap).
