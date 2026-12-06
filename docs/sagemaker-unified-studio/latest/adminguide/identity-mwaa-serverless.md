

# Identity for Amazon MWAA Serverless

Amazon MWAA Serverless supports trusted identity propagation, so a workflow can run with the identity of a workforce user from AWS IAM Identity Center or IAM federation instead of only the workflow execution role. Amazon MWAA Serverless passes the user's identity to the AWS services that the workflow's tasks call, such as AWS Lake Formation, Amazon S3 Access Grants, and Amazon Redshift, which can then authorize data access for the individual user rather than only for the execution role. AWS CloudTrail records which user each run acted as.

You can propagate identity in two ways:
+ **On-demand runs** – A run started with the StartWorkflowRun API carries the identity of the caller. You don't change the workflow.
+ **Scheduled runs on your behalf** – When you create or update a scheduled workflow with the OnBehalfOf parameter set to ORIGIN\_IDENTITY, each scheduled run carries the identity of the user who created or last updated the workflow, even when that user isn't signed in.

Scheduled runs on your behalf require AWS IAM Identity Center, either as the sign-in path or attached to your IAM identity provider. On-demand runs are also supported for IAM federation without IAM Identity Center. A run started with credentials that don't carry an identity (for example, an IAM user) uses only the execution role.

This capability is configured and managed in Amazon MWAA Serverless. For the supported sign-in paths, prerequisites, running on-demand and scheduled workflows, auditing with AWS CloudTrail, and limitations, see [Trusted identity propagation in Amazon MWAA Serverless](https://docs.aws.amazon.com/mwaa/latest/mwaa-serverless-userguide/security-iam-trusted-identity-propagation.html) in the *Amazon MWAA Serverless User Guide*.