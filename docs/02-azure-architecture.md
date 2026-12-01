# Weeks 2–3 · Azure architecture, compute, and networking

## How Azure resources are organized

An Azure **resource** is an individual item such as a virtual machine, virtual network, or storage account. A **resource group** is a management container for resources that often share a lifecycle. A **subscription** is a boundary for resource management, quotas, and usage accounting. **Management groups** organize subscriptions so governance can apply across them. A Microsoft Entra **tenant** provides an identity directory associated with subscriptions.

```text
Management group
└── Learning subscription
    └── Resource group for the club website
        ├── App Service plan
        └── Web app
```

A **region** is an Azure deployment location. An **availability zone** is a physically separate location within a region with independent infrastructure. Supported multi-zone deployments can continue serving during some zone failures. Check service and plan support in your chosen region. A resource group's location specifies where Azure stores its metadata. Individual resources can use different locations. [Microsoft Learn Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)

The Azure portal is a graphical interface. Azure CLI (`az`) lets you repeat management operations from a terminal or a script. Both use the same Azure resource model. The [optional resource group walkthrough](../labs/02-resource-groups.md) demonstrates creating, inspecting, and deleting an empty group.

## Choosing compute

| Service | When it fits | Example |
| --- | --- | --- |
| Azure Virtual Machines | You need control of the guest operating system or installed software. | Host a legacy app that requires a particular OS package. |
| Azure App Service | You want managed hosting for a web app or HTTP API. | Run the club's registration website. |
| Azure Container Apps | Your app is packaged as a container and you want Azure to operate the underlying platform. | Run a packaged web API and a background worker. |
| Azure Functions | You want code to run in response to an event, a timer, or an HTTP request. | Process a message when a registration is submitted. |

## How traffic reaches an app

A **virtual network (VNet)** is a private network in Azure. **Subnets** divide its address space into smaller ranges. A **network security group (NSG)** applies traffic rules to an associated subnet or network interface. **DNS** resolves names to IP addresses. A **public endpoint** can be reached from public networks subject to its access rules. A **private endpoint** gives a supported Azure service a private IP address in a VNet. Private DNS helps clients resolve the service name to that address.

In the club example, a visitor opens the public App Service URL over HTTPS. If the app also needs private access to Blob Storage, a supported deployment can use App Service VNet integration for outbound access, a Storage private endpoint, and private DNS. The website's public entry point and the storage account's private connection serve different traffic paths. [Microsoft Learn Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Regions, availability zones, and resource hierarchy | [Azure regions](https://learn.microsoft.com/en-us/azure/reliability/regions-overview) · [Azure Resource Manager and management scopes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview) | [AZ-900 course · Azure architecture and networking](https://www.youtube.com/watch?v=OWmC6K1O6lo) |
| Virtual machines, App Service, containers, and Functions | [Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) | [Core Azure compute resources](https://www.youtube.com/watch?v=yKDSAYDLGrI) |
| Virtual networks, subnets, and private endpoints | [Azure Virtual Network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) · [Private endpoint overview](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) | [Core Azure networking resources](https://www.youtube.com/watch?v=aNK0C9Oj2sg) · [Public and private endpoints](https://www.youtube.com/watch?v=bPNkXwRFsek) |

Continue to [Storage, identity, and access](03-storage-and-identity.md).
