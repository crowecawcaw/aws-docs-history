

# Configuring VPC connections in AWS Quick

With a *VPC connection*, AWS Quick reaches data that's available only in your virtual private cloud (VPC), over a private network path that stays off the public internet. For the data sources that can use one, see [Supported VPC data sources](supported-vpc-data-sources.md). You can reach private databases and data that you reach by IP address. To reach data on premises, connect your VPC to your on-premises network with AWS Direct Connect, a VPN, or a proxy.

When you create a VPC connection, AWS Quick adds elastic network interfaces in your VPC. Your route tables, network access control lists (ACLs), subnets, and security groups apply to traffic to and from Quick in the same way that they apply to other traffic in your VPC.

You don't need to be a networking expert to connect a VPC to AWS Quick, because the console has a page for adding your network information. To gather that information, you must understand networking concepts and VPCs, and you must have read-only access to the services. Change your network configuration only with help from a networking expert.

To record data access, you can log Quick operations with AWS CloudTrail, as described in [Monitoring with AWS CloudTrail in AWS Quick](monitoring-with-aws-cloudtrail.md). You can create a dashboard to analyze your CloudTrail logs, and combine Quick logs with logs from your other AWS services to see how your data is used.

**Topics**
+ [VPC terminology](vpc-terminology.md)
+ [Supported VPC data sources](supported-vpc-data-sources.md)
+ [Setting up a VPC for AWS Quick](setting-up-vpc.md)
+ [Finding information to connect to a VPC](finding-information-to-connect-to-vpc.md)
+ [Creating and managing VPC connections](#vpc-creating-a-connection-in-quicksight)
+ [Creating a VPC connection in the console](creating-vpc-connection-in-console.md)
+ [Creating a VPC connection with the AWS CLI](creating-vpc-connection-with-aws-cli.md)
+ [Testing a VPC connection in AWS Quick](testing-vpc-connection.md)

## Creating and managing VPC connections
<a name="vpc-creating-a-connection-in-quicksight"></a>

Account administrators can create, edit, and delete a VPC connection in the AWS Quick console or with the AWS CLI. For the steps, see the following pages:
+ [Creating a VPC connection in the console](creating-vpc-connection-in-console.md)
+ [Creating a VPC connection with the AWS CLI](creating-vpc-connection-with-aws-cli.md)
+ [Testing a VPC connection in AWS Quick](testing-vpc-connection.md)