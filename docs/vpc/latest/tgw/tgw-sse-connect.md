

# AWS Transit Gateway SSE connect attachments

A security service edge (SSE) provides access control and security inspection for traffic between your users, your network, and public and SaaS applications. Amazon VPC SSE connect connects your network to an SSE that your SSE provider manages, so you don't need to deploy or manage inspection infrastructure in your VPCs. An SSE connect attachment connects your transit gateway to SSE connect, and your transit gateway sends traffic to the SSE through the attachment.

You don't create an SSE connect attachment from your transit gateway. The SSE connect owner creates the attachment from the SSE connect (see [Create a transit gateway SSE connect attachment](create-sse-connect-attachment.md)), and the attachment then appears on your transit gateway like other attachments:
+ In Amazon VPC Console, the attachment is listed under **Transit gateway attachments** with a type of **SSE Connect**.
+ In the AWS CLI and API, use `describe-transit-gateway-attachments` with a `resource-type` filter of `sse-connect`.

If the same account owns the SSE connect and the transit gateway, AWS accepts the attachment automatically. If different accounts own them, the transit gateway owner must accept the attachment before traffic can flow. For more information, see [Accept or reject a transit gateway SSE connect attachment](accept-reject-sse-connect-attachment.md).

After the attachment is available, associate it with a transit gateway route table and enable route propagation. When the provider-managed SSE is ready, the attachment propagates the default routes `0.0.0.0/0` and `::/0` into the route table. The attachment also propagates the source network address translation (SNAT) ranges that the SSE provider assigned to the SSE connect. It propagates these ranges only if the provider provisioned them when the SSE connect owner linked their account. The SSE provider performs SNAT.

In the other direction, the attachment advertises the routes in its associated route table to the SSE provider. The provider uses these routes to send traffic back to your networks. For more information, see [Route traffic through a transit gateway SSE connect attachment](route-traffic-sse-connect-attachment.md).

SSE connect attachments support tags, flow logs, and CloudWatch metrics in the same way as other transit gateway attachments. The SSE connect owner also deletes the attachment from the SSE connect, not from your transit gateway. For more information, see [Delete a transit gateway SSE connect attachment](delete-sse-connect-attachment.md).

**Topics**
+ [Create a transit gateway SSE connect attachment](create-sse-connect-attachment.md)
+ [View transit gateway SSE connect attachments](view-sse-connect-attachment.md)
+ [Accept or reject a transit gateway SSE connect attachment](accept-reject-sse-connect-attachment.md)
+ [Route traffic through a transit gateway SSE connect attachment](route-traffic-sse-connect-attachment.md)
+ [Delete a transit gateway SSE connect attachment](delete-sse-connect-attachment.md)