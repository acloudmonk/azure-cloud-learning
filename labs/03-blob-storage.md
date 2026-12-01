# Lab 03 · Upload a blob with Microsoft Entra ID

Allow 45–60 minutes. Use the Azure portal and an authorized learning subscription. To complete the lab, you need permission to create and delete the lab group and storage account, and an administrator who can assign a storage data role if your account lacks that permission. Storage operations and data can incur charges. Estimate the cost and set up alerts before creating resources. [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) · [Microsoft Cost Management budgets](https://learn.microsoft.com/en-us/azure/cost-management/tutorial-acm-create-budgets)

## Create a storage account

1. Create a new resource group reserved for this lab. Give it a distinct name such as `rg-azure-learn-03-your-suffix` and confirm the subscription.
2. In **Storage accounts**, choose **Create** and select the lab group. Pick a unique storage account name with 3–24 lowercase letters or numbers. Choose an allowed region, **Standard** performance, and **Locally-redundant storage (LRS)**. Review the settings before creating the account. [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-quickstart-create-account)
3. In the storage account settings, disable anonymous blob access and Shared Key authorization. Set the portal default to Microsoft Entra authorization. Keep the lab file synthetic and use your authorized network to reach the account. [Azure Storage security guidance](https://learn.microsoft.com/en-us/azure/storage/common/secure-storage)

## Upload and verify

1. In the storage account's **Access control (IAM)**, use or request **Storage Blob Data Contributor** for your signed-in identity at the storage account scope. This allows you to create the first container and upload data. You also need at least the Azure Resource Manager **Reader** role on the storage account to navigate to it in the portal. If a new role assignment takes time to apply, refresh and try again. If you cannot obtain the roles, skip the upload and delete the lab group. [Assign a blob data role](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
2. Under **Data storage → Containers**, create a container named `samples` with **Private (no anonymous access)**. Verify that the portal shows **Microsoft Entra user account** as the authentication method when you open the container. [Portal authorization guide](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-data-operations-portal)
3. Create a plain text file named `hello-azure.txt` containing only `Hello from the Azure storage lab.` Upload it and verify the filename appears in the container. Download the file and compare its contents to the original. The portal should still show **Microsoft Entra user account** as the authentication method. If you get an error, check the identity and role before changing any access settings. [Module 3 troubleshooting](../docs/03-storage-and-identity.md#trace-an-access-problem)

## Clean up and record the result

Open the dedicated lab resource group, confirm the account is the only resource in it, and choose **Delete resource group**. This removes the account and its contents. Wait until the group disappears from the subscription's resource group list.

This walkthrough uses two kinds of permissions. Management permissions create and delete the account. The blob data role authorizes reading and writing the contents through Microsoft Entra ID.
