

# Setting up a VPC for AWS Quick

To set up a VPC to use with AWS Quick, you must have access to Amazon VPC and Amazon EC2. You must also have access to each AWS database service that you plan to add to Quick. You can use the console, or you can use the AWS Command Line Interface (AWS CLI). For more information about the CLI, see the [AWS Command Line Interface User Guide](https://docs.aws.amazon.com/cli/latest/userguide/). To work with the CLI, go to [https://aws.amazon.com/cli/](https://aws.amazon.com/cli/).

Before you begin to set up your VPC connection in AWS Quick, make sure that you understand the components of a VPC deployment. As part of that, familiarize yourself with the VPC's subnets and security groups in relation to the destinations (databases) that you want to reach from AWS Quick. To set up a successful VPC connection, make sure that the following components work together to allow network traffic to pass between AWS Quick and your data source:
+ The Amazon VPC service
+ The subnets that your data source is using
+ The AWS Quick elastic network interfaces and the subnets they use
+ The route table
+ Inbound and outbound rules for these security groups:
  + Security group for your VPC. We recommend you create a new security group to isolate the rules on the VPC security group from the rules on the AWS Quick network interface's security group).
  + Security group attached to the AWS Quick network interface.
  + Security group attached to the database server (for each database server that you want to use).
+ (Optional) Amazon Route 53 Resolver inbound endpoints for private DNS resolution.

The following sections describe each network component and its role in the network configuration of your VPC and your AWS Quick VPC connection. AWS Quick creates a network interface during setup, called the *AWS Quick network interface*.

If your VPC is already configured, see [Finding information to connect to a VPC](finding-information-to-connect-to-vpc.md).

**Topics**
+ [VPC](#vpc-amazon-virtual-private-cloud)
+ [Subnets](#vpc-subnets)
+ [Configuring security groups for a VPC connection in AWS Quick](configuring-security-groups-for-vpc-connection.md)
+ [Route table](#vpc-route-table)
+ [AWS Quick elastic network interface](#vpc-qeni)
+ [Inbound endpoints for Amazon Route 53 Resolver](#vpc-route-53)

## VPC
<a name="vpc-amazon-virtual-private-cloud"></a>

A *virtual private cloud (VPC)* is a virtual network dedicated to your AWS account. The Amazon VPC service that provides it is a networking layer for your AWS resources. Using Amazon VPC, you can define a virtual network in your own logically isolated area within the AWS Cloud. A VPC closely resembles a traditional network that you might operate in your own data center, with the benefits of using the AWS scalable infrastructure. Amazon VPC for Amazon EC2 virtual computing environments, known as *instances*, can be used for a variety of AWS resources. 

VPCs offer options that allow for flexibility in a secure environment, for example:
+ To configure your VPC, you can set its IP address range, create subnets, configure route tables, network gateways, network interfaces, and security settings.
+ To make the AWS Cloud an extension of your data center, you can connect your VPC to your own corporate data center.
+ You can connect your instances in the VPC to the internet, or keep your instances isolated on a private network.
+ To protect the resources in each subnet, you can use multiple layers of security, including security groups and network access control lists (ACLs). 

For more information, see the [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html). 

If you have a default VPC and don't specify a subnet when you launch an instance, the instance is launched into your default VPC. You can launch instances into your default VPC without needing to know anything about Amazon VPC. 

If you don't already have a VPC or want to use a new one, you can create one by following the instructions in [Getting started with Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-getting-started.html) in the *Amazon VPC User Guide*. This section offers guidance on how to set up your VPC. The guidance includes options for public and private subnets and for AWS Site-to-Site VPN access for your corporate network (known as *on-premises access*). You can also use VPC peering or Direct Connect to reach an on-premises database instance. 

**Using the AWS CLI**

You can start to set up a VPC in Amazon EC2 by using the [`aws ec2 create-vpc`](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc.html) command. To learn more about VPC settings for the AWS CLI, see [Examples for VPC](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Scenarios.html) in the *Amazon VPC User Guide*.

**Using the Amazon EC2 console**

To view your VPC or create a new one in Amazon EC2, sign in to the AWS Management Console and open the Amazon VPC console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/). To create a new VPC, choose **Launch VPC Wizard** and follow the instructions. Note your new VPC ID for future reference. To view VPCs, choose **Your VPCs** on the left side.

**Amazon VPC resources in VPC guides and AWS Support articles**

For general information, see [Working with VPCs and subnets](https://docs.aws.amazon.com/vpc/latest/userguide/working-with-vpcs.html).

For step-by-step instructions for setting up a VPC, see the following topics (choose the ones that relate to your scenario):
+ [Create an IPv4 VPC and subnets using the AWS CLI](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-subnets-commands-example.html)
+ [Sharing public subnets and private subnets](https://docs.aws.amazon.com/vpc/latest/userguide/example-vpc-share.html)
+ [Working with site-to-site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/working-with-site-site.html)
+ [AWS Site-to-Site VPN Network Administrator Guide](https://docs.aws.amazon.com/vpc/latest/adminguide/Welcome.html) (choose your network device for specific instructions)
+  [Generic Customer Gateway Device Without Border Gateway Protocol](https://docs.aws.amazon.com/vpc/latest/adminguide/GenericConfigNoBGP.html#DetailedViewCustomerGateway6) (recommended for customer gateways)

If you want to migrate data source instances into the same VPC, see the following AWS Support articles:
+ [How do I change the VPC for an Amazon RDS DB instance?](https://aws.amazon.com/premiumsupport/knowledge-center/change-vpc-rds-db-instance/)
+ [How do I move my EC2 instance to another subnet, Availability Zone, or VPC?](https://aws.amazon.com/premiumsupport/knowledge-center/move-ec2-instance/)
+ [How do I move my Amazon Redshift cluster from one VPC to another VPC?](https://aws.amazon.com/premiumsupport/knowledge-center/move-redshift-cluster-vpcs/)

For troubleshooting information, see [How do I troubleshoot issues with VPC route tables?](https://aws.amazon.com/premiumsupport/knowledge-center/troubleshoot-vpc-route-table/), an article with video created by AWS Support.

## Subnets
<a name="vpc-subnets"></a>

A *subnet* is a range of IP addresses in your VPC. You need to provide at least two subnets to create a VPC connection. Each subnet must belong a different availability zone. You can attach AWS resources, such as Amazon EC2 instances and Amazon RDS DB instances, to subnets. You can create subnets to group instances together according to your security and operational needs.

For AWS Quick to connect to your database, the network needs to route traffic to the data sources that you want to reach from one of the subnets used by the AWS Quick network interface. AWS Quick determines which subnet to route traffic through on the backend. If the availability zone that the subnet is attached to experiences an outage, AWS Quick reroutes the traffic to one of the other subnets that are configured in the VPC connection. If the data sources are on different subnets, make sure that there is a route from the AWS Quick network interface to your database instance. By default, each subnet in a VPC is associated with one main route table and can reach the other subnets. For more information, see [VPC and Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html) and [Network ACLs](https://docs.aws.amazon.com/vpc//latest/userguide/vpc-connection-network-acls.html) in the *Amazon VPC User Guide.*

If you use Amazon RDS, DB instances are associated with a subnet group that you can view either in the Amazon RDS console ([https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/)) or in the VPC console. For troubleshooting connectivity to Amazon RDS, see the AWS Support article [How can I troubleshoot connectivity to an Amazon RDS instance that uses a public or private subnet of a VPC?](https://aws.amazon.com/premiumsupport/knowledge-center/rds-connectivity-instance-subnet-vpc/)

## Route table
<a name="vpc-route-table"></a>

To use VPC peering or Direct Connect to reach an on-premises database instance, update the route table that's associated with the VPC you're using with AWS Quick. For more information on route tables, see [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) in the *Amazon VPC User Guide.*

To learn more about VPC peering and view sample scenarios and configurations, see [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) in the *Amazon VPC Peering Guide.* For an example configuration, see [Example: Services using AWS PrivateLink and VPC peering](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-peer-region-example.html) in the *Amazon VPC User Guide.*

**Using the AWS CLI**

The following example creates a route table.

```
aws ec2 create-route-table --vpc-id {{vpc-0daeb67adda59e0cd}}
```

Then you can use the `create-route` command to create a route. For more information and examples, see [create-route](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-route.html) in the *AWS CLI Command Reference.*

For the following examples to work, make sure that you have a subnet in the VPC associated with the route table. The first example describes the route table with the specified VPC ID. The second one describes the route table with the specified route table ID. 

```
aws ec2 describe-route-tables \
--filters "Name=vpc-id,Values={{vpc-0daeb67adda59e0cd}}" 

aws ec2 describe-route-tables \
--route-table-ids {{rtb-45ac473a}}
```

The following example describes the specified associations between a specific VPC and your local gateway route tables.

```sh
aws ec2 describe-local-gateway-route-table-vpc-associations
--filters "Name=vpc-id,Values={{vpc-0daeb67adda59e0cd}}"
```

## AWS Quick elastic network interface
<a name="vpc-qeni"></a>

The *AWS Quick elastic network interface* is a logical networking component in a VPC that represents a virtual network card. Quick creates at least two of these network interfaces to use with a VPC connection based off of the subnets that are attached to it. Then you add the VPC connection to each AWS Quick Sight data source you create. The Quick network interface alone doesn't give Quick direct access to your databases. The VPC connection works only for the AWS Quick Sight data sources that are configured to use it.

When you use the AWS Quick Sight data source to query a database or other instance within your VPC, all the network traffic from AWS Quick originates from this AWS Quick network interface. Because the AWS Quick network interface exists inside your VPC, traffic originating from it can reach destinations within your VPC by using their private IP addresses. Each AWS Quick network interface gets its own private IP address that comes from the subnet you configure. The private IP address is unique for each AWS account, unlike the public IP range.

## Inbound endpoints for Amazon Route 53 Resolver
<a name="vpc-route-53"></a>

*Amazon Route 53 Resolver* provides DNS query capabilities to your VPC. Route 53 Resolver resolves all local DNS queries and recursively looks up any DNS queries that aren't local on public DNS servers. 

AWS Quick can't directly use Route 53 Resolver to query private DNS servers. However, you can set up Route 53 Resolver inbound endpoints to make these queries indirectly. For more information about inbound endpoints, see [Forwarding inbound DNS queries to your VPCs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-inbound-queries.html) in the *Route 53 Resolver Developer Guide*. To use inbound endpoints in AWS Quick, provide the IP addresses of the endpoints for **DNS resolver endpoints** when you create a VPC connection.