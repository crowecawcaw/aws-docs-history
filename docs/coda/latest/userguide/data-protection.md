

# Data protection in IAM CODA

The AWS [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) applies to data protection in AWS IAM Cross Organization Delegation and Access. As described in this model, AWS is responsible for protecting the global infrastructure that runs all of the AWS Cloud. You are responsible for maintaining control over your content that is hosted on this infrastructure. You are also responsible for the security configuration and management tasks for the AWS services that you use. For more information about data privacy, see [Data Privacy FAQ](https://aws.amazon.com/compliance/data-privacy-faq/).  For information about data protection in Europe, see the [General Data Protection Regulation (GDPR) Center](https://aws.amazon.com/compliance/gdpr-center/). 

For data protection purposes, we recommend that you protect AWS account credentials and set up individual users with AWS IAM Identity Center or AWS Identity and Access Management (IAM). That way, each user is given only the permissions necessary to fulfill their job duties. We also recommend that you secure your data in the following ways:
+ Use multi-factor authentication (MFA) with each account.
+ Use SSL/TLS to communicate with AWS resources. We require TLS 1.2 and recommend TLS 1.3.
+ Set up API and user activity logging with AWS CloudTrail. For information about using CloudTrail trails to capture AWS activities, see [Working with CloudTrail trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trails.html) in the *AWS CloudTrail User Guide*.
+ Use AWS encryption solutions, along with all default security controls within AWS services.
+ Use advanced managed security services such as Amazon Macie, which assists in discovering and securing sensitive data that is stored in Amazon S3.
+ If you require FIPS 140-3 validated cryptographic modules when accessing AWS through a command line interface or an API, use a FIPS endpoint. For more information about the available FIPS endpoints, see [Federal Information Processing Standard (FIPS) 140-3](https://aws.amazon.com/compliance/fips/).

We strongly recommend that you never put confidential or sensitive information, such as your customers' email addresses, into tags or free-form text fields such as a **Name** field. This includes when you work with IAM CODA or other AWS services using the console, API, AWS CLI, or AWS SDKs. Any data that you enter into tags or free-form text fields used for names may be used for billing or diagnostic logs. If you provide a URL to an external server, we strongly recommend that you do not include credentials information in the URL to validate your request to that server.

Some of the information that you enter in AWS IAM Cross Organization Delegation and Access (IAM CODA) is shown to the other party of a delegation or recorded in the customer's AWS CloudTrail logs:
+ The customer sees a service provider's capability names, descriptions, policies, parameter values, role names, and role tags. The customer also sees the description of a delegation request.
+ The customer doesn't see the target name of a delegation or its delegation tags.
+ The service provider sees the account ID of each account that an accepted delegation covers, including accounts that later join the organization in AWS Organizations or the targeted organizational units.
+ The customer's CloudTrail logs record the values that a service provider's session context mapping sets. They also record the Amazon Resource Name (ARN) and role session name of the principal that assumes a role.
+ The service provider's CloudTrail logs record a customer's calls to view, accept, reject, or revoke a delegation, and to accept or reject a renewal. For more information, see [IAM CODA management events in CloudTrail](logging-using-cloudtrail.md#logging-using-cloudtrail-info).

Don't put confidential or sensitive information in these fields, in tags, or in names.

A grant context lets the principal that requested it assume the role until the grant context expires. Don't log it or share it. For more information, see [Get programmatic access to a customer account](operator-programmatic-access.md).

## Data encryption
<a name="data-encryption"></a>

See the following information about how IAM CODA encrypts data.

### Encryption at rest
<a name="encryption-rest"></a>

IAM CODA data is encrypted at rest with AWS owned keys.

### Encryption in transit
<a name="encryption-transit"></a>

All data sent to and from IAM CODA is encrypted in transit.

### Key management
<a name="key-management"></a>

IAM CODA encrypts data at rest with AWS owned keys. You don't create or manage these keys, and you can't view them or audit their use. IAM CODA doesn't support customer managed keys. For more information, see [AWS owned keys](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#aws-owned-key) in the *AWS Key Management Service Developer Guide*.

## Internetwork traffic privacy
<a name="inter-network-traffic-privacy"></a>

IAM CODA doesn't create resources in your virtual private clouds (VPCs). You connect to the IAM CODA API and the IAM CODA Access API at their service endpoints, and requests use HTTPS. For the protocols that clients must support, see [Infrastructure security in IAM CODA](infrastructure-security.md). For the endpoints, see [Supported AWS Regions for IAM CODA](supported-regions.md).