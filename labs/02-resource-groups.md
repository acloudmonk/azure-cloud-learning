# Lab 02 · Azure resource groups

Allow 30–45 minutes. You need an Azure learning subscription, permission to create and delete a resource group, and Azure CLI. Install the CLI, reopen PowerShell, and verify that `az version` works. This lab creates an empty resource group. [Azure CLI for Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows)

## Create and inspect a group

Run each command in PowerShell and stop if it reports an error. After sign-in, select your learning subscription in the CLI's subscription picker, if shown, or use `az account set --subscription '<learning-subscription-id>'` locally. Confirm the active subscription before proceeding.

```powershell
az login
az account show --query '{name:name, id:id}' -o table
```

Use `az account list-locations -o table` to identify a region your subscription allows. Replace `centralindia` if needed. The random suffix helps you keep this group separate from earlier attempts.

```powershell
$labGroup = "rg-azure-learn-02-$(New-Guid)"
$labRegion = 'centralindia'
az group create --name $labGroup --location $labRegion --tags purpose=azure-learning lab=02 --query '{name:name, location:location, tags:tags}' -o json
az resource list --resource-group $labGroup -o table
```

Find the group under **Resource groups** in the Azure portal. Check its region and tags. The resource list should be empty.

## Clean up and record the result

Check that the group is the one you just created and contains no resources. Run the delete command and confirm when prompted. The final command should return `false`.

```powershell
az resource list --resource-group $labGroup -o table
az group delete --name $labGroup
az group exists --name $labGroup
```

In `notes/week-02-resource-groups.md`, draw the Azure resource hierarchy, explain what a resource group groups together, and record whether cleanup succeeded. Use placeholders for account information and resource names. [Azure CLI resource group reference](https://learn.microsoft.com/en-us/cli/azure/group/)
