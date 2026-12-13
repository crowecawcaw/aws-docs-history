

# AWS Systems Manager Parameter Store extension in AWS Systems Manager Cloud Extensions

The Parameter Store extension caches parameters from AWS Systems Manager Parameter Store in memory and serves them on a local port. The extension serves the Systems Manager API for the `GetParameter` and `GetParameters` operations. Your application reads parameters with the Systems Manager client of an AWS SDK, or with the AWS CLI, pointed at the extension on localhost instead of at Parameter Store. The extension returns cached values while they're fresh, and calls the Parameter Store `GetParameter` or `GetParameters` operation only when it has to.

On the **Extension catalog** tab of the **Cloud Extensions** page of the Systems Manager console, this extension appears as **AWS Systems Manager Parameter Store**. The identifier of the extension is `aws:parameterstore`.

**Topics**
+ [Overview](#cloud-extensions-ext-parameter-store-overview)
+ [Use cases](#cloud-extensions-ext-parameter-store-use-cases)
+ [Next steps](#cloud-extensions-ext-parameter-store-next-steps)
+ [How the Parameter Store extension in AWS Systems Manager Cloud Extensions works](cloud-extensions-ext-parameter-store-how-it-works.md)
+ [Prerequisites and required IAM permissions for the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-prerequisites.md)
+ [Adding the Parameter Store extension to a profile in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-add-to-profile.md)
+ [Configuration options for the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-configuration.md)
+ [Using the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-using.md)
+ [Errors that the Parameter Store extension in AWS Systems Manager Cloud Extensions returns](cloud-extensions-ext-parameter-store-errors.md)
+ [Monitoring the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-monitoring.md)
+ [Troubleshooting the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-troubleshooting.md)
+ [Best practices for the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-best-practices.md)
+ [Comparison of the Parameter Store extension in AWS Systems Manager Cloud Extensions with the Secrets Manager extension](cloud-extensions-ext-parameter-store-comparison.md)
+ [Examples with curl for the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-curl-examples.md)
+ [Lambda function example for the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-lambda-example.md)

## Overview
<a name="cloud-extensions-ext-parameter-store-overview"></a>

The Parameter Store extension provides the following features:
+ **Caching** – The extension holds parameters in memory and serves them until the cache time to live (TTL) expires.
+ **Error caching** – The extension caches some errors for one TTL. Repeated requests for a parameter that doesn't exist then don't reach Parameter Store.
+ **Resilience** – If Parameter Store throttles a request, returns a server error, or isn't reachable, the extension serves the last good value for another TTL.
+ **The Systems Manager API** – The extension serves `GetParameter` and `GetParameters` with the requests, responses, and errors of Systems Manager, in the AWS JSON 1.1 protocol. An unmodified AWS SDK client for Systems Manager works with the extension.
+ **Secrets Manager references** – The extension reads Secrets Manager secrets that you reference through the `/aws/reference/secretsmanager/` path of Parameter Store.
+ **Cache metrics** – The extension reports its cache hits, cache misses, and cache size as metrics.

The extension reads parameters in the AWS Region where the runtime runs.

## Use cases
<a name="cloud-extensions-ext-parameter-store-use-cases"></a>

The Parameter Store extension suits the following cases:
+ **Application configuration** – Simple key-value pairs, such as environment variables, that you want to change without a code deployment
+ **Encrypted configuration values** – SecureString parameters that you encrypt with your own customer managed AWS Key Management Service (AWS KMS) key. For secrets management, AWS recommends using AWS Secrets Manager and the Secrets Manager extension.
+ **Shared configuration** – Parameters that many applications or environments share

## Next steps
<a name="cloud-extensions-ext-parameter-store-next-steps"></a>
+ [AWS Secrets Manager extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-secrets-manager.md)
+ [AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig.md)
+ [Monitoring AWS Systems Manager Cloud Extensions](cloud-extensions-monitoring.md)
+ [AWS Systems ManagerParameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)