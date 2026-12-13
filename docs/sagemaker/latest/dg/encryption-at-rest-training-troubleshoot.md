

# Troubleshoot AWS KMS key errors

SageMaker AI checks the key format, Region, and output location when you call `CreateTrainingJob`. It doesn't check the key policy or key state at that time. If the key policy or key state causes a problem, the job fails after it starts. To see why, check `FailureReason` in the `DescribeTrainingJob` response.


| Error | Cause and fix | 
| --- | --- | 
| Cross-region keys are not supported | The key ARN is in a different Region. Use a key in the Region of the training job. | 
| VolumeKmsKeyId can not be Key Alias | Specify VolumeKmsKeyId as a key ID or key ARN. | 
| VolumeKmsKeyId is not supported for instance type | The instance type has local NVMe storage. Remove VolumeKmsKeyId or choose a different instance type. | 
| Specifying a KMS key to encrypt data is not supported for this output location | S3OutputPath is an Amazon S3 directory bucket. Remove KmsKeyId and set the default encryption of the directory bucket instead. | 
| Access denied to KMS Key | SageMaker AI couldn't create the grant for the volume key. Allow kms:CreateGrant for the execution role in the key policy and the role's IAM policy. | 
| Unable to use KMS key ... please check KMS key state | The volume key is disabled or pending deletion. Enable the key or use a different key. | 
| KMS Key not found | The volume key doesn't exist in the account or Region. For a key in another account, specify the full key ARN. | 
| Amazon S3 AccessDenied on upload or download | The execution role can't use the output key, the input data key, or the bucket's default encryption key. Allow kms:GenerateDataKey and kms:Decrypt on that key. | 