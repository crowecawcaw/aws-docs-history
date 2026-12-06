

# Viewing Amazon S3 Storage Lens for Tables metrics using a data export

Amazon S3 Storage Lens for Tables metrics are generated daily in CSV or Apache Parquet-formatted metrics export files and placed in an S3 general purpose bucket in your account. From there, you can ingest the metrics export into the analytics tools of your choice, such as AWS Quick and Amazon Athena, where you can analyze storage usage and activity trends. You can also send daily metric exports to an AWS-managed S3 table bucket for immediate querying, using AWS analytics services or third-party tools.

**Topics**
+ [Using an AWS KMS key to encrypt your metrics exports](s3-tables-storage-lens-encrypt-permissions.md)
+ [Destination bucket policy for your metrics exports](s3-tables-storage-lens-export-bucket-policy.md)
+ [What is an Amazon S3 Storage Lens for Tables export manifest?](s3-tables-storage-lens-whatis-metrics-export-manifest.md)
+ [Understanding the Amazon S3 Storage Lens for Tables export schemas](s3-tables-storage-lens-understanding-metrics-export-schema.md)