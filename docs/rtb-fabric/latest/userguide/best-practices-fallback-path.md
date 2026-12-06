

# Creating a fallback path that bypasses RTB Fabric

A fallback path is optional. Some customers are more comfortable onboarding with a fallback path that sends bid traffic around RTB Fabric during testing and the first weeks of a migration. A fallback path gives them a way to move traffic back to their existing path without a code deployment.

This section summarizes how responders and requesters can build a fallback path. For responders, the existing endpoint can be a Network Load Balancer (NLB) or Application Load Balancer (ALB), or a load balancer or other HTTPS endpoint outside AWS, such as in your data center or with another cloud provider.

## When to use a fallback path
<a name="best-practices-fallback-path-when-to-use"></a>

Use a fallback path when any of the following apply:
+ You are running a proof of concept or a staged migration, and you want to keep your existing path available while you validate RTB Fabric.
+ Your change management process requires a rollback option that doesn't need a code deployment.
+ You want to compare latency, fill rate, and win rate between RTB Fabric and your existing path on live traffic.

When your RTB Fabric deployment runs across multiple Availability Zones and has carried your peak traffic stably, you can retire the fallback path or keep it as a cold standby. For more information about multi-AZ deployments, see [Resilience best practices](best-practices-resilience.md).

## How the fallback path works
<a name="best-practices-fallback-path-how-it-works"></a>

The fallback mechanism depends on your role. The following table compares the two approaches.


| Role | Traffic you control | Fallback mechanism | Rollback speed | 
| --- | --- | --- | --- | 
| Responder (DSP or bidder) that receives traffic through an inbound external link with a custom domain | The DNS name that your partners send bid requests to (for example, bid.example.com) | Route 53 weighted records. One record points at the RTB Fabric gateway endpoint, and one points at your existing endpoint. | The record TTL plus partner resolver caching determine rollback speed. With a 60-second TTL, rollback typically takes 1–3 minutes. | 
| Requester (SSP or exchange) that sends traffic through a requester gateway link or an outbound external link | The HTTP client or proxy in your VPC that sends bid requests | A weighted split in the client or in a local proxy (Envoy, NGINX, or HAProxy), with outlier detection | Seconds. The change applies to the next request. | 

**Note**  
RTB Fabric link endpoints on requester gateways are reachable only from within your VPC, and their TLS certificates cover RTB Fabric hostnames, not your own domains. For this reason, requester fallback uses a client-side or proxy-side split rather than a DNS alias.

## Building a fallback path
<a name="best-practices-fallback-path-summary"></a>

At a high level, a fallback path works as follows:
+ **Responders** – Use Amazon Route 53 weighted records on the custom domain that your partners call. One record points at the RTB Fabric gateway endpoint, and one points at your existing endpoint. Lower the record TTL before you start, attach a health check to each record, and shift traffic in stages by changing the weights. To roll back, set the RTB Fabric weight to 0.
+ **Requesters** – Split traffic between the RTB Fabric link endpoint and your existing path in your bid client or a local proxy, such as Envoy, NGINX, or HAProxy. Shift traffic by changing the weights, and move traffic off a path automatically when its error rate or latency crosses a threshold that you define.
+ **Both** – Keep the existing path ready to carry traffic, define rollback criteria in advance, and monitor both paths. Before you move traffic back onto RTB Fabric, follow [Onboarding and traffic ramp best practices](best-practices-traffic-ramp.md).

For help planning a fallback path, contact your account team.