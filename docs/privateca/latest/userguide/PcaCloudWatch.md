

# AWS Private CA CloudWatch metrics

Amazon CloudWatch is a monitoring service for AWS resources. You can use CloudWatch to collect and track metrics, set alarms, and automatically react to changes in your AWS resources. CloudWatch metrics are published at least once.

AWS Private CA supports the following CloudWatch metrics. 





| Metric | Namespace | Description | 
| --- | --- | --- | 
| CRLGenerated | AWS/ACMPrivateCA | A certificate revocation list (CRL) was generated. This metric applies only to a private CA. | 
| MisconfiguredCRLBucket | AWS/ACMPrivateCA | The S3 bucket specified for the CRL is not correctly configured. Check the bucket policy. This metric applies only to a private CA. | 
| Time | AWS/ACMPrivateCA | The time in milliseconds between an issuance request and the completion (or failure) of issuance. This metric applies only to the IssueCertificate operation.  | 
| Success | AWS/ACMPrivateCA | A certificate was successfully issued. This metric applies only to the IssueCertificate operation. | 
| CertificateLimit | AWS/ACMPrivateCA | The certificate quota that AWS Private CA applied to the most recent certificate that a specific private CA issued. The quota depends on the CRL type of the CA. This metric has the PrivateCAArn dimension and the Count unit. Use the Maximum statistic. AWS Private CA publishes this metric when the CA issues certificates, and again every day until you delete the CA, so the gap between values is less than 24 hours. A CA has no data for this metric until it issues a certificate after the metric becomes available in its Region. This metric is only published in the owner account. It is available in AWS Regions in the aws partition, and isn't available yet in the China Regions, the AWS GovCloud (US) Regions, or the AWS European Sovereign Cloud. To create alarms that compare CertificatesPerCA with this metric, see [Alarm before a CA reaches its certificate quota](PcaCertLimitAlarms.md). | 
| Failure | AWS/ACMPrivateCA | An operation failed. This metric applies only to the IssueCertificate operation. | 
| CertificateAuthority | AWS/Usage | The total number of private certificate authorities in your account in the current Region. This metric includes CAs in all states (ACTIVE, DISABLED, CREATING, etc.) and can be used to monitor CA inventory and track usage against account quotas. | 
| CertificatesPerCA | AWS/Usage | The total number of certificates issued by a specific private certificate authority since its creation. This metric increments with each successful certificate issuance and is not decremented when certificates expire or are revoked. This metric applies to individual private CAs and can be used to track certificate issuance volume and capacity planning. This metric is only published in the owner account and is not available in accounts that the CA is shared to. To create alarms on this metric before a CA reaches its quota, see [Alarm before a CA reaches its certificate quota](PcaCertLimitAlarms.md). | 

For more information about CloudWatch metrics, see the following topics:
+ [Using Amazon CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)
+ [Creating Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)