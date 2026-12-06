

# Using trusted identity propagation for IAM federation with AWS Glue

On the IAM federation path, AWS Glue reads the identity context from the identity provider `Subject` and propagates it for AWS Glue Spark ETL jobs and interactive sessions. You create jobs and interactive sessions as usual, and identity propagation is automatic. If no identity context is present on the request, the run uses the execution role.