

# Amazon RDS on AWS Outposts

Publication date: **January 12, 2021 ([Diagram history](diagram-history.md))**

With this architecture, you can deploy [Amazon Relational Database Service](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) (Amazon RDS) on [AWS Outposts](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html). Applications in the parent AWS Region, on the Outpost, and on premises connect to the database. On-premises applications connect through the local gateway. In this architecture, Amazon RDS sends backups to the parent Region, where you can restore the database.

## Amazon RDS on AWS Outposts diagram
<a name="rds-diagram"></a>

![Applications reach Amazon RDS on AWS Outposts locally and from the Region. Backups go to Amazon S3 in the Region for restore.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/amazon-rds-on-aws-outposts.png)


The following steps describe the architecture:

1. Use [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html) or a virtual private network (VPN) to make sure that the connection between your Outpost and its parent Region is secure. If your Outpost loses its connection to the parent Region, Amazon RDS on AWS Outposts continues to run. You can't make API calls or run management tasks until the connection returns.

1. Use the AWS Management Console, the [AWS Command Line Interface](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) (AWS CLI), or the Amazon RDS API to create a database (DB) subnet group. The group includes one subnet that is associated with your Outpost. You can also use [customer-owned IP addresses](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-on-outposts.coip.html) for Amazon RDS on AWS Outposts.

1. Create an Amazon RDS on AWS Outposts DB instance by using the AWS Management Console, AWS CLI, or the Amazon RDS API. Amazon RDS creates an elastic network interface in the DB subnet group that you specify. Amazon RDS on AWS Outposts supports the MySQL, PostgreSQL, Microsoft SQL Server, and Oracle database engines on general purpose and memory optimized DB instance classes. For the current list, see [Supported DB instance classes for Amazon RDS on AWS Outposts](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-on-outposts.db-instance-classes.html).

1. Applications in the same VPC, in the Region or on the Outpost, connect to the database by using the Amazon RDS endpoint. On-premises applications connect through the local gateway on your Outpost.

1. For backups, you can use automated backups or manual snapshots. In this architecture, Amazon RDS stores snapshots and transaction logs in the parent Region. For MySQL and PostgreSQL DB instances, you can also store them locally on your Outpost, which requires [Amazon S3 on Outposts](https://docs.aws.amazon.com/AmazonS3/latest/s3-outposts/S3onOutposts.html) capacity. For more information, see [Considerations for restoring DB instances on Amazon RDS on AWS Outposts](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-on-outposts.restoring.html). By default, Amazon RDS keeps automated backups for 7 days. You can set the retention period up to 35 days.

1. For disaster recovery, you can restore the Amazon RDS database in the parent Region. Use a snapshot taken from the Amazon RDS DB instance that runs on your Outpost.

1. AWS Outposts supports [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) metrics. For a list of supported metrics, see [CloudWatch metrics for AWS Outposts](https://docs.aws.amazon.com/outposts/latest/userguide/outposts-cloudwatch-metrics.html).

## Further reading
<a name="rds-further-reading"></a>

For additional information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 
+  [AWS Outposts](https://aws.amazon.com/outposts/) 