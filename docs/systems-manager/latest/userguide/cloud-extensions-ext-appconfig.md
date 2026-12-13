

# AWS AppConfig extension in AWS Systems Manager Cloud Extensions

The AWS AppConfig extension caches configurations that you deploy with AWS AppConfig in memory and serves them on a local port. Your application calls the extension on localhost instead of calling AWS AppConfig directly. A background poll keeps each configuration fresh. Your application gets an answer from memory and keeps working with the last good configuration when the extension can't reach AWS AppConfig.

On the **Extension catalog** tab of the **Cloud Extensions** page of the Systems Manager console, this extension appears as **AWS AppConfig**.

**Topics**
+ [Overview](#cloud-extensions-ext-appconfig-overview)
+ [Use cases](#cloud-extensions-ext-appconfig-use-cases)
+ [Next steps](#cloud-extensions-ext-appconfig-next-steps)
+ [How the AWS AppConfig extension in AWS Systems Manager Cloud Extensions works](cloud-extensions-ext-appconfig-how-it-works.md)
+ [Prerequisites and required IAM permissions for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-prerequisites.md)
+ [Adding the AWS AppConfig extension to a profile in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-add-to-profile.md)
+ [Configuration options for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-configuration.md)
+ [Using the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-using.md)
+ [Errors that the AWS AppConfig extension in AWS Systems Manager Cloud Extensions returns](cloud-extensions-ext-appconfig-errors.md)
+ [Monitoring the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-monitoring.md)
+ [Troubleshooting the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-troubleshooting.md)
+ [Best practices for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-best-practices.md)
+ [Comparison of the AWS AppConfig extension in AWS Systems Manager Cloud Extensions with the AWS AppConfig Agent](cloud-extensions-ext-appconfig-comparison.md)
+ [Examples with curl for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-curl-examples.md)
+ [HTTP client examples for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-http-examples.md)
+ [Lambda function example for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-lambda-example.md)

## Overview
<a name="cloud-extensions-ext-appconfig-overview"></a>

The AWS AppConfig extension provides the following features:
+ **Caching with background polling** – The extension holds each configuration in memory and checks AWS AppConfig for a new deployment on an interval. Requests never wait for a poll.
+ **Resilience** – If a poll fails, the extension keeps serving the last configuration that it retrieved.
+ **Two read operations** – `GetConfiguration` returns the deployed configuration. `GetFlag` returns one feature flag, evaluated against a context that you send.
+ **Feature flag evaluation in the extension** – The extension evaluates variant rules and returns typed attribute values. Your application doesn't need to parse flag data.
+ **Prefetch** – The extension can retrieve a list of configurations in the background after it starts. A request that arrives after the retrieval gets its answer from memory. A request that arrives before the retrieval finishes waits for it.

## Use cases
<a name="cloud-extensions-ext-appconfig-use-cases"></a>

The AWS AppConfig extension suits the following cases:
+ **Feature flags and targeted rollouts** – Turn features on for some users, countries, or tiers, or for a percentage of users.
+ **Operational settings** – Limits, timeouts, and other values in freeform JSON that you change without a deployment of your application.
+ **Shared configuration** – Configuration that many processes on one host read.

## Next steps
<a name="cloud-extensions-ext-appconfig-next-steps"></a>
+ [Prerequisites and required IAM permissions for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-prerequisites.md)
+ [Adding the AWS AppConfig extension to a profile in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-add-to-profile.md)
+ [Using the AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig-using.md)