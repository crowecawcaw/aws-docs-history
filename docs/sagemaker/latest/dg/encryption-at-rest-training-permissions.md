

# Permissions for AWS KMS keys

SageMaker AI uses the execution role that you pass in `RoleArn` to read and write Amazon S3 data. The execution role needs the following permissions:
+ **Output key** – `kms:GenerateDataKey` and `kms:Decrypt`.
+ **Input data key** – `kms:Decrypt`, if your input data in Amazon S3 is encrypted with SSE-KMS.
+ **Volume key** – `kms:CreateGrant`.

Amazon S3 requires `kms:Decrypt` on the output key for multipart uploads, which SageMaker AI uses for large files.

Every training job that specifies `VolumeKmsKeyId` needs `kms:CreateGrant`. When the job starts, SageMaker AI creates a grant on the key. The grant lets SageMaker AI create the encrypted Amazon EBS volume, and it allows `Encrypt`, `Decrypt`, `ReEncryptFrom`, `ReEncryptTo`, `GenerateDataKeyWithoutPlaintext`, and `CreateGrant`. SageMaker AI retires the grant when the job ends.

SageMaker AI creates the volume grant with the execution role. For a training job that you create directly, if the execution role lacks permission, SageMaker AI tries again with the credentials of the principal that called `CreateTrainingJob`. Training jobs that a hyperparameter tuning job creates don't have this fallback. To make the behavior predictable, give `kms:CreateGrant` to the execution role.

The key policy must also allow the execution role to use the key. The following example JSON key policy statements are for one key that you use for both `KmsKeyId` and `VolumeKmsKeyId`:
+ `AllowSageMakerOutputEncryption` allows `kms:GenerateDataKey` and `kms:Decrypt` only for requests that come through Amazon S3.
+ `AllowSageMakerVolumeEncryption` allows `kms:CreateGrant`. It has no `kms:ViaService` condition because SageMaker AI calls `CreateGrant` directly with the execution role, not through another AWS service.

Add the following JSON statements to the key policy, and replace the placeholder values with your own. In a key policy, `"Resource": "*"` refers to the key that the policy is attached to.

```json
{
  "Sid": "AllowSageMakerOutputEncryption",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::{{111122223333}}:role/{{SageMakerExecutionRole}}"
  },
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "s3.{{us-west-2}}.amazonaws.com"
    }
  }
},
{
  "Sid": "AllowSageMakerVolumeEncryption",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::{{111122223333}}:role/{{SageMakerExecutionRole}}"
  },
  "Action": "kms:CreateGrant",
  "Resource": "*"
}
```

**Note**  
If the key is in the same account as the execution role and the key policy delegates to IAM, you can grant these actions in the role's IAM policy instead.

To control which keys users can specify, use the `sagemaker:OutputKmsKeyArn` and `sagemaker:VolumeKmsKeyArn` condition keys. Both compare against the key ARN. If a user specifies an alias for the output key, SageMaker AI resolves the alias to its key ARN before it evaluates the policy. The following JSON identity-based policy statement allows users to create training jobs only when they specify this key for both the output and the ML storage volume. Replace the key ARNs with your own.

```json
{
  "Sid": "RequireSpecificKmsKeyForTraining",
  "Effect": "Allow",
  "Action": "sagemaker:CreateTrainingJob",
  "Resource": "*",
  "Condition": {
    "ArnEquals": {
      "sagemaker:OutputKmsKeyArn": "arn:aws:kms:{{us-west-2}}:{{111122223333}}:key/{{1234abcd-12ab-34cd-56ef-1234567890ab}}",
      "sagemaker:VolumeKmsKeyArn": "arn:aws:kms:{{us-west-2}}:{{111122223333}}:key/{{1234abcd-12ab-34cd-56ef-1234567890ab}}"
    }
  }
}
```

For other condition keys, see [Actions, resources, and condition keys for Amazon SageMaker AI](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonsagemaker.html) in the *Service Authorization Reference*.