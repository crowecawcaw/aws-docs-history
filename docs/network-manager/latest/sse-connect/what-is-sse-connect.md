

# What is Amazon VPC SSE connect?

Amazon VPC SSE connect connects an AWS network built on AWS Transit Gateway or AWS Cloud WAN to a Security Service Edge (SSE) provider. An SSE connect is a global resource that peers with the provider in the Regions you select and connects to your network through attachments.

AWS provides connectivity only. It does not authenticate users, inspect traffic, apply security policy, or perform source network address translation (SNAT). Your SSE provider performs those functions under your agreement with the provider.

## Supported traffic patterns
<a name="what-is-sse-connect-traffic-patterns"></a>

Workforce access  
Remote, branch, and office users access private, public, and SaaS applications through the SSE provider.

Workload access (Preview)  
Resources in your VPCs access public and SaaS applications through the SSE provider.

## Pricing
<a name="what-is-sse-connect-pricing"></a>

You are charged for SSE connect and the AWS networking resources that you use. Your SSE provider subscription is billed separately. For current pricing, see [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/).

## Next steps
<a name="what-is-sse-connect-next-steps"></a>
+ For components, traffic flow, Regions, and routing behavior, see [How Amazon VPC SSE connect works](sse-connect-how-it-works.md).
+ To create and configure an SSE connect, see [Get started with Amazon VPC SSE connect](sse-connect-getting-started.md).
+ For attachment and routing guidance, see [SSE connect attachments and routing](sse-connect-attachments-routing.md).
+ For security responsibilities and data protection, see [Security in Amazon VPC SSE connect](sse-connect-security.md).