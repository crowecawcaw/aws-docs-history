

# Data protection in AWS App Monetization

The AWS [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) applies to data protection in AWS App Monetization. As described in this model, AWS is responsible for protecting the global infrastructure that runs all of the AWS Cloud. You are responsible for maintaining control over your content that is hosted on this infrastructure. You are also responsible for the security configuration and management tasks for the AWS services that you use. For more information about data privacy, see the [Data Privacy FAQ](https://aws.amazon.com/compliance/data-privacy-faq/). For information about data protection in Europe, see the [AWS Shared Responsibility Model and GDPR](https://aws.amazon.com/blogs/security/the-aws-shared-responsibility-model-and-gdpr/) blog post on the *AWS Security Blog*.

For data protection purposes, we recommend that you protect AWS account credentials and set up individual users with AWS IAM Identity Center or AWS Identity and Access Management (IAM). That way, each user is given only the permissions necessary to fulfill their job duties. We also recommend that you secure your data in the following ways:
+ Use multi-factor authentication (MFA) with each account.
+ Use SSL/TLS to communicate with AWS resources. We require TLS 1.2 and recommend TLS 1.3.
+ Set up API and user activity logging with AWS CloudTrail.
+ Use AWS encryption solutions, along with all default security controls within AWS services.
+ Use advanced managed security services such as Amazon Macie, which assists in discovering and securing sensitive data that is stored in Amazon S3.

We strongly recommend that you never put confidential or sensitive information, such as your customers' email addresses, into tags or free-form text fields such as a **Name** field. This includes when you work with AWS App Monetization or other AWS services using the console, API, AWS CLI, or AWS SDKs. Any data that you enter into tags or free-form text fields used for names may be used for billing or diagnostic logs. If you provide a URL to an external server, we strongly recommend that you do not include credentials information in the URL to validate your request to that server.

AWS App Monetization handles the following categories of data on your behalf:
+ The billing configuration that you define for each of your applications: plans, metrics, and one-time prices. AWS App Monetization does not store or run your application's code.
+ The usage events and entitlement decisions that your application records for your end users.
+ The subscription, invoice, and payment status of each end user.
+ The billing details that each end user enters on the hosted billing portal: legal name, email address, and billing address. AWS App Monetization sends these to the AWS invoicing service that issues invoices.
+ The seller payment registration that you complete to receive payouts.

The payment processor handles end-user payment card data. AWS App Monetization never stores it.

## Data encryption
<a name="data-encryption"></a>

AWS App Monetization encrypts your data at rest and in transit by default. You cannot turn this encryption off.

### Encryption at rest
<a name="encryption-rest"></a>

AWS App Monetization encrypts your data at rest with keys that AWS App Monetization owns and manages. You can't use a customer managed key from your own account.

### Encryption in transit
<a name="encryption-transit"></a>

All communication with AWS App Monetization is encrypted in transit with Transport Layer Security (TLS). The AWS App Monetization API endpoints require TLS 1.2 or later. The hosted pricing page and billing portal that your end users open in a browser are served only over HTTPS.

Requests to the AWS App Monetization API must be signed with AWS Signature Version 4 using credentials that belong to an IAM principal in your AWS account. The hosted pricing page and billing portal are the exception: your end users open them with a session link that your application requests from AWS App Monetization, not with AWS credentials.

### Key management
<a name="key-management"></a>

AWS App Monetization manages the encryption keys for your data. There is no key for you to create, rotate, or grant permissions on, and no additional AWS KMS charge for AWS App Monetization encryption.

## Inter-network traffic privacy
<a name="inter-network-traffic-privacy"></a>

You call the AWS App Monetization API over its public AWS endpoint. Every request uses TLS and is signed with Signature Version 4.

Traffic from your end users to the hosted pricing page and billing portal travels over the public internet and is protected by TLS and by session links that expire and are bound to one app and one end user.

## What you should and should not send to AWS App Monetization
<a name="data-handling"></a>

The `userId` that you pass on every end-user operation is an identifier that you choose. Use an opaque, stable identifier such as a UUID or a hashed account ID. Do not use an email address, a phone number, a name, or any other value that identifies a person. The identifier can appear in your CloudTrail events and in the data that AWS App Monetization keeps for metering, entitlement, and billing.

Metric event `properties`, plan and metric names, and app descriptions are free-text fields that you control. Treat them as configuration, not as a place to store customer records: plan names and descriptions are shown to your end users on the hosted pages.

Seller payment registration asks for your legal name, tax registration number, support email, and business address. AWS App Monetization passes these details to the AWS services that issue invoices and set up payouts. It stores the registration status but not these details, and redacts them from its service logs.

End users enter card numbers on the payment processor's own page. AWS App Monetization never receives the card number. The billing portal shows only the card brand, last four digits, and expiration date.