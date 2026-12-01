# Week 1 · Cloud concepts

Cloud computing gives you access to computing services on demand. In Azure, you can provision a server, deploy an application, or store files without buying the physical infrastructure first. A **workload** is the application or process you are running and the resources it depends on.

## Public, private, and hybrid cloud

| Model | What it means | Example |
| --- | --- | --- |
| Public cloud | A provider operates infrastructure and offers services to multiple customers, with logical isolation between them. | A club deploys its website to Azure App Service. |
| Private cloud | Cloud infrastructure is dedicated to one organization, whether operated on-site or by a provider. | A university offers self-service virtual machines on dedicated infrastructure. |
| Hybrid cloud | A private environment and public cloud work together. | A university keeps records in its own environment and runs a web application in Azure that reads them through a private connection. |

## IaaS, PaaS, and SaaS

| Model | What you get | What you manage | Example |
| --- | --- | --- | --- |
| Infrastructure as a service (IaaS) | Virtualized compute, networking, and storage | The guest operating system, its patches, your application, and its configuration | Azure Virtual Machines |
| Platform as a service (PaaS) | A managed platform for your application | Your code, dependencies, configuration, data, and access | Azure App Service |
| Software as a service (SaaS) | A ready-to-use application | Users, permissions, data, and the settings exposed by the service | Microsoft 365 |

**Shared responsibility** describes which parts Microsoft operates and which parts you control. Microsoft manages the physical infrastructure in all three public cloud service models. You still control your data and identities. More managed services shift work such as guest operating system maintenance to the provider. [Microsoft Learn shared responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)

## Worked example · A student club website

A club has one developer and expects a traffic spike during registration week. For a custom website that fits a supported runtime, Azure App Service is a reasonable choice. Microsoft operates the underlying platform and operating system. The club deploys the site, updates application dependencies, and limits who can administer it. A VM would give the club control over custom operating system packages and add the work of maintaining that operating system. If a ready-made service already met the club's needs, SaaS could remove the need to deploy custom code.

**Scaling up** means giving an instance more resources. **Scaling out** means adding instances. The club could scale out to serve more registration requests and scale back in afterward. That adjustment to changing demand is **elasticity**. **Availability** is about keeping the service reachable when something fails. Multiple instances can help the site keep serving traffic if an instance fails, provided the application and its dependencies support that design. [Azure App Service reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service)

## How cloud charges work

Azure charges according to the selected service and plan. A storage account can meter data stored, operations, and data transfer. A dedicated App Service plan can charge for provisioned instances even during quiet hours. In the club example, adding instances for registration can increase the hosting bill. Scaling in afterward reduces the number of billed instances. **Serverless** services such as Azure Functions can run code in response to events on managed infrastructure. Billing and scaling depend on the hosting plan. [App Service hosting plans](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans) · [Microsoft Learn cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/)

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Cloud models, shared responsibility, and consumption pricing | [Describe cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/) · [Shared responsibility in Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) | [Describe cloud computing](https://www.youtube.com/watch?v=eyARz0pXhPs) |
| IaaS, PaaS, and SaaS | [Describe cloud service types](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/) | [AZ-900 course · Cloud fundamentals](https://www.youtube.com/watch?v=lVccy2Nw70M) |
| Scaling, elasticity, and availability | [Describe the benefits of using cloud services](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/) | [Benefits of high availability and scalability in the cloud](https://www.youtube.com/watch?v=JRbhGzGzoOA) |

Continue to [Azure architecture, compute, and networking](../docs/02-azure-architecture.md).
