

# Supported resources

AWS Ops Agent for networking reads the resources and monitoring data described in this topic. It reads only in the Regions in your network scope where AWS Ops Agent for networking is available.

AWS Ops Agent for networking analyzes network topology and connectivity for one set of resources, and reads network security analysis findings for another set. The two sets differ.

## Resources for network topology and connectivity analysis
<a name="ops-agent-networking-supported-resources-topology"></a>

AWS Ops Agent for networking analyzes network topology and connectivity for the following resources during preview:
+ Amazon VPC – VPCs, subnets, route tables, security groups, network ACLs, internet gateways, NAT gateways, elastic network interfaces, and peering connections.
+ AWS PrivateLink – interface and gateway VPC endpoints.
+ VPC Lattice.
+ AWS Network Firewall – firewall endpoints (stateless rules).
+ AWS Transit Gateway.
+ AWS Cloud WAN.
+ Direct Connect, up to the AWS edge.
+ AWS Site-to-Site VPN, up to the AWS edge.
+ Network Load Balancers.
+ Amazon EC2 instances.

## Resources for network security analysis
<a name="ops-agent-networking-supported-resources-security"></a>

AWS Ops Agent for networking reads network security analysis findings for the following resources during preview:
+ Amazon VPC – VPCs, subnets, internet gateways, NAT gateways, route tables, security groups, network ACLs, elastic network interfaces, VPC endpoints, VPC peering connections, and VPC endpoint services.
+ Amazon EC2 instances.
+ AWS Transit Gateway – transit gateways, transit gateway route tables, and transit gateway attachments.
+ Elastic Load Balancing – Application Load Balancers, Network Load Balancers, target groups, and listeners.
+ AWS Network Firewall – firewalls, firewall policies, and rule groups.
+ AWS WAF – web ACLs.
+ Amazon API Gateway – REST APIs and HTTP APIs, and their stages.
+ Amazon CloudFront – distributions.

## Monitoring and event sources
<a name="ops-agent-networking-supported-resources-monitoring"></a>
+ Amazon CloudWatch – metrics and alarms.
+ Amazon CloudWatch Internet Monitor – monitors and health events.
+ Amazon CloudWatch Network Flow Monitor – monitors and network health indicators.
+ Amazon CloudWatch Network Synthetic Monitor – monitors and network health indicators.
+ AWS Health – networking service events.
+ AWS CloudTrail – resource changes.

## Not supported during preview
<a name="ops-agent-networking-supported-resources-unsupported"></a>
+ IPv6 addresses and dual-stack paths.
+ AWS Client VPN.
+ Resources in Regions that are outside your network scope, or where AWS Ops Agent for networking isn't available.