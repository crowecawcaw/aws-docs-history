

# Adding the Parameter Store extension to a profile in AWS Systems Manager Cloud Extensions

Add the Parameter Store extension to a profile on the console or with the AWS CLI, and approve its capability.

**Topics**
+ [Viewing the extension on the Systems Manager console](#cloud-extensions-ext-parameter-store-add-to-profile-viewing-the-extension-on-the-systems-manager-console)
+ [Adding the extension to a profile](#cloud-extensions-ext-parameter-store-add-to-profile-adding-the-extension-to-a-profile)

## Viewing the extension on the Systems Manager console
<a name="cloud-extensions-ext-parameter-store-add-to-profile-viewing-the-extension-on-the-systems-manager-console"></a>

**To view the settings, capabilities, and versions of the extension**

1. Open the Systems Manager console at [https://console.aws.amazon.com/systems-manager/](https://console.aws.amazon.com/systems-manager/).

1. In the navigation pane, choose **Cloud Extensions**.

1. On the **Extension catalog** tab, choose **AWS Systems Manager Parameter Store**.

The page shows an overview of the extension with its author and its latest version. The page also has a usage guide and three tabs:
+ **Settings** – The settings that you can configure, with the description, type, and default value of each setting.
+ **Capabilities** – What the extension can do in your resources. This extension has one capability. It makes HTTPS calls to Parameter Store to read parameter values by name. The capability has the scope `ssm:GetParameter` and `ssm:GetParameters`, and the extension requires it.
+ **Versions** – The released versions of the extension.

The usage guide recommends the following actions after you add the extension to a profile:
+ Check the logs of the extension in CloudWatch Logs after your next invocation.
+ Review the capabilities that you approve for the extension, and clear the capabilities that you don't need.

## Adding the extension to a profile
<a name="cloud-extensions-ext-parameter-store-add-to-profile-adding-the-extension-to-a-profile"></a>

### Adding the extension on the console
<a name="cloud-extensions-ext-parameter-store-add-to-profile-adding-the-extension-on-the-console"></a>

**To add the extension to a profile**

1. Open the Systems Manager console at [https://console.aws.amazon.com/systems-manager/](https://console.aws.amazon.com/systems-manager/).

1. In the navigation pane, choose **Cloud Extensions**.

1. On the **Extension catalog** tab, select **AWS Systems Manager Parameter Store**, and then choose **Add to profile**.

1. On the **Choose a profile** page, choose **Existing profile** and then choose the profile in **Profile**, or choose **New profile** and enter a **Name**, an optional **Description**, and optional tags. Choose **Next**. For a new profile, the wizard also has a **Set runtime settings** page after **Configure extension**, and its last page is **Review and create**.

1. On the **Configure extension** page, under **Update method**, choose **Latest (recommended)** or **Specific version**.

1. Under **Settings**, enter the **Cache TTL (seconds)** and the **Cache size (entries)**, or keep the default values.

1. Review the **Capabilities summary**. The summary lists one capability, which makes HTTPS calls to Parameter Store to read parameter values by name, with the scope `ssm:GetParameter` and `ssm:GetParameters`. The console approves the capability when you add the extension. Choose **Next**.

1. On the **Review and add** page, choose **Add to profile**.

For more information about the **Configure extension** page, see [Configuring an extension on the console](cloud-extensions-profiles.md#cloud-extensions-profiles-configuring-an-extension-on-the-console).

### Adding the extension with the AWS CLI
<a name="cloud-extensions-ext-parameter-store-add-to-profile-adding-the-extension-with-the-aws-cli"></a>

To add the extension to your Cloud Extensions profile with the AWS CLI, create a profile entry:

```bash
aws cloudextensions create-profile-entry \
  --profile-identifier my-application \
  --extension-identifier aws:parameterstore \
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
  --identifier aws:parameterstore \
  --query 'configuration.capabilities'
```

The extension declares one AWS service capability, `parameterStoreRead`. On the **Configure extension** page, the console shows the purpose of the capability: "Makes HTTPS calls to Parameter Store to read parameter values by name, one or up to 10 at a time." The capability allows the `ssm:GetParameter` and `ssm:GetParameters` operations. The extension uses the capability to call Parameter Store and read parameter values by name. The extension reads one value at a time or up to 10 values at a time. The capability includes Secrets Manager secrets that you reference through `/aws/reference/secretsmanager/`.

The extension requires the capability, so you approve it when you add the extension to a profile. If you leave out `--approve parameterStoreRead`, `create-profile-entry` fails with a `ValidationException`. The error has the reason `FIELD_VALIDATION_FAILED` and the problem `REQUIRED_CAPABILITY_REQUIRES_APPROVAL`. `update-profile-entry` fails with the same error if you try to remove the approval.

For SecureString parameters, the execution role also needs the AWS Key Management Service (AWS KMS) `Decrypt` permission. For more information, see [Required IAM permissions](cloud-extensions-ext-parameter-store-prerequisites.md#cloud-extensions-ext-parameter-store-prerequisites-required-iam-permissions).