

# AWS PrivateLink for Amazon Location

With AWS PrivateLink for Amazon Location, you can provision *interface Amazon VPC endpoints* (interface endpoints) in your virtual private cloud (Amazon VPC). These endpoints are directly accessible from applications that are on premises over VPN and Direct Connect, or in a different AWS Region over [Amazon VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html). Using AWS PrivateLink and interface endpoints, you can simplify private network connectivity from your applications to Amazon Location.

Applications in your VPC don't need public IP addresses to communicate with Amazon Location interface VPC endpoints for Amazon Location operations. Interface endpoints are represented by one or more elastic network interfaces (ENIs) that are assigned private IP addresses from subnets in your Amazon VPC. Requests to Amazon Location over interface endpoints stay on the Amazon network. You can also access interface endpoints in your Amazon VPC from on-premises applications through Direct Connect or AWS Virtual Private Network (Site-to-Site VPN). For more information about how to connect your Amazon VPC with your on-premises network, see the [Direct Connect User Guide](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html) and the [AWS Site-to-Site VPN User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html).

For general information about interface endpoints, see [Interface Amazon VPC endpoints (AWS PrivateLink)](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) in the *AWS PrivateLink Guide*.

**Topics**
+ [Types of Amazon VPC endpoints for Amazon Location Service](#types-of-vpc-endpoints-for-al)
+ [Considerations when using AWS PrivateLink for Amazon Location Service](#privatelink-considerations)
+ [Create an interface endpoint for Amazon Location Service](#al-creating-vpc)
+ [Access Amazon Location API operations from Amazon Location interface endpoints](#accessing-apis-from-interface-endpoints)
+ [Update an on-premises DNS configuration](#updating-on-premises-dns-config)
+ [Create an Amazon VPC endpoint policy for Amazon Location](#creating-vpc-endpoint-policy)

## Types of Amazon VPC endpoints for Amazon Location Service
<a name="types-of-vpc-endpoints-for-al"></a>

You can use one type of Amazon VPC endpoint to access Amazon Location Service: *interface endpoints* (by using AWS PrivateLink). *Interface endpoints* use private IP addresses to route requests to Amazon Location from within your Amazon VPC, on premises, or from an Amazon VPC in another AWS Region by using Amazon VPC peering. For more information, see [What is Amazon VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) and [Transit Gateway vs Amazon VPC peering](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/vpc-to-vpc-connectivity.html).

Interface endpoints are compatible with gateway endpoints. If you have an existing gateway endpoint in the Amazon VPC, you can use both types of endpoints in the same Amazon VPC.

Interface endpoints for Amazon Location have the following properties:
+ Your network traffic remains on the AWS network
+ Use private IP addresses from your Amazon VPC to access Amazon Location Service
+ Allows access from on premises
+ Allows access from an Amazon VPC endpoint in another AWS Region by using Amazon VPC peering or AWS Transit Gateway
+ Interface endpoints are billed

## Considerations when using AWS PrivateLink for Amazon Location Service
<a name="privatelink-considerations"></a>

Amazon VPC considerations apply to AWS PrivateLink for Amazon Location Service. For more information, see [Interface endpoint considerations](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) and [AWS PrivateLink quotas](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-limits-endpoints.html) in the *AWS PrivateLink Guide*. In addition, the following restrictions apply.

AWS PrivateLink for Amazon Location Service doesn't support the following:
+ API key authentication
+ Transport Layer Security (TLS) 1.1
+ Private and Hybrid Domain Name System (DNS) services

Amazon VPC endpoints:
+ Partially support [Amazon Location Service Maps API](https://docs.aws.amazon.com/location/latest/APIReference/API_Operations_Amazon_Location_Service_Maps_V2.html) operations. You can call `GetTile` through a VPC endpoint, but not `GetGlyphs`, `GetSprites`, or `GetStyleDescriptor`. These three operations return static map assets (fonts, icons, and style definitions). To render maps in an application that uses a VPC endpoint, use one of the following approaches:
  + **Bundle the assets with your application** – Package the fonts, icons, and style definitions with your client application. Your application then sends only `GetTile` requests, which go through the VPC endpoint.
  + **Split traffic between the VPC endpoint and the public endpoint** – Send `GetTile` requests through the VPC endpoint, and send `GetGlyphs`, `GetSprites`, and `GetStyleDescriptor` requests to the public Amazon Location endpoint as unsigned requests. These three operations don't require authentication. This approach requires your application to have internet access to the public endpoint.
+ Don't support cross-region requests. Ensure that you create your endpoint in the same region where you plan to issue your API calls to Amazon Location Service.
+ Only support Amazon-provided DNS through Amazon Route 53. If you want to use your own DNS, use conditional DNS forwarding. For more information, see [DHCP Options Sets](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_DHCP_Options.html) in the *Amazon VPC User Guide*. 
+ Must allow incoming connections on port 443 from the private subnet of the VPC through the security group attached to the VPC endpoint

You can submit up to 50,000 requests per second for each AWS PrivateLink endpoint that you enable.

**Note**  
Interface endpoints don't support API key authentication. Requests that pass an API key through an interface endpoint fail with `MissingAuthenticationTokenException`. To use API keys, send requests to the public Amazon Location endpoint instead.

**Note**  
Network connectivity timeouts to AWS PrivateLink endpoints are not within the scope of Amazon Location error responses and need to be appropriately handled by your applications connecting to the AWS PrivateLink endpoints.

## Create an interface endpoint for Amazon Location Service
<a name="al-creating-vpc"></a>

You can create an interface endpoint for Amazon Location Service using either the Amazon VPC Console or the AWS Command Line Interface (AWS CLI). For more information, see [Create an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) in the *AWS PrivateLink Guide*.

There are six different VPC endpoints, one for each feature offered by Amazon Location Service.


| Category | Endpoint | 
| --- | --- | 
| Maps | `com.amazonaws.{{region}}.geo.maps` | 
| Places | `com.amazonaws.{{region}}.geo.places` | 
| Routes | `com.amazonaws.{{region}}.geo.routes` | 
| Geofences | `com.amazonaws.{{region}}.geo.geofencing` | 
| Trackers | `com.amazonaws.{{region}}.geo.tracking` | 
| Metadata | `com.amazonaws.{{region}}.geo.metadata` | 

**For example: **

```bash
com.amazonaws.{{us-east-2}}.geo.maps
```

After you create the endpoint, you have the option to enable a private DNS hostname. To enable, select **Enable Private DNS Name** in the Amazon VPC Console when you create the VPC endpoint. 

If you enable private DNS for the interface endpoint, you can make API requests to Amazon Location Service service using its default Regional DNS name. The following examples show the default Regional DNS names format. 
+ `maps.geo.{{region}}.amazonaws.com`
+ `places.geo.{{region}}.amazonaws.com`
+ `routes.geo.{{region}}.amazonaws.com`
+ `tracking.geo.{{region}}.amazonaws.com`
+ `geofencing.geo.{{region}}.amazonaws.com`
+ `metadata.geo.{{region}}.amazonaws.com`

The previous DNS names are for IPv4 domains. The following IPV6 DNS names can also be used for interface endpoints.
+ `maps.geo.{{region}}.api.aws`
+ `places.geo.{{region}}.api.aws`
+ `routes.geo.{{region}}.api.aws`
+ `tracking.geo.{{region}}.api.aws`
+ `geofencing.geo.{{region}}.api.aws`
+ `metadata.geo.{{region}}.api.aws`

## Access Amazon Location API operations from Amazon Location interface endpoints
<a name="accessing-apis-from-interface-endpoints"></a>

You can use the [AWS CLI](https://docs.aws.amazon.com/cli/latest/reference/location/) or [AWS SDKs](https://docs.aws.amazon.com/location/latest/developerguide/dev-sdks.html) to access Amazon Location API operations through Amazon Location interface endpoints.

**Example: Create a VPC endpoint**

```bash
aws ec2 create-vpc-endpoint \
--region us-east-1 \
--service-name location-service-name \
--vpc-id client-vpc-id \
--subnet-ids client-subnet-id \
--vpc-endpoint-type Interface \
--security-group-ids client-sg-id
```

**Example: Modify a VPC endpoint**

```bash
aws ec2 modify-vpc-endpoint \
--region us-east-1 \
--vpc-endpoint-id client-vpc-endpoint-id \
--policy-document policy-document \ #example optional parameter
--add-security-group-ids security-group-ids \ #example optional parameter 
# any additional parameters needed, see PrivateLink documentation for more details
```

## Update an on-premises DNS configuration
<a name="updating-on-premises-dns-config"></a>

When using endpoint-specific DNS names to access the interface endpoints for Amazon Location, you don't have to update your on-premises DNS resolver. You can resolve the endpoint-specific DNS name with the private IP address of the interface endpoint from the public Amazon Location DNS domain. 

Use interface endpoints to access Amazon Location without a gateway endpoint or an internet gateway in the Amazon VPC

Interface endpoints in your Amazon VPC can route both in-Amazon VPC applications and on-premises applications to Amazon Location over the Amazon network.

## Create an Amazon VPC endpoint policy for Amazon Location
<a name="creating-vpc-endpoint-policy"></a>

You can attach an endpoint policy to your Amazon VPC endpoint that controls access to Amazon Location. The policy specifies the following information: 
+ The AWS Identity and Access Management (IAM) principal that can perform actions
+ The actions that can be performed
+ The resources on which actions can be performed

**Example:** Sample VPCe policy for accessing Amazon Location Service Places APIs:

```bash
{
	"Version": "2012-10-17",		 	 	 
	"Statement": [
		{
			"Sid": "AllowAccessToLocationServicePlacesOperations",
			"Effect": "Allow",
			"Action": [
				"geo-places:*",
				"geo:*"
			],
			"Resource": [
				"arn:aws:geo-places:{{us-east-1}}::provider/default",
				"arn:aws:geo:us-east-1:*:place-index/*"
			]
		}
	]
}
```