

# Adding the Parameter Store extension to a profile in AWS Systems Manager Cloud Extensions

View the Parameter Store extension in the console, add it to a profile in the console or with the AWS CLI, and approve its capability.

**Topics**
+ [View the extension in the Systems Manager console](#cloud-extensions-ext-parameter-store-add-to-profile-view-the-extension-in-the-systems-manager-console)
+ [Adding the extension to a profile](#cloud-extensions-ext-parameter-store-add-to-profile-adding-the-extension-to-a-profile)

## View the extension in the Systems Manager console
<a name="cloud-extensions-ext-parameter-store-add-to-profile-view-the-extension-in-the-systems-manager-console"></a>

**To view the settings, capabilities, and versions of the extension**

1. Open the Systems Manager console at [https://console.aws.amazon.com/systems-manager/](https://console.aws.amazon.com/systems-manager/).

1. In the navigation pane, choose **Cloud Extensions**.

1. On the **Extensions catalog** tab, choose **Parameter Store Extension**.

The page shows an overview of the extension with its author and its latest version. The page also has a usage guide and three tabs:
+ **Settings** – The settings that you can configure, with the description, type, and default value of each setting.
+ **Capabilities** – What the extension can do in your resources. This extension has one capability, Call Parameter Store. The capability has the scope `ssm:GetParameter` and `ssm:GetParameters`, and it's required.
+ **Versions** – The released versions of the extension.

The usage guide recommends the following actions after you add the extension to a profile:
+ Check the logs of the extension in CloudWatch Logs after your next invocation.
+ Review the capabilities that the extension is allowed, and clear the capabilities that you don't need.

## Adding the extension to a profile
<a name="cloud-extensions-ext-parameter-store-add-to-profile-adding-the-extension-to-a-profile"></a>

You can add the extension to a profile in the console or with the AWS CLI.

### Add the extension in the console
<a name="cloud-extensions-ext-parameter-store-add-to-profile-add-the-extension-in-the-console"></a>

**To add the extension to a profile**

1. Open the Systems Manager console at [https://console.aws.amazon.com/systems-manager/](https://console.aws.amazon.com/systems-manager/).

1. In the navigation pane, choose **Cloud Extensions**.

1. On the **Extensions catalog** tab, select **Parameter Store Extension**, and then choose **Add to profile**.

1. On the **Edit extension** page, expand **Update method**, and then choose **Automatic updates (recommended)** or **Pin to a version**.

1. Under **Settings**, enter the **Cache TTL** and the **Cache size**, or keep the default values.

1. Review the **Capabilities summary**. The summary lists the **Call Parameter Store** capability.

1. Save your changes.

For more information about the **Edit extension** page, see [Configuring an extension on the console](cloud-extensions-profiles.md#cloud-extensions-profiles-configuring-an-extension-on-the-console).

### Add the extension with the AWS CLI
<a name="cloud-extensions-ext-parameter-store-add-to-profile-add-the-extension-with-the-aws-cli"></a>

To add the extension to your Cloud Extensions profile with the AWS CLI, create a profile entry:

```bash
aws cloudextensions create-profile-entry \
  --profile-identifier my-application \
  --extension-identifier ssm-parameter-store \
  --version-policy updateStrategy=AUTOMATIC,versionSelector=1.x.x \
  --execution-role arn:aws:iam::111122223333:role/ParameterStoreExtensionRole \
  --approve parameterStoreRead
```

The version policy tracks new releases within major version 1. The IAM execution role is the role that the extension assumes when it calls Parameter Store. You can omit the `--execution-role` option if you set an execution role in the extension defaults of the profile.

### Approving capabilities
<a name="cloud-extensions-ext-parameter-store-add-to-profile-approving-capabilities"></a>

An extension can use a capability only after you approve the capability. To list the capabilities that the extension declares, run the following command:

```bash
aws cloudextensions get-extension \
  --identifier ssm-parameter-store \
  --query 'configuration.capabilities'
```

The extension declares one AWS service capability, `parameterStoreRead`. The console shows the capability as Call Parameter Store. To use this extension, you must approve the capability on the profile entry. The capability allows the `ssm:GetParameter` and `ssm:GetParameters` operations. The extension can then call Parameter Store to read parameter values by name, one at a time or up to 10 at a time. The capability includes Secrets Manager secrets that you reference through `/aws/reference/secretsmanager/`.

If you don't approve the capability, the extension returns an `InternalServerError` for each read. The extension also neither serves from the cache nor stores values in the cache.

For SecureString parameters, the execution role also needs the AWS Key Management Service (AWS KMS) `Decrypt` permission. For more information, see [Approving capabilities](cloud-extensions-profiles.md#cloud-extensions-profiles-approving-capabilities).