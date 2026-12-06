

# Data protection in AWS Assurance

The AWS shared responsibility model applies to data protection in AWS Assurance. As described in this model, we are responsible for protecting the global infrastructure that runs all of the AWS Cloud. You are responsible for maintaining control over your content that is hosted on this infrastructure. This content includes the security configuration and management tasks for the AWS services that you use. Understanding this model helps you determine which security and configuration tasks you manage to protect your data when you use AWS Assurance.

For more information about data privacy, see [Data Privacy FAQ](https://aws.amazon.com/compliance/data-privacy-faq/) on the AWS website. For information about data protection in Europe, see [The AWS Shared Responsibility Model and GDPR](https://aws.amazon.com/blogs/security/the-aws-shared-responsibility-model-and-gdpr/) on the *AWS Security Blog*.

Protect your AWS account credentials, and set up individual users with AWS Identity and Access Management (IAM). That way, each user has only the permissions necessary to fulfill their job duties.

Secure your data in the following ways:
+ Use multi-factor authentication (MFA) with each account.
+ Use Secure Sockets Layer/Transport Layer Security (SSL/TLS) to communicate with AWS resources. Use TLS 1.2 or later.
+ Set up API and user activity logging with AWS CloudTrail.
+ Use AWS encryption solutions, along with all default security controls within AWS services.
+ Use the AWS Assurance HTTPS endpoints. AWS Assurance doesn’t provide FIPS endpoints. For the list of endpoints, see [Service endpoints](setting-up.md#setting-up-endpoints).

Never put sensitive identifying information, such as your customers' account numbers, into free-form fields such as a **Name** field. This includes when you work with AWS Assurance or other AWS services using the console, API, AWS CLI, or AWS SDKs. Diagnostic logs might include any data that you enter into AWS Assurance or other services. When you provide a URL to an external server, don’t include credentials information in the URL to validate your request to that server.

To opt out of having your content used to develop and improve AWS Assurance, see [Opting out of using your data for service improvement](opting-out-of-using-your-data.md).

## Encryption in transit
<a name="encryption-transit"></a>

All communication with AWS Assurance is encrypted in transit using TLS 1.2 or later. All API endpoints require HTTPS. AWS Assurance also uses HTTPS for all internal service-to-service communication.

## Key management
<a name="key-management"></a>

By default, AWS Assurance encrypts all of your data at rest with an AWS owned key. For additional control, you can set up a customer managed AWS Key Management Service (AWS KMS) key for an environment. For more information, see [Encryption at rest for AWS Assurance](encryption-rest.md).

## Amazon Bedrock usage and cross-Region inference
<a name="cross-region-inference"></a>

AWS Assurance stores your data only in the AWS Region where you create the environment. To process inference requests, AWS Assurance can use other Regions within the same geography as the request. Data in transit is encrypted.

AWS Assurance processes inference requests within the following geographies:
+ Requests that originate in the United States are processed within the United States.
+ Requests that originate in the European Union are processed within the European Union.
+ Requests that originate in Australia are processed within Australia.
+ Requests that originate in Japan are processed within Japan.