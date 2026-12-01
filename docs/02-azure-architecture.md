# Module 2 · Azure architecture, compute, and networking

Read this module over weeks 2–3. In week 2, follow how Azure organizes the student club's website and choose a place to run it. In week 3, follow an HTTPS request from a visitor to the site and a separate request from the site to its files. The worked examples can be read without an Azure account.

## How Azure resources are organized

An Azure **resource** is an individual item such as a virtual machine, virtual network, or storage account. A **resource group** is a management container for resources that often share a lifecycle. A **subscription** is a boundary for resource management, quotas, and usage accounting. **Management groups** organize subscriptions so governance can apply across them. A Microsoft Entra **tenant** provides an identity directory associated with subscriptions.

### Worked example · Organize a website and a lab

```text
Management group
└── Learning subscription
    ├── rg-club-web-example
    │   ├── App Service plan
    │   └── Web app
    └── rg-azure-learn-02-network-example
        └── Practice virtual network
```

The lab network has its own resource group so a learner can delete the group and its contents while the website continues running. The website's app and plan share a group because the example retires them together. Administrative access and policy can apply to a scope and its descendants, so a setting on the subscription can affect both groups. [Azure Resource Manager and management scopes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)

The Azure portal is a graphical interface. Azure CLI (`az`) lets you repeat management operations from a terminal or a script. Both use the same Azure resource model. The [optional resource group walkthrough](../labs/02-resource-groups.md) demonstrates creating, inspecting, and deleting an empty group.

### Where Azure runs resources

A **region** is an Azure deployment location. Choose a region by considering user latency, service and plan availability, and where data is allowed to reside. A resource group's region stores group metadata. Individual resources can use other regions.

An **availability zone** is a physically separate group of datacenters within a region with independent infrastructure. If the club enables zone redundancy on a supported App Service plan, multiple zones can help the site survive a zone outage. The site also depends on storage and any other back-end services. A design for surviving a region-wide outage requires a separate decision about additional regions, data replication, and how traffic will fail over. [Azure regions](https://learn.microsoft.com/en-us/azure/reliability/regions-overview) · [Availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) · [App Service reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service)

## Choosing compute

| Service | When it fits | Example |
| --- | --- | --- |
| Azure Virtual Machines | You need control of the guest operating system or installed software. | Host a legacy app that requires a particular OS package. |
| Azure App Service | You want managed hosting for a web app or HTTP API. | Run the club's registration website. |
| Azure Container Apps | Your app is packaged as a container and you want Azure to operate the underlying platform. | Run a packaged web API and a background worker. |
| Azure Functions | You want code to run in response to an event, a timer, or an HTTP request. | Process a message when a registration is submitted. |

### Worked example · Choose how to run the club website

The club's site uses a supported web runtime, serves HTTP requests, and requires little operating system customization. **App Service** fits that workload. The **web app** is where the club deploys its code. The **App Service plan** provides the compute capacity and determines the pricing tier and available scaling options. Before registration week, the club can check whether the plan supports the instance count and scaling behavior it needs. If a registration sends a confirmation email, an event-triggered Function could handle that separate background task. [Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) · [App Service plans](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans)

## How traffic reaches an app

A **virtual network (VNet)** defines an IP address space. **Subnets** divide that space into smaller ranges. The sample VNet `10.20.0.0/16` contains two nonoverlapping subnets. Each `/24` contains 256 addresses. Azure reserves five per subnet, leaving 251 for assignment. The optional walkthrough creates those address ranges as empty subnets. [Virtual Network FAQ](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq)

| Subnet | Address range | Intended use in the website design |
| --- | --- | --- |
| `app-subnet` | `10.20.1.0/24` | App Service outbound VNet integration after configuring the required subnet delegation. |
| `private-endpoints-subnet` | `10.20.2.0/24` | A private IP for the Storage private endpoint. |

**DNS** resolves names to IP addresses. **Routes** determine the network path. A **network security group (NSG)** can allow or deny traffic at an associated subnet or network interface based on properties such as source, destination, protocol, and port. A **public endpoint** can be reachable from the internet subject to its access rules. A **private endpoint** gives a supported service a private IP inside a VNet. [Azure Virtual Network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) · [Network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

### Worked example · Follow two HTTPS requests

```text
Visitor ── HTTPS ──> App Service public endpoint
                           │
                           │ Outbound VNet integration through app-subnet
                           ▼
                   Storage private endpoint
                           │
                           ▼
                       Blob Storage
```

1. A visitor opens the website. Public DNS resolves the website name, and the browser sends an HTTPS request to the public App Service endpoint.
2. The app needs a file from Blob Storage. Private DNS resolves the storage hostname to an address in `private-endpoints-subnet`. The app reaches that address using outbound VNet integration. The storage service still checks whether its identity can access the file.
3. For a private-only storage design, configure the account's public network access separately. Adding a private endpoint by itself leaves the public network settings in place. [App Service VNet integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration) · [Private endpoints](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) · [Azure Private DNS](https://learn.microsoft.com/en-us/azure/dns/private-dns-overview)

If visitors can load the page but it cannot retrieve a file, inspect the app-to-storage path. A storage hostname resolving to a public IP from the app points to private DNS or VNet integration configuration. A successful connection followed by a `403` warrants checking the storage error code, network settings, and the application's data role. Module 3 explains those data roles.

## Optional hands-on walkthroughs

- [Create, inspect, and delete an empty resource group](../labs/02-resource-groups.md)
- [Create and inspect a VNet with two subnets](../labs/04-virtual-network.md)

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Resource hierarchy and management scopes | [Azure Resource Manager and management scopes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview) | [Microsoft Learn · Azure architecture and networking](https://www.youtube.com/watch?v=OWmC6K1O6lo) |
| Regions and availability zones | [Azure regions](https://learn.microsoft.com/en-us/azure/reliability/regions-overview) · [Availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) | [Azure regions and region pairs](https://www.youtube.com/watch?v=4RjPOAN54AE) · [Availability zones](https://www.youtube.com/watch?v=h0enGb17lnw) |
| Virtual machines, App Service, containers, and Functions | [Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) | [Core Azure compute resources](https://www.youtube.com/watch?v=yKDSAYDLGrI) |
| Virtual networks, subnets, and traffic rules | [Azure Virtual Network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) · [Network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) | [Core Azure networking resources](https://www.youtube.com/watch?v=aNK0C9Oj2sg) |
| Public and private endpoints, DNS, and app traffic | [Private endpoint overview](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) · [Azure Private DNS](https://learn.microsoft.com/en-us/azure/dns/private-dns-overview) · [App Service VNet integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration) | [Public and private endpoints](https://www.youtube.com/watch?v=bPNkXwRFsek) |

Continue to [Storage, identity, and access](03-storage-and-identity.md).
