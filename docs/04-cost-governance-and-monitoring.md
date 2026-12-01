# Weeks 5–6 · Costs, governance, and monitoring

## Estimate and track costs

For the club website, estimate the App Service plan, instance count, storage usage, and any expected data transfer before deployment. As an illustrative calculation, if a plan cost 10 units per instance-day, running one instance for 29 days and two instances for one day would produce 31 instance-days, or 310 units for compute. Real Azure rates depend on the service, plan, region, and agreement. [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)

After deployment, **Cost Analysis** shows spending grouped by dimensions such as service or resource group. A **budget** can send an alert when actual or forecast spend crosses a threshold. Resources can still accrue charges afterward. Assign a tag such as `purpose=azure-learning` to identify resources in inventories and cost reports where tag data is available. [Microsoft Cost Management budgets](https://learn.microsoft.com/en-us/azure/cost-management/tutorial-acm-create-budgets)

## Apply governance controls

| Tool | What it does | Example |
| --- | --- | --- |
| Azure RBAC | Grants an identity permission to perform actions at a scope. | Give a maintainer access to the club's resource group. |
| Azure Policy | Evaluates resources against rules. Effects can audit or deny changes, depending on the policy. | Deny creation in regions outside an approved list. |
| Resource locks | Protect management operations, such as deletion, even when the caller has management permissions. | Apply a delete lock to a group that should persist. Remove an authorized lab lock before deleting a temporary lab group. |
| Tags | Attach metadata to resources for organization and reporting. | Mark a resource with its purpose or owner team. |

## Trace a problem in Azure

| Signal | Where to look | Worked example |
| --- | --- | --- |
| Slow responses or errors in the app | Azure Monitor metrics and, when configured, Application Insights or Log Analytics | Check whether response times and failed requests rose during registration. |
| A resource was created, changed, or deleted | Azure Activity Log | Find the management operation that changed settings shortly before the errors. |
| An Azure incident may be affecting the workload | Azure Service Health | Check whether a relevant service or region has an incident or planned maintenance. |
| You want recommendations on cost or reliability | Azure Advisor | Review applicable recommendations for your resources. |

Metrics are numerical measurements sampled over time. Logs are records that can contain details about individual events. Alerts can notify you when a metric or log query meets a condition. For a slow website, start with the application's response times and error rates, then correlate the time window with management changes and service incidents. [Microsoft Learn Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/)

## Documentation and videos

| Topic | Microsoft documentation | YouTube |
| --- | --- | --- |
| Cost estimates, Cost Analysis, and budgets | [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) · [Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management/tutorial-acm-create-budgets) | [Azure Cost Management](https://www.youtube.com/watch?v=FoBjC9CAF08) · [Creating Azure Budgets](https://www.youtube.com/watch?v=MRWR_9JMsF4) |
| Policy, resource locks, and tags | [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview) · [Resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources) · [Resource tags](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources) | [AZ-900 course · Azure management and governance](https://www.youtube.com/watch?v=dHdvHqKCPHw) |
| Metrics, logs, and management events | [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview) · [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log) | [Azure Monitor walkthrough](https://www.youtube.com/watch?v=v68jL-l9Fww) |
| Service incidents and recommendations | [Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/overview) · [Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview) | [Azure Monitor, Advisor, and Service Health explained](https://www.youtube.com/watch?v=H3jqS21f3MY) |

Continue to [Infrastructure as code and guided deployment](05-bicep-and-deployment.md).
