

# Service health

Use the service view in Amazon CloudWatch Omni to monitor a service's health. Review its service level objectives (SLOs), alerts, observations, and investigations. Identify operations or dependencies associated with errors, increased latency, or availability problems. Review requests, errors, and request latency for the service and its individual operations. Examine available runtime metrics. Investigate individual traces and spans to narrow down a problem.

## Open a service
<a name="omni-monitor-a-service-open-a-service"></a>

Open a service from the application map or the **Services** list. The service view shows telemetry for the selected time range.

The service header shows the service name, health status, and identifying properties, including the application, AWS account, Region, environment, and cloud provider. Choose **Show all properties** to view additional attributes.

Use the time range selector to choose the period you want to investigate. The request metrics and other time-scoped telemetry reflect that selection. SLO attainment and error budgets use each SLO's configured evaluation window.

## Review service health
<a name="omni-monitor-a-service-review-service-health"></a>

Start with **Service health history** to see how the service's health has changed over time. The colored timeline identifies periods when the service was **Healthy**, **Warning**, or **Critical**, and helps you find when its condition changed.

Omni determines service health from the observed error rate. For example, service health is **Healthy** when the error rate is below 1%, **Warning** when it is at least 1% but below 5%, and **Critical** when it is 5% or higher. When there is insufficient traffic or telemetry to assess health, the service can show a no-data state.

The health summaries provide additional context:

****Operation health****  
Shows how many operations are critical, healthy, or have no data.

****SLOs by status****  
Shows how many reliability objectives are healthy or breaching.

****Alerts by state****  
Shows how many alerts are in a critical or OK state.

****Investigations by status****  
Shows how many investigations are completed, in progress, or failed.

****Observations****  
Highlights related anomalies in service telemetry. An observation can summarize what happened, the affected services, and supporting evidence. If it has an associated investigation, the card can also show investigation findings and suggested mitigation.

Select a segment of an SLO or alert status chart to focus the corresponding list on that status. Review the relevant SLOs, alerts, or investigations to understand which conditions need attention.

## Review SLOs, alerts, and investigations
<a name="omni-monitor-a-service-review-slos-alerts-and-investigations"></a>

### Review service level objectives
<a name="omni-monitor-a-service-review-service-level-objectives"></a>

The **SLOs** section lists the objectives associated with the service. For each SLO, review:

****Name and status****  
The objective and whether it is healthy or breaching.

****Goal****  
The reliability target configured for the objective.

****Attainment****  
Measured performance against the goal during the objective's evaluation window.

****Budget left****  
The remaining error budget before the allowed amount of failure is exhausted.

Use **Search SLOs** to find an objective. Select an SLO to inspect its details. To add an objective for the service, choose **Create SLO**. For details about configuring objectives and evaluation windows, see [Service level objectives (SLOs)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-ServiceLevelObjectives.html).

The following screenshot shows the service view for a service. The **Service health history** timeline shows the service's status over time. The **Operation health**, **SLOs by status**, **Alerts by state**, and **Investigations by status** summaries count and group items by status. The **SLOs**, **Alerts**, and **Investigations** sections list the individual entries to review.

![The service view showing a service's health history timeline, health summaries, and the SLOs, alerts, and investigations.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-service-health-overview.png)


The **Service health history** timeline shows **Healthy**, **Warning**, and **Critical** states over time. The health summaries group items by status. The **SLOs**, **Alerts**, and **Investigations** lists identify the individual SLOs, alerts, and investigations that need review.

### Review alerts
<a name="omni-monitor-a-service-review-alerts"></a>

The **Alerts** section shows alerts associated with the service. Review each alert's name, state, type, notification setting, threshold, last update, and flapping indicator. A critical alert identifies a condition that crossed its configured threshold.

Use **Search alerts** to find an alert. Select an alert to inspect its details in the side panel. Choose **Create alert** to configure another alert.

For more information, see [Alerts](omni-alerts.md).

### Review investigations
<a name="omni-monitor-a-service-review-investigations"></a>

The **Investigations** section shows investigations associated with the service, including their status, trigger, and recent activity. Investigations can start manually or automatically when the relevant integrations and triggers are configured.

An investigation summary can include:

****Summary****  
The issue being investigated and affected services.

****Root cause****  
The cause identified by the investigation, when available.

****Mitigation****  
Suggested steps to address the problem.

Select an investigation to review its details in the side panel. Choose **View all investigations** to explore additional investigations associated with the service. Review the evidence before applying a suggested mitigation.

## Use request metrics to identify affected operations
<a name="omni-monitor-a-service-use-request-metrics-to-identify-affected-operations"></a>

Review the request metrics to see what changed during the selected time range. The **Service Details** page provides three primary metrics:

****Requests****  
Shows request volume. Use it to spot traffic increases, decreases, or unexpected patterns.

****Request latency****  
Shows how long requests take to complete. The P99 statistic is the latency at or below which 99 percent of measured requests completed.

****Errors****  
Shows requests that report errors, which helps you find periods with increased failures.

Where operation-level data is available, the charts also show a separate line for each operation. Compare these lines with the overall service metrics to tell whether a change affects multiple operations or is concentrated in one. For example, if request latency rises while request volume stays steady, compare the operation-level latency lines to find the operation that is slowing down.

From a point on a metric chart, choose **Search for traces** to inspect the traces from that time bucket. To continue the analysis, choose **Open in Explore**. On a latency chart, choose **Search for slow traces** to focus on the slow requests behind the point you chose.

The following screenshot shows the request metrics on the **Service Details** page for an example service. The alerts table and the **Requests**, **Request latency**, and **Errors** charts let you connect an alert to the metric behavior behind it, with a separate line for each operation.

![Alert rows and three request-metric charts, each drawing a separate line for each operation.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-service-alerts-metrics.png)


## Identify affected operations and dependencies
<a name="omni-monitor-a-service-identify-affected-operations-and-dependencies"></a>

Use the **Operations** and **Dependencies** sections together to narrow the source of a problem.

### Examine operations
<a name="omni-monitor-a-service-examine-operations"></a>

The **Operations** table shows the requests that each service operation handled, including request count, errors, and latency.

Use the table to compare operations and find the ones with elevated errors or latency. Search for a particular operation, or sort by the available metrics, to focus on the operations that need attention.

For example, if `GET /api/orders` has a higher error count than the other operations, investigate that operation to learn whether the failures come from the service itself or from a dependency it calls.

### Examine dependencies
<a name="omni-monitor-a-service-examine-dependencies"></a>

The **Dependencies** view shows the selected service's relationships with other services and resources.

Use the available controls to view the following:

****Callers****  
Services that call the selected service.

****Callees****  
Services or resources that the selected service calls.

****All****  
Both incoming and outgoing relationships.

To see these relationships as a dependency graph, switch to **Map view**. The map shows directional connections between the selected service and its callers and dependencies. Use the map to follow requests between services and find dependencies that might contribute to failures or latency.

A relationship alone does not establish the cause of a problem. Continue into traces to examine the request path and the operations involved.

## Investigate traces and spans
<a name="omni-monitor-a-service-investigate-traces-and-spans"></a>

The **Traces** section lets you examine individual requests associated with the selected service.

Choose **Traces** to inspect complete requests, or **Spans** to examine individual operations within those requests.

The table lists traces with errors first and orders them by duration, so you find failed or slow requests first. Change the sort order with the table columns, or use the available search controls to narrow the results. The table shows information such as the timestamp, the trace or span identifier, the root service, the status, the duration, and the environment.

When you investigate errors, examine the status and duration of the relevant traces or spans. A failed span identifies an operation that encountered a problem, but it does not always mean that the complete request failed.

Select a trace to inspect the request in more detail, including its spans and their timing. Use this detail to find where a request failed, where it spent unexpected time, or which downstream operation added the delay.

For more information about tracing, including how to view related logs and service metrics, see [Tracing](omni-application-traces.md).

## Review additional metrics
<a name="omni-monitor-a-service-review-additional-metrics"></a>

Where available, use runtime and other supporting metrics to investigate behavior that might explain a service-level symptom. For example, runtime or infrastructure metrics can provide evidence of resource constraints around a latency increase. The metrics shown depend on the telemetry available for the selected service and its resources.

The following screenshot shows the operations table, the dependency graph, and the traces table for an example service.

![The Service Details page showing the Operations table, the Dependencies map, and the Traces table.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-service-operations-dependencies-traces.png)


## What to watch out for
<a name="omni-monitor-a-service-what-to-watch-out-for"></a>

Keep the following points in mind when you interpret the service data:
+ **Incomplete traces.** A trace ends where instrumentation ends. A call to an uninstrumented service appears as an outgoing span from the caller, with no detail from the receiving service. To extend the trace, instrument the receiving service.
+ **Missing error metrics.** The **Errors** metric can show **Not available** when the telemetry lacks a required dimension. This does not mean that the error count is zero. Fault metrics are unaffected.
+ **Missing operation health data.** A **No data** status is different from **Healthy**. Check whether the operation generated traffic and whether the required telemetry was collected during the selected time range.
+ **Different measurement windows.** An SLO evaluates performance over its configured objective window. Changing the time range on the service page does not change the SLO's configured reliability target or evaluation window.

## Populate request metrics with span metrics
<a name="omni-monitor-a-service-populate-the-request-metrics-with-span-metrics"></a>

Omni derives the request metrics (**Requests**, **Errors**, and **Latency**) from span metrics.

To generate span metrics, configure OpenTelemetry instrumentation and collection for your application. You can send the telemetry with the CloudWatch agent or an existing OpenTelemetry collector.

The CloudWatch plugin for OpenTelemetry is one option for generating span metrics. The plugin requires a metrics exporter alongside the trace exporter.

For instructions on sending telemetry, see [Send telemetry to CloudWatch Omni](omni-send-telemetry.md) and [Send application telemetry](omni-send-application-telemetry.md).

## Where to go next
<a name="omni-monitor-a-service-where-to-go-next"></a>

Use the following resources to continue your work.


| To do this | See | 
| --- | --- | 
| Investigate an individual request and its spans. | [Tracing](omni-application-traces.md) | 
| Explore telemetry with queries. | [Explore and query your telemetry](omni-explore-and-query-your-telemetry.md) | 
| Review or configure service alerts. | [Alerts](omni-alerts.md) | 
| Investigate an incident with an agent. | [Investigations](omni-investigations.md) | 
| Examine service relationships across an application. | [Monitor applications](omni-monitor-applications-with-the-application-map.md) | 