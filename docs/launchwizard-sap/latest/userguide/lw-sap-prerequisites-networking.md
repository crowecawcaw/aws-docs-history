

# Networking prerequisites for Launch Wizard for SAP

## VPC and subnets
<a name="lw-sap-prerequisites-networking-vpc"></a>

Launch Wizard for SAP deploys SAP systems into an existing VPC that you create and manage. You can create a VPC, subnets, and DNS settings together using the [VPC creation wizard](https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html) in the Amazon VPC console.

### CIDR block
<a name="lw-sap-prerequisites-networking-vpc-cidr"></a>

Select a VPC CIDR block large enough for your current deployment and future growth. SAP environments often expand to include multiple SAP systems and supporting infrastructure within the same VPC.

A `/16` CIDR block (for example, `10.0.0.0/16`) provides 65,536 addresses. This is typically sufficient for SAP workloads with room for growth.

**Note**  
If you plan to connect this VPC to on-premises networks or other VPCs using VPC peering or AWS Transit Gateway, choose a CIDR block that does not overlap with your existing networks. Overlapping CIDR blocks prevent VPC peering and can cause routing conflicts.

### Subnets
<a name="lw-sap-prerequisites-networking-subnets"></a>

Deploy SAP instances in **private subnets** - subnets that do not have a direct route to an internet gateway. Create subnets across multiple Availability Zones, even if your initial deployment requires only one.

The number of subnets depends on your deployment pattern:


| Deployment pattern | Minimum subnet requirement | 
| --- | --- | 
|  **Single instance** (HANA or application server) | One private subnet | 
|  **Distributed** (separate HANA and application server instances) | One private subnet (instances deploy in the same Availability Zone) | 
|  **High availability** (HANA HA or application server HA) | Two private subnets in **different** Availability Zones | 
|  **Scale-out** (HANA scale-out) | One private subnet with enough IP addresses for the primary node, all worker nodes, and the standby node | 

Size your subnets to accommodate multiple deployments over time. A `/22` subnet provides 1,019 usable addresses. You also need at least one public subnet for the NAT gateway.

 AWS reserves five IP addresses in each subnet (the first four and the last address). For details, see [Subnet CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html) in the *Amazon VPC User Guide*.

**Note**  
High availability deployments require an overlay IP address for cluster failover. You will need to identify a CIDR block for the overlay IP when configuring the deployment. For more information, see the [high availability deployment guides](https://docs.aws.amazon.com/sap/latest/sap-hana/sap-hana-pacemaker-sles-concepts.html).

### DNS settings
<a name="lw-sap-prerequisites-networking-dns"></a>

We recommend enabling the following DNS settings on your VPC:
+  **DNS resolution** (`enableDnsSupport = true`) - Enables DNS resolution within the VPC. Required if you use VPC interface endpoints for AWS service connectivity, and used by SAP components that resolve hostnames during installation.
+  **DNS hostnames** (`enableDnsHostnames = true`) - Assigns DNS hostnames to EC2 instances. SAP installation and Launch Wizard for SAP provisioning scripts reference instances by hostname.

## Outbound connectivity
<a name="lw-sap-prerequisites-networking-connectivity"></a>

Launch Wizard for SAP instances require outbound access to the following services during and after deployment:
+  ** AWS Systems Manager** - remote command execution and instance configuration (`ssm`, `ssmmessages`, `ec2messages` endpoints)
+  **Amazon S3** - downloading SAP installation media and SAP HANA backups to and from your S3 bucket
+  ** AWS CloudFormation** - stack signal callbacks during provisioning
+  **Operating system package repositories** - `yum` or `zypper` updates during installation
+  **Operating system registration** - subscription and registration endpoints for Red Hat or SUSE (on-demand images register automatically; BYOS images require outbound access to the vendor’s registration service)

We recommend deploying a **NAT gateway** in a public subnet to provide internet access for operating system package updates and subscription registration. Add a default route (`0.0.0.0/0` → NAT gateway) to the route tables associated with your private subnets.

We also strongly recommend creating **VPC endpoints** for the AWS services listed above. VPC endpoints keep traffic on the AWS network and reduce NAT gateway data processing costs, particularly for large transfers such as downloading SAP installation media from Amazon S3.

Create the following VPC endpoints in your VPC:


| Service | Endpoint type | Endpoint name | 
| --- | --- | --- | 
|  AWS Systems Manager | Interface |  `com.amazonaws.region.ssm`  | 
| SSM Messages | Interface |  `com.amazonaws.region.ssmmessages`  | 
| EC2 Messages | Interface |  `com.amazonaws.region.ec2messages`  | 
|  AWS CloudFormation | Interface |  `com.amazonaws.region.cloudformation`  | 
| Amazon S3 | Gateway |  `com.amazonaws.region.s3`  | 

Replace ` region ` with your AWS Region (for example, `us-west-2`). The Amazon S3 gateway endpoint is free. Interface endpoints incur an hourly charge and data processing fees. For current pricing, see [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/).

**Tip**  
Using VPC endpoints for AWS service traffic and a NAT gateway only for internet-bound traffic minimises NAT gateway data processing costs, which are charged per GB processed.

## Shared VPC environments
<a name="lw-sap-prerequisites-networking-shared-vpc"></a>

If your SAP transport directory or management tools are hosted in a different VPC, configure connectivity between the VPCs using [VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) or [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) before deploying with Launch Wizard for SAP.