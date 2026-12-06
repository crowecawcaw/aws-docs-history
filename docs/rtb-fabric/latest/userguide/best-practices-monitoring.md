

# Monitoring best practices

RTB Fabric publishes metrics to Amazon CloudWatch in the `AWS/RTBFabric` namespace. You can monitor the latency and errors of your RTB Fabric traffic in CloudWatch, by gateway and by link. Set CloudWatch alarms that are appropriate for your traffic, your partners, and your latency requirements.

This section lists recommended starting points for alarms, shows how to read the metrics correctly, and describes what to monitor in your own infrastructure.

## Use the Sum statistic for count metrics
<a name="best-practices-monitoring-sum"></a>

RTB Fabric publishes several data points per minute for each count metric. Always use the **Sum** statistic for these metrics:
+ `total-request-count`
+ `success-request-count`
+ `failure-request-count`
+ `request-status-count`

Average or Maximum undercounts traffic. To get transactions per second (TPS), divide the one-minute Sum by 60.

## Recommended alarms
<a name="best-practices-monitoring-alarms"></a>

The following table lists recommended starting points for alarms in a production deployment. Adjust the thresholds to match your own traffic baseline and your partners' requirements.


| Alarm | Metric and statistic | Dimensions | Suggested condition | 
| --- | --- | --- | --- | 
| Traffic approaching quota | total-request-count, Sum, 1 minute | Gateway, Link | Greater than 80% of the link's approved TPS × 60, for 3 of 5 data points | 
| Traffic drop | total-request-count, Sum, 1 minute | Gateway, Link | Use anomaly detection, or alarm on a value less than 50% of the value at the same time in the previous week | 
| Timeout rate | request-status-count, Sum | Link, HttpStatusCode = 408 Request Timeout | Greater than 1% of total-request-count, using metric math, for 3 of 5 data points | 
| Server error rate | request-status-count, Sum | Link, HttpStatusCode = 503 Service Unavailable (and other 5xx values) | Greater than 1% of total-request-count, for 3 of 5 data points | 
| Latency approaching deadline | forwarding-latency, Maximum | Link, Statistic = P99 | Greater than 1,000,000 microseconds (1 second) for 3 of 5 data points | 
| Target loss (responders) | target-ip-count, Average, 1 minute | Gateway | Less than the minimum number of targets that can serve your peak | 
| Unhealthy targets (responders, health checks enabled) | target-ip-count minus healthy-target-ip-count, using metric math | Gateway | Greater than 0 for 5 minutes. RTB Fabric emits healthy-target-ip-count only when health checks are enabled on Auto Scaling group managed endpoints. | 
| Unmatched traffic | request-status-count or the Unmatched link value | Gateway | Greater than 0, if you expect all traffic to match a link | 

Keep the following in mind when you create these alarms:
+ The values of the `HttpStatusCode` dimension include the reason phrase, such as `200 OK`, `408 Request Timeout`, and `503 Service Unavailable`. Use the full value when you create an alarm. An alarm on a bare number, such as `408`, receives no data.
+ RTB Fabric publishes latency percentiles as separate metrics, which you select with the `Statistic` dimension (`P90`, `P95`, or `P99`). The values are in microseconds. Don't apply a CloudWatch percentile statistic to these metrics.
+ Tune thresholds to your own baseline. A link that carries only health check traffic needs absolute thresholds, not percentages.
+ Add CloudWatch anomaly detection on your total TPS to catch changes that static thresholds miss.

For information about setting up alarms and dashboards, see [Creating CloudWatch alarms for RTB Fabric](monitoring-cloudwatch-alarms.md) and [Creating CloudWatch dashboards for RTB Fabric](monitoring-cloudwatch-dashboards.md).

## Monitor what RTB Fabric metrics don't cover
<a name="best-practices-monitoring-gaps"></a>

RTB Fabric metrics begin at the HTTP layer. Failures that happen before an HTTP response exists don't appear in `AWS/RTBFabric`. These include refused connections, TCP resets, and TLS handshake failures. The following table lists what to monitor in your own infrastructure.


| Where | What to monitor | 
| --- | --- | 
| Requester clients | Connection errors and refusals, TLS handshake failures, new connections per second, requests per connection, and DNS lookup failures | 
| Responder bidders | Requests per target, per Availability Zone, for requests that carry the x-amz-rtb-link-id header; p99 latency; CLOSE\_WAIT sockets; file-descriptor usage; accept-queue overflows; and CPU throttling | 
| Partners | Partner callout volume and throttling signals. A drop in partner callouts can be the first sign of trouble. | 
| Fallback path | Traffic share and health of each path, if you use a fallback path | 

During an incident, you can ask AWS Support for gateway-side TLS failure and connection reset counts.