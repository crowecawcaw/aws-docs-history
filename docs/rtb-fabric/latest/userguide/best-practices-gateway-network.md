

# Gateway and network configuration best practices

This section covers configuration choices that are difficult to change later. These include gateway composition, subnets, ports, and payloads.

## Plan gateway composition
<a name="best-practices-gateway-network-composition"></a>

A gateway carries the traffic for all of its links. RTB Fabric provides some isolation between the links on a gateway, such as a separate TPS quota for each link. However, links on the same gateway share the gateway's capacity. A traffic surge, a retry storm, or a slow destination on one link can consume capacity that the other links on the gateway need, and starve them.

Use the following guidelines to decide which links share a gateway:
+ **Isolate high-volume and critical links** – Put links that carry very high transactions per second (TPS), or partners whose traffic you can't afford to disrupt, on separate gateways.
+ **Group links with similar traffic** – Links with similar volume, payload size, and latency profiles share a gateway more predictably than a mix of very large and very small links.
+ **Spread partners across gateways** – Spreading partners across more than one gateway limits the effect of a problem on any single gateway. For quotas that apply to the number of gateways, see [Scale out across gateways](best-practices-quotas.md#best-practices-quotas-scale-out).

### Give each partner its own hostname (responders)
<a name="best-practices-gateway-network-partner-hostnames"></a>

If you're a responder, give each partner a separate hostname where possible, instead of one hostname that all partners share. For example, give one partner `dsp-1.provider.com` and another partner `dsp-2.provider.com`. Create each hostname as a CNAME record that points to an RTB Fabric gateway endpoint. Then use [Configuring routing rules](configure-routing-rule.md) to send each hostname to its own inbound external link. A wildcard certificate, such as `*.provider.com`, covers all of the partner hostnames.

The following table shows an example layout.


| Partner | Hostname that you give the partner | CNAME target | Link | 
| --- | --- | --- | --- | 
| Partner A | dsp-1.provider.com | Gateway 1 endpoint | Link for partner A | 
| Partner B | dsp-2.provider.com | Gateway 1 endpoint | Link for partner B | 
| Partner C (high volume) | dsp-3.provider.com | Gateway 2 endpoint | Link for partner C | 

Separate hostnames give you the following benefits:
+ Each partner's traffic arrives on its own link, so you can monitor, limit, and troubleshoot each partner separately.
+ You can move a partner to a different gateway by changing only that partner's CNAME record. The partner doesn't need to change anything.
+ You can ramp, roll back, or fail over one partner at a time, for example with [Creating a fallback path that bypasses RTB Fabric](best-practices-fallback-path.md).

### Client-to-server traffic
<a name="best-practices-gateway-network-separate-c2s"></a>

RTB Fabric is designed for persistent server-to-server connections between bidding partners. Client-to-server traffic, such as requests from browsers, mobile SDKs, and header-bidding clients, isn't a supported use case. This traffic uses thousands of short-lived connections and DNS resolvers that you don't control, and it can affect the server-to-server traffic on the same gateway.

## Size and dedicate gateway subnets
<a name="best-practices-gateway-network-subnets"></a>

Gateways create network interfaces in your subnets, and the number of interfaces grows as the gateway scales. Use the following guidelines:
+ Provide at least 200 free IPv4 addresses in each subnet for each gateway. Leave room to grow beyond your initial traffic. Each gateway starts with about 10 network interfaces and adds more as it scales.
+ Use a subnet CIDR block that is larger than the 200-address minimum. The following table shows common sizes. AWS reserves 5 addresses in every subnet.


<table>
<thead>
  <tr><th>CIDR block</th><th>Usable IPv4 addresses</th><th>Recommendation</th></tr>
</thead>
<tbody>
  <tr><td>/24</td><td>251</td><td>Minimum. Meets the 200-address requirement, with little room to grow.</td></tr>
  <tr><td>/23</td><td>507</td><td>Recommended for production gateways.</td></tr>
  <tr><td>/22</td><td>1,019</td><td>Recommended for gateways that you expect to carry very high TPS, or for subnets that several gateways share.</td></tr>
</tbody>
</table>

+ If you have IP address constraints and can't provide subnets of these sizes, contact AWS Support before you create the gateway. Options are available.
+ Prefer subnets dedicated to RTB Fabric. Other workloads can use up the addresses in shared subnets, and a gateway without free addresses can't scale or activate. For information about creating and maintaining subnets, including subnet CIDR reservations, see [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) in the *Amazon VPC User Guide*.
+ When you add or replace subnets, make sure that the following conditions are true:
  + The CIDR ranges belong to the gateway's VPC.
  + The route tables reach your bidders.
  + The security groups allow traffic from the gateway.
+ Monitor free IP addresses in gateway subnets, and alarm when they run low.

## Responder gateway port and protocol
<a name="best-practices-gateway-network-port"></a>
+ On a responder gateway, `port` and `protocol` describe how RTB Fabric connects to your targets, the bidder instances behind the gateway. The port is the backend port that your targets listen on. It doesn't set the port that partners connect to. Inbound external endpoints listen on 443.
+ You can't change the port after you create the gateway, so choose it carefully.
+ When you call `update-responder-gateway`, include `--port` and `--protocol` with their existing values, even if you are changing only another setting, such as the routing policy.

## Payloads and compression
<a name="best-practices-gateway-network-payload"></a>
+ RTB Fabric supports OpenRTB traffic. RTB Fabric doesn't support other payload formats, even if they pass through today.
+ RTB Fabric passes compression through as it receives it and doesn't compress payloads for you. To reduce payload size, compress bid requests and responses with gzip in your application. Set the `Content-Encoding` header to `gzip`, and make sure that your partners accept gzip.

**Important**  
RTB Fabric bills the payload that exceeds 2 KiB (2,048 bytes) in each transaction as TransactionData, per GiB. Compressing payloads in your application reduces these charges.

## Identify RTB Fabric requests
<a name="best-practices-gateway-network-headers"></a>

RTB Fabric adds the `x-amz-rtb-link-id` header to every request that it forwards to your bidders. The header value is the ID of the link that carried the request. Use this header to do the following:
+ Identify requests that arrived through RTB Fabric, and separate them from traffic that reaches your bidders by another path, such as a [Creating a fallback path that bypasses RTB Fabric](best-practices-fallback-path.md).
+ Attribute requests to a link and partner in your logs and metrics.
+ Compare latency, bid rate, and errors between RTB Fabric traffic and your existing path during a migration.

Responses that RTB Fabric returns to requesters also carry `x-amz-rtb-link-id`, and `x-amz-response-source` identifies the component that generated the response.

For traffic through an inbound external link, RTB Fabric rewrites the `Host` header to your managed endpoint name. It also adds the following headers, so that your bidder can identify the original request:
+ `X-Forwarded-Host` – The original `Host` header.
+ `X-Forwarded-For` – The client IP address.
+ `X-Forwarded-Port` and `X-Forwarded-Proto` – The original port and protocol.

RTB Fabric appends to `X-Forwarded-For` and `X-Forwarded-Host` rather than overwriting them, so the last entry is the value that RTB Fabric received. RTB Fabric sets `X-Forwarded-Port` and `X-Forwarded-Proto` itself, and replaces any value that the client sent. You don't need to enable anything. To monitor or route by partner, use `X-Forwarded-Host`, not `Host`.

For the full list of request headers, see [Common request headers](common-request-headers.md).