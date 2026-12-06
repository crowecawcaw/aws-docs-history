

# SSE connect attachments in AWS Cloud WAN

AWS Cloud WAN supports native integration with Security Service Edge (SSE) providers through SSE connect attachments. Attaching an Amazon VPC SSE connect to your core network lets users and workloads in your segments reach public and SaaS applications through your provider's authentication, policy, and inspection services, without deploying appliances in a VPC.

You attach your SSE connect directly to a core network. A single attachment serves the whole core network, so adding an AWS Region later doesn't require a new attachment. SSE connect attachments support existing Cloud WAN features, including central policy-based management, tag-based attachment automation, service insertion, and segmentation.

An SSE connect attachment is a service insertion attachment. The provider is a network function in the traffic path rather than a destination network, so you place the attachment in a network function group and steer segment traffic to it with a `send-to` segment action.

For more information about Amazon VPC SSE connect, see the [*Amazon VPC SSE connect User Guide*](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html).

## Prerequisites
<a name="cloudwan-sse-attachment-prereqs"></a>

The following are required before you can create an SSE connect attachment in a core network:
+ An SSE connect in the **Available** state, configured with the AWS Regions you intend to use, and with account linking to your SSE provider complete.
+ A core network in the **Available** state.
+ Permission to create SSE connect attachments and to change and deploy the core network policy.
+ Prefixes advertised through attachments on the same SSE connect must not overlap.

## Limitations
<a name="cloudwan-sse-attachment-limits"></a>

The following limits apply to SSE connect attachments in a core network:
+ One SSE connect attachment per core network. To connect a second core network, create a separate attachment on the SSE connect.
+ You can't choose an AWS Region or edge location when you create the attachment. The attachment's edge locations are derived from the AWS Regions configured on the SSE connect and the edge locations present in the core network.
+ You can't create routes in SSE connect. Routes are read-only. Control which traffic uses the provider from the core network side, using segment actions and more specific routes.
+ You can only associate an SSE connect attachment with a network function group that segments use through a `send-to` action. You can't associate it with a segment, and you can't place it in a network function group that a `send-via` action uses.
+ The prefixes advertised from the core network to the SSE provider are those of the segments with a `send-to` action for the network function group.

## Service insertion
<a name="cloudwan-sse-attachment-service-insertion"></a>

To put the attachment in the traffic path, do the following in your core network policy:

1. Create a network function group.

1. Add an attachment policy rule with an `add-to-network-function-group` action that matches the tags on your SSE connect attachment.

1. Add a `send-to` segment action for each segment whose traffic should reach the provider. A segment with no `send-to` action for the group doesn't send traffic to the provider.

Traffic from a participating segment is sent to the provider, which applies its policy and forwards it on — to a public or SaaS application, or back into your core network toward another attachment. For more information about traffic actions, see [Traffic actions and modes](cloudwan-policy-service-insertion.md#cloudwan-policy-service-insertion-modes).

**Note**  
A `send-to` action makes the provider reachable for traffic that has no more specific route. Longest-prefix match still applies, so a segment's own prefixes continue to take their direct path. This keeps east-west traffic, including VPC-to-VPC traffic, off the SSE path.

**Important**  
Tags are evaluated when the attachment is created, and the attachment can't be modified afterward. An attachment created without the tag that your rule matches won't join the network function group, and no traffic will reach the provider even though the attachment reports **Available**. To correct this, delete the attachment and create a new one with the correct tags.

For more information, see [AWS Cloud WAN service insertion](cloudwan-policy-service-insertion.md).

## Route propagation
<a name="cloudwan-sse-attachment-routes"></a>

SSE connect attachments support dynamic route propagation in both directions.

For inbound routes,
+ SSE connect advertises the default routes `0.0.0.0/0` and `::/0` into the core network. These routes appear in the segment route tables of the segments that have a `send-to` action for the network function group.
+ SSE connect also advertises the source network address translation (SNAT) ranges that your provider assigned to the SSE connect, but only if the provider provisioned them when you linked your account. SNAT is performed by the SSE provider.

For outbound routes,
+ Cloud WAN propagates the routes of the participating segments to the attachment. SSE connect learns these and re-originates them toward the provider, so that inspected traffic and provider-initiated traffic can reach your applications, branches, and data centers.
+ These prefixes appear in the network function group route table at every edge location in the core network.

A participating segment reaches the provider through the network function group regardless of which edge location the traffic originates from. You don't need an attachment, or an SSE connect AWS Region, in every edge location of the core network.

Traffic returning from the provider arrives with a source address from the SNAT ranges assigned to your SSE connect. If a security group, network ACL, or firewall filters on source address, allow those ranges. You can read the current ranges from the routes with a type of `SNAT` in `GetSseConnectRoutes`.

You can view routes in both directions with the read-only `GetSseConnectRoutes` API, and from the core network side with [GetNetworkRoutes](https://docs.aws.amazon.com/networkmanager/latest/APIReference/API_GetNetworkRoutes.html).

## Responsibilities
<a name="cloudwan-sse-attachment-responsibilities"></a>

AWS provides the connection between your core network and the provider. Your SSE provider authenticates users, applies security policy, inspects traffic, performs SNAT, and connects users and workloads to public and SaaS applications. AWS doesn't inspect this traffic or apply security policy to it.

**Topics**
+ [Prerequisites](#cloudwan-sse-attachment-prereqs)
+ [Limitations](#cloudwan-sse-attachment-limits)
+ [Service insertion](#cloudwan-sse-attachment-service-insertion)
+ [Route propagation](#cloudwan-sse-attachment-routes)
+ [Responsibilities](#cloudwan-sse-attachment-responsibilities)
+ [Create an SSE connect attachment](cloudwan-sse-attachment-add.md)
+ [View an SSE connect attachment](cloudwan-sse-attachment-view.md)