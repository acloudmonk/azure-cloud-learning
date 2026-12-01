# Weeks 7–8 · Infrastructure as code and guided deployment

**Infrastructure as code (IaC)** describes resources in files you can review and version. **Azure Resource Manager (ARM)** is Azure's deployment and management layer. **Bicep** is a language for declaring resources that compiles to an ARM template. The example below describes the storage account and private container from the earlier walkthrough. You can read it without signing in to Azure.

## Worked example · A storage account and private container

Save the example as `main.bicep` if you want to run it. The `uniqueString` function derives a stable suffix from the lab group's ID. The template sets storage redundancy and access settings explicitly. A private container blocks anonymous requests. The account still has a public network endpoint subject to authentication and network rules.

```bicep
param location string = resourceGroup().location

resource account 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'stlearn${uniqueString(resourceGroup().id)}'
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2025-06-01' = {
  parent: account
  name: 'default'
}

resource samples 'Microsoft.Storage/storageAccounts/blobServices/containers@2025-06-01' = {
  parent: blobService
  name: 'samples'
  properties: {
    publicAccess: 'None'
  }
}
```

The account provides the storage service, `default` is its blob service, and `samples` is a container inside that service. Referencing `parent` lets Bicep infer deployment order. The template creates no role assignments. To upload data, an authorized administrator can grant **Storage Blob Data Contributor** on the `samples` container. [Storage account template reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/2025-06-01/storageaccounts) · [Blob container template reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/2025-06-01/storageaccounts/blobservices/containers)

## Optional · Preview, deploy, and clean up

Use PowerShell, Azure CLI, and an authorized learning subscription. Review costs and follow the creation steps in the [resource group walkthrough](../labs/02-resource-groups.md), replacing `rg-azure-learn-02-` with `rg-azure-learn-08-` in the group name. Keep `$labGroup` set to that group and leave it in place for the deployment. Run each command separately from the directory containing `main.bicep` and stop if you get an error.

```powershell
az bicep build --file main.bicep --stdout
az deployment group what-if --resource-group $labGroup --template-file main.bicep
```

`build` checks the Bicep file locally and prints the compiled template. `what-if` asks Azure to show the changes it expects without applying them. In a fresh group, inspect the preview for the storage account, its blob service, and the `samples` container. If the preview matches the plan, deploy it.

```powershell
az deployment group create --resource-group $labGroup --template-file main.bicep
```

Once your data role is in place, upload a synthetic file and download it again to verify the contents. Use the [Blob Storage verification steps](../labs/03-blob-storage.md) for the portal workflow. Check that the group is the dedicated deployment lab group, delete it, and verify that `az group exists --name $labGroup` returns `false`. [Deploy Bicep with Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli) · [Preview changes with what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if)

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Infrastructure as code, ARM, and Bicep | [What is Bicep?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) | [Microsoft Learn Live · Introduction to infrastructure as code using Bicep](https://www.youtube.com/watch?v=MP60ND7Upn4) |
| Write and deploy a template | [Deploy Bicep files with Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli) | [Microsoft Learn Live · Build your first Bicep template](https://www.youtube.com/watch?v=jncLNpZzDz0) |
| Preview changes before deployment | [Bicep what-if reference](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if) | [Microsoft Learn Live · Preview Azure deployment changes using what-if](https://www.youtube.com/watch?v=njcJM6Rb5Qk) |
