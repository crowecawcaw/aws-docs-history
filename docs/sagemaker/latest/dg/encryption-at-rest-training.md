

# Use AWS KMS keys with SageMaker AI training jobs

A training job uses two AWS KMS keys. You set each one in the `CreateTrainingJob` request, and each one is optional.


| Parameter | What it encrypts | Accepted key formats | If you don't specify a key | 
| --- | --- | --- | --- | 
| OutputDataConfig.KmsKeyId | Everything the job writes to Amazon S3: model artifacts, output data, checkpoints (CheckpointConfig), and SageMaker AI Debugger, TensorBoard, and profiler output. | Key ID, key ARN, alias name, or alias ARN | Amazon S3 encrypts the objects with the AWS managed key for Amazon S3 (aws/s3) in the account of the execution role. | 
| ResourceConfig.VolumeKmsKeyId | The ML storage volume attached to each training instance (/opt/ml/ and /tmp/). | Key ID or key ARN. Aliases aren't supported. | SageMaker AI still encrypts the volume, as described in [Notebook instances, SageMaker AI jobs, and Endpoints](encryption-at-rest-nbi.md). | 

The following JSON example shows the two keys in a `CreateTrainingJob` request. Replace the placeholder values with your own. The example omits other required parameters. For the full request syntax, see [CreateTrainingJob](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateTrainingJob.html) in the *SageMaker AI API Reference*.

```json
{
  "TrainingJobName": "{{my-training-job}}",
  "RoleArn": "arn:aws:iam::{{111122223333}}:role/{{SageMakerExecutionRole}}",
  "OutputDataConfig": {
    "S3OutputPath": "s3://{{amzn-s3-demo-bucket}}/output/",
    "KmsKeyId": "arn:aws:kms:{{us-west-2}}:{{111122223333}}:key/{{1234abcd-12ab-34cd-56ef-1234567890ab}}"
  },
  "ResourceConfig": {
    "InstanceType": "ml.m5.xlarge",
    "InstanceCount": 1,
    "VolumeSizeInGB": 50,
    "VolumeKmsKeyId": "arn:aws:kms:{{us-west-2}}:{{111122223333}}:key/{{1234abcd-12ab-34cd-56ef-1234567890ab}}"
  },
  ...
}
```