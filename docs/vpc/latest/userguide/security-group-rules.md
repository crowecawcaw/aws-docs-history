

# Security group rules

The rules of a security group control the inbound traffic that's allowed to reach the resources that are associated with the security group. The rules also control the outbound traffic that's allowed to leave them.

You can add or remove rules for a security group (also referred to as *authorizing* or *revoking* inbound or outbound access). A rule applies either to inbound traffic (ingress) or outbound traffic (egress). You can grant access to a specific source or destination.

**Topics**
+ [Security group rule basics](#security-group-rule-characteristics)
+ [Components of a security group rule](#security-group-rule-components)
+ [Security group referencing](#security-group-referencing)
+ [Security group size](#security-group-size)
+ [Maximum rules (MaxRules)](#security-group-max-rules)
+ [Stale security group rules](#vpc-stale-security-group-rules)

## Security group rule basics
<a name="security-group-rule-characteristics"></a>

The following are the characteristics of security group rules:
+ You can specify allow rules, but not deny rules.
+ When you first create a security group, it has no inbound rules. Therefore, no inbound traffic is allowed until you add inbound rules to the security group.
+ When you first create a security group, it has an outbound rule that allows all outbound traffic from the resource. You can remove the rule and add outbound rules that allow specific outbound traffic only. If your security group has no outbound rules, no outbound traffic is allowed.
+ When you associate multiple security groups with a resource, the rules from each security group are aggregated to form a single set of rules that are used to determine whether to allow access.
+ When you add, update, or remove rules, your changes are automatically applied to all resources associated with the security group. For instructions, see [Configure security group rules](working-with-security-group-rules.md).
+ The effect of some rule changes can depend on how the traffic is tracked. For more information, see [Connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html) in the *Amazon EC2 User Guide*.
+ When you create a security group rule, AWS assigns a unique ID to the rule. You can use the ID of a rule when you use the API or CLI to modify or delete the rule.

**Limitation**  
Security groups cannot block DNS requests to or from the Route 53 Resolver, sometimes referred to as the 'VPC\+2 IP address' (see [Amazon Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html) in the *Amazon Route 53 Developer Guide*), or as [AmazonProvidedDNS](DHCPOptionSet.md). To filter DNS requests through the Route 53 Resolver, use [Route 53 Resolver DNS Firewall](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html).

## Components of a security group rule
<a name="security-group-rule-components"></a>

The following are the components of inbound and outbound security group rules:
+ **Protocol**: The protocol to allow. The most common protocols are 6 (TCP), 17 (UDP), and 1 (ICMP).
+ **Port range**: For TCP, UDP, or a custom protocol, the range of ports to allow. You can specify a single port number (for example, `22`), or range of port numbers (for example, `7000-8000`).
+ **ICMP type and code**: For ICMP, the ICMP type and code. For example, use type 8 for ICMP Echo Request or type 128 for ICMPv6 Echo Request. For more information, see [Rules for ping/ICMP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-rules-reference.html#sg-rules-ping) in the *Amazon EC2 User Guide*.
+ **Source or destination**: The source (inbound rules) or destination (outbound rules) for the traffic to allow. Specify one of the following:
  + A single IPv4 address. You must use the `/32` prefix length. For example, `203.0.113.1/32`. 
  + A single IPv6 address. You must use the `/128` prefix length. For example, `2001:db8:1234:1a00::123/128`.
  + A range of IPv4 addresses, in CIDR block notation. For example, `203.0.113.0/24`.
  + A range of IPv6 addresses, in CIDR block notation. For example, `2001:db8:1234:1a00::/64`.
  + The ID of a prefix list. For example, `pl-1234abc1234abc123`. For more information, see [Managed prefix lists](managed-prefix-lists.md).
  + The ID of a security group. For example, `sg-1234567890abcdef0`. For more information, see [Security group referencing](#security-group-referencing).
+ **(Optional) Description**: You can add a description for the rule, which can help you identify it later. A description can be up to 255 characters in length. Allowed characters are a-z, A-Z, 0-9, spaces, and .\_-:/()\#,@[]\+=;{}\!$\*.

For examples, see [Security group rules for different use cases](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-rules-reference.html) in the *Amazon EC2 User Guide*.

## Security group referencing
<a name="security-group-referencing"></a>

When you specify a security group as the source or destination for a rule, the rule affects all instances that are associated with the security groups. The instances can communicate in the specified direction, using the private IP addresses of the instances, over the specified protocol and port.

For example, the following represents an inbound rule for a security group that references security group sg-0abcdef1234567890. This rule allows inbound SSH traffic from the instances associated with sg-0abcdef1234567890.


| Source | Protocol | Port range | 
| --- | --- | --- | 
| {{sg-0abcdef1234567890}} | TCP | 22 | 

When referencing a security group in a security group rule, note the following:
+ You can reference a security group in the inbound rule of another security group if any of the following is true:
  + The security groups are associated with the same VPC.
  + There is a peering connection between the VPCs that the security groups are associated with.
  + There is a transit gateway between the VPCs that the security groups are associated with.
+ You can reference a security group in the outbound rule if any of the following is true:
  + The security groups are associated with the same VPC.
  + There is a peering connection between the VPCs that the security groups are associated with.
+ No rules from the referenced security group are added to the security group that references it.
+ For inbound rules, the EC2 instances associated with a security group can receive inbound traffic from the private IP addresses from the network interfaces for the EC2 instances associated with the referenced security group.
+ For outbound rules, the EC2 instances associated with a security group can send outbound traffic to the private IP addresses from the network interfaces for the EC2 instances associated with the referenced security group.
+ We do not authorize against referenced security groups in the following actions: `AuthorizeSecurityGroupIngress`, `AuthorizeSecurityGroupEgress`, `RevokeSecurityGroupIngress`, and `RevokeSecurityGroupEgress`. We only check whether the security group exists. This results in the following:
  + Specifying the referenced security group in IAM policies for these actions has no effect.
  + When a referenced security group is owned by another account, the owner account does not receive CloudTrail events for these actions.

**Limitation**

If you configure routes to forward the traffic between two instances in different subnets through a middlebox appliance, you must ensure that the security groups for both instances allow traffic to flow between the instances. The security group for each instance must reference the private IP address of the other instance or the CIDR range of the subnet that contains the other instance as the source. If you reference the security group of the other instance as the source, this does not allow traffic to flow between the instances.

**Example**

The following diagram shows a VPC with subnets in two Availability Zones, an internet gateway, and an Application Load Balancer. Each Availability Zone has a public subnet for web servers and a private subnet for database servers. There are separate security groups for the load balancer, the web servers, and the database servers. Create the following security group rules to allow traffic.
+ Add rules to the load balancer security group to allow HTTP and HTTPS traffic from the internet. The source is 0.0.0.0/0.
+ Add rules to the security group for the web servers to allow HTTP and HTTPS traffic only from the load balancer. The source is the security group for the load balancer.
+ Add rules to the security group for the database servers to allow database requests from the web servers. The source is the security group for the web servers.

![Architecture with web and db servers, security groups, internet gateway, and load balancer.](https://docs.aws.amazon.com/vpc/latest/userguide/images/security-group-referencing.png)


## Security group size
<a name="security-group-size"></a>

The type of source or destination determines how each rule counts toward the maximum number of rules that you can have per security group. The maximum is the security group's MaxRules value, or the Inbound or outbound rules per security group quota if MaxRules isn't set.
+ A rule that references a CIDR block counts as one rule.
+ A rule that references another security group counts as one rule, no matter the size of the referenced security group.
+ A rule that references a customer-managed prefix list counts as the maximum size of the prefix list. For example, if the maximum size of your prefix list is 20, a rule that references this prefix list counts as 20 rules.
+ A rule that references an AWS-managed prefix list counts as the weight of the prefix list. For example, if the weight of the prefix list is 10, a rule that references this prefix list counts as 10 rules. For more information, see [Available AWS-managed prefix lists](working-with-aws-managed-prefix-lists.md#available-aws-managed-prefix-lists).

Prefix list counts apply to MaxRules the same way they apply to the quota. MaxRules applies separately to IPv4 inbound, IPv4 outbound, IPv6 inbound, and IPv6 outbound rules.

## Maximum rules (MaxRules)
<a name="security-group-max-rules"></a>

By default, every security group in your account can have the same maximum number of rules. The Inbound or outbound rules per security group quota (60 by default) sets this maximum. With MaxRules, you can set a different maximum for individual security groups, and you can associate security groups with different rule limits with the same network interface.

Use MaxRules to give a security group a larger number of rules when a workload needs them. You can keep other security groups smaller. Without MaxRules, you must raise the account-level quota, which applies to every security group in your account and can leave rules unused in some of your security groups. With MaxRules, you set the rule limit for each security group separately.

For example, you can associate the following security groups with one network interface:
+ Security group A has a MaxRules value of 150, for the database tier.
+ Security group B has a MaxRules value of 80, for the application tier.
+ Security group C has a MaxRules value of 70, for management access.

The MaxRules values add up to 300, which is the default value of the Security group rules per network interface quota.

MaxRules is optional. If you don't set MaxRules on a security group, the security group continues to use the Inbound or outbound rules per security group quota. You don't need to make any changes.

### How MaxRules works
<a name="security-group-max-rules-how"></a>

MaxRules works in the following ways:
+ MaxRules applies separately to IPv4 inbound rules, IPv4 outbound rules, IPv6 inbound rules, and IPv6 outbound rules. For example, if you set MaxRules to 100, the security group can have up to 100 rules in each of those four categories.
+ The MaxRules value must be at least 1 and can't be more than your Security group rules per network interface quota. For an existing security group, the value must be greater than or equal to the highest rule count among the four categories.
+ The sum of the MaxRules values of all security groups that are associated with a network interface can't exceed your Security group rules per network interface quota. The default is 300, and you can request an increase to a maximum of 1,000. Amazon VPC checks the sum when you associate a security group with a network interface and when you change a MaxRules value.
+ The Security groups per network interface quota doesn't apply to a network interface that has at least one security group with MaxRules. Such a network interface can have up to 16 security groups, as long as it stays within your Security group rules per network interface quota.
+ Rules count toward MaxRules in the same way that they count toward the quota. For example, a rule that references a customer-managed prefix list counts as the maximum size of the prefix list.

### Security groups with and without MaxRules on a network interface
<a name="security-group-max-rules-mixed"></a>

You can associate security groups that have MaxRules and security groups that don't have MaxRules with the same network interface. This way, you can move to MaxRules one security group at a time. Security groups without MaxRules continue to use the Inbound or outbound rules per security group quota.

While a network interface has this mix, every security group on it counts as the full Inbound or outbound rules per security group quota (60 by default) toward your Security group rules per network interface quota. In addition, no MaxRules value can be higher than the Inbound or outbound rules per security group quota. With the default quotas, that allows 5 security groups (5 × 60 = 300). To use higher values or more security groups, set MaxRules on every security group on the network interface. For instructions, see [Move existing network interfaces to MaxRules](set-security-group-max-rules.md#move-network-interfaces-max-rules).

### Shared security groups
<a name="security-group-max-rules-shared"></a>

Only the owner of a shared security group can set or remove its MaxRules value. The value applies to every network interface that uses the security group, including network interfaces in participant accounts. When a participant associates a shared security group with a network interface, Amazon VPC checks the sum of the MaxRules values. Amazon VPC compares the sum to the Security group rules per network interface quota of the network interface owner. For more information, see [Share security groups with AWS Organizations](security-group-sharing.md).

### Supported resources
<a name="security-group-max-rules-supported"></a>

MaxRules is supported for network interfaces that are used by Amazon EC2 instances (including Amazon EC2 Auto Scaling groups), Amazon EKS, Elastic Load Balancing (Application Load Balancers, Network Load Balancers, and Classic Load Balancers), Amazon RDS, Amazon API Gateway, and AWS Client VPN.

### Set and manage MaxRules
<a name="security-group-max-rules-manage"></a>

To create a security group with MaxRules, see [Create a security group for your VPC](creating-security-groups.md). To change, view, or remove MaxRules, see [Set the maximum number of rules for a security group](set-security-group-max-rules.md).

## Stale security group rules
<a name="vpc-stale-security-group-rules"></a>

If your VPC has a VPC peering connection with another VPC, or if it uses a VPC shared by another account, a security group rule in your VPC can reference a security group in that peer VPC or shared VPC. This allows resources that are associated with the referenced security group and those that are associated with the referencing security group to communicate with each other. For more information, see [Update your security groups to reference peer security groups](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-security-groups.html) in the *Amazon VPC Peering Guide*.

If you have a security group rule that references a security group in a peer VPC or shared VPC, the rule is marked as stale when the referenced security group is deleted or the VPC peering connection is deleted. You can delete stale security group rules as you would any other security group rule.