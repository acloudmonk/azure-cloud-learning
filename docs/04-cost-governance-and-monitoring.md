# Module 4 · Costs, governance, and monitoring

In weeks 5–6, the club prepares its website for registration week. In week 5, follow how the club estimates spending and sets rules for its resources. In week 6, see how it investigates a slowdown. The examples use fictional data and are readable without an Azure account.

## Estimate and track costs

Before deployment, estimate the App Service plan, instance count, storage usage, and expected data transfer. The club expects to run one web instance for 29 days and two instances for the busiest day. That gives `29 × 1 + 1 × 2 = 31` instance-days. At a fictional rate of 10 units per instance-day, the compute estimate is 310 units. Storage and data transfer would add their own line items. Use the pricing calculator with the actual region and plan when estimating a real deployment. [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)

### Worked example · Follow a budget alert

The club allocates 400 units per month for its subscription and sets an **actual cost** alert at 80%. The threshold is `400 × 0.8 = 320` units. An actual cost alert uses recorded spending. A **forecast** alert uses projected spending for the budget period and can arrive earlier. The club uses the alert as a prompt to look at usage, since resources keep accruing charges and cost data can arrive after usage occurs. [Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)

In **Cost Analysis**, the club selects the same subscription and date range as the budget, then groups by resource group or service. If the App Service plan accounts for the increase, the maintainer checks when extra instances were running and whether the plan scaled back in after the rush. A tag such as `purpose=azure-learning` can help identify lab resources in inventories and supported cost reports. [Start using Cost Analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis)

## Apply governance controls

| Tool | What it does | Example |
| --- | --- | --- |
| Azure RBAC | Grants an identity permission to perform actions at a scope. | Give a maintainer access to the club's resource group. |
| Azure Policy | Evaluates resources against rules. Effects can audit or deny changes, depending on the policy. | Deny creation in regions outside an approved list. |
| Resource locks | Protect management operations, such as deletion, even when the caller has management permissions. | Apply a delete lock to a group that should persist. Remove an authorized lab lock before deleting a temporary lab group. |
| Tags | Attach metadata to resources for organization and reporting. | Mark a resource with its purpose or owner team. |

### Worked example · Prevent a deployment mistake

The club lets its maintainer deploy to the website resource group through **Azure RBAC**. The subscription also has an **Azure Policy** assignment with the **Deny** effect for unapproved regions. If the maintainer tries to deploy in an unapproved region, the operation can be blocked even though the identity has permission to create resources. An **Audit** effect can record noncompliance while allowing the operation. The club can put a **Delete** lock on a long-lived resource group to protect its resources from accidental management-plane deletion. Blob data operations use their own permissions, as described in [Module 3](03-storage-and-identity.md). [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview) · [Resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)

## Trace a problem in Azure

| Signal | Where to look | Worked example |
| --- | --- | --- |
| Slow responses or errors in the app | Azure Monitor metrics and, when configured, Application Insights or Log Analytics | Check whether response times and failed requests rose during registration. |
| A resource was created, changed, or deleted | Azure Activity Log | Find the management operation that changed settings shortly before the errors. |
| An Azure incident may be affecting the workload | Azure Service Health | Check whether a relevant service or region has an incident or planned maintenance. |
| You want recommendations on cost or reliability | Azure Advisor | Review applicable recommendations for your resources. |

**Metrics** are numerical measurements sampled over time, such as average response time. **Logs** store records with event details, such as a request failure or a configuration change. Azure Monitor can evaluate alert conditions, and an **action group** can define how to notify someone when an alert fires. The Activity Log covers management events. Application Insights can show application requests and dependencies when configured. [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview) · [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log)

### Worked example · Trace a slowdown during registration

At 10:05 UTC, students report slow registration pages. The club uses the same time window and time zone for each signal it compares.

1. In **Azure Monitor**, the maintainer sees requests rise at 10:00, followed by higher response times and HTTP 5xx errors. This tells them when the problem started and how it affected users.
2. In the **Activity Log**, the maintainer sees an App Service configuration update at 09:58. The timing makes the update worth investigating. When Application Insights is configured, dependency timings can help narrow the issue to the app or a service it calls.
3. In **Service Health**, the maintainer sees no reported incident for the relevant service and region. They focus on the application and the recent change, then use the same metrics to verify whether service improves. **Azure Advisor** can suggest improvements after the incident, such as changes for cost or reliability. [App Service metrics reference](https://learn.microsoft.com/en-us/azure/app-service/monitor-app-service-reference) · [Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/overview) · [Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)

The [optional walkthrough](../labs/05-cost-and-monitoring.md) follows an example budget and incident from first signal to next action. It includes an optional read-only portal tour.

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Cost estimates, Cost Analysis, and budgets | [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) · [Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management/tutorial-acm-create-budgets) | [Azure Cost Management](https://www.youtube.com/watch?v=FoBjC9CAF08) · [Creating Azure Budgets](https://www.youtube.com/watch?v=MRWR_9JMsF4) |
| Policy, resource locks, and tags | [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview) · [Resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources) · [Resource tags](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources) | [AZ-900 course · Azure management and governance](https://www.youtube.com/watch?v=dHdvHqKCPHw) · [Anatomy of Azure Policy](https://www.youtube.com/watch?v=4wGns611G4w) |
| Metrics, logs, and management events | [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview) · [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log) | [Azure Monitor walkthrough](https://www.youtube.com/watch?v=v68jL-l9Fww) |
| Service incidents and recommendations | [Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/overview) · [Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview) | [Azure Monitor, Advisor, and Service Health explained](https://www.youtube.com/watch?v=H3jqS21f3MY) |

Continue to [Infrastructure as code and guided deployment](05-bicep-and-deployment.md).
