# Optional walkthrough · Follow a budget alert and investigate a slowdown

Allow about 20 minutes. The two examples use fictional costs and telemetry and need no Azure subscription. [Module 4](../docs/04-cost-governance-and-monitoring.md) explains each tool used below.

## Read the cost alert

The club received an actual cost alert after spending crossed 320 units on a 400-unit monthly budget. Its cost report covers the same subscription and month as the alert.

| Service in Cost Analysis | Recorded spend |
| --- | --- |
| App Service plan | 310 units |
| Storage | 12 units |
| Data transfer | 6 units |
| **Total** | **328 units** |

The total is 82% of the monthly budget. App Service is the largest line item, so the maintainer opens the daily cost view and checks the plan's instance counts around the busiest day. If the plan stayed scaled out, the maintainer can evaluate whether reducing the instance count would still handle current traffic. Cost data may lag, so the maintainer checks it again after the next update. [Cost Analysis quickstart](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis) · [Azure Cost Management on YouTube](https://www.youtube.com/watch?v=FoBjC9CAF08)

## Compare signals from the same time window

These records describe the club's registration site. Each timestamp is UTC.

| Time | Source | Observation |
| --- | --- | --- |
| 09:58 | Activity Log | An App Service configuration update succeeds. |
| 10:00 | Azure Monitor metrics | Requests climb from 120 to 360 per minute. |
| 10:05 | Azure Monitor metrics | Average response time goes from 250 ms to 1.8 s, and HTTP 5xx errors begin. |
| 10:10 | Azure Service Health | No active issue is shown for the app's Azure service and region. |

The two strongest leads are the traffic spike and the configuration update. The maintainer reviews the update and checks whether latency increased in a dependency or within the app, using Application Insights if it is configured. The timing alone leaves the cause open. After any fix, the maintainer compares response time and errors against the earlier baseline at similar traffic levels. [Metrics Explorer](https://learn.microsoft.com/en-us/azure/azure-monitor/metrics/analyze-metrics) · [Azure Monitor walkthrough on YouTube](https://www.youtube.com/watch?v=v68jL-l9Fww)

## Optional · Open the corresponding views in Azure

If you already have an authorized learning subscription with suitable read permissions, open these views for resources you already have. The walkthrough requires no deployments or settings changes.

1. Open **Cost Management → Cost analysis**. Select the learning subscription, use the current month, and group by service. A new subscription can have little or no cost data.
2. Open **Monitor → Activity Log**. Select the same subscription and a date range that includes an earlier lab deployment. If you deleted a previous lab group, look for its operations from the subscription view.
3. If a resource already has metrics, open **Monitor → Metrics**, choose that resource as the scope, and select an available metric. Open **Service Health** for Azure service notifications relevant to the subscription.

Keep real cost exports, raw logs, account identifiers, and screenshots with personal or subscription details out of the repository. [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log) · [Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/overview)
