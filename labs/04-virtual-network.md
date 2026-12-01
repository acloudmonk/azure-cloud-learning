# Optional walkthrough · Create a virtual network with two subnets

This walkthrough turns the address plan from [Module 2](../docs/02-azure-architecture.md) into an Azure virtual network. Allow about 25–35 minutes. Use Azure CLI in PowerShell and an authorized learning subscription with permission to create and delete a resource group and virtual network. The walkthrough creates a resource group, a VNet, and two empty subnets. Review the pricing before adding services to the network. [Azure Virtual Network pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-network/)

## Select the learning subscription

If you need to install Azure CLI or choose a subscription, follow the sign-in steps in the [resource group walkthrough](02-resource-groups.md). Confirm the selected account and use a region allowed by your subscription. Replace `centralindia` if necessary. Run each command separately and stop if it reports an error.

```powershell
az account show --query '{name:name,id:id}' -o table
$labRegion = 'centralindia'
$labGroup = "rg-azure-learn-02-network-$(New-Guid)"
$labVnet = 'vnet-club-network-example'
```

## Create the VNet and subnets

```powershell
az group create --name $labGroup --location $labRegion --tags purpose=azure-learning lab=network --output none
az network vnet create --resource-group $labGroup --name $labVnet --location $labRegion --address-prefixes 10.20.0.0/16 --subnet-name app-subnet --subnet-prefixes 10.20.1.0/24 --output none
az network vnet subnet create --resource-group $labGroup --vnet-name $labVnet --name private-endpoints-subnet --address-prefixes 10.20.2.0/24 --output none
```

The first subnet is created with the VNet. The second subnet is added to the same network afterward. The names describe how the club could use the subnets later. This example reserves address space and leaves both subnets empty. [Create a virtual network with Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-network/quickstart-create-virtual-network?tabs=azure-cli) · [Manage virtual network subnets](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-subnet)

## Verify the address ranges

```powershell
az network vnet subnet list --resource-group $labGroup --vnet-name $labVnet --query '[].{Name:name,Prefix:addressPrefix || addressPrefixes[0]}' -o table
```

Expect `app-subnet` with `10.20.1.0/24` and `private-endpoints-subnet` with `10.20.2.0/24`. In the Azure portal, open the VNet and select **Subnets** to see the same ranges. These two ranges sit inside `10.20.0.0/16` and do not overlap. [Core Azure networking resources on YouTube](https://www.youtube.com/watch?v=aNK0C9Oj2sg)

## Clean up

Confirm that the current subscription and the resource group are the ones you created for this walkthrough. The resource list should show the lab VNet. Run the delete command and confirm when prompted. Deleting the lab group also deletes its VNet and subnets. The final command should return `false`.

```powershell
az account show --query name -o tsv
az resource list --resource-group $labGroup -o table
az group delete --name $labGroup
az group exists --name $labGroup
```
