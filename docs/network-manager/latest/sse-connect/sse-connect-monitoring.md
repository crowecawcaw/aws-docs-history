

# Monitor Amazon VPC SSE connect

## Status and health
<a name="sse-connect-monitoring-status"></a>

1. Access the Network Manager console at [https://console.aws.amazon.com/networkmanager/home/](https://console.aws.amazon.com/networkmanager/home), and then choose **SSE connects**.

1. Choose the SSE connect.

1. Review the SSE connect state, **Link status**, and peer health for each Region.

1. Choose **Attachments** to review attachment states.

Before expecting routes from the provider-managed SSE, verify that the SSE connect and attachment are available, the link status is `LINKED`, and the peer in the relevant Region is `HEALTHY`. For state definitions, see [SSE connect states and link status](sse-connect-working-with.md#sse-connect-working-with-status) and [Network Manager states for transit gateway attachments](sse-connect-attachments-routing.md#sse-connect-attachments-routing-tgw-states).

## Data transfer
<a name="sse-connect-monitoring-traffic"></a>

The attachment details page shows bytes received from and sent to the attached transit gateway or core network. Use these values to determine whether traffic is reaching the attachment and whether return traffic is leaving it.

## Routes
<a name="sse-connect-monitoring-routes"></a>

Use the transit gateway route table or Cloud WAN core network policy to verify the routes that direct traffic to SSE connect. Use `GetSseConnectRoutes` to view routes learned by SSE connect for a Region and destination.

## Transit Gateway Flow Logs
<a name="sse-connect-monitoring-flow-logs"></a>

For a transit gateway attachment, use [Transit Gateway Flow Logs](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-flow-logs.html) to review traffic sent to and received from the SSE connect attachment. Traffic returned by the SSE provider uses the provider's SNAT addresses.

## CloudTrail events
<a name="sse-connect-monitoring-cloudtrail"></a>

CloudTrail records Network Manager API activity for SSE connect. It also records the Amazon EC2 API activity used to accept or reject a transit gateway SSE connect attachment. For more information, see [Logging Network Manager API calls using CloudTrail](https://docs.aws.amazon.com/network-manager/latest/tgwnm/nm-logging-using-cloudtrail.html).