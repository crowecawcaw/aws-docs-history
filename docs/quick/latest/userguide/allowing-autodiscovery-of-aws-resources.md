

# Allowing autodiscovery of AWS resources

With *autodiscovery*, AWS Quick finds the Amazon RDS DB instances and Amazon Redshift clusters in your AWS account that are in the same AWS Region as your Quick account. Each AWS service that you access from AWS Quick must allow traffic from Quick. Instead of opening each service console to add permissions, a Quick administrator can allow it in the administration screen.

When you turn on autodiscovery, Quick creates an AWS Identity and Access Management (IAM) role in your AWS account. This role grants your account permission to identify and retrieve data from your AWS data sources. Because AWS limits the number of IAM roles that you can create, you must have at least one role available for Quick to create.

To make each discovered resource reachable, do one of the following:
+ For an Amazon RDS DB instance that you created in a default VPC and didn't make private, or that isn't in a VPC, create a security group that allows connections from AWS Quick servers. For the steps, see [Configuring access to Amazon RDS](configuring-access-to-amazon-rds.md).
+ For an Amazon Redshift cluster that you created in a default VPC and didn't make private, or that isn't in a VPC, create a security group that allows connections from AWS Quick servers. For the steps, see [Configuring access to Amazon Redshift](configuring-access-to-amazon-redshift.md).
+ For an Amazon RDS DB instance or Amazon Redshift cluster in a nondefault VPC, create the security group as described in [Configuring access to Amazon RDS](configuring-access-to-amazon-rds.md) or [Configuring access to Amazon Redshift](configuring-access-to-amazon-redshift.md). Then make sure that the VPC meets the requirements in [Network configuration for an AWS instance in a nondefault VPC](network-and-database-requirements.md#network-configuration-aws-nondefault-vpc).
+ If you don't use a private VPC, set up the Amazon RDS instance to allow connections from the public IP address of your AWS Quick Region.

Autodiscovery is the simplest way to make this data available in AWS Quick. People can still create data connections manually, whether or not you turn on autodiscovery.