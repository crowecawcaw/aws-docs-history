

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Access Amazon EKS using AWS PrivateLink

You can use AWS PrivateLink to create a private connection between your VPC and Amazon Elastic Kubernetes Service. You can access Amazon EKS as if it were in your VPC, without the use of an internet gateway, NAT device, VPN connection, or AWS Direct Connect connection. Instances in your VPC don’t need public IP addresses to access Amazon EKS.

You establish this private connection by creating an interface endpoint powered by AWS PrivateLink. We create an endpoint network interface in each subnet that you enable for the interface endpoint. These are requester-managed network interfaces that serve as the entry point for traffic destined for Amazon EKS.

For more information, see [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html) in the * AWS PrivateLink Guide*.

## Before you begin
<a name="vpc-endpoint-prerequisites"></a>

Before you start, make sure you have performed the following tasks:
+ Review [Access an AWS service using an interface VPC endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html#considerations-interface-endpoints) in the * AWS PrivateLink Guide* 

## Considerations
<a name="vpc-endpoint-considerations"></a>
+  **Support and Limitations**: Amazon EKS interface endpoints enable secure access to all Amazon EKS API actions from your VPC but come with specific limitations: they do not support access to Kubernetes APIs, as these have a separate private endpoint, you cannot configure Amazon EKS to be accessible only through the interface endpoint. The cluster OIDC discovery and JWKS endpoint used by IAM roles for service accounts (IRSA) is also served from a separate interface endpoint with its own service name and access-control behavior; see [Access the cluster OIDC endpoint using AWS PrivateLink](#oidc-vpc-interface-endpoints).
+  **Pricing**: Using interface endpoints for Amazon EKS incurs standard AWS PrivateLink charges: hourly charges for each endpoint provisioned in each Availability Zone, data processing charges for traffic through the endpoint. To learn more, see [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/).
+  **Security and Access Control**: We recommend enhancing security and controlling access with these additional configurations—use VPC endpoint policies to control access to Amazon EKS through the interface endpoint, associate security groups with endpoint network interfaces to manage traffic, use VPC flow logs to capture and monitor IP traffic to and from the interface endpoints, with logs publishable to Amazon CloudWatch or Amazon S3. To learn more, see [Control access to VPC endpoints using endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) and [Logging IP traffic using VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html).
+  **Connectivity Options**: Interface endpoints offer flexible connectivity options using **on-premises access** (connect your on-premises data center to a VPC with the interface endpoint using AWS Direct Connect or AWS Site-to-Site VPN) or via **inter-VPC connectivity** (use AWS Transit Gateway or VPC peering to connect other VPCs to the VPC with the interface endpoint, keeping traffic within the AWS network).
+  **IP Version Support**: Endpoints created before August 2024 support only IPv4 using eks.region.amazonaws.com. New endpoints created after August 2024 support dual-stack IPv4 and IPv6 (e.g., eks.region.amazonaws.com, eks.region.api.aws).
+  **Regional Availability**: AWS PrivateLink for the EKS API is not available in Asia Pacific (Malaysia) (ap-southeast-5), Asia Pacific (Thailand) (ap-southeast-7), Mexico (Central) (mx-central-1), and Asia Pacific (Taipei) (ap-east-2) regions. AWS PrivateLink support for eks-auth (EKS Pod Identity) is available in the Asia Pacific (Malaysia) (ap-southeast-5) region. AWS PrivateLink for the cluster OIDC endpoint (`com.amazonaws.region-code.oidc-eks`) is available in most AWS Regions.

## Create an interface endpoint for Amazon EKS
<a name="vpc-endpoint-create"></a>

You can create an interface endpoint for Amazon EKS using either the Amazon VPC console or the AWS Command Line Interface (AWS CLI). For more information, see [Create a VPC endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html#create-interface-endpoint-aws) in the * AWS PrivateLink Guide*.

Create an interface endpoint for Amazon EKS using the following service names:

### EKS API
<a name="_eks_api"></a>
+ com.amazonaws.region-code.eks
+ com.amazonaws.region-code.eks-fips (for FIPS-compliant endpoints)

If anything in your VPC reads the cluster’s OIDC discovery document or keys, also create the cluster OIDC endpoint. For more information, see [Private DNS and dual-stack names](#oidc-vpc-endpoint-private-dns).

### EKS Auth API (EKS Pod Identity)
<a name="_eks_auth_api_eks_pod_identity"></a>
+ com.amazonaws.region-code.eks-auth

### EKS cluster OIDC endpoint (IRSA discovery / JWKS)
<a name="_eks_cluster_oidc_endpoint_irsa_discovery_jwks"></a>
+ com.amazonaws.region-code.oidc-eks

This endpoint has access-control behavior that differs from the EKS API endpoints. For more information, see [Access the cluster OIDC endpoint using AWS PrivateLink](#oidc-vpc-interface-endpoints).

### EKS console resource views
<a name="_eks_console_resource_views"></a>
+ com.amazonaws.region-code.eks-proxy

This endpoint service backs cluster resource views in AWS consoles. It is consumed by AWS-managed consoles and services, not called directly by your applications (there is no public SDK or CLI). Create this endpoint when your VPC has no internet egress, or when you override the `eks.region-code.amazonaws.com` zone in a private hosted zone. It is required in those cases for console resource views to work.

This endpoint registers two private DNS names:
+  `eks-proxy.region-code.api.aws` (dual-stack)
+  `eks-proxy.eks.region-code.amazonaws.com` (IPv4; use this on IPv4-only networks)

## Private DNS feature for Amazon EKS interface endpoints
<a name="vpc-endpoint-private-dns"></a>

The private DNS feature, enabled by default for interface endpoints of Amazon EKS and other AWS services, facilitates secure and private API requests using default Regional DNS names. This feature ensures that API calls are routed through the interface endpoint over the private AWS network, enhancing security and performance.

The private DNS feature activates automatically when you create an interface endpoint for Amazon EKS or other AWS services. To enable, you need to configure your VPC correctly by setting specific attributes:
+  **enableDnsHostnames**: Allows instances within the VPC to have DNS hostnames.
+  **enableDnsSupport**: Enables DNS resolution throughout the VPC.

For step-by-step instructions to check or modify these settings, see [View and update DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-dns.html#vpc-dns-updating).

### DNS names and IP address types
<a name="_dns_names_and_ip_address_types"></a>

With the private DNS feature enabled, you can use specific DNS names to connect to Amazon EKS, and these options evolve over time:
+  **eks.region.amazonaws.com**: The traditional DNS name, resolving only to IPv4 addresses before August 2024. For existing endpoints updated to dual-stack, this name resolves to both IPv4 and IPv6 addresses.
+  **eks.region.api.aws**: Available for new endpoints created after August 2024, this dual-stack DNS name resolves to both IPv4 and IPv6 addresses.

After August 2024, new interface endpoints come with two DNS names, and you can opt for the dual-stack IP address type. For existing endpoints, updating to dual-stack modifies **eks.region.amazonaws.com** to support both IPv4 and IPv6.

### Using the Private DNS feature
<a name="_using_the_private_dns_feature"></a>

Once configured, the private DNS feature can be integrated into your workflows, offering the following capabilities:
+  **API Requests**: Use the default Regional DNS names, either `eks.region.amazonaws.com` or `eks.region.api.aws`, based on your endpoint’s setup to make API requests to Amazon EKS.
+  **Application Compatibility**: Your existing applications that call EKS APIs require no changes to leverage this feature.
+  ** AWS CLI with Dual-Stack**: To use the dual-stack endpoints with the AWS CLI, see the [Dual-stack and FIPS endpoints](https://docs.aws.amazon.com/sdkref/latest/guide/feature-endpoints.html) configuration in the * AWS SDKs and Tools Reference Guide*.
+  **Automatic Routing**: Any call to the Amazon EKS default service endpoint is automatically directed through the interface endpoint, ensuring private and secure connectivity.

## Access the cluster OIDC endpoint using AWS PrivateLink
<a name="oidc-vpc-interface-endpoints"></a>

Each Amazon EKS cluster publishes a public OpenID Connect (OIDC) discovery document and JSON Web Key Set (JWKS) at its OIDC issuer URL. IAM roles for service accounts (IRSA) uses this endpoint to publish the cluster’s public signing keys. Tools that set up IRSA or validate tokens directly retrieve keys from this endpoint.

You can use AWS PrivateLink to reach this OIDC endpoint privately from your VPC, without internet egress. This is useful for private or no-egress VPCs where in-VPC tooling needs to reach the OIDC endpoint, for example, creating the cluster’s IAM OIDC identity provider (`eksctl`, Terraform, or the AWS CLI), or running your own token validators inside the VPC. Previously, reaching this endpoint required internet access or DNS workarounds (see [containers-roadmap\#2038](https://github.com/aws/containers-roadmap/issues/2038) on GitHub).

Create an interface endpoint for the cluster OIDC endpoint using the following service name:
+  `com.amazonaws.region-code.oidc-eks` 

### Considerations
<a name="oidc-vpc-endpoint-considerations"></a>
+  **This endpoint does not support VPC endpoint policies.** The OIDC discovery and JWKS documents are served anonymously. This is required by the OpenID Connect specification and is how IRSA works: validators fetch public keys without presenting credentials. Because requests carry no IAM principal or action, a VPC endpoint policy has nothing to evaluate against. This endpoint accepts only the default full-access policy. Control who can reach the endpoint with the security groups on the endpoint network interfaces and with subnet routing.
+  **Private connectivity is not an authorization boundary.** Reaching the OIDC endpoint over AWS PrivateLink keeps this traffic on the AWS network — it does not, by itself, control who can assume an IAM role. The data served is public key material. The trust policy of the assumed role enforces IRSA authorization, not the network path used to reach the OIDC endpoint. This enforcement happens when a workload calls `sts:AssumeRoleWithWebIdentity`. Control which workloads can assume a role with the `aud` and `sub` conditions in the role’s trust policy; see [Assign IAM roles to Kubernetes service accounts](associate-service-account-role.md).
+  ** AWS STS validates tokens on its own path.** This endpoint does not affect how AWS STS validates IRSA tokens. When a workload calls `AssumeRoleWithWebIdentity`, STS fetches the cluster’s JWKS from within AWS, not through your VPC or this endpoint. Creating this endpoint, or overriding OIDC DNS in your VPC, does not change token validation. To also keep the workload’s `AssumeRoleWithWebIdentity` call private, create an AWS STS interface endpoint and configure the regional STS endpoint separately; see [Configure the AWS Security Token Service endpoint for a service account](https://docs.aws.amazon.com/eks/latest/userguide/configure-sts-endpoint.html).
+  **Pricing:** Standard AWS PrivateLink charges apply. See [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/).

### Private DNS and dual-stack names
<a name="oidc-vpc-endpoint-private-dns"></a>

Amazon EKS serves each cluster’s OIDC discovery document and JWKS at two hostnames: the issuer hostname, and a dual-stack hostname for clients that need IPv6 connectivity.

Every cluster’s OIDC issuer URL uses the `oidc.eks.region-code.amazonaws.com` hostname, for both IPv4 and IPv6 clusters. In the China Regions, the hostname is `oidc.eks.region-code.amazonaws.com.cn`. Use the cluster’s issuer URL for its IAM OIDC identity provider and in role trust policies. For more information about IAM OIDC identity providers, see [Create an IAM OIDC provider for your cluster](enable-iam-roles-for-service-accounts.md).

The dual-stack hostname is `oidc-eks.region-code.api.aws`, which resolves to both IPv4 and IPv6 addresses. In the China Regions, the dual-stack hostname is `oidc-eks.region-code.api.amazonwebservices.com.cn`.

The dual-stack hostname isn’t an issuer. The discovery document from either hostname has the same `issuer` and `jwks_uri` values, and both use the `oidc.eks` hostname.

The interface endpoint registers both hostnames as private DNS names. With private DNS enabled (the default), both hostnames resolve to your interface endpoint. A client that follows a token’s issuer URL, or that uses the dual-stack hostname, reaches the endpoint privately.

**The EKS API endpoint affects the issuer hostname**  
When your VPC has an interface endpoint for the EKS API (`com.amazonaws.region-code.eks`) with private DNS enabled, the issuer hostname `oidc.eks.region-code.amazonaws.com` doesn’t resolve in the VPC. This happens even if the VPC has internet access. The private DNS zone for `eks.region-code.amazonaws.com` also covers the issuer hostname, but has no record for it. Applications in the VPC that validate service account tokens against the issuer URL then fail with a DNS error. To resolve the issuer hostname, create the `com.amazonaws.region-code.oidc-eks` endpoint in the same VPC with private DNS enabled.