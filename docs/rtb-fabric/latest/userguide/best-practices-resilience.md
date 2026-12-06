

# Resilience best practices

This section explains how to design an RTB Fabric deployment that stays available when an Availability Zone, a gateway host, or a bidder node fails. It also explains how to prepare for disaster recovery.

## Use multiple Availability Zones
<a name="best-practices-resilience-multi-az"></a>

By default, a gateway runs in a single Availability Zone. In a single-AZ deployment, if that Availability Zone becomes impaired, the gateway stops serving traffic. Use the following guidelines:
+ For production traffic, request an increase to the **Availability Zones per gateway** quota, and run each gateway in at least two Availability Zones. Three is better.
+ Run bidder capacity in every Availability Zone that the gateway uses, balanced as described in [Balance capacity across Availability Zones and nodes](best-practices-responder-capacity.md#best-practices-responder-capacity-balance).

## Choose the Availability Zone routing policy
<a name="best-practices-resilience-az-routing"></a>

The client routing policy of a responder gateway controls which Availability Zones RTB Fabric uses to reach it. Responder gateways support two client routing policies:
+ **`AVAILABILITY_ZONE_AFFINITY` (default)** – RTB Fabric prefers the fastest path, and keeps each requester's traffic in the requester's own Availability Zone when the gateway has capacity there. Depending on where your partners run, this can send more traffic to some Availability Zones than others. Each Availability Zone needs enough healthy targets for its share of traffic.
+ **`ANY_AVAILABILITY_ZONE`** – RTB Fabric spreads each requester's traffic across every Availability Zone that the gateway spans. Use this policy to spread traffic across Availability Zones when your partners' traffic is concentrated, or when you can't keep your fleet balanced to match it.

For information about configuring the routing policy, see [Responder gateways](working-with-responder-gateways.md).

## (Optional) Prepare disaster recovery gateways
<a name="best-practices-resilience-dr"></a>

If you use separate gateways for disaster recovery, use the following guidelines:
+ Give disaster recovery gateways the same capacity preparation, quotas, and monitoring as your primary gateways. A disaster recovery gateway that AWS hasn't pre-warmed (prepared with capacity in advance) starts at default capacity. For more information about capacity preparation, see [Pre-warming applies to specific gateways](best-practices-traffic-ramp.md#best-practices-traffic-ramp-per-gateway).
+ DNS-based failover between gateways works only if clients re-resolve DNS. Verify DNS behavior before you rely on DNS-based failover. For more information about DNS re-resolution, see [Honor the DNS TTL](best-practices-dns.md#best-practices-dns-honor-ttl).

## (Optional) Keep a fallback path while you test
<a name="best-practices-resilience-fallback"></a>

Some customers are more comfortable onboarding with a fallback path that bypasses RTB Fabric during a proof of concept and early migration. For more information about fallback paths, see [Creating a fallback path that bypasses RTB Fabric](best-practices-fallback-path.md).

## Expect host replacement
<a name="best-practices-resilience-host-replacement"></a>

RTB Fabric replaces gateway hosts during scaling, deployments, and certificate renewal. When RTB Fabric replaces a host, the connections on that host close. Requesters that follow these practices handle replacement transparently:
+ Re-resolve DNS, as described in [DNS best practices for requesters](best-practices-dns.md).
+ Reconnect without bursts, and honor `Connection: close`, as described in [Connection management best practices](best-practices-connections.md).

If you're a responder, size your listen backlogs and proxy connection limits for the reconnection burst that follows a replacement.