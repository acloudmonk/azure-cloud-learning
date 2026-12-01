# Optional walkthrough · Deploy private Blob Storage with Bicep

Allow about 30–45 minutes. Start at the root of your repository checkout and use PowerShell. The local build needs Azure CLI with Bicep support. The preview and deployment additionally need an authorized learning subscription, permission to create and delete the dedicated group, and deployment permissions in that group. Uploading the sample requires a blob data role. Storage and operations can incur charges. Review the price and budget before proceeding. [Install Bicep tools](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install) · [Azure Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/)

## Build locally

Run each command separately and stop if it reports an error.

```powershell
$templateFile = 'infra/module-05/main.bicep'
az bicep build --file $templateFile --stdout
```

The build should print a JSON template with a storage account, its blob service, a container, and a storage account name output. `--stdout` sends the output to the terminal. You can finish here if you only want to learn how Bicep compiles. [Module 5 template explanation](../docs/05-bicep-and-deployment.md#worked-example--a-storage-account-and-private-container)

## Preview in a dedicated resource group

Sign in and confirm the learning subscription as described in the [resource group walkthrough](02-resource-groups.md). Replace `centralindia` if your subscription requires a different region. Keep the same PowerShell session through cleanup so the variables stay available.

```powershell
az account show --query '{name:name,id:id}' -o table
$labRegion = 'centralindia'
$labGroup = "rg-azure-learn-08-$(New-Guid)"
$deploymentName = 'module-05-storage'
az group create --name $labGroup --location $labRegion --tags purpose=azure-learning lab=bicep --output none
az deployment group what-if --name $deploymentName --resource-group $labGroup --template-file $templateFile
```

Check the target group and confirm that the changes match the storage account and container you expect to create. The preview may also show the blob service. Investigate unexpected changes or a partial preview before deploying. If you stop after the preview, go straight to cleanup. [Azure Bicep what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if)

## Deploy and verify

```powershell
az deployment group create --name $deploymentName --resource-group $labGroup --template-file $templateFile --query properties.outputs.storageAccountName.value -o tsv
az resource list --resource-group $labGroup -o table
```

1. Open the account named in the deployment output. Confirm that it requires secure transfer, disallows anonymous blob access and Shared Key authorization, and contains a private `samples` container.
2. To try the data operation, have an authorized administrator assign **Storage Blob Data Contributor** on the `samples` container to your signed-in identity. The portal also requires management read access on the storage account. If the learning subscription cannot grant these permissions, continue to cleanup after the infrastructure checks. [Assign a blob data role](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
3. In the container, use **Microsoft Entra user account** authentication. Upload a text file containing only `Hello from the Azure Bicep lab.`, then download it and verify the contents. [Portal authorization guide](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-data-operations-portal)

## Clean up and confirm deletion

Check the active subscription and the contents of the dedicated lab group. Verify that every resource listed belongs to this walkthrough. Delete the lab group and confirm when prompted. The final command should return `false`.

```powershell
az account show --query name -o tsv
az resource list --resource-group $labGroup -o table
az group delete --name $labGroup
az group exists --name $labGroup
```

Use placeholders in any notes you share. Keep real deployment output, account and subscription details, credentials, and local deployment parameters out of Git. [Git and GitHub guide](../CONTRIBUTING.md)
