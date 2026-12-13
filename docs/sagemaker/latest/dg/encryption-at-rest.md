

# Protect Data at Rest Using Encryption

Amazon SageMaker AI automatically encrypts your data using server-side encryption with AWS Key Management Service keys (SSE-KMS) by default for the following features: Studio notebooks, notebook instances, model-building data, model artifacts, and output from Training, Batch Transform, and Processing jobs. If you don't specify a key, SageMaker AI encrypts the data that it writes to Amazon S3 with the AWS managed key for Amazon S3 (`aws/s3`). For the default encryption of storage volumes, see [Notebook instances, SageMaker AI jobs, and Endpoints](encryption-at-rest-nbi.md).

For cross-account access, you must specify your own customer managed key when creating SageMaker AI resources, as the default AWS managed key for Amazon S3 can't be shared across accounts. For data output to Amazon S3 Express One Zone, SageMaker AI doesn't set an encryption configuration, so the default encryption configuration of the directory bucket applies. You can't specify a AWS KMS key for output to an Amazon S3 directory bucket. For more information on AWS KMS, see [What is AWS Key Management Service?](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)

**Topics**
+ [Studio notebooks](encryption-at-rest-studio.md)
+ [Notebook instances, SageMaker AI jobs, and Endpoints](encryption-at-rest-nbi.md)
+ [Use AWS KMS keys with SageMaker AI training jobs](encryption-at-rest-training.md)
+ [SageMaker geospatial capabilities](geospatial-encryption-at-rest.md)