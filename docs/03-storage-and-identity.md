# Module 3 · Storage, identity, and access

In week 4, the club's website needs somewhere to keep its flyers and a way to retrieve them. Follow a file from its storage account to the app, then see how Azure grants different permissions to the club editor and to the website. You can read this module without an Azure account.

## Choose a storage service

| Service | Stores | Example |
| --- | --- | --- |
| Azure Blob Storage | Objects, such as images and documents, inside containers | Store the club's public-event flyers for authorized editors. |
| Azure Files | Managed file shares that applications or users can mount | Share files with an application that expects a network drive. |
| Azure Queue Storage | Messages for asynchronous processing | Queue registrations for a background worker. |
| Azure Table Storage | Structured entities accessed by keys | Store simple event metadata keyed by club and event ID. |

The club picks **Blob Storage** for downloadable PDFs. An Azure storage account provides the service endpoint and settings. A **container** organizes blobs and gives the club a scope for granting access. A **blob** holds the file itself. The example request addresses `registration.pdf` inside the `flyers` container.

```text
Storage account: stclubexample
└── Blob container: flyers
    └── Blob: registration.pdf
```

## Choose an access tier and redundancy option

| Choice | What it changes | Worked example |
| --- | --- | --- |
| Access tier | Storage and retrieval costs, plus how quickly you can read the blob. | Keep the registration flyer in **Hot** while students access it regularly. Consider **Cool** or **Cold** for older flyers that still need immediate retrieval. **Archive** requires rehydration before reading and can incur early-deletion charges. |
| Redundancy | Where Azure keeps copies. | Use **LRS** for the temporary lab, which keeps copies in one datacenter in the primary region. Consider **ZRS** for a website that needs storage to remain available during a zone failure. **GRS** also replicates to a secondary region asynchronously, so a regional failover can lose recent writes. |

The club can use **Hot** for frequent downloads of `registration.pdf` and **ZRS** to spread its copies across availability zones. Check which combinations the account and region support before choosing. [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) · [Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)

## Identity and access

**Authentication** establishes who is making the request. **Authorization** determines what that identity may do. Microsoft Entra ID provides identities and sign-in. Azure **role-based access control (RBAC)** combines an identity, a role, and a scope. The role says what actions are allowed, and the scope indicates where the role applies. [Microsoft Entra overview](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra) · [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

### Worked example · Assign roles to the club editor and website

| Identity | Role | Scope | What it allows in this example |
| --- | --- | --- | --- |
| Infrastructure maintainer | **Contributor** | Club resource group | Manages infrastructure, including storage account settings. Blob access using Entra ID requires a data role. |
| Club editor | **Storage Blob Data Contributor** | `flyers` container | Reads, uploads, replaces, and deletes files in that container. |
| Club web app | **Storage Blob Data Reader** | `flyers` container | Reads the club's flyers. The role grants no write permissions. |

Creating the account is a **management-plane** operation. Reading `registration.pdf` is a **data-plane** operation. When an editor uses the Azure portal, they also need permission to navigate to the storage account. In the optional lab, the storage-account data role scope lets you create the first container before that narrower scope exists. [Authorize blob access with Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory) · [Assign a blob data role](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)

### Follow a request made with a managed identity

1. The club enables a **system-assigned managed identity** on its App Service web app. That identity is tied to the app's lifecycle. A **user-assigned managed identity** is an independent Azure resource that can be attached to supported workloads.
2. An administrator grants the app's identity **Storage Blob Data Reader** at the `flyers` container scope. The app can then request a Microsoft Entra access token for Azure Storage through the platform. The application needs the storage endpoint and container name, and uses the platform identity to authenticate.
3. The app requests `registration.pdf`. Azure Storage evaluates the token and the role assignment at the relevant scope. The private connection from [Module 2](02-azure-architecture.md) gives the app a network path, and the data role provides access to the file. [Managed identities in App Service](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity) · [Authorize blob access with Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory)

## Trace an access problem

| Observation | Where to look |
| --- | --- |
| The app resolves the storage hostname to a public IP in the private-only design. | Check private DNS and VNet connectivity from the app. |
| The upload returns a permission error after reaching Storage. | Check the identity, the blob data role, the scope, and whether a recent role assignment has propagated. Use the Storage error code to distinguish network and authorization failures. |
| The portal switches to the access-key method and fails. | Switch to **Microsoft Entra user account** and verify the portal user has management read access and the correct blob data role. |

A private container requires authorized access to its contents. A **private endpoint** changes how the network reaches the account. An account with a public network endpoint can still require Entra authentication for every blob request. [Portal authorization guide](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-data-operations-portal) · [Azure private endpoint overview](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)

The [optional Blob Storage walkthrough](../labs/03-blob-storage.md) uses a synthetic file, a private container, and Microsoft Entra sign-in.

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Storage services, access tiers, and redundancy | [Introduction to Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction) · [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) · [Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) | [Azure storage account resources](https://www.youtube.com/watch?v=AI2XoRFwqYE) |
| Microsoft Entra, authentication, and storage permissions | [What is Microsoft Entra?](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra) · [Authorize blob access with Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory) | [AZ-900 course · Azure storage and identity](https://www.youtube.com/watch?v=EDE7auxyeX8) |
| Azure RBAC and permission scopes | [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) | [Azure Role-Based Access Control Deep Dive](https://www.youtube.com/watch?v=qFoHDTxkQII) |
| Managed identities for applications | [Managed identities in App Service](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity) | [Microsoft Azure Managed Identity Deep Dive](https://www.youtube.com/watch?v=rC1TV0_sIrM) |

Continue to [Costs, governance, and monitoring](04-cost-governance-and-monitoring.md).
