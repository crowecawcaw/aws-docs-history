

# Considerations for working with firewalls and firewall endpoints

Before you create, update, or delete a firewall and its endpoints in AWS Network Firewall, review these considerations.

For information on considerations specific to transit gateway-attached firewalls, see [Considerations for transit gateway-attached firewalls](tgw-firewall-considerations.md).

## General firewall considerations
<a name="general-firewall-considerations"></a>

**Account status impacts**  
When a firewall owner's account becomes inactive:  
+ The firewall enters a `FAIL_CLOSED` state, dropping all traffic through both primary endpoints and VPC endpoint associations
+ No metering occurs for the firewall or its associated endpoints
+ VPC endpoint association owners receive a notification about the firewall account's inactive state
When a VPC endpoint association owner's account becomes inactive:  
+ Only that specific VPC endpoint association enters a `FAIL_CLOSED` state
+ The inactive endpoint is excluded from the firewall's consolidated billing
+ Other VPC endpoint associations continue to function normally
For more information on potential error scenarios and how to resolve them, see [Troubleshooting firewall endpoint failures in AWS Network Firewall](firewall-troubleshooting-endpoint-failures.md)

**CloudWatch metrics access**  
Access to CloudWatch metrics varies by role:  
+ Firewall owners have full access to metrics
+ VPC endpoint association owners have limited access
For details, see [AWS Network Firewall metrics in Amazon CloudWatch](monitoring-cloudwatch.md).

**AWS KMS key considerations**  
When there are issues with the AWS KMS key used by the firewall owner:  
+ A failure notification appears in the firewall's status
+ A failure notification appears in all associated VPC endpoint association statuses
+ The firewall cannot process traffic until the AWS KMS key is restored to an active state
These failures can occur if the AWS KMS key is revoked, disabled, or deleted. To restore service, the firewall owner must ensure their AWS KMS key is active and properly configured.  
For more information on potential error scenarios and how to resolve them, see [Troubleshooting firewall endpoint failures in AWS Network Firewall](firewall-troubleshooting-endpoint-failures.md).

## VPC endpoint association considerations
<a name="vpc-endpoint-association-considerations"></a>

Before you use VPC endpoint associations in AWS Network Firewall, consider the following:

**Firewall unsharing impacts**  
When a firewall owner unshares a firewall:  
+ Existing VPC endpoint associations continue to function
+ VPC endpoint association owners can no longer view firewall metadata
+ VPC endpoint association owners can still delete their associations
+ The firewall cannot be deleted until all VPC endpoint associations are removed
For more information about unsharing firewalls, see [Unsharing a shared Network Firewall resource](sharing.md#sharing-unshare).

**TLS inspection limitations**  
Firewalls support TLS inspection on the following endpoints:  
+ A firewall's primary endpoints.
+ VPC endpoint associations in the same account as the firewall.
A firewall can't have both a TLS inspection configuration and a VPC endpoint association in a different account from the firewall. If a firewall has a TLS inspection configuration, you can't add a VPC endpoint association from another account; and if a firewall has a VPC endpoint association from another account, you can't add a TLS inspection configuration to its policy.  
For details, see [Troubleshooting firewall endpoint failures in AWS Network Firewall](firewall-troubleshooting-endpoint-failures.md) and [Inspecting SSL/TLS traffic with TLS inspection configurations in AWS Network Firewall](tls-inspection-configurations.md).

**NAT/Proxy firewalls**  
For a NAT/Proxy firewall, each VPC can have at most one firewall endpoint for the firewall in each Availability Zone, counting the firewall's own endpoints. Traffic from the association leaves through the firewall's NAT gateway in the same Availability Zone, and the proxy hostname resolves in the associated VPC. To create the association, you must have permission to associate a Route 53 private hosted zone with the VPC. For information about NAT/Proxy VPC endpoint associations, see [Using the proxy from other VPCs](nfw-proxy-managing.md#nfw-proxy-vpc-endpoint-associations).

**IP address considerations**  
When managing multiple VPCs:  
+ Exercise caution with overlapping IP address ranges
+ Security and network policies apply consistently across overlapping IP ranges in different VPCs
+ Configure the `HOME_NET` setting explicitly in firewall policies to include associated endpoints
For more information on potential error scenarios and how to resolve them, see [Troubleshooting firewall endpoint failures in AWS Network Firewall](firewall-troubleshooting-endpoint-failures.md).

**Overlapping CIDR ranges**  
When VPCs with firewall endpoints use overlapping CIDR ranges, IP addresses alone can't tell their traffic apart. You can instead match traffic by the VPC that contains the firewall endpoint it entered through, using the `aws_firewall_endpoint_vpc` rule option. For more information, see [Filtering traffic by firewall endpoint VPC](stateful-rule-groups-endpoint-vpc.md).