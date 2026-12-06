

# Responder capacity and scaling best practices

RTB Fabric forwards requests to your bidders and waits up to 1.5 seconds for each response. When your bidder fleet is undersized, unevenly spread, or slow, these effects compound. Timeouts cause new connections, and the extra connections add load to bidders that are already behind. This section explains how to size and scale the targets behind a responder gateway. In this section, *targets* are the bidder instances or pods that RTB Fabric forwards requests to.

## Size for real peak, per endpoint
<a name="best-practices-responder-capacity-size"></a>
+ Size the fleet behind each responder gateway for that gateway's peak transactions per second (TPS), plus headroom. Don't size it for the average.
+ Measure the TPS that a single target sustains at your target p99 latency, and then use the following formula.

  `instances needed = peak TPS ÷ per-instance TPS × headroom factor (1.3–1.5)`

  For example, a fleet of 67 targets that sustain 150 requests per second each supports about 10,000 TPS, not 100,000.
+ Make sure that the number of targets RTB Fabric sees grows with your fleet. Compare the RTB Fabric metric `target-ip-count` with your own count of ready targets, such as Kubernetes EndpointSlice ready addresses or the Auto Scaling group `InService` count. If you enable health checks on Auto Scaling group managed endpoints, also compare `healthy-target-ip-count`. RTB Fabric emits `healthy-target-ip-count` only when those health checks are enabled. If those counts don't match, or RTB Fabric sees only a few targets, RTB Fabric can't spread the load.

## Configure autoscaling for RTB Fabric
<a name="best-practices-responder-capacity-autoscale"></a>
+ Make sure that autoscaling is configured to work with RTB Fabric. Use a managed endpoint (Auto Scaling group or Amazon EKS discovery) so that RTB Fabric discovers new targets as your fleet scales, and confirm that `target-ip-count` follows your fleet size.
+ In Kubernetes, check container CPU throttling (`container_cpu_cfs_throttled_seconds_total`). CPU utilization percentages are relative to the pod's request, so throttled pods can look underused.
+ Keep warm headroom, and [scale ahead of planned ramps](best-practices-traffic-ramp.md#best-practices-traffic-ramp-scale-ahead).

## Balance capacity across Availability Zones and nodes
<a name="best-practices-responder-capacity-balance"></a>

By default, the responder gateway uses the `AVAILABILITY_ZONE_AFFINITY` client routing policy. RTB Fabric prefers the fastest path and keeps each requester's traffic in the requester's own Availability Zone. Depending on where your partners run, this can send more traffic to some Availability Zones than others. If one Availability Zone has fewer targets than its share of traffic needs, that Availability Zone overloads while the others stay underused. Use the following guidelines:
+ Use topology spread constraints, or an equivalent, so that one node doesn't host targets for several gateways at once. Otherwise, losing a single node removes capacity from every gateway.
+ RTB Fabric doesn't publish metrics by Availability Zone. Measure the distribution across Availability Zones in your own infrastructure.
+ Configure the client routing policy to match your traffic. To spread traffic across all of the gateway's Availability Zones instead of following your partners' Availability Zones, set the policy to `ANY_AVAILABILITY_ZONE`. For more information about client routing policies, see [Choose the Availability Zone routing policy](best-practices-resilience.md#best-practices-resilience-az-routing).

## Make health checks reflect readiness to bid
<a name="best-practices-responder-capacity-health"></a>
+ Make your health endpoint fail when the target can't serve bids within the deadline, not only when the process is down. For example, check dependency health, queue depth, or recent latency.
+ On links with very low traffic, such as a link used only for synthetic monitoring, a few slow requests produce a high error percentage. Interpret those rates together with their volume.
+ If you enable health checks on Auto Scaling group managed endpoints, alarm when `healthy-target-ip-count` falls under `target-ip-count`.

For information about health check configuration, see [Health checks for Managed Endpoints](health-checks-for-managed-endpoints.md).

## Managed endpoint configuration
<a name="best-practices-responder-capacity-managed-endpoints"></a>

If RTB Fabric can't discover your targets, requests fail, even though your fleet is healthy. After you set up a managed endpoint, make sure that `target-ip-count` matches your ready targets before you send traffic.

The following items are the ones that customers most often miss. For the complete requirements, see [IAM role requirements](managed-endpoints.md#managed-endpoints-iam-requirements).

**All managed endpoints**
+ Tag the IAM role with `RTBFabricManagedEndpoint: true`.
+ Include both `rtbfabric.amazonaws.com` and `rtbfabric-endpoints.amazonaws.com` in the role's trust policy.
+ Use gateways that you created with the RTB Fabric service-linked role. Trust policies from earlier setups might not include the current service principals.

**Amazon EKS**
+ Map the role to the RTB Fabric integration user in the Amazon EKS access configuration (access entries or `aws-auth`).
+ Create a Kubernetes Role that grants `get` on the named Endpoints resource in the correct namespace, and a RoleBinding that binds it to that user.

**Auto Scaling groups**
+ Allow `autoscaling:DescribeAutoScalingGroups`, `ec2:DescribeInstances`, `ec2:DescribeInstanceStatus`, `ec2:DescribeAvailabilityZones`, and `ec2:DescribeSubnets` in the role.