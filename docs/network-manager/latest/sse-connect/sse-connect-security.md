

# Security in Amazon VPC SSE connect

## Shared responsibility
<a name="sse-connect-security-responsibility"></a>
+ AWS provides connectivity between your transit gateway or Cloud WAN core network and the SSE provider. AWS does not inspect traffic or apply security policy.
+ You choose which traffic uses SSE connect, control access to the AWS resources, approve account linking, and configure routing.
+ Your SSE provider authenticates users, applies policy, inspects traffic, performs SNAT, and connects users and workloads to public and SaaS applications. The provider's handling of your traffic is governed by your agreement with the provider.

## Identity and access management
<a name="sse-connect-security-iam"></a>

SSE connect control-plane operations use the Network Manager service prefix `networkmanager`. Accepting or rejecting a transit gateway SSE connect attachment uses the Amazon EC2 service prefix `ec2`. Subscribing through AWS Marketplace requires Marketplace permissions.

Grant only the permissions required for each role. For general Network Manager IAM guidance, see [Identity and access management for Network Manager](https://docs.aws.amazon.com/network-manager/latest/tgwnm/nm-security-iam.html). For the current SSE connect operation names, see [API operations for Amazon VPC SSE connect](sse-connect-api-reference.md).

SSE connect uses a service-linked role to read your SSE provider integration secret. For more information, see [Using service-linked roles for Amazon VPC SSE connect](sse-connect-service-linked-roles.md) and [AWS managed policies for Amazon VPC SSE connect](sse-connect-security-iam-awsmanpol.md).

## Account linking
<a name="sse-connect-security-account-linking"></a>

Account linking associates the AWS account that owns the SSE connect with your account at the SSE provider. You start account linking from the Network Manager console and complete the provider-specific steps in the provider's console.

The provider can send a temporary access request to your AWS account. Review the requested permissions and duration before approving the request. The delegated access is temporary and expires automatically.

## Data protection
<a name="sse-connect-security-data-protection"></a>

SSE connect carries traffic between your AWS network and your SSE provider. The SSE provider receives and processes the traffic that you route to it. AWS does not inspect that traffic or apply security policy.

During account linking, the SSE provider receives the AWS account ID and SSE connect information required to associate the accounts. The provider reports subscription information required for SSE connect billing.

Use application-layer encryption, such as TLS, when your security requirements call for end-to-end encryption.

## Compliance validation
<a name="sse-connect-security-compliance"></a>

For information about AWS services in scope of specific compliance programs, see [AWS services in scope by compliance program](https://aws.amazon.com/compliance/services-in-scope/). Compliance certifications for your SSE provider's service are separate from those for SSE connect. For information about your provider's compliance programs, contact your SSE provider.