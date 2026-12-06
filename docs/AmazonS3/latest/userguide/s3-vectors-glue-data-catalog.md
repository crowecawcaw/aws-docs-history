

# Using S3 Vectors with the AWS Glue Data Catalog

AWS services prepare metadata about your resources so that it is ready for use in the Glue Data Catalog. When you enable auto-discovery, that prepared metadata is made available as assets in the Glue Data Catalog for your account.

For S3 Vectors, the AWS Glue Data Catalog shows your vector buckets and vector indexes as assets, with each vector index linked to the vector bucket that contains it. You can use them to find your vector indexes across vector buckets, for example indexes that still use the `CLASSIC` index mode. To move those indexes to `ENHANCED`, see [Changing a vector index's mode](s3-vectors-index-mode.md).

For more information, see [AWS service assets in the AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/aws-service-assets.html) in the *AWS Glue User Guide*. To query your vector buckets and vector indexes with SQL, see [Use Amazon S3 system tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/use-amazon-s3-system-tables.html).