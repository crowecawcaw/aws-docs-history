

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Enabling workload identity on an Amazon EKS cluster

**Note**  
IAM for agents is in preview release for Amazon Elastic Kubernetes Service (Amazon EKS) and is subject to change. It is available in all commercial AWS Regions except Middle East (Bahrain) (`me-south-1`) and Middle East (UAE) (`me-central-1`).

Before your workloads can get a verifiable identity, enable workload identity on the cluster. This page covers the prerequisites, an end-to-end example, and how to turn on workload identity for a Pod Identity association.

## Prerequisites
<a name="pod-id-wi-prereqs"></a>

Before you enable workload identity on a cluster, make sure the following are in place:
+  **The EKS Pod Identity agent** – Workload identity is delivered through the EKS Pod Identity agent, so the Pod Identity agent must be present on the nodes where your workloads run. How you get it depends on your node type:
  +  **EKS Auto Mode nodes** – The Pod Identity agent is built into the Bottlerocket AMI that Auto Mode uses, so it is already present and there is nothing to install. Workload identity requires the Auto Mode AMI released on November 18, 2026 or later. To move to a newer agent version, roll or recycle your nodes so they come up on the latest AMI. For more information, see [Automate cluster infrastructure with EKS Auto Mode](automode.md).
  +  **Non-Auto-Mode nodes (managed node groups, self-managed nodes, and Karpenter)** – Install the EKS Pod Identity agent add-on yourself. Workload identity requires version v1.5.0-eksbuild.3 or later of the EKS Pod Identity agent add-on. Run the latest version. For more information, see [Set up the Amazon EKS Pod Identity Agent](pod-id-agent-setup.md).

  Workload identity builds on the same Pod Identity setup you use for AWS credentials today.
+  **Supported AMIs** – Workload identity is supported on the AL2023-based EKS-optimized AMIs and on Bottlerocket (used by EKS Auto Mode, with the Pod Identity agent built in). Amazon Linux 2 (AL2) is not supported.
+  **A provider and a template** – Workload identity requires a workload identity provider and a template. The *provider* establishes the *trust domain* and is the authority for the identities issued under it. The *template* defines the shape of the SPIFFE ID and the facts a workload must prove to receive one. You reference both when you enable workload identity on a Pod Identity association.
+  **A signer for the provider** – The provider signs the credentials it issues, and how signing works differs by credential form:
  + For X.509-SVIDs, you bring an AWS Private Certificate Authority (AWS Private CA) resource, and the provider uses it to sign the certificates.
  + For JWT-SVIDs, there is nothing for you to set up. AWS signs the tokens for you.
+  **Permissions to create the association** – The AWS Identity and Access Management (IAM) principal that creates or updates the Pod Identity association needs permission to read and pass the role, the template, and the provider. These permissions are `iam:GetRole` and `iam:PassRole` on the role, `iam:PassWorkloadIdentityTemplate`, `iam:GetWorkloadIdentityTemplate`, and `iam:GetWorkloadIdentityTemplateAttestationPolicy` on the template, and `iam:GetWorkloadIdentityProvider` on the provider. For example:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["iam:GetRole", "iam:PassRole"],
        "Resource": "arn:aws:iam::111122223333:role/checkout-role"
      },
      {
        "Effect": "Allow",
        "Action": [
          "iam:PassWorkloadIdentityTemplate",
          "iam:GetWorkloadIdentityTemplate",
          "iam:GetWorkloadIdentityTemplateAttestationPolicy",
          "iam:GetWorkloadIdentityProvider"
        ],
        "Resource": "*"
      }
    ]
  }
  ```
+  **Permission for the node role** – Add `sts:GetTrustBundles` to the IAM role for your nodes, alongside the permissions from `AmazonEKSWorkerNodePolicy`. For example:

  ```json
  {
    "Effect": "Allow",
    "Action": "sts:GetTrustBundles",
    "Resource": "*"
  }
  ```
+  **Permissions for the workload’s role** – To get X.509-SVIDs or JWT-SVIDs, the IAM role on the workload’s Pod Identity association must allow `sts:GetCertificate` and `sts:GetWebIdentityToken`. For example:

  ```json
  {
    "Effect": "Allow",
    "Action": ["sts:GetWebIdentityToken", "sts:GetCertificate"],
    "Resource": "*",
    "Condition": {
      "StringLike": {
        "aws:OriginIdentity/Subject": "spiffe://example.prod/111122223333/us-west-2/eks/cluster-1/*"
      }
    }
  }
  ```

  The role also needs permission to retrieve trust bundles. This statement has no condition, because the `sts:GetTrustBundles` action doesn’t support resource-level permissions:

  ```json
  {
    "Effect": "Allow",
    "Action": "sts:GetTrustBundles",
    "Resource": "*"
  }
  ```

  To get X.509-SVIDs, the role also needs permission to use your AWS Private CA. Add these actions in a separate statement, without the `aws:OriginIdentity/Subject` condition:

  ```json
  {
    "Effect": "Allow",
    "Action": ["acm-pca:IssueCertificate", "acm-pca:GetCertificate"],
    "Resource": "arn:aws:acm-pca:us-west-2:111122223333:certificate-authority/<ca-id>"
  }
  ```
+  **IMDS configured so that Pods use workload identity rather than the node role** – Set the instance metadata service (IMDS) hop limit to 1 on your nodes. This prevents Pods on the Pod network from reaching IMDS and assuming the node’s IAM role instead of their own workload identity. The rationale is the same as for EKS Pod Identity today: workloads use their own identity, and access follows least privilege.
+  **Private DNS for VPC endpoints, if you use them** – If your cluster reaches AWS through interface VPC endpoints, enable private DNS for both the AWS STS endpoint and the Amazon EKS Auth endpoint. For more information, see [Configure an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html) in the * AWS PrivateLink Guide*.

## Getting started with workload identities
<a name="pod-id-wi-get-started"></a>

To give a workload an identity and use that identity to scope access to an Amazon S3 bucket, complete the following steps. The example uses the {{checkout-sa}} service account in the {{payments}} namespace of the cluster {{prod-cluster-1}}, the IAM role {{checkout-role}} in account `111122223333`, and the bucket `amzn-s3-demo-bucket`. Replace these with your own values. Before you start, make sure the [Prerequisites](#pod-id-wi-prereqs) are in place.

The provider establishes your trust domain and signs the identities issued under it. The template defines the shape of each identity.

**To create a provider and a template**

1. Open the [IAM console](https://console.aws.amazon.com/iam/).

1. Choose **Agent and workload identity**, and then choose **Create provider**.

1. For **Name**, enter {{payments-prod}}.

1. Under **Identity format and scope**, keep the default scheme and trust domain, and choose **This account** for the scope.

1. For **Templates**, choose **Customize templates**.

1. On the **Amazon EKS** card, choose **Add**, enter {{eks-prod-1}} for the name, and keep the default identity path and attestation policy.

1. Choose **Create provider and templates**.

    AWS creates the provider with signing keys, so your workloads can get JWT-SVIDs right away. To get X.509-SVIDs, you also attach an AWS Private CA to the provider.

**To turn on workload identity for the Pod Identity association**

1. Set `workloadIdentityConfig` on the association for {{checkout-sa}}, with the ARNs of the template and the provider from the previous procedure:

   ```bash
   aws eks update-pod-identity-association \
     --cluster-name prod-cluster-1 \
     --association-id <association-id> \
     --workload-identity-config '{
       "enabled": true,
       "templateArn": "arn:aws:iam::111122223333:workload-identity-template/eks-prod-1",
       "providerArn": "arn:aws:iam::111122223333:workload-identity-provider/payments-prod"
     }'
   ```

   You can also set it in the Amazon EKS console. For more information, see [Enabling the workload identity](#pod-id-wi-enable).

**To restart the Pods**

1. Workload identity is applied when a Pod is created, so restart the Pods of the workload to pick it up. For example, run `kubectl rollout restart deployment checkout -n payments`.

**To scope a bucket to the workload**

1. Add the following policy to `amzn-s3-demo-bucket`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AllowCheckoutWorkload",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
         "Condition": {
           "StringEquals": {
             "aws:PrincipalAccount": "111122223333",
             "aws:OriginIdentity/Subject": "spiffe://payments-prod.111122223333.aws.internal/us-west-2/eks/prod-cluster-1/ns/payments/sa/checkout-sa",
             "aws:OriginIdentity/Issuer": "arn:aws:iam::111122223333:workload-identity-provider/payments-prod"
           }
         }
       }
     ]
   }
   ```

   It allows read access only to this workload, and it matches both condition keys because an identity is unique only within its provider.

   The `aws:PrincipalAccount` condition limits the statement to principals in your account. Without it, Amazon S3 Block Public Access treats a policy with `"Principal": "*"` as public and rejects it.

**To test access**

1. From a Pod that runs as {{checkout-sa}}, read the object with `aws s3 cp s3://amzn-s3-demo-bucket/orders/hello.txt -`. The command prints the contents of the object. From a Pod that uses a different service account but the same role, the same command fails with `AccessDenied`, as long as the role doesn’t grant access to the bucket on its own. That Pod’s identity doesn’t match the bucket policy, even though both Pods use the same role.

1. If a Pod doesn’t receive an identity, check the EKS Pod Identity agent logs on the node. Confirm that the cluster, namespace, and service account of the Pod match the conditions in the template’s attestation policy.

**To remove the example**

1. Delete the bucket policy and set `enabled` to `false` on the association. The association keeps its ARNs and continues to provide AWS credentials, and it stops issuing identities to new Pods.

## Enabling the workload identity
<a name="pod-id-wi-enable"></a>

You configure workload identity on a Pod Identity association by setting a `workloadIdentityConfig` on it. You can do this when you create a new association, or add it to an association you already have. In both cases, the association provides AWS credentials as it normally does, and workload identity is added on top. A Pod Identity association is the unit of configuration, so workload identity is scoped to the namespace and service account that the association targets.

**To enable workload identity on an association**

1. Set `enabled` to `true` and provide the provider and template ARNs:

   ```json
   "workloadIdentityConfig": {
     "enabled": true,
     "templateArn": "arn:aws:iam::111122223333:workload-identity-template/my-template",
     "providerArn": "arn:aws:iam::111122223333:workload-identity-provider/my-provider"
   }
   ```

   Both the template ARN and the provider ARN are required to enable workload identity. To change either one later, provide both ARNs in the update.

**To turn workload identity off**

1. Set `enabled` to `false`. The association keeps the provider and template ARNs and continues to provide AWS credentials, and it stops issuing workload identities for new Pods. Setting `enabled` back to `true` turns it on again without re-entering the ARNs.

A Pod Identity association that has never had a `workloadIdentityConfig` set behaves exactly as a standard Pod Identity association. Adding the configuration is additive, and it does not change the existing AWS credential behavior.

**Note**  
Workload identity is applied to a Pod when the Pod is created. Enabling workload identity on an association, or changing its configuration, affects Pods created after the change. Existing Pods continue to run as they are until they are recreated.

The following image shows the IAM for agents settings on a Pod Identity association in the Amazon EKS console.

![IAM for agents settings on a Pod Identity association, showing provider and template fields.](https://docs.aws.amazon.com/eks/latest/userguide/images/pod-id-wi-console-enable.png)
