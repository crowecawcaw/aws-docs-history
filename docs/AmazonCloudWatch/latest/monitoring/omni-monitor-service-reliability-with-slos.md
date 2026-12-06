

# Service Level Objectives (SLOs)

Use Service Level Objectives (SLOs) in CloudWatch Omni to set reliability goals for your services and operations, monitor whether they are meeting those goals over time, and investigate problems that affect your customers. For example, you might require 99.9% of checkout requests to succeed over a rolling 28-day window. Omni uses your existing telemetry to measure performance against this goal and track how much failure your service can tolerate. You can create SLOs using standard or custom measurements, configure [alerts](omni-alerts.md) for error-budget consumption and burn rate, and investigate reliability issues using related service telemetry.

## Find SLOs that need your attention
<a name="omni-monitor-service-reliability-with-slos-find-slos"></a>

Open **SLOs** from the Omni homepage, or use the `/slo list` command in Omni AI, to review reliability across your services. The SLO list shows each SLO's name, status, associated service, reliability goal, attainment, and remaining error budget. The summary at the top of the page helps you identify:
+ **Breaching**: SLOs that have exhausted their error budget.
+ **At risk**: SLOs that have reached their configured error-budget warning threshold. By default, an SLO becomes at risk when 50% of its error budget has been consumed. You can change or disable this threshold under **Advanced settings**. If you disable the warning, the SLO moves directly from **Healthy** to **Breaching** when its error budget is exhausted.
+ **No data**: SLOs that cannot currently be evaluated using the available measurements.
+ **Services without SLOs**: Services that do not have an associated SLO.

Select a summary to focus on the corresponding SLOs. You can also search for an SLO by name using **Search SLOs**, or filter and sort the list by status, service, environment, or error-budget consumption. For example, select **Breaching** to find SLOs that have missed their goals. Compare their attainment and remaining error budgets to decide which issue to investigate, then select an SLO to open its details. You can also use Omni AI commands to manage SLOs:
+ `/slo new` – Create an SLO.
+ `/slo open {{name}}` – Open an existing SLO.
+ `/slo edit {{name}}` – Edit an existing SLO.

Replace {{name}} with the SLO name.

The following screenshot shows the SLO list. The status summary at the top groups SLOs by state. You can see how many are breaching, at risk, healthy, or without data, how those SLOs are distributed across scopes, and how much error budget they have consumed. The table below the summary lists each SLO with its service, reliability goal, attainment, remaining error budget, and burn rate. Use the table to compare SLOs and decide which one to investigate.

![The CloudWatch Omni SLO list, showing the status summary and a table of SLOs.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-slo-list.png)


## Understand what an SLO measures
<a name="omni-monitor-service-reliability-with-slos-understand-what-an-slo-measures"></a>

An SLO defines how reliably your service should perform over a specified period. Each SLO has three essential parts.
+ *Measurement (SLI)*: A *Service Level Indicator (SLI)* determines whether the measured performance meets a condition. For example, an SLI can measure successful requests or request latency.
+ *Reliability goal*: The percentage of eligible requests or measurement periods that must meet the condition, such as 99.9%.
+ *Measurement window*: The period over which Omni evaluates the goal, such as a rolling 28-day window.

When creating an SLO, choose one of the following measurements from the **SLI** menu:
+ **Latency**: Measures how long requests take to complete. Use this to track response times for services or operations.
+ **Availability**: Measures the share of requests that return successful responses. Use this to track how consistently requests succeed.
+ **Custom query**: Measures reliability using a query you define with Prometheus Query Language (PromQL), a query language for metrics. Use this when the standard Latency or Availability options do not cover your reliability goal.

## Understand request-based and period-based SLOs
<a name="omni-monitor-service-reliability-with-slos-request-based-and-period-based"></a>

Omni supports two ways to measure reliability: by requests or by time periods.
+ *Request-based SLOs*: Measure the share of eligible requests that meet a condition. For example, "99.9% of checkout requests must succeed over 28 days." Omni compares successful requests with the total number of eligible requests.
+ *Period-based SLOs*: Divide the measurement window into shorter periods and check whether each period meets a condition. For example, "During 99% of 1-minute periods over 28 days, checkout latency must remain within the configured limit." Omni counts each period as meeting or missing the condition.

Use request-based SLOs when you want to measure the reliability of individual requests. Use period-based SLOs when you want to measure how consistently a performance condition is met over time.

## Create an SLO
<a name="omni-monitor-service-reliability-with-slos-create-an-slo"></a>

Use **Create SLO** to define a reliability goal for a service or operation, or to create an SLO using a custom metric query.

1. **Select a service:** Open the **Service** dropdown and search for the service you want to monitor. The list includes identifying information to help you distinguish services with similar names.

1. **Choose an operation:** Use the **Operation** dropdown to select a specific operation, or leave **All operations** selected to measure the service across its operations. For example, you can monitor checkout availability for the entire service or only the `POST /checkout` operation.

1. **Choose an SLI:** Select **Latency**, **Availability**, or **Custom query** from the **SLI** dropdown. Omni generates the measurement definition for Latency and Availability. Choose Custom query to use your own PromQL expression, apply specific filters, or define the good and total measurements.

1. **Name your SLO:** In **Details**, enter an SLO name and, optionally, a description. Use a name that identifies the service and reliability goal, such as `checkout-availability`.

1. **Set the objective:** Review the objective shown under **Set the objective**. For example, "99% of 1-minute periods over the rolling 28 days." Expand **Advanced settings** to configure the performance threshold, reliability target, measurement method, or time window.

1. **Review the query and preview:** Omni displays the query used to calculate the SLO. For standard measurements, it generates the query from the selected service, operation, and SLI. Use the query builder to inspect or change the measurement.

   The preview shows how the SLO would have performed using available historical metrics. For example, if the target is 99% of 1-minute periods, the preview might show that 99.952% of periods were good. Review the chart and measurement threshold to determine whether the configuration meets your requirements.

   If the query is invalid or the required data is unavailable, correct the measurement before continuing.

After you complete these steps, the new SLO appears in the SLO list with its configured reliability goal, and Omni begins measuring attainment against that goal.

## Configure SLO alerts
<a name="omni-monitor-service-reliability-with-slos-configure-slo-alerts"></a>

An SLO measures reliability. An alert changes state when a configured condition is met and can send notifications to the destinations you choose.

During SLO creation, select **Add alert**, and then choose one of the following conditions:
+ **Error budget consumed**: Monitors how much of the SLO's allowed error budget has been spent during its measurement window.
+ **Burn rate**: Monitors how quickly the SLO is consuming its error budget.

### Configure an error-budget alert
<a name="omni-monitor-service-reliability-with-slos-configure-error-budget-alert"></a>

Choose **Error budget consumed** to display the budget-consumption chart and configure the warning and critical thresholds.

For example, you can set a warning when 75% of the error budget has been consumed and a critical alert when 100% has been consumed. These thresholds represent consumed budget, not remaining budget.

Review the evaluation period, enter an alert name, and configure the available access settings.

### Configure a burn-rate alert
<a name="omni-monitor-service-reliability-with-slos-configure-burn-rate-alert"></a>

In the alert configuration, choose **Burn rate** to receive an alert when an SLO consumes its error budget faster than expected.

You can use a single observation window or a longer window paired with a shorter one. With two windows, the alert fires only when the burn rate exceeds the configured threshold in both windows. This helps detect problems that have continued over time and are still occurring.

Recommended window pairs include 1 hour and 5 minutes, 6 hours and 30 minutes, 1 day and 1 hour, or 3 days and 6 hours.

When you add a burn-rate alert during SLO creation, Omni initially suggests a 1-hour window. Review the condition and adjust the windows or thresholds as needed.

### Add notifications
<a name="omni-monitor-service-reliability-with-slos-add-notifications"></a>

Choose **Add notifications** to specify where the alert should send notifications. Supported destinations include Slack, PagerDuty, and Amazon SNS.

An alert without notification rules still changes state when its condition is met, but it does not send a notification.

After configuring the alert condition and notification rules, add the alert to the SLO creation flow. You can also create an SLO without alerts and configure them later.

## Review SLO health and reliability history
<a name="omni-monitor-service-reliability-with-slos-review-slo-health"></a>

After creating an SLO, review its attainment, error budget, and burn rate to understand whether the service is meeting its reliability goal and whether it needs attention. *Attainment* is the percentage of eligible requests or measurement periods that meet the SLO condition. For example, if 99,950 out of 100,000 eligible requests succeed, attainment is 99.95%. This meets an availability SLO with a 99.9% target. *Error budget* is the amount of failure allowed by the SLO target. A request-based SLO with a 99.9% target allows up to 0.1% of eligible requests to fail while still meeting its objective. As failures occur, the budget is consumed. The **Budget left** column shows how much of this allowance remains. *Burn rate* shows how quickly the SLO is consuming its error budget. A burn rate of 1× represents consumption at the rate allowed by the objective. A rate of 2× means the SLO is consuming the budget twice as quickly. Review these measurements together. Remaining error budget shows how much failure the service can still tolerate. Burn rate helps identify when that allowance is being consumed unusually quickly, even before the service exhausts the budget.

## Investigate an SLO issue
<a name="omni-monitor-service-reliability-with-slos-investigate-an-slo-issue"></a>

When an SLO is breaching or consuming its error budget quickly, identify the affected service and review when the problem occurred. For example, checkout availability might decline because requests to a downstream payment service are failing. Use the SLO's status and related telemetry to investigate the affected requests, operations, and dependencies.

### Inspect the affected service
<a name="omni-monitor-service-reliability-with-slos-inspect-the-affected-service"></a>

You can find SLO status in the places where you already monitor services:
+ **Services list**: Use the **SLO status** column or the **Services by SLO status** summary to find affected services. For example, a service might show "2 of 3 breaching." You can also create an SLO for a service that does not have one.
+ **Service details**: Use **SLO status** and **Operations by SLO status** to identify affected reliability goals and operations.
+ **Application map**: Find services with breaching or at-risk SLOs using their SLO status indicators. Select an indicator to open the associated SLO.

From the affected service, review request activity, latency, errors, and related service calls to identify where the problem occurred.

### Inspect related traces
<a name="omni-monitor-service-reliability-with-slos-inspect-related-traces"></a>

Use trace investigation to inspect slow or failed requests during the affected time range. Traces show how requests move through services. Review the operations involved and the trace timeline to identify where errors or delays occurred.

### Investigate with Omni AI or DevOps Agent
<a name="omni-monitor-service-reliability-with-slos-investigate-with-omni-ai"></a>

Use Omni AI or DevOps Agent to investigate an SLO issue. For example, you can ask why checkout availability is falling or why a latency SLO is breaching. Review the investigation findings and supporting telemetry to decide what to examine or change next. You can find manually started and automatically triggered investigations associated with the service on its details page.

The following screenshot shows an Omni AI investigation. The status summary identifies which SLOs need attention, the investigation details report the findings for the flagged SLO and its attainment against the reliability goal, and the time-series graph plots that attainment against the goal and at-risk thresholds over time. Read together, the summary points to the SLO under investigation, the details explain why it is at risk, and the graph shows how its attainment has trended toward those thresholds.

![An Omni AI SLO investigation, showing the status summary, investigation details, and an attainment graph.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-slo-investigation.png)
