

# Resolving KMS errors during data delivery

These errors appear in the error logs and CloudWatch metrics of your Firehose stream, not in `PutRecord` responses. Find the error in the following list.

`Firehose.KMS.*` errors, or the `KMSKeyAccessDenied`, `KMSKeyDisabled`, `KMSKeyInvalidState`, or `KMSKeyNotFound` metrics  
Restore the key or the Amazon Data Firehose grant within 24 hours. After 24 hours, Amazon Data Firehose skips the records that it can't decrypt.

`Kinesis.KMS.*` errors  
Give the delivery role `kms:Decrypt` on the key of the source Kinesis Data Streams stream.

`S3.KMS.*` errors  
Give the delivery role `kms:GenerateDataKey` and `kms:Decrypt` on the key that encrypts the Amazon S3 bucket.

Encryption status `ENABLING_FAILED`  
Make sure that the key is enabled and that you have `kms:CreateGrant` on it, and then call `StartDeliveryStreamEncryption` again.

For more information, see [Data protection in Amazon Data Firehose](encryption.md).