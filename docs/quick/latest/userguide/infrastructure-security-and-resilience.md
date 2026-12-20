

# Infrastructure security and resilience in AWS Quick

Quick is delivered as a web application, hosted on dedicated Amazon EC2 hosts, separate from AWS virtual private clouds (VPCs). Instead of deploying AWS Quick on your own hosts, you access the AWS Quick service through Regional public endpoints. AWS Quick accesses data sources over a secured internet connection from Regional endpoints. To access data sources that are located inside a corporate network, configure the network to allow access from one of the AWS Quick public IP address blocks. We recommend that you consider using a VPC (a virtual network dedicated to your AWS account). 

For more information, see the following: 
+ [Global Infrastructure: The Most Extensive, Reliable, and Secure Global Cloud Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure)
+ [AWS Regions, websites, IP address ranges, and endpoints](https://docs.aws.amazon.com/quick/latest/userguide/regions-and-ip-ranges.html)
+ [Connecting to a Amazon VPC with AWS Quick](https://docs.aws.amazon.com/quick/latest/userguide/configuring-vpc-connections.html)

As a managed service, Quick is protected by the AWS global network security procedures that are described in the [Amazon Web Services: Overview of Security Processes](https://tinyurl.com/AWSSecurityPaper) paper.

If you use AWS published API calls to access AWS Quick through the network, clients must support Transport Layer Security (TLS) 1.2 or later. Clients must also support cipher suites with perfect forward secrecy (PFS) such as Ephemeral Diffie-Hellman (DHE) or Elliptic Curve Ephemeral Diffie-Hellman (ECDHE). Most modern systems such as Java 7 and later support these modes.

Additionally, requests must be signed by using an access key ID and a secret access key that is associated with an AWS Identity and Access Management (IAM) principal. Or you can use the [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html) (AWS STS) to generate temporary security credentials to sign requests.

You can call these API operations from any network location, but AWS Quick does support resource-based access policies, which can include restrictions based on the source IP address. You can also use AWS Quick policies to control access from specific Amazon Virtual Private Cloud (Amazon VPC) endpoints or specific VPCs. Effectively, this isolates network access to a given AWS Quick resource from only the specific VPC within the AWS network. For more information on using AWS Quick in a VPC, see [Connecting to a Amazon VPC with AWS Quick](https://docs.aws.amazon.com/quick/latest/userguide/configuring-vpc-connections.html).

## Resilience in AWS Quick
<a name="disaster-recovery-resiliency"></a>

Quick is built by AWS and runs on AWS-managed infrastructure. It takes full advantage of the high availability features provided by AWS. 

The AWS global infrastructure is built around AWS Regions and Availability Zones. AWS Regions provide multiple physically separated and isolated Availability Zones, which are connected with low-latency, high-throughput, and highly redundant networking. With Availability Zones, you can design and operate applications and databases that automatically fail over between Availability Zones without interruption. Availability Zones are more highly available, fault tolerant, and scalable than traditional single or multiple data center infrastructures. 

Because AWS Quick is an AWS-managed application, all patches and updates are applied by AWS as needed. 

For more information about AWS Regions and Availability Zones, see [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/).