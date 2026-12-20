

# Monitor requests through a Bedrock gateway

When an application reports failed requests, first check whether traffic reached the gateway and whether its policy refused any requests.

1. Open CloudWatch in the gateway owner's account and Region. Under **Metrics**, select the `AWS/Bedrock` namespace and find your gateway under **By GatewayId**.

1. Graph `GatewayRequests` and `GatewayRefusals` for that gateway. Use the **Sum** statistic and the same time period for both. If refusals increased, inspect the `RefusalReason` dimension. For example, `gateway_spending_limit_exceeded` means a gateway spending limit blocked a request. See [CloudWatch metrics](gateway-monitoring.md#gateway-monitoring-metrics).

If callers report failures while policy refusals stay flat, inspect the HTTP status and error body from a failed request. A caller's IAM permissions can cause a `403 access_denied` without increasing `GatewayRefusals`. If gateway request logging was enabled, check the request record for its refusal code. For log setup and record fields, see [Configure gateway request logging](gateway-monitoring-logs.md).

If failures started after a configuration change, look for `UpdateGateway` management events in AWS CloudTrail around that time to identify who changed the gateway. See [CloudTrail](gateway-monitoring.md#gateway-monitoring-cloudtrail).