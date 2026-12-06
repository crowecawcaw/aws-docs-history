

# Timeouts and error handling best practices

This section explains what RTB Fabric timeout and error responses mean, and how to tell whether a failure came from RTB Fabric or from your bidder.

## Request timeout
<a name="best-practices-timeouts-errors-timeout"></a>

RTB Fabric waits up to 1.5 seconds for a responder to answer a forwarded request. Use the following guidelines:
+ Design bidders and partner integrations for this deadline.
+ If your integration needs a different timeout, contact your account team before you design around it. Ask how AWS applies the setting to your links, and whether it persists through link updates.

## Interpreting responses
<a name="best-practices-timeouts-errors-interpreting"></a>

The following table describes common responses, what they mean, and where to investigate.


| Response | Meaning | Where to look | 
| --- | --- | --- | 
| HTTP 408 | The responder didn't answer within the 1.5-second deadline, or the requester's request body didn't arrive within the deadline. | Bidder latency, capacity, and distribution across targets and Availability Zones. If request bodies arrive slowly, the requester's client and network path. | 
| HTTP 503 with x-amz-response-source: RTBFabric | RTB Fabric couldn't forward the request. Causes include no healthy targets, a destination name that doesn't resolve, and a connection failure to the destination. | Target discovery (target-ip-count), responder DNS, security groups, and the destination endpoint | 
| Any status with x-amz-response-source: Responder | Your bidder generated the response, and RTB Fabric passed it through. | Your bidder's logs | 
| Connection refused, reset, or TLS failure before any HTTP response | The connection failed before RTB Fabric processed a request. RTB Fabric metrics don't count these failures. | Client connection pooling, DNS spread, and reconnection rate, as described in [Connection management best practices](best-practices-connections.md) | 

Keep these points in mind when you read RTB Fabric metrics:
+ When `forwarding-latency` stays at about 1.5 seconds, it reports the deadline, not your bidder's actual response time.
+ If upstream callers abandon requests before RTB Fabric responds, the timeout count is lower than the actual impact. Compare it against partner-side callout volume.
+ Original callers cancel many requests before the deadline. Expect cancellations to outnumber timeouts on your bidders.

## Information to collect during an incident
<a name="best-practices-timeouts-errors-incident"></a>

When you contact AWS Support about bid traffic, include the following information:
+ Your AWS account ID and the AWS Region
+ Gateway IDs (`rtb-gw-...`) and link IDs (`link-...`)
+ The start time in UTC, and whether the issue is ongoing
+ Impact, including the percentage of traffic affected and the bid-request transactions per second (TPS) on the affected links
+ The status code breakdown from the `request-status-count` metric, using the Sum statistic, and the `x-amz-response-source` values that you observe
+ Client-side connection errors and TLS failure counts, if you have them

For production impact, open the case at a high severity, so that it reaches on-call engineers outside business hours. You can ask AWS Support for gateway-side TLS handshake failure and connection reset counts for the affected window.