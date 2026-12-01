# Week 4 · Storage, identity, and access

## Choose a storage service

| Service | Stores | Example |
| --- | --- | --- |
| Azure Blob Storage | Objects, such as images and documents, inside containers | Store the club's public-event flyers for authorized editors. |
| Azure Files | Managed file shares that applications or users can mount | Share files with an application that expects a network drive. |
| Azure Queue Storage | Messages for asynchronous processing | Queue registrations for a background worker. |
| Azure Table Storage | Structured entities accessed by keys | Store simple event metadata keyed by club and event ID. |

For Blob Storage, **access tiers** trade storage costs against access costs and retrieval behavior. Hot fits frequently accessed data, while cool and cold fit less frequent access. Archive is offline and requires rehydration before reading. **Redundancy** describes where Azure keeps copies. LRS keeps copies within one datacenter in the primary region. ZRS distributes copies across availability zones in the primary region. GRS adds asynchronous replication to a secondary region. Product and region support vary. [Microsoft Learn Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)

## Identity and access

**Authentication** establishes who is making the request. **Authorization** determines what that identity may do. Microsoft Entra ID provides identities, sign-in, and capabilities such as multifactor authentication. Azure **role-based access control (RBAC)** combines an identity, a role, and a scope. The role says what actions are allowed, and the scope indicates where the role applies. A **managed identity** gives an Azure workload an identity that can request tokens without embedding credentials in application code.

In the club example, a person with the Azure **Contributor** role can manage a storage account but needs a data role to upload blobs using Microsoft Entra authentication. Granting **Storage Blob Data Contributor** at the `flyers` container gives an editor write access there. **Storage Blob Data Reader** is enough for a reader. In the hands-on walkthrough, the storage-account scope lets you create the first container before a narrower container scope exists. [Microsoft Entra authorization for Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory)

The [optional Blob Storage walkthrough](../labs/03-blob-storage.md) uses a synthetic file, a private container, and Microsoft Entra sign-in.

Continue to [Costs, governance, and monitoring](04-cost-governance-and-monitoring.md).
