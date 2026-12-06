

# Data lineage support matrix

The following tables list the sources that send lineage to the AWS Glue Data Catalog, how lineage is captured, and what each source records.

## AWS services
<a name="aws-services"></a>


| Service | Versions and deployment options | 
| --- | --- | 
| Amazon EMR | emr-spark-8.2.0 and later on Amazon EMR on EC2, Amazon EMR Serverless, and Amazon EMR on EKS | 
| AWS Glue ETL | AWS Glue 6.1 and later | 
| Amazon SageMaker AI | Training jobs, models, endpoints, and feature groups | 
| AWS Glue Data Catalog | Tables created in the Data Catalog | 

## Third-party and open-source sources
<a name="third-party-and-open-source-sources"></a>


| Source | How lineage is captured | 
| --- | --- | 
| Snowflake | AWS Glue crawler reads Snowflake access and query history | 
| Databricks Unity Catalog | AWS Glue crawler reads Unity Catalog lineage system tables | 
| Open-source Apache Spark, Apache Airflow, dbt, and other OpenLineage producers | OpenLineage Spark listener or OpenLineage client with the AWS Glue transport | 
| Your own code | PostLineageEvent API | 

## Datasets
<a name="datasets"></a>


| Dataset type | Identified as | 
| --- | --- | 
| Table in your account's Data Catalog | Table ARN, for example arn:aws:glue:us-east-1:111122223333:table/sales\_db/orders | 
| Amazon S3 location | OpenLineage namespace and name, for example s3://amzn-s3-demo-bucket and /sales/orders | 
| Table in Amazon S3 Tables | Table ARN, for example arn:aws:s3tables:region:owner-account-id:bucket/bucket-name/table/table-id | 
| SageMaker AI resource | Resource ARN, for example arn:aws:sagemaker:us-west-2:111122223333:training-job/my-job | 

## What AWS services capture
<a name="what-aws-services-capture"></a>


| Operation | Captured | 
| --- | --- | 
| Writes that create or change data, such as CREATE TABLE AS SELECT, INSERT, MERGE, UPDATE, and DELETE, and DataFrame writes | Yes | 
| DDL, such as CREATE TABLE and ALTER TABLE | Yes | 
| Queries that only read data, such as SELECT | No | 

For service-specific exceptions, see the page for each service.