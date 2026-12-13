

# Access AWS Continuum using an interface endpoint (AWS PrivateLink)

You can use AWS PrivateLink to create a private connection between your VPC and AWS Continuum. You can access AWS Continuum as if it were in your VPC, without the use of an internet gateway, NAT device, VPN connection, or Direct Connect connection. Instances in your VPC don't need public IP addresses to access AWS Continuum.

You establish this private connection by creating an *interface endpoint*, powered by AWS PrivateLink. We create an endpoint network interface in each subnet that you enable for the interface endpoint. These are requester-managed network interfaces that serve as the entry point for traffic destined for AWS Continuum.

For more information, see [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html) in the *AWS PrivateLink Guide*.

## Considerations for AWS Continuum
<a name="vpc-endpoint-considerations"></a>

Before you set up an interface endpoint for AWS Continuum, review [Considerations](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html#considerations-interface-endpoints) in the *AWS PrivateLink Guide*.

AWS Continuum has two endpoint services, one for each API endpoint. To make every request private, create an interface endpoint for each one:
+ `com.amazonaws.{{region}}.continuum` – The configuration operations, such as managing policies, policy exceptions, and tags. Its private DNS name is `continuum.{{region}}.api.aws`.
+ `com.amazonaws.{{region}}.data-continuum` – The decision operations of Continuum for software supply chain, such as requesting a package decision. Its private DNS name is `data-continuum.{{region}}.api.aws`. For the operations, see [Reviewing package decisions and evidence](sc-decisions.md).

In a Region that has FIPS endpoints, each interface endpoint also resolves the `-fips` name, such as `continuum-fips.{{region}}.api.aws`. For the Regions and endpoints of Continuum for software supply chain, see [Regions and endpoints](software-supply-chain.md#software-supply-chain-regions-endpoints).

Both endpoint services support VPC endpoint policies. By default, the endpoint policy allows full access to AWS Continuum through the interface endpoint.

## Create an interface endpoint for AWS Continuum
<a name="vpc-endpoint-create"></a>

You can create an interface endpoint for AWS Continuum using either the Amazon VPC console or the AWS Command Line Interface (AWS CLI). For more information, see [Create an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html#create-interface-endpoint-aws) in the *AWS PrivateLink Guide*.

Create an interface endpoint for each of the following service names:

```
com.amazonaws.{{region}}.continuum
com.amazonaws.{{region}}.data-continuum
```

If you enable private DNS for the interface endpoints, you can make requests to AWS Continuum using its default Regional DNS names, `continuum.{{region}}.api.aws` and `data-continuum.{{region}}.api.aws`, and the AWS CLI and AWS SDKs use the interface endpoints without any change.

## Create an endpoint policy for your interface endpoint
<a name="vpc-endpoint-policy"></a>

An endpoint policy is an IAM resource that you can attach to an interface endpoint. The default endpoint policy allows full access to AWS Continuum through the interface endpoint. To control the access allowed to AWS Continuum from your VPC, attach a custom endpoint policy to the interface endpoint.

An endpoint policy specifies the following information:
+ The principals that can perform actions (AWS accounts, IAM users, and IAM roles).
+ The actions that can be performed.
+ The resources on which the actions can be performed.

For more information, see [Control access to services using endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) in the *AWS PrivateLink Guide*.

**Example – VPC endpoint policy for AWS Continuum actions**  
The following is an example of a custom endpoint policy. When you attach this policy to the `data-continuum` interface endpoint, it grants access to the listed decision actions for all principals on all resources.

```json
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Principal": "*",
         "Effect": "Allow",
         "Action": [
            "continuum:CreatePackageDecision",
            "continuum:ListPackageDecisions",
            "continuum:GetPackageDecision",
            "continuum:ListDecisionEvidence",
            "continuum:GetVulnerability"
         ],
         "Resource": "*"
      }
   ]
}
```