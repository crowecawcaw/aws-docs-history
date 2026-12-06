

# Quotas for Aurora zero-ETL integrations

Your account has the following quotas for integrations. Each quota is per-Region unless otherwise specified.


| Name | Default | Description | 
| --- | --- | --- | 
| Integrations | 100 | The total number of integrations within an AWS account. | 
| Integrations per target | 50 | The number of integrations sending data to a single target data warehouse, lakehouse, or Amazon S3 Tables table bucket. | 
| Integrations per source cluster | 5 | The number of integrations sending data from a single source DB cluster. | 

In addition, the target warehouse places certain limits on the number of tables allowed in each DB instance or cluster node. For more information about Amazon Redshift quotas and limits, see [Quotas and limits in Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/amazon-redshift-limits.html) in the *Amazon Redshift Management Guide*.

For Amazon S3 Tables table bucket targets, the number of namespaces and tables that an integration can create is bounded by Amazon S3 Tables quotas. For more information, see [S3 Tables quotas](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-regions-quotas.html#s3-tables-quotas) in the *Amazon Simple Storage Service User Guide*.

## Quotas
<a name="s3tables-integration.limitations.quotas"></a>

The Integrations per source cluster quota in the preceding table includes integrations with Amazon S3 Tables. The following quota applies only to the integration with Amazon S3 Tables.


| Name | Default | Adjustable | Description | 
| --- | --- | --- | --- | 
| Maximum size of a source row | 100 MB | No | The combined length of all column values, represented as text. Applies to the full sync and to change data capture. A table with a larger row enters the FAILED state. | 