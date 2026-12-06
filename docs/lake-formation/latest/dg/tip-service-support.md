

# Trusted identity propagation support

With enhanced trusted identity propagation, the following analytics services pass the user's identity to Lake Formation, so that Lake Formation can authorize the user and CloudTrail can record the user. For more information, see [Granting permissions to users and groups](identity-center-integration.md).


| Service | IAM federation | AWS IAM Identity Center | 
| --- | --- | --- | 
| Amazon Athena | Supported, including the console query editor | Supported through Amazon SageMaker Unified Studio and Amazon EMR Studio. The console isn't supported. | 
| Amazon EMR on Amazon EC2 and Amazon EMR on Amazon EKS | Supported with release 8.2 and later | Supported with release 8.2 and later | 
| Amazon EMR Serverless | Supported with release 7.8 and later, except streaming jobs | Supported with release 7.8 and later, except streaming jobs | 
| AWS Glue ETL jobs | Supported for Spark jobs with AWS Glue 5.0 and later | Supported for Spark jobs with AWS Glue 5.0 and later | 
| AWS Glue interactive sessions | Supported through Amazon SageMaker Unified Studio. AWS Glue Studio notebooks aren't supported. | Supported through Amazon SageMaker Unified Studio. AWS Glue Studio notebooks aren't supported. | 
| Amazon Redshift | Supported | Supported | 
| Amazon Managed Workflows for Apache Airflow (Amazon MWAA) | Supported. Scheduled Airflow jobs run as the user who scheduled them. | Supported. Scheduled Airflow jobs run as the user who scheduled them. | 

On Amazon EMR, enhanced trusted identity propagation supports Spark batch jobs, Apache Livy interactive sessions, and Spark Connect sessions, through the console, API, AWS CLI, SDKs, and Amazon SageMaker Unified Studio.