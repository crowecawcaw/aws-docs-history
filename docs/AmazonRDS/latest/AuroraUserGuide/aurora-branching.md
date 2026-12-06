

# Using database branches

A database branch is an isolated, queryable, copy-on-write version of your Aurora cluster's data. Developers and AI coding agents use branches to test schema and data changes, such as running migration scripts, against production-derived data. This testing doesn't affect the data in your production cluster or other branches. Each branch has its own serverless compute and its own read/write endpoint. You can run many branches in parallel, so multiple pull requests and agent tasks can test changes at the same time.

**Important**  
Database branches are in preview release for Aurora PostgreSQL and are subject to change. The capability's behavior, defaults, and limits might change before general availability. We don't recommend that you use this capability for production workloads.

Database branches are in preview release for Aurora PostgreSQL version 17 and higher in the US East (Ohio), Europe (Frankfurt), and Asia Pacific (Mumbai) AWS Regions.

**Topics**
+ [How database branches work](aurora-branching-how-it-works.md)
+ [Getting started with database branches](aurora-branching-getting-started.md)
+ [Controlling access to database branches with IAM](aurora-branching-iam.md)
+ [Choosing between Aurora clones, Blue/Green Deployments, and database branches](aurora-branching-choosing.md)
+ [Branch capabilities, limitations, and quotas](aurora-branching-limitations.md)