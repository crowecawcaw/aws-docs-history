

# Remediating exposures for Amazon S3 buckets

AWS Security Hub can generate exposure findings for Amazon Simple Storage Service (Amazon S3) buckets.

On the Security Hub console, the Amazon S3 bucket involved in an exposure finding and its identifying information are listed in the **Resources** section of the finding details. Programmatically, you can retrieve resource details with the [GetFindingsV2](https://docs.aws.amazon.com/securityhub/1.0/APIReference/API_GetFindingsV2.html) operation of the Security Hub CSPM API.

After identifying the resource involved in an exposure finding, you can delete the resource if you don't need it. Deleting a nonessential resource can reduce your exposure profile and AWS costs. If the resource is essential, follow these recommended remediation steps to help mitigate the risk. The remediation topics are divided based on the type of trait. 

A single exposure finding contains issues identified in multiple remediation topics. Conversely, you can address an exposure finding and bring down its severity level by addressing just one remediation topic. Your approach to risk remediation depends on your organizational requirements and workloads.

**Note**  
 The remediation guidance provided in this topic might require additional consultation in other AWS resources. 

**Contents**
+ [Misconfiguration traits for Amazon S3 buckets](#s3-bucket-misconfiguration)
  + [The Amazon S3 bucket has versioning disabled](#versioning-disabled)
  + [The Amazon S3 bucket has Object Lock disabled](#object-lock-disabled)
  + [Amazon S3 bucket is not encrypted at rest with AWS KMS keys](#sse-kms-not-used)
  + [Multi-factor authentication (MFA) delete is disabled on a versioned Amazon S3 bucket](#mfa-delete-disabled)
  + [The Amazon S3 bucket allows principals from other AWS accounts to modify bucket permissions](#external-aws-access-allowed)
  + [The Amazon S3 bucket feeds a knowledge base that an action-capable agent reads web content from](#action-capable-agent-web-data-source)
+ [Reachability traits for Amazon S3 buckets](#s3-bucket-reachability)
  + [The Amazon S3 bucket has public read access](#public-read-allowed)
  + [The Amazon S3 bucket has public write access](#public-write-allowed)
+ [Sensitive data traits for Amazon S3 buckets](#sensitive-data)
  + [The Amazon S3 bucket contains sensitive data](#sensitive-data-present)

## Misconfiguration traits for Amazon S3 buckets
<a name="s3-bucket-misconfiguration"></a>

Here are misconfiguration traits for Amazon S3 buckets and suggested remediation steps.

### The Amazon S3 bucket has versioning disabled
<a name="versioning-disabled"></a>

 Amazon S3 Versioning helps you keep multiple variants of an object in the same bucket. When versioning is disabled, Amazon S3 stores only the most recent version of each object, meaning that if objects are accidentally or maliciously deleted or overwritten, they cannot be recovered. Versioning-enabled buckets provide protection against accidental deletion, application failures, and security incidents like ransomware attacks, where unauthorized modification or deletion of data could occur. Following security best practices, enable versioning for buckets containing important data that would be difficult or impossible to recreate if lost. 

**Remediation: Enable versioning**  
 To enable Amazon S3 Versioning on a bucket, see [Enabling versioning on buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/manage-versioning-examples.html) in the *Amazon S3 User Guide*. When enabling versioning, consider implementing lifecycle rules to manage storage, as versioning will maintain multiple copies of objects. 

### The Amazon S3 bucket has Object Lock disabled
<a name="object-lock-disabled"></a>

 Amazon S3 Object Lock provides a write-once-read-many (WORM) model for Amazon S3 objects, preventing them from being deleted or overwritten for a fixed period or indefinitely. When Object Lock is disabled, your objects could be vulnerable to accidental or malicious deletion, modification, or encryption by ransomware. Object Lock is especially important for compliance with regulatory requirements that demand immutable data storage and for protection against sophisticated threats like ransomware that may attempt to encrypt your data. By enabling Object Lock, you can enforce retention policies as an added layer of data protection and create an immutable backup strategy for your critical data. Following security best practices, enable Object Lock to prevent malicious modification of your objects. 

**Remediation: Configure S3 Object Lock**  
 Note that Object Lock can only be enabled when creating a new bucket, so you will need to create a new bucket with Object Lock enabled. For large migrations, consider using Batch Operations to copy objects to the new bucket. Before you lock any objects, you must also enable Amazon S3 Versioning and Object Lock on a bucket. Since Object Lock can only be enabled on new buckets, you’ll need to migrate existing data to a new bucket with Object Lock enabled. For information about how to configure Object Lock on a bucket, see [Configuring Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html) in the *Amazon S3 User Guide*. After setting up Object Lock, choose an appropriate retention mode according to your environment. 

### Amazon S3 bucket is not encrypted at rest with AWS KMS keys
<a name="sse-kms-not-used"></a>

 Amazon S3 applies server-side encryption with Amazon S3 managed keys as the default level of encryption for all new buckets. While Amazon S3 managed keys provides strong encryption protection, it does not offer the same level of access control and audit capabilities as AWS Key Management Service keys. When using KMS keys, access to objects requires permissions to both the Amazon S3 bucket and the KMS key that encrypted the object. This is particularly important for sensitive data where you need granular control over who can access the encrypted objects and comprehensive audit logging of encryption key usage. Following security best practices, use KMS keys to encrypt buckets containing sensitive data or for environments with strict compliance requirements. 

**Remediation: Configure S3 bucket key**  
 To configure a bucket to use an Amazon S3 bucket key for new objects, see [Configuring your bucket to use an Amazon S3 Bucket Key with SSE-KMS for new objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/configuring-bucket-key.html) in the *Amazon S3 User Guide*. For information about how to encrypt an existing object, see [Encrypting objects with Amazon S3 Batch Operations](https://aws.amazon.com/blogs/storage/encrypting-objects-with-amazon-s3-batch-operations/) in the AWS Storage Blog. 

 When implementing AWS KMS encryption, consider the following: 
+  **Key management** – Decide on whether to use an AWS managed key or a customer managed key (CMK). CMKs offer customers full control over the lifecycle and usage of their keys. For more information on the difference between these two types of keys, see [AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#key-mgmt) in the *AWS Key Management Service Developer Guide*. 
+  **Key rotation** – For additional security measures, enable automatic key rotation for your KMS keys. For more information, see [Enable automatic key rotation]() in the *AWS Key Management Service Developer Guide*. 

### Multi-factor authentication (MFA) delete is disabled on a versioned Amazon S3 bucket
<a name="mfa-delete-disabled"></a>

 Multi-factor authentication (MFA) delete provides an additional layer of security for your Amazon S3 bucket. It requires multi-factor authentication for destructive Amazon S3 operations. When MFA delete is disabled, users with appropriate permissions can permanently delete object versions or suspend versioning on your bucket without additional authentication challenges. Enabling MFA delete helps protect against unauthorized or accidental deletion of your data, providing enhanced protection against ransomware attacks, insider threats, and operational errors. MFA delete is particularly valuable for buckets containing critical or compliance-sensitive data that must be protected from unauthorized deletion. Following security best practices, enable MFA for your Amazon S3 buckets. 

**Remediation**  
Take one or more of the following actions to address this exposure:

**Review MFA types**  
 AWS supports the following [MFA types](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html#id_credentials_mfa-types). Although authentication with a physical device typically provides more stringent security protection, using any type of MFA is more secure than having MFA disabled. 

**Enforce MFA at the resource policy level**  
 Use the `aws:MultiFactorAuthAge` condition key in a bucket policy to require MFA for sensitive operations. For more information, see [Requiring MFA](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html#example-bucket-policies-MFA) in the *Amazon S3 User Guide*. 

**Enable MFA**  
 To enable MFA delete, first, ensure that versioning is enabled on your Amazon S3 bucket. MFA delete is only supported on buckets that have versioning enabled. For information about how to enable Amazon S3 versioning, see [Enabling versioning on buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/manage-versioning-examples.html) in the *Amazon S3 User Guide*. MFA delete cannot be enabled through the Amazon S3 console. You must use the Amazon S3 API or the AWS CLI. For more information, see [Configuring MFA delete](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html) in the *Amazon S3 User Guide*. 

### The Amazon S3 bucket allows principals from other AWS accounts to modify bucket permissions
<a name="external-aws-access-allowed"></a>

 Amazon S3 bucket policies control access to buckets and objects. When bucket policies allow principals from other AWS accounts to modify bucket permissions, unauthorized users can reconfigure your bucket. If external principal credentials are compromised, unauthorized users can gain control over your bucket, leading to data breaches or service disruptions. Following standard security principles, restrict permission management actions to trusted principals only. 

**Remediation**  
Take one or more of the following actions to address this exposure:

**Review and identify bucket policies**  
 In the exposure, identify the Amazon S3 bucket in the ARN field. In the Amazon S3 console, select the bucket, and navigate to the **Permissions** tab to review the bucket policy. Review the permissions policy attached to the bucket. Look for policy statements that grant actions like `s3:PutBucketPolicy, s3:PutBucketAcl, s3:DeleteBucketPolicy, s3:* ` or policy statements that allow access to principals outside your account, as denoted in the principal statement. 

**Modify the bucket policy**  
 Modify the bucket policy to remove or restrict actions granted to other AWS accounts: 
+ Remove policy statements that grant external accounts permission management actions.
+  If cross-account access is required, replace broad permissions `(s3:*)` with specific actions that do not include bucket permission management. 

 For information about modifying a bucket policy, see [Adding a bucket policy by using the Amazon S3 console](https://docs.aws.amazon.com/AmazonS3/latest/userguide/add-bucket-policy.html) in the *Amazon S3 User Guide*. 

### The Amazon S3 bucket feeds a knowledge base that an action-capable agent reads web content from
<a name="action-capable-agent-web-data-source"></a>

 The Amazon S3 bucket is a data source of an Amazon Bedrock knowledge base that also has a web crawler data source, and an Amazon Bedrock agent that has action groups retrieves from that knowledge base. Anyone who can publish or change a crawled web page can plant instructions in it that steer the agent's actions, and those actions can reach the data that the knowledge base ingests from this bucket. The condition is on the knowledge base and its agents, not on the bucket. Following security best practices, we recommend that you remediate the knowledge base. 

**Remediation: Remediate the knowledge base**  
 In the exposure finding, identify the knowledge base that the bucket feeds. Then either delete the knowledge base's web crawler data sources or delete the action groups of every agent that uses the knowledge base. You don't need to change the bucket. For instructions, see [The Amazon Bedrock knowledge base has a web data source used by an action-capable agent](https://docs.aws.amazon.com/securityhub/latest/userguide/exposure-bedrock-knowledge-base.html#action-capable-agent-web-data-source). 

## Reachability traits for Amazon S3 buckets
<a name="s3-bucket-reachability"></a>

Here are reachability traits for Amazon S3 buckets and suggested remediation steps.

### The Amazon S3 bucket has public read access
<a name="public-read-allowed"></a>

 Amazon S3 buckets with public read access allow anyone on the internet to view the contents of your bucket. While this may be necessary for publicly accessible websites or shared resources, it can create security risks if the bucket contains sensitive data. Public read access can lead to unauthorized viewing and downloading, which can lead to data breaches if sensitive data is stored in those buckets. Following standard security principles, restrict access to Amazon S3 buckets to necessary users and systems. 

**Remediation**  
Take one or more of the following actions to address this exposure:

**Block public access at the bucket level**  
 Amazon S3 provides Block Public Access settings that can be configured at both the bucket and account levels to prevent public access regardless of bucket policies or ACLs. For more information, see [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) in the *Amazon S3 User Guide*. After blocking public access, review your bucket access control configuration to make sure it aligns with your access requirements. Then review your Amazon S3 bucket policy to explicitly define who can access your bucket. For examples of bucket policies see [Examples of Amazon S3 bucket policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html) in the *Amazon S3 User Guide*. 

**Alternative access methods**  
 If public read access is required, consider these more secure alternatives: 
+  **Amazon CloudFront** – Use CloudFront with an Origin Access Identity (OAI) or Origin Access Control (OAC) to allow read access from a private Amazon S3 bucket. This alternative restricts direct access to your Amazon S3 bucket while allowing content to be publicly accessible through CloudFront. For more information, see [Restricting access to an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) in the *Amazon CloudFront Developer Guide*. 
+  **Presigned URLs** – Use presigned URLs for temporary access to specific objects. For more information, see [Sharing objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) in the *Amazon S3 User Guide*. 

### The Amazon S3 bucket has public write access
<a name="public-write-allowed"></a>

 Amazon S3 buckets with public write access allow anyone on the internet to upload, modify, or delete objects in your bucket. This creates significant security risks, including the potential for someone to upload malicious files, modify existing files, and delete data. Public write access creates security vulnerabilities that can be exploited by attackers. Following standard security principles, restrict write access to your Amazon S3 buckets to only necessary users and systems. 

**Remediation**  
Take one or more of the following actions to address this exposure:

**Block public access at the account and bucket level**  
 Amazon S3 provides block public access settings that can be configured at both the bucket and account levels to prevent public access regardless of bucket policies or ACLs. For more information, see [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) in the *Amazon S3 User Guide*. 

**Modify bucket policies**  
 For a more granular approach to remove public write access, review the bucket policy. You can look for `s3:PutObject`, `s3:DeleteObject`, or `s3:*`. For more information on managing bucket policies, see [Bucket policies for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html) in the *Amazon S3 User Guide*. 

**Alternative access methods**  
 If public write access is required, consider these more secure alternatives: 
+  **Presigned URLs** – Use presigned URLs for temporary access to specific objects. For more information, see [Sharing objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) in the *Amazon S3 User Guide*. 
+  **Amazon API Gateway proxy** – Use an intermediary such as API Gateway with AWS Lambda to validate and authorize requests before writing to your Amazon S3 bucket. This approach ensures that clients never write to the bucket directly. For more information, see [Tutorial: Create a REST API as an Amazon S3 proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/integrating-api-with-aws-services-s3.html) in the *API Gateway Developer Guide*. 
+  **Amazon CloudFront** – Use CloudFront with an Origin Access Control (OAC) configured to always sign requests. Enable the PUT and POST methods to allow authenticated writes without exposing your Amazon S3 bucket directly. Configure your bucket policy to restrict `s3:DeleteObject` permissions to authorized principals only, so that unauthorized users cannot delete objects you want to keep. For more information, see [Restrict access to an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) in the *Amazon CloudFront Developer Guide*. 

## Sensitive data traits for Amazon S3 buckets
<a name="sensitive-data"></a>

 Here are the sensitive data traits for Amazon S3 buckets and suggested remediation steps. 

### The Amazon S3 bucket contains sensitive data
<a name="sensitive-data-present"></a>

 A data security scan has confirmed that sensitive data is present in the Amazon S3 bucket. An integrated data security product sets this trait when it inspects the objects in the bucket and identifies content that requires protection. Security Hub reports the trait the same way regardless of which product performed the inspection. 

Sensitive data can include:
+ Credentials
+ Personally identifiable information
+ Financial information
+ Confidential content requiring protection

 If sensitive data is exposed through misconfiguration or unauthorized access, it could lead to compliance violations, data breaches, identity theft, or financial loss. Following security best practices, ensure proper classification of data and continuous monitoring of sensitive data in your Amazon S3 buckets. 

**Remediation**  
 To clear this trait, remove the sensitive data from the bucket. If your workload requires the bucket to store sensitive data, implement the following security controls to reduce the risk of exposure. 

**Review the sensitive data in the bucket**  
 In the exposure finding, choose **Open resource**. Review the data security finding that reported the sensitive data to determine which objects or prefixes contain it. If the detection came from Macie, the finding type describes the category of sensitive data. For more information, see [Types of Macie findings](https://docs.aws.amazon.com/macie/latest/user/findings-types.html) in the *Amazon Macie User Guide*. 

 Based on the type of sensitive data discovered, implement the appropriate security controls: 
+  **Restrict access to the bucket** – Review bucket permissions to make sure they follow the principle of least privilege. Use IAM policies, bucket policies, and ACLs to restrict access. For more information, see [Identity and Access Management for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-iam.html) in the *Amazon S3 User Guide*. 
+  **Enable server-side encryption** – Enable server-side encryption with KMS keys keys for additional protection. For more information, see [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) in the *Amazon S3 User Guide*. 
+  **Redact or transform the sensitive data** – If the objects do not need to retain sensitive values, use AWS Glue DataBrew to prepare the data. Apply the masking, replacement, or hashing transformations that remove those values before downstream systems consume the data. Write the prepared output to a separate bucket that has its own access controls. For more information, see [What is AWS Glue DataBrew](https://docs.aws.amazon.com/databrew/latest/dg/what-is.html) in the *AWS Glue DataBrew Developer Guide*. 