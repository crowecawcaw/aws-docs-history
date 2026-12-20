

# Connecting HealthOmics workflows to a VPC

With Amazon Virtual Private Cloud (Amazon VPC), you can launch AWS resources in a private, virtual network that you've defined. You can give your HealthOmics workflows access to resources in your VPC by configuring your runs to use VPC networking mode. When VPC networking is enabled, your runs can access resources within your VPC and connect to external resources over the public internet if your VPC has internet access configured.

**Note**  
Every HealthOmics workflow run executes inside a VPC that is owned and managed by the HealthOmics service. These VPCs are maintained automatically and are not visible to customers. Configuring your run to access resources in your Amazon VPC has no effect on the HealthOmics-managed VPC.

## When to use VPC networking
<a name="vpc-when-to-use"></a>

Use VPC networking when your runs need to:
+ Access publicly available datasets over the internet (for example, NIH datasets, academic repositories)
+ Connect to third-party license servers or external APIs
+ Read or write data from Amazon S3 buckets in other AWS Regions
+ Access on-premises resources in your private network
+ Connect to AWS resources within your VPC

**Note**  
When you connect a run to a VPC, it can only access resources available within that VPC. To give your run access to the internet, you must also configure your VPC for internet access. For more information, see [Internet access for VPC-connected workflows](workflows-vpc-internet.md).

**Topics**
+ [When to use VPC networking](#vpc-when-to-use)
+ [Networking modes](#vpc-networking-modes)
+ [Best practices](#vpc-best-practices)
+ [Setting up VPC networking](vpc-getting-started.md)
+ [Service-linked role for VPC networking](vpc-service-linked-role.md)
+ [Connecting to a VPC in another account](workflows-vpc-cross-account.md)
+ [Managing VPC configurations](vpc-configuration-apis.md)
+ [Running workflows with VPC networking](vpc-running-workflows.md)
+ [Troubleshooting VPC networking](vpc-troubleshooting-guide.md)

## Networking modes
<a name="vpc-networking-modes"></a>

HealthOmics Workflows supports two networking modes. By default, workflow runs operate in RESTRICTED mode. You can enable VPC networking on a per-run basis when you start the workflow run.

**RESTRICTED (default)**  
Runs can only access Amazon S3 and Amazon ECR resources within the same AWS Region. Runs cannot access other AWS services, resources across AWS Regions, or the public internet.

**VPC**  
Run traffic is routed through elastic network interfaces (ENIs) provisioned by HealthOmics in your VPC subnets. You control network routing, security groups, network ACLs, and internet access through NAT gateways. This mode enables access to:  
+ Public internet resources (requires NAT Gateway configuration)
+ AWS services in other Regions
+ Private resources in your VPC
+ Access on-premises resources in your private network

You specify the networking mode when you start a workflow run using the `networkingMode` parameter in the `StartRun` API.

## Best practices
<a name="vpc-best-practices"></a>

### Security
<a name="vpc-bp-security"></a>

1. **Use least-privilege security groups.** Allow only the minimum required outbound traffic. Use specific destination CIDR blocks instead of 0.0.0.0/0 when possible. Document the purpose of each security group rule.

1. **Separate configurations by environment.** Create separate configurations for development, staging, and production. Use different VPCs or subnets for each environment. Apply appropriate tags to configurations for organization.

1. **Implement network monitoring.** Enable VPC Flow Logs for security analysis. Set up CloudWatch alarms for unusual traffic patterns. Regularly review CloudTrail logs for configuration changes.

1. **Use VPC endpoints for AWS services.** Configure VPC endpoints for Amazon S3, Amazon ECR, and other AWS services. This reduces NAT Gateway costs, improves performance, and provides additional security by keeping traffic within the AWS network.

### Performance
<a name="vpc-bp-performance"></a>

1. **Plan for network scaling.** Network throughput starts at 10 Gbps and scales to 100 Gbps over time. For immediate high-throughput needs, plan ahead and request pre-warming. Monitor network metrics to understand your workflow requirements.

1. **Deploy NAT Gateways per Availability Zone.** Use one NAT Gateway per AZ for production workloads. This improves resiliency and throughput, and reduces cross-AZ data transfer costs.

1. **Reuse configurations.** Create configurations that can be shared across multiple workflows. This reduces configuration management overhead and ensures consistent network settings.

1. **Test configurations before production use.** Validate network connectivity with test workflows. Verify security group rules allow required traffic. Test failover scenarios with multi-AZ configurations.

### Cost optimization
<a name="vpc-bp-cost"></a>

1. **Use VPC endpoints instead of NAT Gateway.** For AWS service access, use VPC endpoints (no data processing charges). Amazon S3 Gateway endpoints have no additional costs. Interface endpoints have hourly charges but can be more cost-effective than NAT Gateway.

1. **Monitor data transfer costs.** Data transfer in has no charge. Data transfer out to internet incurs standard AWS data transfer rates. Cross-Region data transfer has higher rates. Use AWS Cost Explorer to track VPC-related costs.

1. **Right-size NAT Gateway deployment.** For development, use one NAT Gateway for all AZs. For production, use one NAT Gateway per AZ for resiliency. Monitor NAT Gateway utilization to avoid over-provisioning.

1. **Delete unused configurations.** Regularly review and delete configurations no longer in use. Use tags to identify configuration ownership and purpose.

### Operational
<a name="vpc-bp-operational"></a>

1. **Use descriptive configuration names.** Include environment, purpose, and team in the name (for example, `prod-genomics-vpc`, `dev-clinical-trials-vpc`).

1. **Tag all configurations.** Use consistent tagging strategy across all resources. Include tags for Environment, Owner, CostCenter, and Purpose.

1. **Document network requirements.** Document which external services each configuration accesses. Maintain a map of security group rules and their purposes. Share network architecture diagrams with your team.