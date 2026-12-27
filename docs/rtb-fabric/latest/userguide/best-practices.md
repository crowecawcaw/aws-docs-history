

# Best practices for AWS RTB Fabric

Many production issues with RTB Fabric integrations can be avoided with a small set of client practices. These include honoring DNS TTLs, reusing connections, ramping traffic gradually, and balancing bidder capacity. Review this section before you onboard traffic, and again before each major traffic increase.

In these best practices, a *requester* sends bid requests through RTB Fabric, and a *responder* receives them. A responder's *bidders*, which RTB Fabric calls *targets*, are the instances or pods that serve bid requests.

## Quick reference
<a name="best-practices-quick-reference"></a>

### All customers
<a name="best-practices-all-customers"></a>

The following table summarizes the best practices for both requesters and responders.


| Practice | Recommendation | 
| --- | --- | 
| IP address family | Use IPv4. The data plane doesn't support IPv6. [Details](best-practices-dns.md#best-practices-dns-ip-family) | 
| Protocol | Use HTTP/1.1. RTB Fabric doesn't support HTTP/2. [Details](best-practices-connections.md#best-practices-connections-protocol) | 
| Gateway composition | Links on a gateway share its resources, and a surge on one link can affect the others. Put high-volume and critical links on separate gateways. [Details](best-practices-gateway-network.md#best-practices-gateway-network-composition) | 
| Compression | Compress payloads with gzip in your application. [Details](best-practices-gateway-network.md#best-practices-gateway-network-payload) | 
| Monitoring | Monitor the latency and errors of your RTB Fabric traffic in Amazon CloudWatch, and set alarms that are appropriate for your traffic. [Details](best-practices-monitoring.md) | 

### Requesters
<a name="best-practices-requesters"></a>

The following table summarizes the best practices for requesters, which send bid requests to RTB Fabric endpoints.


| Practice | Recommendation | 
| --- | --- | 
| DNS TTL | Honor the record TTL. Re-resolve at least every 30 seconds. Never cache addresses for the life of a process. [Details](best-practices-dns.md#best-practices-dns-honor-ttl) | 
| Large DNS answers | Enable Extension Mechanisms for DNS (EDNS(0)) and TCP fallback on resolvers for server-to-server traffic. Never reject truncated responses. [Details](best-practices-dns.md#best-practices-dns-large-responses) | 
| Address spread | Resolve per host or pod, and spread connections across all returned addresses in random order. [Details](best-practices-dns.md#best-practices-dns-spread) | 
| Connection reuse | Use persistent connections from a shared pool. Never use one request per connection. [Details](best-practices-connections.md#best-practices-connections-requesters) | 
| Connection lifetime | Recycle connections after no more than 15 minutes, with randomized jitter. Honor Connection: close. [Details](best-practices-connections.md#best-practices-connections-max-age) | 
| TLS | Support TLS 1.3, session resumption, and ECDSA certificates. Make sure that resumption works in your client. [Details](best-practices-connections.md#best-practices-connections-tls) | 

### Onboarding and ramps
<a name="best-practices-onboarding-and-ramps"></a>

The following table summarizes the best practices for onboarding and traffic ramps.


| Practice | Recommendation | 
| --- | --- | 
| Quotas first | Request every quota that your peak traffic needs before you start onboarding. Increases can take several business days. [Details](best-practices-quotas.md#best-practices-quotas-before-onboarding) | 
| Ramp rate | Add traffic in increments to warm the gateway, at no more than 150,000 transactions per second (TPS) per minute. For faster ramps, contact AWS Support or your account team first. [Details](best-practices-traffic-ramp.md#best-practices-traffic-ramp-ramp-rate) | 
| Declare large ramps | Declare a ramp to AWS only if you plan to increase traffic faster than 150,000 TPS per minute. Give AWS your gateway IDs, link IDs, schedule, and peak TPS in advance, and wait for confirmation. [Details](best-practices-traffic-ramp.md#best-practices-traffic-ramp-declare-ramps) | 
| New gateways | A new or replacement gateway starts at default capacity. Ramp onto it at no more than 150,000 TPS per minute, or declare the ramp if you need it to be faster. [Details](best-practices-traffic-ramp.md#best-practices-traffic-ramp-per-gateway) | 
| Fallback (optional) | Some customers are more comfortable onboarding with a fallback path. To enable one, keep a bypass path with Route 53 weighted records and your existing endpoint, such as a load balancer in AWS or in another environment, while you test. [Details](best-practices-fallback-path.md) | 

### Responders
<a name="best-practices-responders"></a>

The following table summarizes the best practices for responders.


| Practice | Recommendation | 
| --- | --- | 
| Deadline | Design bidders and partner integrations to respond within the 1.5-second request timeout. [Details](best-practices-timeouts-errors.md#best-practices-timeouts-errors-timeout) | 
| Autoscaling | Make sure that autoscaling is configured to work with RTB Fabric, and scale ahead of planned ramps. [Details](best-practices-responder-capacity.md#best-practices-responder-capacity-autoscale) | 
| Traffic balancing | Configure the responder gateway's client routing policy deliberately. By default, RTB Fabric keeps each requester's traffic in its own Availability Zone when possible, which can send more traffic to some Availability Zones, depending on where your partners run. To spread traffic across all of the gateway's Availability Zones, set the client routing policy to ANY\_AVAILABILITY\_ZONE. [Details](best-practices-responder-capacity.md#best-practices-responder-capacity-balance) | 
| Availability Zones | Run in at least two Availability Zones, with balanced capacity in each. [Details](best-practices-resilience.md#best-practices-resilience-multi-az) | 
| Server timeouts | Use a keep-alive idle timeout of more than 60 seconds, and a write timeout close to the deadline. [Details](best-practices-connections.md#best-practices-connections-responders) | 
| Proxy limits | Size Envoy, HAProxy, or NGINX connection limits for gateway fan-out. [Details](best-practices-connections.md#best-practices-connections-proxies) | 
| Partner hostnames | Give each partner its own hostname, such as dsp-1.provider.com, as a CNAME to the gateway endpoint, and route each hostname to its own link. [Details](best-practices-gateway-network.md#best-practices-gateway-network-partner-hostnames) | 
| Endpoint DNS | Make sure that responder domains resolve from RTB Fabric and have A records. [Details](best-practices-dns.md#best-practices-dns-responder-dns) | 
| Identify RTB Fabric requests | Use the x-amz-rtb-link-id header that RTB Fabric adds to each forwarded request to identify RTB Fabric traffic and attribute it to a link. [Details](best-practices-gateway-network.md#best-practices-gateway-network-headers) | 
| Target counts | Alarm when target-ip-count doesn't match your ready targets. If you enable health checks on Auto Scaling group managed endpoints, also alarm when healthy-target-ip-count drops. [Details](best-practices-monitoring.md#best-practices-monitoring-alarms) | 