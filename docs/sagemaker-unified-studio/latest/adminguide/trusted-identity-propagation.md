

# Trusted identity propagation

Amazon SageMaker Unified Studio supports trusted identity propagation, which carries each user's individual identity through the analytics engines in a project. With trusted identity propagation, you can enforce per-user data access control and capture per-user audit trails, even when users share the same IAM role.

When identity propagation is active, AWS Lake Formation and Amazon S3 Access Grants can grant data access to an individual user, a group, or an attribute, such as department or cost center. Grants to a group or an attribute automatically cover people who join later. AWS CloudTrail records the individual user behind each request. A user's identity is carried across the accounts in the same AWS organization. Your existing IAM policies, Lake Formation permissions, and IAM Identity Center configurations continue to work unchanged.

Trusted identity propagation applies to interactive sessions across the analytics engines in Amazon SageMaker Unified Studio, including Amazon Athena, Amazon Redshift, AWS Glue, Amazon EMR on EC2, Amazon EMR Serverless, and Amazon EMR on EKS. For scheduled sessions, identity propagation is supported for workflows that run on Amazon MWAA, which run as the identity of the user who created the schedule.

You can turn on trusted identity propagation for users who sign in through IAM federation with a SAML or OIDC identity provider, or for users who sign in through IAM Identity Center. For domains that were created before the IAM Identity Center toggle was available, you can turn on identity propagation through a project profile. The following topics describe each approach.

**Note**  
When identity propagation is active, AWS Lake Formation, Amazon S3 Access Grants, and Amazon Redshift evaluate the union of the grants on the individual identity and the grants on the IAM role, and apply the least-restrictive combination. Review your existing role-level grants when you add identity-based grants, so that you don't unintentionally widen access.

**Topics**
+ [TIP for AWS IAM federation](tip-iam-federation.md)
+ [TIP for AWS IAM Identity Center](tip-with-iam-identity-center.md)
+ [Auditing with AWS CloudTrail](tip-auditing-cloudtrail.md)
+ [Identity based subscriptions](identity-publishing-subscribing.md)
+ [Identity for Amazon MWAA Serverless](identity-mwaa-serverless.md)
+ [Setting identity in project profiles](setting-identity-in-project-profiles.md)