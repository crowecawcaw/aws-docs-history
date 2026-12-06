

# VPC endpoints (AWS PrivateLink)

With an interface VPC endpoint, you can connect to AWS Context from your virtual private cloud (VPC) without sending traffic over the internet. Your VPC doesn’t need an internet gateway or NAT device to reach AWS Context, and traffic between your VPC and AWS Context stays on the AWS network. For more information about interface endpoints, see [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html) in the *AWS PrivateLink Guide*.

 **Considerations** 
+  **AWS Regions** – Interface endpoints for AWS Context are available in US East (N. Virginia), US West (Oregon), and Europe (Ireland).
+  **Supported operations** – One interface endpoint supports all AWS Context API operations and the AWS Context Model Context Protocol (MCP) server. You don’t need a separate endpoint for the MCP server.
+  **MCP server** – To use the AWS Context MCP server through an interface endpoint, enable private DNS for the endpoint.
+  **IP address types** – AWS Context interface endpoints support IPv4, IPv6, and dual-stack.

**Topics**
+ [Create an interface endpoint](automation-vpc-endpoint-create.md)
+ [Endpoint policies](automation-vpc-endpoint-policy.md)