

# Simplified experience for trusted identity propagation (recommended)

The simplified experience for trusted identity propagation (TIP) is the recommended way to propagate a user's workforce identity on the IAM Identity Center path through AWS Glue to downstream services such as AWS Lake Formation, Amazon S3 Access Grants, and Amazon Redshift. Users sign in through IAM Identity Center, the user's identity travels directly on the request credentials, and AWS Glue reads that identity at runtime. You get per-user fine-grained access control and per-user audit trails in these services.

With the simplified experience for TIP, each user's identity flows to downstream services so that those services authorize and audit access as the individual user rather than as a shared execution role.

## What changed from the legacy experience for TIP
<a name="security-tip-simplified-what-changed"></a>

The simplified experience for TIP makes identity propagation easier to adopt and operate. Access control and audit trails are based on each user's username. Setup is simpler because there is no AWS Glue managed IAM Identity Center application to register or maintain. For more information, see [Simplified experience for trusted identity propagation in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html).

## Supported workloads
<a name="security-tip-simplified-supported"></a>

The simplified experience for TIP is available with AWS Glue 5.0 and later for both interactive sessions and Spark ETL jobs.

**Note**  
AWS Glue jobs are supported only with the simplified experience for TIP. AWS Glue jobs never supported the legacy experience for TIP.

## How the simplified experience for TIP works
<a name="security-tip-simplified-how-it-works"></a>

A user authenticates through IAM Identity Center and then interacts with AWS Glue as they do today. The Signature Version 4 (SigV4) credentials that reach AWS Glue carry the user's identity.

When a session or job runs, AWS Glue reads the identity context on the incoming credentials. If the account uses the simplified experience for TIP, AWS Glue uses the caller's individual identity for downstream authorization and auditing. The user's core identity flows to downstream services such as AWS Lake Formation, Amazon S3 Access Grants, and Amazon Redshift. Group membership is not propagated as context; instead, downstream grant engines retrieve each user's group membership by calling the IAM Identity Center directory store APIs. These services authorize based on who the user is. AWS Glue also records the caller's individual identity so that you can audit activity by the person who performed it. For more information, see [Auditability with the simplified experience for TIP](security-tip-simplified-auditability.md).

## Getting started with the simplified experience for TIP
<a name="security-tip-simplified-getting-started"></a>

End users sign in through IAM Identity Center. The simplified experience for TIP requires no setup in AWS Glue.

All IAM Identity Center instances use the legacy experience until an administrator turns on the simplified experience for TIP at the account or organization level. For how to turn on the simplified experience for TIP, see [Simplified experience for trusted identity propagation in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html).

After you turn on the simplified experience for TIP, no further setup is required. There is no IAM Identity Center connection to create, no configuration in AWS Glue, and no change to the execution role. End users authenticate through IAM Identity Center as they do today, and identity propagation happens automatically. If you are moving from the legacy experience, see [Moving to the simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-migration.html).

## Supported Regions
<a name="security-tip-simplified-regions"></a>

The simplified experience for TIP is available in all commercial AWS Regions, the China Regions, and the AWS GovCloud (US) Regions.