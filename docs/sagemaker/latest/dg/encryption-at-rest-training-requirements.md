

# Key requirements

The AWS KMS keys that you use for a training job must meet the following requirements:
+ Use a symmetric encryption AWS KMS key.
+ Use a key in the same AWS Region as the training job. SageMaker AI rejects a key ARN from another Region with a validation error.
+ Use the full key ARN for a key in another AWS account. A key ID or alias name resolves to a key in the account of the job or the execution role, not in the key owner's account.
+ Omit `VolumeKmsKeyId` for instance types that have local Non-Volatile Memory Express (NVMe) instance storage. Those instance types don't use an Amazon EBS volume for ML storage.
+ Omit `OutputDataConfig.KmsKeyId` when `S3OutputPath` is an Amazon S3 directory bucket. A directory bucket supports only one customer managed key for its lifetime, which you set in the bucket's default encryption configuration. Because SageMaker AI can't confirm that a key in the job request matches that key, it uses the bucket's default encryption instead. To encrypt output in a directory bucket with a AWS KMS key, set the default encryption configuration of the directory bucket. SageMaker AI also uses the bucket's default encryption for checkpoints that it writes to a directory bucket.