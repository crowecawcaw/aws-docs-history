

# Document history for IPAM

The following table describes the releases for IPAM.


| Feature | Description | Release Date | 
| --- | --- | --- | 
| [Updates to the AWS managed policy](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | November 19, 2026 | 
| [Updates to the AWS managed policy](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - New policy | New AWSIPAMOutboundServiceRolePolicy and AWSServiceRoleForIPAMOutbound service-linked role for discovering resources in external providers. | October 28, 2026 | 
| [Updates to the AWS managed policy](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | October 15, 2026 | 
| [Updates to the AWS managed policy](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | September 9, 2026 | 
| [Monitor BGP route protection and delegate RPKI for BYOIP prefixes](monitor-bgp-route-security.md) | You can now monitor RPKI validity, ROA strength, and route overlaps for your BYOIP prefixes across accounts and Regions, and delegate ROA management to AWS with delegated RPKI. This feature requires IPAM Advanced Tier. | August 6, 2026 | 
| [Bring your own IP to CloudFront using IPAM](tutorials-byoip-cloudfront.md) | Use IPAM to manage your BYOIP CIDRs for AWS global services, starting with CloudFront anycast services. | November 21, 2025 | 
| [Define public IPv4 allocation strategy with IPAM policies](define-public-ipv4-allocation-strategy-with-ipam-policies.md) | You can now use IPAM policies to define rules that map AWS services to specific IPAM pools, helping define public IPv4 allocation strategy. | November 19, 2025 | 
| [Integrate IPAM with Infoblox infrastructure](integrate-infoblox-ipam.md) | You can now integrate IPAM with Infoblox infrastructure, enabling you to manage AWS IP addresses through your existing Infoblox workflows while gaining cloud-native AWS capabilities. This integration is available for private scopes and requires IPAM Advanced Tier. | November 7, 2025 | 
| [Automate prefix list updates](automate-prefix-list-updates.md) | You can now use IPAM prefix list resolvers to automate prefix list updates based on IPAM pool CIDRs. | October 31, 2025 | 
| [Updates to the AWS managed policy](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | October 23, 2025 | 
| [Manage alarms from IPAM console](cloudwatch-ipam-manage-alarms.md) | You can now create and manage Amazon CloudWatch alarms directly from the IPAM console. IPAM-related alarms will appear as warning bars and visual indicators when in INSUFFICIENT\_DATA or ALARM states. | August 21, 2025 | 
| [Enable cost distribution](ipam-enable-cost-distro.md) | When you enable cost distribution, you distribute the [charges for active IP addresses](pricing-ipam.md) to the accounts using the IP addresses rather than to the IPAM owner. This is useful for large organizations where the delegated IPAM admin manages the IP addresses centrally using IPAM and each account is responsible for their own usage, eliminating the need for manual billing calculations. | May 1, 2025 | 
| [Exclude organizational units from IPAM](exclude-ous.md) | If your IPAM is integrated with AWS Organizations, you can now exclude organizational units from IPAM. IPAM will not manage the IP addresses in accounts in organizational unit exclusions. | November 21, 2024 | 
| [AWS managed policy updates ](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | November 21, 2024 | 
| [Allocate sequential Elastic IP addresses from an IPAM pool](tutorials-eip-pool.md) | IPAM now enables you to provision Amazon-owned public IPv4 blocks to IPAM pools and allocate sequential Elastic IP addresses from those pools to AWS resources. Sequential Elastic IP addresses enable you to simplify your networking and security allowlisting needs. | August 28, 2024 | 
| [Private IPv6 GUA and ULAs](enable-prov-ipv6-gua.md) | You can now provision private IPv6 GUA and ULA ranges to an IPAM pool in a private scope. Private IPv6 addresses are only available in IPAM. For more information about private IPv6 addressing, see [Private IPv6 addresses](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-ip-addressing.html#vpc-ipv6-addresses-private) in the Amazon VPC User Guide. | August 8, 2024 | 
| [IPAM Free and Advanced Tiers](create-ipam.md) | You can now choose between Free Tier and Advanced Tier for your IPAM. | November 17, 2023 | 
| [Public IP insights](view-public-ip-insights.md) | Previously, you could only view public IP insights in a single Region. You can now view public IP insights across Regions. In addition, you can now view [public IP address insights in Amazon CloudWatch](cloudwatch-ipam-res-util.md). | November 17, 2023 | 
| [Plan VPC IP address space for subnet IP allocations](tutorials-subnet-planning.md) | You can now use IPAM to plan for subnet IP space within a VPC and monitor IP address-related metrics at the subnet and VPC level. | November 17, 2023 | 
| [Bring your own ASN (BYOASN)](tutorials-byoasn.md) | You can now bring your own autonomous system number (ASN) to AWS. | November 17, 2023 | 
| [AWS managed policy updates ](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | November 17, 2023 | 
| [AWS managed policy updates ](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | November 1, 2023 | 
| [Resource utilization metrics](cloudwatch-ipam-res-util.md) | IPAM now publishes IP utilization metrics for resources that the IPAM monitors to Amazon CloudWatch. | August 2, 2023 | 
| [Public IP insights](view-public-ip-insights.md) | Public IP insights shows you all public IPv4 addresses used by services in this Region in your account. You can use these insights to identify public IPv4 address usage and view recommendations to release unused Elastic IP addresses. | July 28, 2023 | 
| [AWS managed policy updates ](iam-ipam-managed-pol.md#iam-ipam-managed-pol-updates) - Update to an existing policy | Existing AWSIPAMServiceRolePolicy updated. | January 25, 2023 | 
| [Integrate IPAM with accounts outside of your organization](enable-integ-ipam-outside-org.md)  | You can now manage IP addresses outside of your organization from a single IPAM account and share IPAM pools with the accounts of other AWS Organizations. | January 25, 2023 | 
| Amazon-provided IPv6 contiguous CIDR block for IPAM pools | When you create an IPAM pool in the public scope, you can now provision an Amazon-provided IPv6 contiguous CIDR block to the pool. For more information, see [Create IPv6 address pools in your IPAM](intro-create-ipv6-pools.md). | January 25, 2023 | 
| Initial release | This release introduces Amazon VPC IP Address Manager. | December 2, 2021 | 