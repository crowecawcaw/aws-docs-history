

# Configuring ODB peering to an Amazon VPC in Oracle Database@AWS

*ODB peering* is a user-created network connection that enables traffic to be routed privately between an Amazon VPC and an ODB network. After you create a peering connection using the console, CLI, or API, make sure to update your VPC route tables and configure DNS resolution. For a conceptual overview of ODB peering, see [ODB peering](how-it-works.md#how-it-works.peering). When creating the ODB peering connection, you can opt for implicit network route management to skip [Configuring VPC route tables for ODB peering](#configure-routes). To enact this feature as part of the Peering Connection workflow, specify the VPC (or underlying subnet) Route Table to which a managed route should be added.

## Creating an ODB peering connection in Oracle Database@AWS
<a name="network-peering"></a>

**Note**  
Now, you can have up to 125 ODB peering connections between your Amazon VPCs and ODB network, allowing you to establish low-latency connectivity at scale between your Exadata databases in your ODB network and applications in your VPCs.

With ODB peering connections, you can establish private network connectivity between your Oracle Exadata infrastructure and the applications running in your Amazon VPCs. Each ODB peering connection is a separate resource that you can create, view, and delete independently of the ODB network.

When you create or update an ODB peering connection, you specify peer network CIDRs, which are the IP address ranges from the peer network that the ODB network accepts traffic from. A peer network CIDR is an advertised route, so you can specify any IPv4 prefix from /0 to /32, including a summarized supernet (for example, 10.0.0.0/8) or a default route (0.0.0.0/0). When CIDRs overlap, longest-prefix match applies. The most specific matching CIDR always wins, so a supernet or default route only carries traffic that no more-specific route already handles. Specifying narrower CIDRs limits access to required subnets for segmentation. Specifying a supernet or default route simplifies route management when many destinations are reachable through a transit Amazon VPC.

**Note**  
A default route (0.0.0.0/0) here refers only to the peer network CIDR on the peering connection. It does not make the ODB network the default gateway for your Amazon VPC. Existing peering connections continue to work and do not need to be recreated to use broader CIDRs.

You can create the following types of ODB peering connections:

**Same-account ODB peering**  
You can create an ODB peering connection between an ODB network and an Amazon VPC in the same AWS account.

**Cross-account ODB peering**  
You can create an ODB peering connection between an ODB network in one account and an Amazon VPC in a different account, after the ODB network has been shared using AWS RAM. VPC owner accounts can manage CIDR ranges specified in the peering connection without also owning the ODB network.

**Important**  
Currently, your Amazon VPC must have at least one subnet in the Availability Zone where you deployed your ODB network. If it doesn't, the console shows the peering connection as available. However, you can't send cross-Availability Zone (cross-AZ) traffic between your Amazon VPC and the ODB network. You don't need to add any resources to the subnet.

### Peering connection limits
<a name="peering-limit"></a>

You can create up to 125 peerings for a single ODB network.

Peer network CIDRs are subject to the same restricted IP address ranges as the ODB network, even when you use a supernet or the default route 0.0.0.0/0. For the list of restricted ranges, see [Restrictions for IP addresses in the ODB network](getting-started.md#getting-started-ip-restrict).

### Console
<a name="CreatePeering.CON"></a>

1. Sign in to the AWS Management Console and open the Oracle Database@AWS console at [https://console.aws.amazon.com/odb/](https://console.aws.amazon.com/odb/).

1. In the navigation pane, choose **ODB peering connections**.

1. Choose **Create ODB peering connection**.

1. (Optional) For **ODB peering name**, enter a unique name for your connection.

1. For **ODB network**, choose the ODB network to peer.

1. For **Peer network**, choose the Amazon VPC to peer with your ODB network.

1. (Optional) For **Peer network route table**, specify the VPC Table for which the route should be added by ODB as part of the Peering Connection workflow. You can also follow [Configuring VPC route tables for ODB peering](#configure-routes) instead.

1. (Optional) For **Peer network CIDRs**, specify additional CIDR blocks from the peer VPC that can access the ODB network. If you don't specify CIDRs, all CIDRs from the peer VPC are allowed access.

1. (Optional) In **Tags**, add a key and value pair.

1. Choose **Create ODB peering connection**.

After creating an ODB peering connection, ensure that all your Amazon VPC route tables are configured to route traffic to the peered ODB network. For more information, see [Configuring VPC route tables for ODB peering](#configure-routes). Note that Oracle Database@AWS automatically configures the ODB network route tables.

### AWS CLI
<a name="CreatePeering.CLI"></a>

To create an ODB peering connection, use the `create-odb-peering-connection` command.

```
aws odb create-odb-peering-connection \
    --odb-network-id {{odbnet-1234567890abcdef}} \
    --peer-network-id {{vpc-abcdef1234567890}}
```

To limit access to the ODB network to specific CIDR ranges, use the `--peer-network-cidrs-to-be-added` parameter. If you don't specify CIDR ranges, all ranges have access.

To adopt implicit network route management, use the `--peer-network-route-table-ids` parameter.

```
aws odb create-odb-peering-connection \
    --odb-network-id {{odbnet-1234567890abcdef}} \
    --peer-network-id {{vpc-abcdef1234567890}} \
    --peer-network-route-table-ids {{rtb-1234567890abcdefg}} \
    --peer-network-cidrs-to-be-added {{"10.0.1.0/24,10.0.2.0/24"}}
```

To summarize many destinations behind a transit Amazon VPC into a single entry, specify a supernet or a default route:

```
aws odb create-odb-peering-connection \
    --odb-network-id {{odbnet-1234567890abcdef}} \
    --peer-network-id {{vpc-abcdef1234567890}} \
    --peer-network-cidrs-to-be-added {{"10.0.0.0/8"}}
```

To list your ODB peering connections, use the `list-odb-peering-connections` command.

```
aws odb list-odb-peering-connections
```

To get details about a specific ODB peering connection, use the `get-odb-peering-connection` command. 

```
aws odb get-odb-peering-connection \
    --odb-peering-connection-id {{odbpcx-1234567890abcdef}}
```

### Updating an ODB peering connection
<a name="updating-peering"></a>

You can update an existing ODB peering connection to add or remove peer network CIDRs. You control which subnets in the peer VPC have access to your ODB network.

#### Console
<a name="UpdatePeering.CON"></a>

1. Sign in to the AWS Management Console and open the Oracle Database@AWS console at [https://console.aws.amazon.com/odb/](https://console.aws.amazon.com/odb/).

1. In the navigation pane, choose **ODB peering connections**.

1. Select the ODB peering connection that you want to update.

1. Choose **Actions**, and then choose **Update peering connection**.

1. In the **Peer network CIDRs** section, add or remove CIDR blocks as needed:
   + To add CIDRs, choose **Add CIDR** and enter the CIDR block.
   + To remove CIDRs, choose the **X** next to the CIDR block you want to remove.

1. Choose **Update peering connection**.

#### AWS CLI
<a name="UpdatePeering.CLI"></a>

To add peer network CIDRs to an ODB peering connection, specify the parameter `--peer-network-cidrs-to-be-added` in the `update-odb-peering-connection` command.

```
aws odb update-odb-peering-connection \
    --odb-peering-connection-id {{odbpcx-1234567890abcdef}} \
    --peer-network-cidrs-to-be-added {{"10.0.1.0/24,10.0.3.0/24"}}
```

To remove peer network CIDRs from an ODB peering connection, specify the parameter `--peer-network-cidrs-to-be-removed` in the `update-odb-peering-connection` command.

```
aws odb update-odb-peering-connection \
    --odb-peering-connection-id {{odbpcx-1234567890abcdef}} \
    --peer-network-cidrs-to-be-removed {{"10.0.1.0/24,10.0.3.0/24"}}
```

You can add and remove CIDRs in the same command. Because more-specific routes always win, you can add a summarizing supernet before removing the specific CIDRs that it replaces, with no interruption to traffic:

```
aws odb update-odb-peering-connection \
    --odb-peering-connection-id {{odbpcx-1234567890abcdef}} \
    --peer-network-cidrs-to-be-added {{"10.0.0.0/16"}} \
    --peer-network-cidrs-to-be-removed {{"10.0.0.0/24,10.0.1.0/24"}}
```

### Advanced peered-CIDR routing
<a name="advanced-peered-cidr"></a>

The following routing patterns rely on longest-prefix match, where the most specific matching CIDR always wins. You can combine broad and narrow CIDRs across peering connections and let longest-prefix match resolve them.

#### Supernet CIDR for transit VPC architectures
<a name="supernet-transit-vpc"></a>

A single supernet (for example, 10.0.0.0/8) on the transit Amazon VPC peering summarizes every destination reachable behind a transit gateway, instead of listing each CIDR. More-specific CIDRs on other peerings still win through longest-prefix match.

#### Zero-downtime route summarization
<a name="zero-downtime-summarization"></a>

Add the summarizing supernet first. Traffic stays on the existing specific CIDRs because they are more specific. Verify the configuration, and then remove the specific CIDRs so that traffic shifts to the supernet. Neither transition causes an outage. Overlap on the same peering is allowed.

#### Default route to AWS
<a name="default-route-to-aws"></a>

Register 0.0.0.0/0 on the transit Amazon VPC peering so that all OCI traffic that no more-specific route handles forwards to AWS. A directly peered Amazon VPC CIDR on another peering still wins for its range.

#### Peered CIDR that encompasses the ODB network client subnet
<a name="peered-cidr-encompass-client-subnet"></a>

A peered CIDR can contain (encompass) the ODB network client subnet, as long as the two are not identical. Longest-prefix match keeps client-subnet traffic on the local route, and other traffic that matches the peered CIDR routes to AWS.

### Rules and limitations for peered CIDRs
<a name="peered-cidr-rules"></a>
+ A given CIDR, including a supernet or 0.0.0.0/0, can appear on only one peering connection per ODB network. You cannot use identical prefixes on two peerings because there is no longest-prefix-match tiebreaker.
+ The Amazon VPC CIDRs of two VPCs that are directly peered to the same ODB network must not overlap, and their subnets must not be identical. Peer network CIDRs advertised as routes can overlap, but this restriction applies to the underlying Amazon VPC address space of directly peered VPCs.
+ A peered CIDR can encompass the ODB network client subnet but must not be identical to it.

**Note**  
The ODB network validates that directly peered Amazon VPC CIDRs do not overlap when you create or update a peering connection. It does not revalidate afterward. If you add a CIDR to a VPC that is already peered, for example by associating a secondary CIDR block, you can introduce an overlap that was not present when the peering was created. If two directly peered VPCs then contain identical subnets, return traffic can be routed to the wrong VPC, which causes intermittent or broken connectivity. You are responsible for keeping the CIDRs of directly peered VPCs non-overlapping, including any CIDRs that you add after you create the peering connection.

### MTU
<a name="peering-mtu"></a>

The *maximum transmission unit (MTU)* can vary because of internal network encapsulation between OCI and AWS.

**MTU mismatch causes dropped packets**  
The link between OCI and AWS doesn't support Path MTU Discovery (PMTUD). The link drops packets that are larger than its MTU without notice. To avoid dropped packets, you must set the MTU of your resources to match the link MTU.

Always test the MTU for your network. To find the MTU, follow the instructions in [Finding the MTU](https://docs.oracle.com/en-us/iaas/Content/Network/Troubleshoot/connectionhang.htm#Finding) on the Oracle Cloud Infrastructure Documentation website. After you test, set the MTU on both your AWS resources and your OCI resources, such as your Amazon EC2 instances and Exadata VMs, to the tested value.

## Configuring VPC route tables for ODB peering
<a name="configure-routes"></a>

This step is optional if networking route management is used at creation time.

A route table contains a set of rules, called routes, that determine where network traffic from your subnet or gateway is directed. The destination CIDR in a route table is a range of IP addresses where you want traffic to go. If you specified a VPC for ODB peering to your ODB network, update your VPC route table with the destination IP range in your ODB network. For more information about ODB peering, see [ODB peering](how-it-works.md#how-it-works.peering).

To update a route table, use the AWS CLI `ec2 create-route` command. The following examples updates Amazon VPC route tables. For more information, see [Configuring VPC route tables for ODB peering](#configure-routes).

```
aws ec2 create-route \
    --route-table-id {{rtb-1234567890abcdef}} \
    --destination-cidr-block {{10.0.0.0/16}} \
    --odb-network-arn {{arn:aws:odb:us-east-1:111111111111:odb-network/odbnet_1234567890abcdef}}
```

The ODB network route tables are automatically updated with the VPC CIDRs. To allow access to the ODB network for only specific subnet CIDRs rather than all CIDRs in the VPC, you can specify peer network CIDRs when creating an ODB peering connection or update an existing ODB peering connection to add or remove peered CIDR ranges. Peer network CIDRs (the routes advertised to the ODB network) and your Amazon VPC route table entries serve different purposes and do not need to match. On the Amazon VPC side, you typically continue to route the specific CIDR of the ODB network. When multiple routes match a destination, longest-prefix match applies, and the most specific route is always used.

For more information about VPC route tables, see [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html) in the *Amazon Virtual Private Cloud User Guide* and [ec2 create-route](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-route.html) in the *AWS CLI Command Reference*.

## Configuring DNS for Oracle Database@AWS
<a name="configuring-dns"></a>

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service that you can use for DNS routing. When you create an ODB peering connection between your ODB network and a VPC, you need a mechanism to resolve DNS queries for ODB network resources from within the VPC. You can use Amazon Route 53 to configure the following resources:
+ An outbound endpoint

  The endpoint is required to send DNS queries to the ODB network.
+ A resolver rule

  This rule specifies the domain name of the DNS queries that the Route 53 Resolver forwards to the DNS for the ODB network.

### How DNS works in Oracle Database@AWS
<a name="how-dns-works"></a>

Oracle Database@AWS manages Domain Name System (DNS) configuration for the ODB network automatically. For the domain name, you can either specify a custom prefix for the default domain name `oraclevcn.com` or a fully custom domain name. For more information, see [Step 1: Create an ODB network in Oracle Database@AWS](getting-started.md#getting-started-odb).

When Oracle Database@AWS provisions an ODB network, it creates the following resources:
+ An Oracle Cloud Infrastructure (OCI) virtual cloud network (VCN) with the same CIDR blocks as the ODB network

  This VCN resides in the customer’s linked OCI tenancy. There is a 1:1 mapping between an ODB network and an OCI VCN. Every ODB network is associated with an OCI VCN.
+ A private DNS resolver within the OCI VCN

  This DNS resolver handles DNS queries within the OCI VCN. OCI automation creates records for the VM cluster. Scans use the `*.oraclevcn.com` fully qualified domain name (FQDN).
+ A DNS listening endpoint within the OCI VCN for the private DNS resolver

  You can find the DNS listening endpoint in the ODB network details page on the Oracle Database@AWS console.

### Configuring an outbound endpoint in an ODB network in Oracle Database@AWS
<a name="configuring.endpoint"></a>

An outbound endpoint allows DNS queries to be sent from your VPC to a network or IP address. The endpoint specifies the IP addresses from which queries originate. To forward DNS queries from your VPC to your ODB network, create an outbound endpoint using the Route 53 console. For more information, see [Forwarding outbound DNS queries to your network](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-outbound-queries.html).

**To configure an outbound endpoint in an ODB network**

1. Sign in to the AWS Management Console and open the Route 53 console at [https://console.aws.amazon.com/route53/](https://console.aws.amazon.com/route53/).

1. From the left pane, choose **Outbound endpoints**.

1. On the navigation bar, choose the **Region** for the VPC where you want to create the outbound endpoint.

1. Choose **Create outbound endpoint**.

1. Complete the **General settings for outbound endpoint** section as follows:

   1. Choose a **Security group** that allows outbound TCP and UDP connectivity to the following:
      + IP addresses that the resolvers use for DNS queries on your ODB network
      + Ports that the resolvers use for DNS queries on your ODB network

   1. For **Endpoint Type**, choose **IPv4**.

   1. For **Protocols for this endpoint**, choose **Do53**.

1. In **IP addresses**, provide the following information:
   + Either specify IP addresses or let the Route 53 Resolver choose IP addresses for you from the available addresses in the subnet. Choose a minimum of 2 up to a maximum of 6 IP addresses for DNS queries. We recommend that you choose IP addresses in at least two different Availability Zones.
   + For **Subnet**, choose subnets that have the following:
     + Route tables that include routes to the IP addresses of the DNS listener on ODB network
     + Network access control lists (ACLs) that allow UDP and TCP traffic to the IP addresses and the ports that the resolvers use for DNS queries on ODB network
     + Network ACLs that allow traffic from resolvers on destination port range 1024-65535

1. (Optional) For **Tags**, specify tags for the endpoint.

1. Choose **Submit**.

### Configuring a resolver rule in Oracle Database@AWS
<a name="configuring.resolver"></a>

A resolver rule is a set of criteria that determines how to route DNS queries. Either reuse or create a rule that specifies the domain name of the DNS queries that the resolver forwards to the DNS for the ODB network.

#### Using an existing resolver rule
<a name="existing-rule"></a>

To use an existing resolver rule, your action depends on the type of rule:

A rule for the same domain in the same AWS Region as the VPC in your AWS account  
Associate the rule with your VPC instead of creating a new rule. Choose the rule from the rule dashboard and associate it with the applicable VPCs in the AWS Region.

A rule for the same domain in the same Region as your VPC but in a different account  
Use AWS Resource Access Manager to share the rule from the remote account to your account. When you share a rule, you also share the corresponding outbound endpoint. After you share the rule with your account, choose the rule from the rule dashboard and associate it with the VPCs in your account. For more information, see [Managing forwarding rules](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-rules-managing.html#resolver-rules-managing-sharing).

#### Creating a new resolver rule
<a name="new-rule"></a>

If you can't reuse an existing resolver rule, create a new rule using the Amazon Route 53 console.

**To create a new resolver rule**

1. Sign in to the AWS Management Console and open the Route 53 console at [https://console.aws.amazon.com/route53/](https://console.aws.amazon.com/route53/).

1. From the left pane, choose **Rules**.

1. On the navigation bar, choose the **Region** for the VPC where the outbound endpoint exists.

1. Choose **Create rule**.

1. Complete the **Rule for outbound traffic** sections as follows:

   1. For **Rule type**, choose **Forward rule**.

   1. For **Domain name**, specify the full domain name from ODB network.

   1. For **VPCs that use this rule**, associate it with the VPC from where DNS queries are forwarded to your ODB network.

   1. For **Outbound endpoint**, choose the outbound endpoint that you created in [Configuring an outbound endpoint in an ODB network in Oracle Database@AWS](#configuring.endpoint).
**Note**  
The VPC associated with this rule doesn't need to be the same VPC where you created the outbound endpoint.

1. Complete the **Target IP addresses** section as follows:

   1. For **IP address**, specify the IP address of the DNS listener IP on your ODB network.

   1. For **Port**, specify **53**. This is the port that the resolver uses for DNS queries.
**Note**  
The Route 53 Resolver forwards DNS queries that match this rule and originate from a VPC associated with this rule to the referenced outbound endpoint. These queries are forwarded to the target IP addresses that you specify in the **Target IP addresses**.

   1. For **Transmission protocol**, choose **Do53**.

1. (Optional) For **Tags**, specify tags for the rule.

1. Choose **Submit**.

### Testing your DNS configuration in Oracle Database@AWS
<a name="configuring.testing"></a>

After you have created your outbound endpoint and resolver rule, test to make sure that the DNS resolves correctly. Using an Amazon EC2 instance in your application VPC, perform a DNS resolution as follows:

**For Linux or MacOS**  
Use a command of the form `dig {{record-name}} {{record-type}}`.

**For Windows**  
Use a command of the form `nslookup -type={{record-name}} {{record-type}}`.

## Configuring Multiple Application VPCs for Oracle Database@AWS
<a name="multiple-app-vpcs"></a>

You can configure multiple application VPCs to connect directly to your ODB network through ODB peering connections. This architecture supports the following connectivity patterns:
+ **Multiple VPCs to one ODB network** – Connect multiple application VPCs to a single ODB network
+ **One VPC to multiple ODB networks** – Connect a single application VPC to multiple ODB networks
+ **Multiple VPCs to multiple ODB networks** - Connect multiple application VPCs to multiple ODB networks
+ **Multiple VPCs to multiple ODB networks via TGW** – Connect multiple application VPCs peered with multiple ODB networks with TGW and cloud WAN.

### Architecture
<a name="multiple-app-vpcs-architecture"></a>

The following diagrams show example architectures for multiple application VPC configurations:

**Single AZ with multiple Application VPC peers:**

![ODBNetwork with Oracle Database@AWS connecting to applications in VPC1, VPC2, and VPC3 via ODB Peering.](https://docs.aws.amazon.com/odb/latest/UserGuide/images/Single-AZ-map.png)


**Multi-AZ with a single application VPC peer:**

![Application VPC in two availability zones connected via ODB peering to Oracle Database networks.](https://docs.aws.amazon.com/odb/latest/UserGuide/images/Multi-AZ-single-peering.png)


**Multi-AZ with Data Guard Observer for fast start failover (FSFO):**

![Oracle Database deployment across three AZs with Data Guard replication and observer instance.](https://docs.aws.amazon.com/odb/latest/UserGuide/images/Multipe-AZ-with-DG.png)


**Note**  
Data Guard communications between ODB networks must be routed through the OCI network or a transit gateway with transit VPCs.

### Benefits
<a name="multiple-app-vpcs-benefits"></a>
+ **Direct connectivity** – Application traffic flows directly between VPCs and the ODB network, reducing latency by eliminating intermediate routing hops.
+ **Independent management** – Create, modify, or delete each peering connection independently without affecting other connections.
+ **Network isolation** – Traffic between different application VPCs remains isolated, as each VPC communicates only with the ODB network through its own peering connection.
+ **Flexible scaling** – Add or remove application VPCs or ODB networks as needed by creating or deleting individual peering connections.
+ **Multi-network access** – Connect a single VPC to multiple ODB networks for cross-database operations, migrations, or disaster recovery scenarios.

### Considerations
<a name="multiple-app-vpcs-considerations"></a>

Before implementing this architecture, consider the following:
+ An ODB network supports up to a maximum of 125 peering connections.
+ Each VPC CIDR block consumes routing resources in the ODB network.
+ The Amazon VPC CIDRs of two VPCs that are directly peered to the same ODB network must not overlap. Peer network CIDRs advertised as routes can overlap. For example, a supernet on one peering can contain a more-specific CIDR on another, because longest-prefix match resolves them.
+ A VPC can establish multiple peering connections to different ODB networks, but only one peering connection to each ODB network.
+ Supernet CIDR blocks and a default route (0.0.0.0/0) are supported as peer network CIDRs. When CIDRs overlap, longest-prefix match determines routing.
+ The error message "security rules per network security group count limit exceeded" indicates that you have reached your NSG rule limit on OCI. To fix this issue, you raise the quota limit from the OCI console to increase your NSG rule limit (limit-name: securityrules-per-networksecuritygroup-count). This limit request is auto approved. Once your NSG rules are increased, you can add more ODB peering.
+  ODB networks in US East (N. Virginia) and US West (Oregon) created before February 7, 2026, require a network upgrade before adding more than 1 ODB peering. To upgrade, you need to fully recreate your ODB network. Deletion of ODB network requires you to delete all Exadata VMs but does not require you to delete or recreate your Exadata Infrastructure.

### Prerequisites
<a name="multiple-app-vpcs-prerequisites"></a>

To implement this architecture, you need:
+ An ODB network configured in your AWS account, or access to an ODB network shared with your account via AWS Resource Access Manager. For more information, see [Step 1: Create an ODB network in Oracle Database@AWS](getting-started.md#getting-started-odb).
+ One or more application VPCs in the same AWS Region as the ODB network. For more information, see [Create a VPC](https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html) in the *Amazon Virtual Private Cloud User Guide*.
+ Non-overlapping Amazon VPC CIDR blocks for any VPCs that are directly peered to the same ODB network. (Peer network CIDRs advertised as routes can overlap.)

### Configuration steps
<a name="multiple-app-vpcs-configuration"></a>

1. Identify your application VPCs that require access to the ODB network, or identify the ODB networks that a single VPC needs to access.

1. Verify that the Amazon VPC CIDR blocks of directly peered VPCs do not overlap.

1. Create ODB peering connections for each VPC-to-ODB network relationship that you need to establish.

1. Test connectivity from each application VPC to verify successful communication with the ODB network.

For more information about creating and managing ODB peering connections, see [Creating an ODB peering connection in Oracle Database@AWS](#network-peering).

## Configuring Amazon VPC Transit Gateways for Oracle Database@AWS
<a name="configuring-tgw"></a>

Amazon VPC Transit Gateways is a network transit hub that interconnects virtual private clouds (VPCs) and on-premises networks. Each VPC in the hub-and-spoke architecture can connect to the transit gateway to gain access to other connected VPCs. AWS Transit Gateway supports traffic for both IPv4 and IPv6.

In Oracle Database@AWS, an ODB network supports up to 125 peering connections. You can establish direct peering connections between your ODB network and multiple VPCs. Alternatively, if you connect a transit gateway to a VPC that is peered to an ODB network, you can route traffic from multiple VPCs through this central hub. Applications running in these different VPCs can access an Exadata VM cluster running in your ODB network. On that peering connection, you can advertise a single supernet CIDR or a default route (0.0.0.0/0). This route summarizes every destination reachable behind the transit gateway, instead of listing each CIDR individually.

When you advertise a supernet or default route, the peering connection no longer limits which destinations the ODB network can reach. Control reachability using your transit gateway route tables, security groups, and network ACLs.

The following diagram shows a transit gateway that is connected to two VPCs and one on-premises network. 

![Shows an ODB network peered with a VPC that is connected to a transit gateway. The gateway is connected to a VPC and an on-premises network.](https://docs.aws.amazon.com/odb/latest/UserGuide/images/ODB-tgw.png)


In the preceding diagram, one VPC is peered to an ODB network. In this configuration, the ODB network can route traffic to all VPCs attached to the transit gateway. The route table for each VPC includes both the local route and routes that send traffic destined for the ODB network to the transit gateway.

In AWS Transit Gateway, you're charged for the number of connections that you make to the transit gateway per hour and the amount of traffic that flows through AWS Transit Gateway. For cost information, see [AWS Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/).

### Requirements
<a name="odb-req-tgw"></a>

Make sure your Oracle Database@AWS environment meets the following requirements:
+ The VPC that is peered to your ODB network must have a transit gateway attachment.
**Note**  
If the transit gateway is configured for sharing, it can reside in any account. Thus, the gateway itself doesn't need to be in the same account as the VPC and ODB network.
+ The transit gateway attachment must be in the same Availability Zone (AZ) as the ODB network.

### Limitations
<a name="odb-limit-tgw"></a>

Note the following limitations of Amazon VPC Transit Gateways for Oracle Database@AWS:
+ Amazon VPC Transit Gateways doesn't offer native integration to use an ODB network as an attachment. Therefore, VPC features such as the following aren't available:
  + Resolution of public DNS hostnames to private IP addresses
  + Event notification for changes in the ODB network topology, routing, and connection status
+ Multicast traffic to the ODB network isn't supported.

### Setting up and configuring a transit gateway
<a name="odb-create-tgw"></a>

You create and configure a transit gateway by using the Amazon VPC console or `aws ec2` commands. The following procedure assumes that you don't have an ODB network peered to a VPC in your AWS account. If an ODB network and VPC are already peered in your account, skip steps 1–2.

**Note**  
If you attach or reattach the attachments on your VPC, make sure you re-enter the CIDR ranges for the corresponding ODB peering connection.

**To set up and configure a transit gateway for Oracle Database@AWS**

1. Create an ODB network. For more information, see [Step 1: Create an ODB network in Oracle Database@AWS](getting-started.md#getting-started-odb).

1. Create an ODB peering connection between your ODB network and your VPC. For more information, see [Configuring ODB peering to an Amazon VPC in Oracle Database@AWS](configuring.md).

1. Set up a transit gateway by following the steps in [Get started with using Amazon VPC Transit Gateways](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-getting-started.html). The gateway must be either in the same AWS account as the ODB network and VPC, or shared by another account.
**Important**  
Create the transit gateway attachment in the same AZ as the ODB network.

1. Add CIDR ranges to your ODB network for the VPCs and on-premises networks that you plan to attach to your core network. For more information, see [Updating an ODB peering connection](#updating-peering). 

   If you're using the CLI, run the command `update-odb-network` with `--peered-cidrs-to-be-added` and `--peered-cidrs-to-be-removed`. For more information, see the *[AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/odb/update-odb-network.html)*.

## Configuring AWS Cloud WAN for Oracle Database@AWS
<a name="configuring-cwan"></a>

AWS Cloud WAN is a managed wide-area networking (WAN) service. You can use AWS Cloud WAN to build, manage, and monitor a unified global network that connects resources running across your cloud and on-premises environments. 

In AWS Cloud WAN, a global network is a single, private network that acts as the high-level container for your network objects. A core network is the part of your global network managed by AWS.

AWS Cloud WAN provides the following key benefits:
+ Centralized network management that simplifies operations while maintaining security across multiple Regions
+ Core networks with built-in segmentation to isolate traffic through multiple routing domains
+ Support for policies to automate network management and define consistent configurations across your global network

In Oracle Database@AWS, an ODB network supports up to 125 peering connections. You can connect multiple VPCs directly to your ODB network, or use AWS Cloud WAN for global traffic routing. If you connect a AWS Cloud WAN core network to one or more peered VPCs, it enables global traffic routing. Applications in attached VPCs across multiple Regions can access Exadata VM clusters in your ODB network. You can isolate ODB network traffic in its own segment or enable access to other segments. When you attach a AWS Cloud WAN core network to a peered Amazon VPC, you can advertise a single supernet CIDR or a default route (0.0.0.0/0) on that peering. This route summarizes all destinations reachable through the core network.

The following diagram shows an AWS Cloud WAN core network that is connected to three VPCs and one on-premises network. 

![Shows an ODB network peered with a VPC that is connected to a AWS Cloud WAN core network. The network is connected to three VPCs and an on-premises network.](https://docs.aws.amazon.com/odb/latest/UserGuide/images/odb-cwan.png)


AWS Cloud WAN doesn't offer native integration to use an ODB network as an attachment. Therefore, VPC features such as the following aren't available:
+ Resolution of public DNS hostnames to private IP addresses
+ Event notification for changes in the ODB network topology, routing, and connection status

In AWS Cloud WAN, you're charged hourly for the following:
+ Number of Regions (core network edges)
+ Number of core network attachments
+ The amount of traffic that flows through your core network through the attachments

For detailed pricing information, see [AWS Cloud WAN pricing](https://aws.amazon.com/cloud-wan/pricing/).

**To configure a core network for Oracle Database@AWS**

1. Add CIDR ranges to your ODB network for the VPCs and on-premises networks that you plan to attach to your core network. For more information, see [Updating an ODB peering connection](#updating-peering).
**Note**  
If you attach or reattach the attachments on your VPC, make sure you re-enter the CIDR ranges for the corresponding ODB peering connection.

1. Follow the steps in [Create an AWS Cloud WAN global network and core network](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-getting-started.html).