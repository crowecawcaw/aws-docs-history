

# Alarm before a CA reaches its certificate quota

Each private CA can issue a limited number of certificates. The count includes expired and revoked certificates. When a CA reaches its quota, `IssueCertificate` requests to that CA fail with a `LimitExceededException` error.

To find out before requests fail, create CloudWatch alarms that compare the `CertificatesPerCA` metric with the `CertificateLimit` metric. This topic describes three alarms for each CA:
+ **Usage alarm** – The CA has issued 80 percent of its quota.
+ **Runway alarm** – At the issuance rate of the last day, the CA will reach its quota within 3 days. This alarm catches a sudden increase in issuance that might use up the rest of the quota before you can act on the usage alarm.
+ **Missing count alarm** – CloudWatch hasn't received a `CertificatesPerCA` value of 0 or more for 1 hour. Without this alarm, a metric that stops arriving looks the same as a CA that has stopped issuing.

The `CertificateLimit` metric is available in AWS Regions in the `aws` partition. It isn't available yet in the China Regions, the AWS GovCloud (US) Regions, or the AWS European Sovereign Cloud.

## Step 1: Find the quota for your CA
<a name="PcaCertLimitAlarms-quota"></a>

The quota that applies to a CA depends on its CRL type. For the quota values, see [AWS Private CA quotas](https://docs.aws.amazon.com/general/latest/gr/pca.html#limits_pca) in the *AWS General Reference*. For more information about CRL types, see [CRL types](crl-planning.md#crl-type).

AWS Private CA publishes the quota that it applied to the most recent certificate that the CA issued as the `CertificateLimit` metric. When the quota or the CRL type of the CA changes, the metric shows the new quota after the CA issues its next certificate. Your alarms then use the new quota without any changes.

To see the current quota of a CA, view its `CertificateLimit` metric in the CloudWatch console. A CA has no `CertificateLimit` data until it issues a certificate after the metric becomes available in its Region. For such a CA, use the applied quota value for its CRL type in Service Quotas. For more information, see [AWS Private CA service quotas](PcaLimits.md). You use this value as a fallback in the alarm expressions in Step 3.

## Step 2: Identify the metrics
<a name="PcaCertLimitAlarms-metrics"></a>

The alarms use the following metrics. AWS Private CA publishes them in the account that owns the CA.


| ID in the expressions | Namespace | Metric name | Dimensions | 
| --- | --- | --- | --- | 
| usage | AWS/Usage | ResourceCount | `Service` = `Private Certificate Authority`<br />`Type` = `Resource`<br />`Resource` = `CertificatesPerCA`<br />`Class` = `None`<br />`ResourceId` = the CA ID, which is the last part of the CA ARN, after `certificate-authority/` | 
| limit | AWS/ACMPrivateCA | CertificateLimit | `PrivateCAArn` = the full CA ARN | 
| issued | AWS/ACMPrivateCA | Success | `Operation` = `IssueCertificate`<br />`PrivateCAArn` = the full CA ARN | 

CloudWatch receives a `CertificatesPerCA` value about every 5 minutes, even when the count doesn't change. It receives a `CertificateLimit` value when the CA issues certificates, and again every day, so the gap between `CertificateLimit` values is less than 24 hours. Use the `Maximum` statistic for both metrics. A CA has no `CertificatesPerCA` data until it issues its first certificate, and no `CertificateLimit` data until it issues a certificate after the metric becomes available in its Region.

## Step 3: Create the alarms
<a name="PcaCertLimitAlarms-settings"></a>

Create the three alarms with the following settings. In the expressions, replace {{QUOTA}} with the quota value from Step 1. The alarms use this value only for a period that has no `CertificateLimit` value. Because a CA that doesn't issue certificates gets one `CertificateLimit` value a day, use a period of 1 day for the usage and runway alarms, and treat missing data as not breaching.


| Setting | Usage alarm | Runway alarm | Missing count alarm | 
| --- | --- | --- | --- | 
| Metrics | usage (Maximum, 1 day) and limit (Maximum, 1 day) | usage (Maximum, 1 day), limit (Maximum, 1 day), and issued (Sum, 1 day) | usage (Maximum, 5 minutes) | 
| Expression | 100 \* usage / FILL(limit, {{QUOTA}}) | 100 \* (usage \+ 3 \* FILL(issued, 0)) / FILL(limit, {{QUOTA}}) | None. The alarm uses the metric directly. | 
| Condition | Greater than or equal to 80 | Greater than or equal to 100 | Less than 0 | 
| Data points to alarm | 1 out of 1 | 1 out of 1 | 12 out of 12 (1 hour) | 
| Missing data treatment | Treat missing data as good (not breaching) | Treat missing data as good (not breaching) | Treat missing data as bad (breaching) | 

The runway expression adds 3 times the number of certificates issued in the last day to the current count.

Set the usage threshold so that the certificates left at that point last as long as it takes you to replace the CA or change its CRL type, at your normal issuance rate.

You can create the usage and runway alarms before the CA issues its first certificate. Until then, they have no data and stay in the `OK` state. Create the missing count alarm after the CA issues its first certificate. Otherwise, it goes into the `ALARM` state when you create it.

To create the alarms in the CloudWatch console, see [Create a CloudWatch alarm based on a metric math expression](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create-alarm-on-metric-math-expression.html).

## Step 4: Respond when an alarm fires
<a name="PcaCertLimitAlarms-respond"></a>

When the usage alarm or the runway alarm fires, do one of the following before the CA reaches its quota:
+ **Replace the CA with a new CA.** The new CA starts with a count of 0. For more information, see [Rotate the CA key](ca-best-practices.md#rotate-ca-key).
+ **Change the CA to a partitioned CRL.** The CA then uses the higher quota for new certificates. Certificates that the CA already issued stay on the complete CRL. For those certificates, the CA can still have no more than 1,000,000 revoked certificates that haven't expired. Before you change the CRL type, make sure that your clients can process partitioned CRLs, including the critical issuing distribution point (IDP) extension. For more information, see [CRL types](crl-planning.md#crl-type) and [Updating a CA's revocation configuration (console)](PCAUpdateCA.md#update-revocation).

You can't adjust this quota in the Service Quotas console. To request a higher quota for a CA, contact the [AWS Support Center](https://aws.amazon.com/premiumsupport/).

Review your alarms whenever you create, replace, or delete a CA, or change its quota or CRL type. Each CA needs its own alarms, and the {{QUOTA}} fallback should match the current `CertificateLimit` value.