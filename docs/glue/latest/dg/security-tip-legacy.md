

# Legacy experience for trusted identity propagation

The legacy experience for trusted identity propagation uses a per-account AWS Glue managed IAM Identity Center application with OAuth scopes. It works only on the IAM Identity Center path, and it supports AWS Glue interactive sessions only. It is retained for existing customers. We recommend the simplified experience for TIP for new workloads. For more information, see [Simplified experience for trusted identity propagation (recommended)](security-tip-simplified.md).

## How the legacy experience for TIP works
<a name="security-trusted-identity-propagation-how-it-works"></a>

![Architecture diagram showing AWS Glue Interactive Sessions workflow. A user logs into client-facing applications (SageMaker Unified Studio, or custom applications) through IAM Identity Center. The user's identity is propagated to AWS Glue Interactive Sessions, which connects to access control services including IAM Identity Center, AWS Lake Formation, AWS Glue Data Catalog, and Amazon S3 Access Grant, before finally accessing S3 Storage.](https://docs.aws.amazon.com/glue/latest/dg/images/GlueISSMAI.png)


 A user logs into client-facing applications (SageMaker AI, or custom applications) using their corporate identity through IAM Identity Center. This identity is then propagated through the entire data access pipeline. 

 The authenticated user launches AWS AWS Glue Interactive Sessions, which serve as the compute engine for data processing. These sessions maintain the user's identity context throughout the workflow. 

 AWS Lake Formation and the AWS Glue Data Catalog work together to enforce fine-grained access controls. Lake Formation applies security policies based on the user's propagated identity, while Amazon S3 Access Grant provides additional permission layers, ensuring users can only access data they're authorized to view. 

 Finally, the system connects to Amazon S3 Storage where the actual data resides. All access is governed by the combined security policies, maintaining data governance while enabling interactive data exploration and analysis. This architecture enables secure, identity-based data access across multiple AWS services while maintaining a seamless user experience for data scientists and engineers working with large datasets. 