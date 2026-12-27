

# DNS best practices for requesters

RTB Fabric distributes traffic across its gateway fleet by using DNS. As a gateway scales, deploys, and rebalances, RTB Fabric adds and removes IP addresses in the gateway's DNS records. Clients that resolve DNS correctly spread load evenly and benefit from that scaling automatically.

Some clients cache addresses, use only part of the answer, or reject large answers. These clients concentrate traffic on a few hosts. Those hosts reach their limits, and you see elevated latency, HTTP 408 timeouts, and connection resets, even while other hosts in the gateway are lightly loaded.

Most of the practices in this section apply to requesters, which are the clients that send traffic to an RTB Fabric gateway or link endpoint, including load generators. Responders don't resolve RTB Fabric endpoints, so these settings don't apply to their bidders. If you're a responder, see [DNS requirements for responders](#best-practices-dns-responder-dns). If partners send traffic to your custom domain, share these practices with them, because their resolvers look up your domain.

## Honor the DNS TTL
<a name="best-practices-dns-honor-ttl"></a>

RTB Fabric publishes gateway records with a short TTL (time to live).

**Recommendations**
+ Configure clients to re-resolve the gateway hostname at least every 30 seconds.
+ Never cache a resolved address for longer than the record's TTL.
+ Never cache an address for the lifetime of a process or connection pool.
+ Check every caching layer between your application and the authoritative answer. The following table lists the caching layers to check and what to verify at each one.


<table>
<thead>
  <tr><th>Layer</th><th>What to check</th></tr>
</thead>
<tbody>
  <tr><td>Language runtime</td><td>For Java, set <code>networkaddress.cache.ttl=30</code> and <code>networkaddress.cache.negative.ttl=5</code> in <code>java.security</code>, or with <code>Security.setProperty</code>. Some JVM configurations cache addresses forever by default. For Go, Node.js, Python, and Rust, find out whether your HTTP client library caches lookups, and for how long.</td></tr>
  <tr><td>HTTP client or connection pool</td><td>If your client resolves the hostname only once, when it creates a pool, it never sees new addresses. Use a client that re-resolves when it opens new connections. Combine this with a <a href="best-practices-connections.md#best-practices-connections-max-age">maximum connection age</a>.</td></tr>
  <tr><td>Host resolver</td><td>For <code>nscd</code>, <code>systemd-resolved</code>, <code>dnsmasq</code>, or a node-local DNS cache, set the maximum cache TTL to 30 seconds or less, or configure the resolver to honor the record TTL.</td></tr>
  <tr><td>Kubernetes DNS</td><td>For the CoreDNS <code>cache</code> plugin, keep the maximum TTL at 30 seconds or less for RTB Fabric zones.</td></tr>
  <tr><td>Scheduled refresh jobs</td><td>Don't replace TTL-based resolution with a periodic job, such as a job that rewrites <code>/etc/hosts</code> every 15 minutes. That interval is too coarse.</td></tr>
</tbody>
</table>

+ After you change a gateway or link configuration, wait for cached answers to expire before you retest. Open fresh connections for the retest.

**Why it matters** – A client that caches addresses doesn't see the capacity that RTB Fabric adds while scaling. Traffic stays on the original hosts, and those hosts saturate. Average utilization across the fleet can still look normal, so autoscaling doesn't respond to the hot hosts.

## Support large DNS responses
<a name="best-practices-dns-large-responses"></a>

A gateway's DNS answer can contain many IP addresses. Plain UDP, without extensions, limits a DNS response to 512 bytes. That holds about 20–24 IPv4 address records, and gateways at scale routinely return more.

**Recommendations**
+ **Enable EDNS(0)** – Enable Extension Mechanisms for DNS (EDNS(0), RFC 6891) on resolvers that serve server-to-server bid traffic, with a UDP buffer size of at least 1232 bytes. 4096 bytes is common. EDNS(0) lets the resolver receive the full set of addresses without truncation.
+ **Enable TCP fallback** – Enable TCP fallback (RFC 7766). When a response has the truncation (TC) flag set, the resolver must retry over TCP. RTB Fabric name servers support DNS over TCP.
+ **Never reject a truncated response** – If your resolver can't use EDNS(0) or TCP, configure it to accept truncated answers. A truncated answer still returns a working subset of addresses. Because RTB Fabric rotates addresses through its records, your fleet picks up new hosts over time. A resolver that fails on large answers keeps its old cached addresses indefinitely, regardless of TTL.
+ **CoreDNS** – In the `forward` plugin, keep `prefer_udp` unset, or make sure that TCP is allowed for truncated responses. If you use the `bufsize` plugin, set it to 1232 or higher. To verify, run the following command from a pod.

  ```
  dig @<coredns-service-ip> <gateway-or-link-hostname> A +bufsize=4096
  ```

  Make sure that the answer section is complete and that the response doesn't have the `tc` flag.
+ **Third-party DNS providers** – If a partner looks up your custom domain through a DNS provider that limits the number of records in a response, test the full answer size before migration.
+ **Resolvers you can't change** – If some of your callers use resolvers that you can't configure, contact your account team. RTB Fabric is designed for server-to-server traffic, and client-to-server traffic from browsers, mobile SDKs, and embedded devices isn't a supported use case. For more information about client-to-server traffic, see [Client-to-server traffic](best-practices-gateway-network.md#best-practices-gateway-network-separate-c2s).

**Why it matters** – When a resolver receives a large answer and can't use EDNS(0) or fall back to TCP, it usually treats the lookup as a failure. The client keeps using a small, stale set of addresses, and load concentrates on those hosts. Partners then see timeouts and might throttle your traffic.

## Resolve per host and spread connections across all addresses
<a name="best-practices-dns-spread"></a>

**Recommendations**
+ **Resolve on each host or pod** – A single shared cache for a whole fleet, such as a fleet-wide resolver with a long cache time, gives every caller the same small set of addresses. Even though RTB Fabric rotates its records, the shared cache sends most traffic to the same hosts. On Amazon Elastic Kubernetes Service (Amazon EKS), use NodeLocal DNSCache with a short maximum TTL, or a short CoreDNS cache, so that callers get independent answers.
+ **Use every address in the answer, in random order** – Some HTTP clients try addresses in order and stop at the first one that works, including Go's default dialer and many Rust and C\+\+ clients. Those clients open every pooled connection to one address. Shuffle the address list before you dial, or use a client that balances connections across addresses. On CoreDNS, also enable the `loadbalance` plugin, which randomizes record order.
+ **Remove limits on distinct endpoints** – Find out whether your client or proxy caps the number of distinct upstream addresses that it keeps connections to. A cap of a few addresses defeats the gateway's distribution.

**Why it matters** – When most connections land on a few gateway hosts, those hosts reach their per-host limits for concurrent new connection setups. They start resetting new connections while other hosts sit idle.

## DNS requirements for responders
<a name="best-practices-dns-responder-dns"></a>

If your responder gateway forwards to your bidders by domain name rather than through a managed endpoint, follow these rules:
+ **The domain must resolve from RTB Fabric** – Names that resolve only inside your VPC return `NXDOMAIN` to RTB Fabric. Examples include `*.compute.internal` names and names in a private hosted zone that isn't shared with RTB Fabric. RTB Fabric then fails the requests with HTTP 503 and `x-amz-response-source: RTBFabric`.
+ **The domain must have A records** – If the name returns only AAAA records, forwarding fails.
+ **Keep answers compact, or use managed endpoints** – For large bidder fleets, prefer [Managed endpoints](managed-endpoints.md) (Amazon EKS or Auto Scaling group discovery) over a single DNS name that returns hundreds of addresses. Large answers increase lookup cost and are harder to resolve reliably.

## IP address family
<a name="best-practices-dns-ip-family"></a>

The RTB Fabric data plane is currently IPv4 only. Gateway endpoints, link endpoints, and forwarding to responders use IPv4. Follow these guidelines:
+ Make sure that clients and resolvers can reach RTB Fabric over IPv4, including in dual-stack VPCs that prefer IPv6.
+ Give every responder domain A records.
+ Size gateway subnets in IPv4 addresses. For more information about subnet sizing, see [Size and dedicate gateway subnets](best-practices-gateway-network.md#best-practices-gateway-network-subnets).

The RTB Fabric control-plane API (the AWS SDK and AWS CLI endpoints) is separate from the data plane. For information about control-plane endpoints, see [What is AWS RTB Fabric?](what-is-rtb-fabric.md).

## Verify DNS behavior before you scale
<a name="best-practices-dns-verify"></a>

DNS problems show up at low traffic volume, so you don't need peak load to find them. Before each ramp step, check the following:

1. **Query rate** – Enable DNS query logging on your client resolvers, for example Route 53 Resolver query logging. Make sure that each host queries the gateway hostname at an interval close to the TTL.

1. **Spread across addresses** – On a sample of client hosts, count the distinct gateway IP addresses with established connections. For example, run `ss -tn dst <gateway-ip>` for each address, or check your proxy's per-upstream statistics. Each host needs connections to many addresses, not just a few.

1. **Rebalancing over time** – After one connection lifetime (no more than 15 minutes), check again. Make sure that connections have moved to the new addresses that RTB Fabric publishes.

1. **Answer size** – Make sure that a lookup from inside your environment returns the full, untruncated answer.

Fix any imbalance before you increase traffic.