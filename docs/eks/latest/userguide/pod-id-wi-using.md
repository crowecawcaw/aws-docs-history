

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Using the workload identity

**Note**  
IAM for agents is in preview release for Amazon Elastic Kubernetes Service (Amazon EKS) and is subject to change. It is available in all commercial AWS Regions except Middle East (Bahrain) (`me-south-1`) and Middle East (UAE) (`me-central-1`).

<a name="pod-id-wi-use"></a>After a workload has its identity, how it uses that identity depends on what it is authenticating to. This section covers using the identity within AWS, with systems outside the cluster, and between workloads, including in a service mesh and directly from application code.

## Using the identity in AWS
<a name="pod-id-wi-use-aws"></a>

Within AWS, the workload’s identity is carried automatically on the calls it already makes. A *decorated SigV4 credential* is the same credential the workload’s AWS SDK uses today, with the workload’s identity context added to it, so there is no change to the application and no additional setup.

The following diagram shows a workload using its identity to call an AWS service.

![A Pod gets credentials from the Pod Identity agent and calls Amazon S3 with decorated SigV4 matched by the bucket policy.](https://docs.aws.amazon.com/eks/latest/userguide/images/pod-id-wi-use-aws.png)


Because the identity travels on those calls, you can write an AWS Identity and Access Management (IAM) policy that is scoped to a specific workload. The SPIFFE ID appears in the policy as a condition key, `aws:OriginIdentity/Subject`, so access is granted only when the request carries that workload’s identity.

For example, this policy allows read access to a bucket prefix only for the {{checkout-sa}} workload:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111122223333:role/checkout-role" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/ledger/*",
  "Condition": {
    "StringEquals": {
      "aws:OriginIdentity/Subject": "spiffe://example.prod/111122223333/us-west-2/eks/cluster-1/ns/payments/sa/checkout-sa",
      "aws:OriginIdentity/Issuer": "arn:aws:iam::111122223333:workload-identity-provider/my-provider"
    }
  }
}
```

Match both keys. `aws:OriginIdentity/Subject` is the workload’s SPIFFE ID, and `aws:OriginIdentity/Issuer` is the ARN of the provider that issued it. A SPIFFE ID is unique only within its provider.

The principal remains the IAM role. The workload identity adds the condition, so even if another workload could assume the same role, only the workload carrying this SPIFFE ID satisfies the policy and is granted access.

## Using the identity with systems outside the cluster
<a name="pod-id-wi-use-external"></a>

A workload can use its identity to authenticate to a system outside the cluster, without a shared secret or a long-lived API key. For this, the workload uses its identity as a *JWT-SVID*, a signed token that carries its SPIFFE ID, and presents that token to the external system.

The following diagram shows a workload authenticating to a system outside the cluster.

![A Pod presents a JWT-SVID to an external system, which fetches the provider’s signing keys to verify the token.](https://docs.aws.amazon.com/eks/latest/userguide/images/pod-id-wi-use-external.png)


The external system verifies the token through standard OIDC federation. It is configured once to trust your provider, by trusting the provider’s issuer and recognizing the specific workload identity that is allowed. When the workload presents its token, the external system checks three things: that the token was signed by the trusted issuer, that its subject is the workload identity the rule allows, and that its audience is the external system itself. Only then is the workload authenticated.

The workload’s JWT-SVID carries its SPIFFE ID as the subject and names the external system as the audience:

```json
{
  "iss": "https://<issuer-id>.workloads.tokens.sts.global.api.aws",
  "sub": "spiffe://eks-cluster-1.us-west-2.111122223333.aws.internal/ns/inference/sa/agent-worker",
  "aud": "https://api.example.com",
  "iat": 1790000000,
  "exp": 1790003600
}
```

A workload running in Amazon EKS requests a JWT-SVID scoped to the external system as its audience and presents it to authenticate, in place of a long-lived API key stored in the cluster. For the full tutorial, see [Authenticating to an external system with IAM for agents](pod-id-wi-external.md).

**Note**  
An external system must support this kind of identity federation and be configured to trust your provider before it can accept the workload’s identity. A workload’s identity is not accepted automatically simply because it is presented.

## Using the identity between workloads
<a name="pod-id-wi-use-between"></a>

Workloads can use their identities to authenticate to one another. There are a few ways to consume the identity for this, depending on how your workloads are set up. Each is covered in detail on its own page. The summaries below point you to the right one.

The following diagram shows two workloads authenticating to each other.

![Two Pods authenticate to each other with mutual TLS using X.509-SVIDs from the EKS Pod Identity agent.](https://docs.aws.amazon.com/eks/latest/userguide/images/pod-id-wi-use-between.png)


### In a service mesh
<a name="pod-id-wi-use-mesh"></a>

A service mesh manages how workloads communicate and commonly secures that communication with mutual authentication. With workload identity, the mesh’s proxies present the AWS-issued SPIFFE identity instead of a mesh-only one, so a workload carries the same identity inside the mesh and everywhere else. Use the mesh (Kubernetes-style) template for these workloads. For more information, see [Using IAM for agents with Istio in Amazon EKS](pod-id-wi-istio.md).

### With self-managed Envoy sidecars
<a name="pod-id-wi-use-sidecars"></a>

If you run Envoy sidecars yourself rather than a full mesh product, each Envoy fetches the workload’s X.509-SVID and trust bundle from the EKS Pod Identity agent over the Secret Discovery Service (SDS) and uses them for mutual TLS. For more information, see [Using IAM for agents with self-managed Envoy sidecars in Amazon EKS](pod-id-wi-envoy.md).

### Directly from application code (library or SDK)
<a name="pod-id-wi-use-code"></a>

The EKS Pod Identity agent exposes the SPIFFE Workload API over a unix socket (for example `FetchX509SVID`, `FetchX509Bundles`, `FetchJWTSVID`, `FetchJWTBundles`, and `ValidateJWTSVID`). A workload can consume these directly using a SPIFFE SDK such as [go-spiffe](https://github.com/spiffe/go-spiffe), doing mutual TLS in its own code with no sidecar. This is one of the ways to consume workload identity. It is not the preferred path for most Kubernetes customers, who are better served by the mesh and sidecar models above, but it is fully supported. For more information, see [Using a SPIFFE library for IAM for agents in Amazon EKS](pod-id-wi-library.md).