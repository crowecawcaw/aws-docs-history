

# How AWS Global Networks for Transit Gateways works

To use global networks for transit gateways, you first create a *global network* to represent your network. Initially, the global network is empty. You then register your existing transit gateways and define your on-premises resources in the global network. This enables you to visualize and monitor your AWS resources and your on-premises networks through the global networks dashboard on the AWS Network Manager console.

After you create your global network, you can monitor your networks through this dashboard. You can view network activity and health using Amazon CloudWatch metrics and Amazon CloudWatch Events. The global networks dashboard can help you identify whether issues in your network are caused by AWS resources, your on-premises resources, or the connections between them.

global networks does not create, modify, or delete your transit gateways and their attachments. To work with transit gateways, use the Amazon VPC console and the Amazon EC2 APIs.

**Topics**
+ [Register transit gateways](#nm-how-it-works-tgws)
+ [Define and associate your on-premises network](#nm-how-it-works-on-premises)
+ [Supported resource types](#nm-supported-resource-type)

## Register transit gateways
<a name="nm-how-it-works-tgws"></a>

You can register transit gateways that are in the same AWS account as your global network. When you register a transit gateway, the following transit gateway attachments are automatically included in your global network:
+ VPCs
+ Site-to-Site VPN connections
+ Direct Connect gateways
+ Transit Gateway Connect
+ Transit gateway peering connections

When you register a transit gateway that has a peering attachment, you can view the peer transit gateway in your global network, but you cannot view its attachments. If you own the peer transit gateway, you can register it in your global network to view its attachments. 

If you delete a transit gateway, it's automatically deregistered from your global network.

### Multi-Region and multi-account network
<a name="multi-region-tgw"></a>

You can create a global network that includes transit gateways in multiple AWS Regions and accounts. This enables you to monitor the global health of your AWS network. In the following diagram, the global network includes a transit gateway in the `us-east-2` Region from Account A and a transit gateway in the `us-west-2` Region from Account B. Each transit gateway has VPC and VPN attachments. You can use the Network Manager console to view and monitor both of the transit gateways and their attachments.

![Multi-Region global network](https://docs.aws.amazon.com/network-manager/latest/tgwnm/images/nm-multi-region-tgw.png)


## Define and associate your on-premises network
<a name="nm-how-it-works-on-premises"></a>

To represent your on-premises network, you add *devices*, *links*, and *sites* to your global network. A site represents the physical location of your branch, office, store, campus, or data center. When you add a site, you can specify the location information, including the physical address and coordinates.

A device represents the physical or virtual appliance that establishes connectivity with a transit gateway over an IPsec tunnel. A link represents a single outbound internet connection used by a device, for example, a 20-Mbps broadband link.

When you create a device, you can specify its physical location, and the site where it's located. A device can have a more specific location than the site, for example, a building in a campus or a floor in a building. When you create a link, you create it for a specific site. You can then associate a device with a link. 

To connect your on-premises network to your AWS resources, associate a customer gateway that's in your global network with the device. If you've created a device to represent a virtual appliance sitting inside your VPC, and you've established a Connect peer from your virtual appliance to your AWS Transit Gateway, associate a Connect peer with the device to connect your virtual appliance network to your AWS resources. In the following diagram, the on-premises network is connected to a transit gateway through a Site-to-Site VPN connection.

![On-premises network](https://docs.aws.amazon.com/network-manager/latest/tgwnm/images/nm-single-device-single-vpn.png)


You can have multiple devices in a site, which you can associate a device with multiple links. For examples, see [AWS Global Networks for Transit Gateways scenarios](gnw-scenarios.md).

You can work with one of our Partners in the AWS Partner Network (APN) to provision and connect your on-premises networks. For more information, see [AWS Network Manager](https://aws.amazon.com/transit-gateway/network-manager).

## Supported resource types
<a name="nm-supported-resource-type"></a>

After you register a transit gateway, you can view and monitor the resources in your global network.


<table>
<tbody>
  <tr><th colspan="2"><b>Amazon VPC resources</b></th></tr>
  <tr><td><b>Resource</b></td><td><b>Related resources</b></td></tr>
  <tr><td>Transit gateway</td><td> <ul><li>Transit gateway attachment</li><li>Transit gateway route table</li></ul> </td></tr>
  <tr><td>Transit gateway attachment</td><td> <ul><li>Direct Connect gateway</li><li>Transit gateway</li><li>Transit gateway attachment</li><li>Transit Gateway Connect peer</li><li>VPC</li><li>VPN connection</li></ul> </td></tr>
  <tr><td>Transit gateway route table</td><td> <ul><li>Transit gateway</li></ul> </td></tr>
  <tr><td>Transit Gateway Connect peer</td><td> <ul><li>Device</li><li>Transit gateway attachment</li></ul> </td></tr>
  <tr><th colspan="2"><b>Site-to-Site VPN resources</b></th></tr>
  <tr><td><b>Resource</b></td><td><b>Related resources</b></td></tr>
  <tr><td>Customer gateway</td><td> <ul><li>Device</li><li>VPN connection</li></ul> </td></tr>
  <tr><td>VPN connection</td><td> <ul><li>Customer gateway</li><li>Transit gateway attachment</li></ul> </td></tr>
  <tr><th colspan="2"><b>Direct Connect resources</b></th></tr>
  <tr><td><b>Resource</b></td><td><b>Related resources</b></td></tr>
  <tr><td>Direct Connect connection</td><td> <ul><li>Virtual interface</li></ul> </td></tr>
  <tr><td>Direct Connect gateway</td><td> <ul><li>Transit gateway attachment</li><li>Virtual interface</li></ul> </td></tr>
  <tr><td>Virtual interface</td><td> <ul><li>Direct Connect connection</li><li>Direct Connect gateway</li></ul> </td></tr>
  <tr><th colspan="2"><b>AWS Network Manager resources</b></th></tr>
  <tr><td><b>Resource</b></td><td><b>Related resources</b></td></tr>
  <tr><td>Connection</td><td> <ul><li>Device</li></ul> </td></tr>
  <tr><td>Device</td><td> <ul><li>Connection</li><li>Customer gateway</li><li>Link</li><li>Site</li><li>Transit Gateway Connect peer</li></ul> </td></tr>
  <tr><td>Link</td><td> <ul><li>Device</li><li>Site</li></ul> </td></tr>
  <tr><td>Site</td><td> <ul><li>Device</li><li>Link</li></ul> </td></tr>
</tbody>
</table>
