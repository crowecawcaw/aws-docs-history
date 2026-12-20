

# Monitor and troubleshoot

When a caller reports a failure, collect the HTTP status, response body, `x-amzn-requestid`, and any `x-amzn-gateway-*` headers from the same request. For example, HTTP 429 can mean a gateway spending limit was reached or a model provider throttled the request. The next step depends on which component returned it.


**Investigate a failed inference request**  

| What you see | Where to look next | 
| --- | --- | 
| x-amzn-gateway-refusal contains gateway\_spending\_limit\_exceeded | Read the limit name and reset time in the response. Check the policy's grouping to see which other callers share the exhausted balance. | 
| x-amzn-gateway-arn is present and the refusal header is absent | The gateway governed the request. Read the API error body for details such as an unsupported model and API combination or a provider throttle. | 
| The response has no gateway headers | Check the host, Region, and /gateway/<gatewayId>/ path. A request can fail before the gateway is resolved. | 

To find out how many callers are affected, start with `GatewayRequests` and `GatewayRefusals` in CloudWatch. The latter counts refusals caused by gateway policy. If gateway request logging is enabled, inspect individual records for the caller, requested model, and limit. If failures began after a policy change, use AWS CloudTrail to identify who activated the version and when.

**Topics**
+ [Monitor a gateway](gateway-monitoring.md)
+ [Configure gateway request logging](gateway-monitoring-logs.md)
+ [Troubleshoot gateway errors](gateway-troubleshooting.md)