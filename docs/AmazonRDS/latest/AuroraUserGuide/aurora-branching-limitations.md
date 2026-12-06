

# Branch capabilities, limitations, and quotas

Database branches support common development and testing tasks while Aurora manages the branch's compute, engine version, and configuration. Review the following capabilities, limitations, and quotas before you use branches.

## What you can do in a branch
<a name="aurora-branching-capabilities"></a>

In a branch, you can do the following:
+ Read and write data.
+ Run data definition language (DDL) statements, such as creating and modifying tables and adding indexes.
+ Test schema migrations.
+ Monitor the branch with Amazon CloudWatch Database Insights and the built-in statistics views in PostgreSQL.
+ Configure the branch's serverless compute capacity range in Aurora Capacity Units (ACUs).

## What Aurora manages and branch limitations
<a name="aurora-branching-managed"></a>

Aurora manages the following aspects of a branch, which results in the following limitations:
+ Every branch runs on Aurora Serverless, whether the parent cluster is provisioned or serverless, and scales to zero when idle.
+ Aurora manages each branch's engine version.
+ Each branch inherits its database parameters from the parent cluster, including later updates to those parameters. As a result, you can't independently change the engine version or parameters, choose provisioned instance types, or add read replicas for a branch.
+ Each branch is a single compute instance with no Multi-AZ failover, no automated backups, and no service-level agreement (SLA). Branches are for development and testing, not for production workloads.
+ During preview, you can't change a branch's settings after you create the branch.

## Quotas and limits
<a name="aurora-branching-quotas"></a>

The following quotas and limits apply to database branches:
+ You can create up to 10 branches per cluster on the AWS Free Tier, and up to 50 branches per cluster otherwise.
+ You can create up to 2,000 branches in your AWS account.
+ You can create one level of child branches.
+ Branch compute has a minimum of 0 ACU and a configurable maximum. The default maximum is 16 ACU. On the AWS Free Tier, the maximum is 4 ACU. Otherwise, you can select a value up to 64 ACU in 0.5 increments.
+ A branch requires a TTL from 1 hour to 90 days (1–2160 hours). A branch's TTL can't exceed its source's remaining TTL.

## Availability
<a name="aurora-branching-availability"></a>

Database branches are in preview release for Aurora PostgreSQL version 17 and higher in the US East (Ohio), Europe (Frankfurt), and Asia Pacific (Mumbai) AWS Regions.