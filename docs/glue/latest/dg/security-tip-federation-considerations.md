

# Considerations and limitations

Consider the following points when you use trusted identity propagation on the IAM federation path with AWS Glue:

**Important**  
In the following cases, AWS Glue does not propagate user identity and the run uses the execution role. The execution role alone governs access, so scope that role accordingly:  
AWS Glue versions earlier than 5.0, for interactive sessions and jobs.
Job types other than Spark ETL, for example streaming, Python shell, and Ray jobs.
Requests that carry no identity context from the identity provider.
+ Trusted identity propagation on the IAM federation path is supported on AWS Glue 5.0 and later, for Spark ETL jobs and interactive sessions.