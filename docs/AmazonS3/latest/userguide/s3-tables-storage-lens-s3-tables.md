

# Viewing metrics in AWS managed S3 Tables

Amazon S3 Storage Lens for Tables can export your daily metrics so that you can query them with your own tools and keep long-term copies. You choose a file export, a table export, or both. A file export delivers each dataset as report files (CSV or Apache Parquet) to a general purpose bucket that you own, along with a manifest file that lists them. A table export delivers each dataset as an Apache Iceberg table in the AWS managed `aws-s3` table bucket, which you can query with AWS analytics services like Amazon Athena, Amazon EMR, and Amazon Redshift.

An export is optional. You can view the same daily metrics as interactive dashboards in the Amazon S3 console without exporting anything. Use an export when you want to run your own queries, join the metrics with other data, or retain the metrics yourself.

**Topics**
+ [Exporting S3 Storage Lens metrics to S3 Tables](s3-tables-storage-lens-s3-tables-export.md)
+ [Table naming for S3 Storage Lens export to S3 Tables](s3-tables-storage-lens-s3-tables-naming.md)
+ [Amazon S3 Storage Lens for Tables export column schemas](s3-tables-storage-lens-s3-tables-schemas.md)
+ [Permissions for S3 Storage Lens tables](s3-tables-storage-lens-s3-tables-permissions.md)
+ [Querying S3 Storage Lens data with analytics tools](s3-tables-storage-lens-s3-tables-querying.md)
+ [Using AI assistants with S3 Storage Lens tables](s3-tables-storage-lens-s3-tables-ai-tools.md)