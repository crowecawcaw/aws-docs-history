

# Configuring access to data sources in AWS Quick

With data source access, you can connect AWS Quick to the data that people use. Most of the setup is on the **AWS resources** tab, where you choose the AWS services that Quick can use. AWS Quick Sight data sources use it for Amazon S3, Amazon Athena, Amazon Redshift, and other services. Knowledge bases and data loss prevention also use it, for example for an AWS Key Management Service (AWS KMS) key or an AWS Secrets Manager secret.

Databases that you run yourself must accept network traffic from Quick, and must have a database user with the permissions that AWS Quick Sight needs. To reach data in a private network, you create a VPC connection. After your users can connect, you can give each user their own permissions in the data source with trusted identity propagation.

**Topics**
+ [Granting access to AWS resources in AWS Quick](granting-access-to-aws-resources.md)
+ [Assigning IAM policies to users and groups in AWS Quick](assigning-iam-policies-to-users-and-groups.md)
+ [Allowing autodiscovery of AWS resources](allowing-autodiscovery-of-aws-resources.md)
+ [Network and database requirements for AWS Quick](network-and-database-requirements.md)
+ [Configuring access to Amazon RDS](configuring-access-to-amazon-rds.md)
+ [Configuring access to Amazon Redshift](configuring-access-to-amazon-redshift.md)
+ [Configuring access to Amazon EC2](configuring-access-to-amazon-ec2.md)
+ [Configuring access to Amazon Athena](configuring-access-to-amazon-athena.md)
+ [Using AWS Lake Formation with Athena](using-aws-lake-formation-with-athena.md)
+ [Configuring access to Amazon OpenSearch Service](configuring-access-to-amazon-opensearch-service.md)
+ [Configuring VPC connections in AWS Quick](configuring-vpc-connections.md)
+ [Exploring your AWS data in AWS Quick](exploring-your-aws-data.md)
+ [Data access integrations](data-access-integrations.md)
+ [AWS service connectors](builtin-services-integration.md)
+ [Trusted identity propagation in AWS Quick](trusted-identity-propagation.md)