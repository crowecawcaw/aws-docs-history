

# Security in intelligent ingestion

Intelligent ingestion is a native capability of your Amazon OpenSearch Service domain, so the security controls that protect the domain also protect the data that intelligent ingestion writes to it. For the security documentation for OpenSearch Service itself, including data protection, compliance, infrastructure security, and resilience, see [Security in Amazon OpenSearch Service](security.md). This topic covers only the security considerations that are specific to intelligent ingestion.

## Data protection in intelligent ingestion
<a name="intelligent-ingestion-security-data-protection"></a>

Intelligent ingestion reads objects from the source that you configure, processes their content, and writes the results to the target index on your domain. Documents that fail processing go to a failure index named `{{index-name}}-ingestion-failures` on the same domain. Apply the same access controls to the failure index that you apply to the target index, because it can contain the same source content.

Intelligent ingestion verifies bucket ownership on every request that it makes to a source Amazon S3 bucket by including the expected bucket owner in the request. If the account that owns the bucket doesn't match the expected owner, the request fails. For a bucket in your own account, you don't need to configure anything. For a bucket in another AWS account, you must specify the bucket owner's account ID in the source configuration. This protects you from unintentionally reading from a bucket that has changed ownership, for example a bucket that was deleted and re-created in a different account.

### Encryption at rest
<a name="intelligent-ingestion-security-encryption-at-rest"></a>

Intelligent ingestion writes your data to the target index and the failure index on your domain, where the domain's encryption at rest configuration protects it. For more information, see [Encryption of data at rest for Amazon OpenSearch Service](encryption-at-rest.md).

You control the encryption of the source data, for example through server-side encryption on the source Amazon S3 bucket. For more information, see [Protecting data with server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html) in the *Amazon S3 User Guide*.

### Encryption in transit
<a name="intelligent-ingestion-security-encryption-in-transit"></a>

Intelligent ingestion uses TLS-encrypted connections when it reads from the source, and the ingestion APIs accept only HTTPS connections.

### Key management
<a name="intelligent-ingestion-security-key-management"></a>

Intelligent ingestion doesn't introduce any encryption keys of its own. The AWS Key Management Service (AWS KMS) key that protects the ingested data is the key that you choose for the domain's encryption at rest. For more information, see [Encryption of data at rest for Amazon OpenSearch Service](encryption-at-rest.md).

## Access control for intelligent ingestion
<a name="intelligent-ingestion-security-iam"></a>

Intelligent ingestion uses two layers of access control:
+ **AWS Identity and Access Management (IAM)** controls who can call the ingestion APIs on the domain and who can read the source. For an ingestion job, your caller identity provides access to the source bucket. For an ingestion stream, the service assumes a dedicated ingestion role to read the Amazon SQS queue and the source buckets. For the required permissions and example policies, see [Ingestion jobs](intelligent-ingestion-s3.md#intelligent-ingestion-s3-jobs) and [Ingestion streams](intelligent-ingestion-s3.md#intelligent-ingestion-s3-streams).
+ **Fine-grained access control** controls the writes to the target index. Intelligent ingestion writes through the domain's fine-grained access control. It doesn't use the domain's [resource-based access policy](ac.md#ac-types-resource) (the domain access policy). Map the caller identity (for a job) or the ingestion role (for a stream) to a fine-grained access control role that grants only the index permissions that ingestion requires on the target index and the failure index. For more information, see [Fine-grained access control in Amazon OpenSearch Service](fgac.md).

Intelligent ingestion requires fine-grained access control on the destination domain; domains without fine-grained access control enabled aren't supported. It also requires explicit role mappings. You can't use intelligent ingestion on a domain that maps identities through the [`default_role`](fgac.md#fgac-enabling-defaultrole), on a domain with a role mapping that uses a wildcard (`*`), or on a domain that has anonymous authentication enabled. Map the specific caller identity or ingestion role to the fine-grained access control role instead.

Because intelligent ingestion is native to the domain, it doesn't use the domain's VPC access policy, and you don't need to configure any networking, such as VPC endpoints or security group rules, for ingestion.

Follow the principle of least privilege when you grant permissions:
+ Scope the ingestion API actions to the ARN of the specific domain instead of all domains in the account.
+ Grant read access only to the source buckets, and the Amazon SQS queue, that ingestion uses.
+ Scope the `iam:PassRole` permission of a stream caller to the ARN of the specific ingestion role, so that the caller can't pass more privileged roles to the service.
+ In the fine-grained access control role, grant index permissions only on the target index and its failure index.

## Cross-service confused deputy prevention
<a name="intelligent-ingestion-security-confused-deputy"></a>

For an ingestion stream, the OpenSearch Service service principal (`opensearchservice.amazonaws.com`) assumes the ingestion role on your behalf. To prevent the service from being used as a confused deputy, the trust policy for the ingestion role uses the `aws:SourceArn` condition key to limit the role to ingestion streams on your domain. For the trust policy, see [Stream ingestion role](intelligent-ingestion-s3.md#intelligent-ingestion-s3-streams-role).

Ingestion jobs don't use a service-assumed role, so they aren't exposed to this problem. For more information about the confused deputy problem in OpenSearch Service, see [Cross-service confused deputy prevention](cross-service-confused-deputy-prevention.md).

## Auditing ingestion activity
<a name="intelligent-ingestion-security-monitoring"></a>

Use the following capabilities to audit and monitor intelligent ingestion activity:
+ **AWS CloudTrail** – Calls to the intelligent ingestion APIs, such as `CreateIngestionJob`, `CreateIngestionStream`, and `DeleteIngestionStream`, are logged as management events in CloudTrail. Use these events to audit who configured ingestion on a domain and when. For more information, see [Monitoring Amazon OpenSearch Service API calls with AWS CloudTrail](managedomains-cloudtrailauditing.md).
+ **Audit logs** – Because the destination domain uses fine-grained access control, you can enable audit logs to record the index operations on the domain, including the writes that ingestion performs. For more information, see [Monitoring audit logs in Amazon OpenSearch Service](audit-logs.md).

## Security best practices
<a name="intelligent-ingestion-security-best-practices"></a>

The following best practices are general guidelines and don't represent a complete security solution. Because these best practices might not be appropriate or sufficient for your environment, treat them as helpful considerations rather than prescriptions.

### Preventative
<a name="intelligent-ingestion-security-best-practices-preventative"></a>
+ Scope ingestion to the data that you intend to make searchable. Use a key prefix in the source configuration so that ingestion reads only the intended objects, and grant the caller or the ingestion role read access only to that bucket.
+ Use a dedicated ingestion role for each ingestion stream instead of reusing a role with broader permissions, and keep its trust policy scoped with the `aws:SourceArn` condition.
+ Restrict the access policy of the Amazon SQS queue that receives the Amazon S3 event notifications so that only your source buckets can send messages to it and only the ingestion role can read from it.
+ Map only the identities that create and manage ingestion to the fine-grained access control role that can write to the target index. Protect the failure index with the same fine-grained access control permissions as the target index, because it can contain the same source content.

### Detective
<a name="intelligent-ingestion-security-best-practices-detective"></a>
+ Monitor the CloudTrail events for the ingestion APIs to detect unexpected changes to the ingestion configuration on your domains.
+ Review the fine-grained access control role mappings periodically to confirm that only the intended identities can write to the target index.
+ Review the failure index regularly, and delete it when you no longer need it.