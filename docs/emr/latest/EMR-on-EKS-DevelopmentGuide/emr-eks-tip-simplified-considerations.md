

# Considerations and limitations

Note the following considerations and limitations when you use simplified trusted identity propagation with Amazon EMR on EKS:
+ On the IAM federation path, authorization is based on user information by default. Group-based access control and revocation checking require that you attach an IAM Identity Center instance to your IAM identity provider.
+ On the IAM federation path without an attached IAM Identity Center instance, the maximum identity lifetime is 7 days. A workload that runs longer, such as a Spark structured streaming job, fails when the maximum is reached. Attach an IAM Identity Center instance for a 90-day maximum.
+ If Amazon EMR on EKS cannot propagate a user identity because the incoming credentials carry no identity context or no system role is defined, the job runs under the job execution role without a propagated user identity.
+ Jupyter Enterprise Gateway is not supported.
+ Identity propagation isn't supported across AWS Organizations. If a job reaches resources in another account by role chaining, the identity context isn't carried to the chained credentials when the target account is in a different organization.
+ Identity propagation through AWS Step Functions is not supported.
+ When you revoke a user's access by ending the user's IAM Identity Center session, revocation is not immediate. Amazon EMR on EKS rechecks the user's identity about every hour, and stops renewing it when a recheck fails. Running work can continue for a short time without further credential renewal. Already-issued credentials stay valid until they expire, up to 1 hour, so calls that do not evaluate the user's identity, such as Amazon S3 reads authorized by IAM alone, can continue until then.
+ Only the identity that started a Spark Connect or Apache Livy session can reconnect to it or run statements on it. The subject, issuer, and IAM Identity Center user ID must match.

## Regional availability
<a name="emr-eks-tip-simplified-considerations-regions"></a>

Regional availability for Amazon EMR on EKS depends on the workload type:
+ Batch jobs are available in AWS commercial Regions, the AWS GovCloud (US) Regions, and the China Regions.
+ Interactive workloads are available in AWS commercial Regions only.

Simplified trusted identity propagation for Amazon EMR on EKS is not available in the AWS European Sovereign Cloud Regions, the ISO Regions, or the ADC Regions.