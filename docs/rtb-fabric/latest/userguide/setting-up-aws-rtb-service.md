

# Setting up AWS RTB Fabric

Before you can use RTB Fabric, you must complete several setup tasks including account configuration, IAM permissions, and VPC networking. This chapter walks you through the prerequisites and configuration steps needed to get started with RTB Fabric.

## Prerequisites
<a name="prerequisites"></a>

Before you begin using RTB Fabric, ensure you have completed the following prerequisites:
+ **IAM permissions** – You must configure appropriate AWS Identity and Access Management (IAM) permissions to create and manage RTB Fabric resources. RTB Fabric requires permissions for core operations such as creating gateways and links, as well as optional permissions for features like log delivery.

  For details about required permissions and example policies, see [Identity and access management for AWS RTB Fabric](security-iam.md). RTB Fabric also uses service-linked roles that are automatically created when you first use the service.

### Sign up for an AWS account
<a name="sign-up-for-aws"></a>

To get started with AWS, you need an AWS account. There are two ways to sign up for AWS. If you want complete control over account configuration and where your content is stored, or if you have regulated workloads such as HIPAA or FedRAMP, use [Sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html). If you are a new user and want to use a login you already own to sign in to AWS and create an AWS environment with preconfigured defaults in select [AWS Regions](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html), use [Sign up for AWS](https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html).

## VPC requirements
<a name="vpc-requirements"></a>

RTB Fabric gateways connect to your existing virtual private clouds (VPCs). Most customers already have an existing VPC where their RTB application (SSP or DSP) is running. RTB Fabric gateways connect to this existing VPC to facilitate real-time bidding traffic. If you don't have an existing VPC, see [What is Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) in the *Amazon VPC User Guide* to create one.

Your VPC must meet the following requirements for RTB Fabric:
+ **IP address availability** – RTB Fabric supports IPv4 only. Ensure you have sufficient free IPv4 addresses in each VPC subnet where you plan to connect your gateway. The number of required addresses depends on your expected traffic scale.
+ **Security group configuration** – Configure security groups with appropriate inbound rules based on your role:
  + **For requesters**: HTTPS (TCP port 443) inbound from your VPC Classless Inter-Domain Routing (CIDR) range or compute instance IP.
  + **For responders**: HTTPS (TCP port 443) inbound to your VPC CIDR range or fleet endpoint IP.
+ **Network access controls** – Configure network ACLs, security groups, and routes to prevent unauthorized access within your AWS account.
+ **DNS configuration** – For requesters, configure clients that send requests to the service to honor the DNS TTL (time to live) of RTB Fabric records, and to re-resolve gateway hostnames at least every 30 seconds. Enable EDNS(0) and TCP fallback on resolvers that serve server-to-server traffic. For more information about DNS configuration, see [DNS best practices for requesters](best-practices-dns.md).

When selecting or configuring your VPC for RTB Fabric, ensure you have the following information ready:
+ **VPC ID** – The VPC where your RTB application runs.
+ **Subnet IDs** – Subnets with sufficient IPv4 addresses for gateway connections.
+ **Availability Zone configuration** – RTB Fabric supports single Availability Zone deployment by default. Multi-AZ deployment is optional and may require a service quota increase.
+ **Security group ID** – Configured with the appropriate inbound rules for your role (requester or responder).

You will provide this VPC information when creating RTB Fabric gateways to connect your RTB applications.