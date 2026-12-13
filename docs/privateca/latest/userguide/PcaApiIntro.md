

# Use AWS Private CA with the AWS SDK for Java 2.x

You can use the AWS Private Certificate Authority API to programmatically interact with the service by sending HTTP requests. The service returns HTTP responses. For more information see [AWS Private Certificate Authority API Reference](https://docs.aws.amazon.com/privateca/latest/APIReference/). 

In addition to the HTTP API, you can use the AWS SDKs and command line tools to interact with AWS Private CA. This is recommended over the HTTP API. For more information, see [Tools for Amazon Web Services](https://aws.amazon.com/tools/). The following topics show you how to use the [AWS SDK for Java 2.x](https://aws.amazon.com/sdk-for-java/) to program the AWS Private CA API. 

The `GetCertificateAuthorityCsr`, `GetCertificate`, and `DescribeCertificateAuthorityAuditReport` operations support waiters. You can use waiters to control the progression of your code based on the presence or state of certain resources. For more information, see the following topics, as well as [Using waiters in the AWS SDK for Java 2.x](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/waiters.html) in the *AWS SDK for Java 2.x Developer Guide*.

The examples require version 2.59.15 or later of the AWS SDK for Java 2.x. For the full list of what you need to compile and run the examples, see [Prerequisites for the examples](#PcaApiIntroPrereqs).

## Prerequisites for the examples
<a name="PcaApiIntroPrereqs"></a>

To compile and run the examples, you need the following:
+ Version 2.59.15 or later of the AWS SDK for Java 2.x. The examples that issue certificates use the `ReturnValues` parameter of the `IssueCertificate` operation, which requires that version.
+ Credentials and an AWS Region that the default provider chains can find. The examples create the client with the default credential provider chain and the default Region provider chain.
+ A helper class, for the examples that issue a certificate as part of a larger task, such as activating a certificate authority (CA). The helper sets `ReturnValues` to `CERTIFICATE`, sets a universally unique identifier (UUID) as the idempotency token, retries, and falls back to `GetCertificate`. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).
+ The `acm-pca:GetCertificate` permission on the CA in addition to `acm-pca:IssueCertificate`, to return the certificate in the `IssueCertificate` response. Without `acm-pca:GetCertificate`, the request is denied.