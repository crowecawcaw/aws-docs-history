

# Considerations and limitations for the simplified experience for TIP

Consider the following points when you use the simplified experience for TIP with AWS Glue:

**Important**  
In the following cases, AWS Glue does not propagate user identity and the run uses the execution role. The execution role alone governs access, so scope that role accordingly:  
AWS Glue versions earlier than 5.0, for interactive sessions and jobs.
Job types other than Spark ETL, for example streaming, Python shell, and Ray jobs.
Accounts whose IAM Identity Center instance has not moved to the simplified experience for TIP. Jobs require the simplified experience for TIP.
Interactive sessions on a legacy instance that has no AWS Glue managed IAM Identity Center application.
+ The simplified experience for TIP is supported on AWS Glue 5.0 and later, for both interactive sessions and Spark ETL jobs.
+ On the IAM Identity Center path, revoking a user's access does not translate to an immediate failure of an ongoing job or session. If you disable the user or revoke the session, the run fails at the next credential refresh, within about 1 hour. For more information, see [Simplified experience for trusted identity propagation in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html).
+ AWS Glue retains job run records for 365 days so that you can query your job run history. As a result, AWS Glue retains the propagated user identity as part of these records for up to 365 days. AWS Glue also stores the propagated subject on the interactive session record. You control what the username or subject value contains. To limit the personal data that AWS Glue retains, do not include personally identifiable information, such as an email address, in the username or subject. AWS Glue encrypts this identity with a service-owned AWS Key Management Service (AWS KMS) key that only the service can use to encrypt and decrypt.