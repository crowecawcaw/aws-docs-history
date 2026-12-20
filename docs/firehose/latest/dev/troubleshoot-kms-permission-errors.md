

# Resolving KMS errors for `PutRecord` and `PutRecordBatch` requests

If your Firehose stream uses a customer managed AWS KMS key, a [PutRecord](https://docs.aws.amazon.com/firehose/latest/APIReference/API_PutRecord.html) or [PutRecordBatch](https://docs.aws.amazon.com/firehose/latest/APIReference/API_PutRecordBatch.html) request can fail with [InvalidKMSResourceException](https://docs.aws.amazon.com/firehose/latest/APIReference/API_PutRecord.html#API_PutRecord_Errors). Amazon Data Firehose accepts no records from a failed request. Check the `code` field of the exception, and then find it in the following table.


| Code | Cause | Fix | 
| --- | --- | --- | 
| KMSAccessDeniedException | The caller is missing kms:GenerateDataKey or kms:Decrypt on the key, or the Amazon Data Firehose grant on the key was revoked. | See [KMSAccessDeniedException](#troubleshoot-kms-access-denied). | 
| KMS.UnrecognizedClient, KMS.ExpiredToken | The caller's temporary credentials were issued more than 6 hours ago. | Refresh the caller's credentials at least every 6 hours. | 
| KMSDisabledException | The key is disabled. | Enable the key. | 
| KMSNotFoundException | The key was deleted. | Call [StartDeliveryStreamEncryption](https://docs.aws.amazon.com/firehose/latest/APIReference/API_StartDeliveryStreamEncryption.html) with an existing key. | 
| KMSInvalidStateException | The key is pending deletion or pending import. | Cancel the deletion and enable the key, or use another key. | 

Amazon Data Firehose caches permission results for up to 60 minutes, so requests can keep failing for up to 60 minutes after you fix a permission. If AWS KMS throttles a request, retry with exponential backoff.

## KMSAccessDeniedException
<a name="troubleshoot-kms-access-denied"></a>

If the `KMSDryRunKeyAccessDenied` metric has data points, the caller is missing a permission. For more information, see [Server-Side Encryption (SSE) CloudWatch Metrics](monitoring-with-cloudwatch-metrics.md#fh-metrics-sse).
+ Give the principal that calls Amazon Data Firehose `kms:GenerateDataKey` and `kms:Decrypt` on the key in its IAM policy. If the key is in another account, also add them to the key policy. If an AWS service writes to your Firehose stream, such as CloudWatch Logs or Amazon Connect, the caller is the role that the service uses.
+ Don't require `kms:EncryptionContext` keys for these actions.

If there's no issue, you won't see any data points for this metric.