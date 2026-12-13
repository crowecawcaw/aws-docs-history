

# Troubleshooting the AWS AppConfig extension in AWS Systems Manager Cloud Extensions

Find solutions to common problems with the AWS AppConfig extension, such as stale configurations, missing flags, and access errors.

**Topics**
+ [Your application reads an old configuration](#cloud-extensions-ext-appconfig-troubleshooting-your-application-reads-an-old-configuration)
+ [A configuration isn't found](#cloud-extensions-ext-appconfig-troubleshooting-a-configuration-isnt-found)
+ [A flag isn't found or can't be read](#cloud-extensions-ext-appconfig-troubleshooting-a-flag-isnt-found-or-cant-be-read)
+ [Access denied](#cloud-extensions-ext-appconfig-troubleshooting-access-denied)
+ [The extension can't reach AWS AppConfig](#cloud-extensions-ext-appconfig-troubleshooting-the-extension-cant-reach-aws-appconfig)
+ [The runtime returns BadGatewayException](#cloud-extensions-ext-appconfig-troubleshooting-the-runtime-returns-badgatewayexception)
+ [The runtime returns UNKNOWN\_OPERATION](#cloud-extensions-ext-appconfig-troubleshooting-the-runtime-returns-unknown_operation)
+ [The runtime returns ServiceUnavailableException](#cloud-extensions-ext-appconfig-troubleshooting-the-runtime-returns-serviceunavailableexception)

## Your application reads an old configuration
<a name="cloud-extensions-ext-appconfig-troubleshooting-your-application-reads-an-old-configuration"></a>

**Symptom:** You deployed a new configuration version, but your application still reads the old one.

The extension picks up a new deployment at its next poll. Check that the deployment is complete in AWS AppConfig, and check the **Poll interval** setting. Lower the value if your application needs changes sooner:

```bash
aws cloudextensions get-profile-entry \
  --profile-identifier my-application \
  --identifier {{profile-entry-id}} \
  --query 'effectiveSettings'
```

In a Lambda function, the extension polls only during invocations. A request at the start of an invocation can get the previous configuration. For more information, see [Polls in Lambda functions](cloud-extensions-ext-appconfig-how-it-works.md#cloud-extensions-ext-appconfig-how-it-works-polls-in-lambda-functions).

## A configuration isn't found
<a name="cloud-extensions-ext-appconfig-troubleshooting-a-configuration-isnt-found"></a>

**Symptom:** The extension returns `RESOURCE_NOT_FOUND`. Or the extension returns `AccessDeniedException`, and the resource ARN in the message contains a name that you sent.

Check the names or IDs of the application, environment, and configuration profile. Check that you deployed a configuration version to the environment in the Region that the extension uses. The extension keeps trying in the background, so it picks up a configuration that you deploy later.

If the policy of the IAM execution role names each configuration, a misspelled name returns `AccessDeniedException` with the reason `ACCESS_DENIED_BY_REMOTE`, not `RESOURCE_NOT_FOUND`. The resource ARN in the message contains the name that doesn't exist, as you sent it. In the following example, the configuration profile `no-such-profile` doesn't exist:

```json
{"__type":"AccessDeniedException","message":"User: arn:aws:sts::111122223333:assumed-role/AppConfigExtensionRole/{{session-name}} is not authorized to perform: appconfig:StartConfigurationSession on resource: arn:aws:appconfig:us-east-1:111122223333:application/{{application-id}}/environment/{{environment-id}}/configuration/no-such-profile because no identity-based policy allows the appconfig:StartConfigurationSession action","reason":"ACCESS_DENIED_BY_REMOTE"}
```

## A flag isn't found or can't be read
<a name="cloud-extensions-ext-appconfig-troubleshooting-a-flag-isnt-found-or-cant-be-read"></a>

**Symptom:** `GetFlag` returns `FLAG_NOT_FOUND` or `FLAG_UNREADABLE`.

For `FLAG_NOT_FOUND`, check the flag key. Keys are case-sensitive. For `FLAG_UNREADABLE`, the configuration profile isn't of type `AWS.AppConfig.FeatureFlags`. Use `GetConfiguration` for a freeform profile.

## Access denied
<a name="cloud-extensions-ext-appconfig-troubleshooting-access-denied"></a>

**Symptom:** The extension returns `AccessDeniedException`.

If the reason is `MISSING_AUTHENTICATION`, `SIGNATURE_EXPIRED`, `UNKNOWN_ACCESS_KEY`, `IAM_CREDENTIAL_USED`, or `SIGNATURE_MISMATCH`, the profile requires signed requests. Sign each request with the credentials of the runtime. If the profile uses an extension key, sign with the access key ID and the secret key of the profile. For more information, see [Authentication](cloud-extensions-security.md#cloud-extensions-security-authentication). Otherwise, check that the IAM execution role allows `appconfig:StartConfigurationSession` and `appconfig:GetLatestConfiguration` on the configuration, in the Region that the extension uses. For the policy, see [Required IAM permissions](cloud-extensions-ext-appconfig-prerequisites.md#cloud-extensions-ext-appconfig-prerequisites-required-iam-permissions). If the resource ARN in the message contains a name that you sent, check the name. For more information, see [A configuration isn't found](#cloud-extensions-ext-appconfig-troubleshooting-a-configuration-isnt-found).

## The extension can't reach AWS AppConfig
<a name="cloud-extensions-ext-appconfig-troubleshooting-the-extension-cant-reach-aws-appconfig"></a>

**Symptom:** The extension returns `500 InternalServerException` with the message `Unable to call AWS AppConfig`.

Check the following:
+ The **AWS region** setting is the code of an AWS Region, such as `us-east-1`. The Cloud Extensions API accepts any value of 1 to 64 characters, so it doesn't catch a misspelled Region. To see the value, read the `effectiveSettings` field of the profile entry. To return to the Region of the runtime, set `region` to `null`. For the steps, see [Changing the settings with the AWS CLI](cloud-extensions-ext-appconfig-configuration.md#cloud-extensions-ext-appconfig-configuration-changing-the-settings-with-the-aws-cli).
+ The runtime has network access to AWS AppConfig.
+ The runtime can get the credentials of the IAM execution role. The role needs a trust policy that allows the role that the runtime runs as to assume it. For the trust policy, see [IAM execution role](cloud-extensions-security.md#cloud-extensions-security-iam-execution-role).

## The runtime returns BadGatewayException
<a name="cloud-extensions-ext-appconfig-troubleshooting-the-runtime-returns-badgatewayexception"></a>

**Symptom:** Every request returns `502 BadGatewayException`.

Check the `reason` member of the body:
+ **`PROFILE_NOT_CONFIGURED`** – The runtime has no profile name. In Lambda, set the `AWS_CLOUDEXTENSIONS_PROFILE` environment variable of the function to the profile name or ID. For the steps, see [Connecting AWS Lambda functions to AWS Systems Manager Cloud Extensions](cloud-extensions-lambda.md).
+ **`PROFILE_NOT_FOUND`** – The profile doesn't exist. Check the profile name.
+ **`PROFILE_ACCESS_DENIED`** – The runtime can't retrieve its profile. Allow the `cloudextensions:SyncState` action for the role that the runtime runs as. For the action, see [Permissions for the runtime](cloud-extensions-security.md#cloud-extensions-security-permissions-for-the-runtime).
+ **`EXTENSION_INITIALIZE_FAILED`** – The extension didn't start. Check the log of the runtime for the cause.

## The runtime returns UNKNOWN\_OPERATION
<a name="cloud-extensions-ext-appconfig-troubleshooting-the-runtime-returns-unknown_operation"></a>

**Symptom:** The runtime returns `400` with the reason `UNKNOWN_OPERATION`.

The profile doesn't include the extension, the path is wrong, the method isn't `POST`, the `X-Amz-Target` header is missing or names an unknown operation, or the content type isn't `application/x-amz-json-1.1`. The endpoint is `/appconfig/`, and the targets are `AppConfig.GetConfiguration` and `AppConfig.GetFlag`.

## The runtime returns ServiceUnavailableException
<a name="cloud-extensions-ext-appconfig-troubleshooting-the-runtime-returns-serviceunavailableexception"></a>

**Symptom:** The runtime returns `503 ServiceUnavailableException`.

The extension is still loading, or a settings update replaced it during the call. Retry the request. If the error continues, check the log of the runtime.