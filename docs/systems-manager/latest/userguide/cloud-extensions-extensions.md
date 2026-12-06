

# Extensions in AWS Systems Manager Cloud Extensions

Browse the extension catalog and choose extensions that serve configuration data, parameters, and secrets locally to your AWS Lambda functions and containers.

In AWS Systems Manager Cloud Extensions, an extension is a component that runs alongside your application and serves calls to one AWS service locally. AWS builds and maintains each extension. For example, an extension can serve configuration data, parameters, or secrets from a local cache.

**Topics**
+ [Extension catalog](#cloud-extensions-extensions-extension-catalog)
+ [Extension integrity](#cloud-extensions-extensions-extension-integrity)
+ [Extensions with dedicated topics](#cloud-extensions-extensions-extensions-with-dedicated-topics)
+ [AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig.md)
+ [AWS Systems Manager Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store.md)
+ [AWS Secrets Manager extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-secrets-manager.md)

## Extension catalog
<a name="cloud-extensions-extensions-extension-catalog"></a>

The extension catalog lists the available extensions. To browse the catalog on the Systems Manager console, choose **Cloud Extensions** in the navigation pane, and then choose the **Extension catalog** tab.

Each extension in the catalog shows the following details:
+ The name of the extension
+ A short description of what the extension does

## Extension integrity
<a name="cloud-extensions-extensions-extension-integrity"></a>

The Cloud Extensions runtime checks each extension before it runs the extension. The runtime compares the SHA-256 hash of each extension that it downloads with the hash in the profile state. If the hashes don't match, the runtime downloads the extension again. For more information, see [Integrity checks of extensions](cloud-extensions-security.md#cloud-extensions-security-integrity-checks-of-extensions).

You don't manage these checks. The runtime runs them each time it loads a profile.

## Extensions with dedicated topics
<a name="cloud-extensions-extensions-extensions-with-dedicated-topics"></a>

The following table lists the extensions that have their own topics in this guide.


| Extension name | Description | More information | 
| --- | --- | --- | 
| AWS AppConfig | Gives your workload access to AWS AppConfig configuration data and feature flags at runtime. | [AWS AppConfig extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-appconfig.md) | 
| AWS Systems Manager Parameter Store | Gives your workload cached, local access to AWS Systems Manager Parameter Store values. | [AWS Systems Manager Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store.md) | 
| AWS Secrets Manager | Gives your workload secure, cached access to secrets from AWS Secrets Manager. | [AWS Secrets Manager extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-secrets-manager.md) | 

To review the current list of extensions and the details of each one, browse the catalog on the **Cloud Extensions** page of the Systems Manager console.