

# AWS Lake Formation access control models

AWS Glue 5.0 and above supports two models for accessing data through AWS Lake Formation. The following topics describe both models, and Lake Formation-governed UDFs, which you can use with either model.

**Topics**
+ [Using AWS Glue with AWS Lake Formation for Full Table Access](security-access-control-fta.md)
+ [Using AWS Glue with AWS Lake Formation for fine-grained access control](security-lf-enable.md)
+ [Using Lake Formation-governed UDFs in AWS Glue](lake-formation-governed-udfs.md)

The following table describes summary of how to choose between Fine-grained access control (FGAC) and Full table access (FTA) for your workload.


| Feature | Fine-grained access control (FGAC) | Full table access (FTA) | 
| --- |--- |--- |
| Access Level | Column/row level | Full table | 
| Use Case | Queries and ETL with limited permissions | ETL | 
| Performance Impact | Requires system/user space transitions for access control evaluation, adding latency | Optimized performance | 
| UDFs with custom classes | Lake Formation-governed Hive UDFs and GenericUDFs only (AWS Glue 6.1 and higher) | Supported, including Lake Formation-governed Hive UDFs and GenericUDFs (AWS Glue 6.1 and higher) | 