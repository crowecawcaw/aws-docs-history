

# How Amazon VPC SSE connect works

## Components
<a name="sse-connect-how-it-works-components"></a>

SSE connect  
A global Network Manager resource that represents the connection between your AWS network and one SSE provider. You choose the Regions where SSE connect peers with the provider.

SSE connect attachment  
The connection between an SSE connect and your transit gateway or Cloud WAN core network. A transit gateway attachment is Regional. A core network attachment is global.

SSE provider  
A company that operates an SSE service. The service authenticates users, applies policy, inspects traffic, and connects users and workloads to public and SaaS applications.

Account link  
The association between your AWS account and your account with the SSE provider. You complete the link in the provider's console before adding attachments.

## Traffic flows
<a name="sse-connect-how-it-works-traffic-flows"></a>

Branch or office access to public and SaaS applications  
Traffic enters AWS through Direct Connect, AWS Site-to-Site VPN, or an SD-WAN connection. The default route sends it through the SSE connect attachment. The provider applies policy, inspects the traffic, performs SNAT, and sends allowed traffic to its destination.

Remote-user access to private applications  
The provider authenticates the remote user, applies policy, performs SNAT, and sends allowed traffic to SSE connect. SSE connect selects an attachment that can reach the application prefix. Return traffic follows the route to the provider's SNAT address.

Workload access to public and SaaS applications (Preview)  
A default route sends VPC traffic through the SSE connect attachment to the provider. More-specific routes keep east-west traffic on its direct path.

**Note**  
If a security group, network ACL, host firewall, or application allowlist filters traffic by source address, allow the SNAT prefixes assigned by your SSE provider.

## Routing
<a name="sse-connect-how-it-works-routing"></a>

SSE connect exchanges routes dynamically with the attached transit gateway or Cloud WAN core network:
+ After the provider-managed SSE is ready, SSE connect advertises `0.0.0.0/0`, `::/0`, and any SNAT ranges that the provider assigned to your network.
+ SSE connect learns the prefixes advertised through your attachment. It re-originates those prefixes toward your SSE provider so that allowed traffic can reach your applications, branches, and data centers.
+ Use `GetSseConnectRoutes` to view the routes and provider-assigned SNAT ranges learned by SSE connect. Routes are read-only.

### Transit gateway routing
<a name="sse-connect-how-it-works-tgw-routing"></a>

Enable propagation from the SSE connect attachment to route tables that should use the provider. Associate the attachment with a route table containing the prefixes the provider must reach. For complete configuration steps, see [Route traffic through an AWS Transit Gateway SSE connect attachment](https://docs.aws.amazon.com/vpc/latest/tgw/route-traffic-sse-connect-attachment.html).

### Cloud WAN routing
<a name="sse-connect-how-it-works-cloudwan-routing"></a>

A core network uses one global attachment whose edge locations are derived from the SSE connect Regions and core network edges. Place the attachment in a network function group and use `send-to` for participating segments. For complete configuration steps, see [SSE connect attachments in AWS Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html).

**Warning**  <a name="sse-connect-how-it-works-overlap-warning"></a>
Prefixes advertised through different attachments on the same SSE connect must not overlap. Review the prefixes propagated by your transit gateway or Cloud WAN configuration before adding an attachment.

## Regions
<a name="sse-connect-how-it-works-regions"></a>

An SSE connect spans the Regions that you select. A transit gateway connects through an attachment in its Region. A Cloud WAN core network connects through one global attachment. Traffic can enter through the SSE provider in one Region and reach an attached network in another Region through SSE connect.