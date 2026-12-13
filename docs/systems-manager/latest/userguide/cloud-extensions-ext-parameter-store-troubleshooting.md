

# Troubleshooting the Parameter Store extension in AWS Systems Manager Cloud Extensions

Find solutions to common problems with the Parameter Store extension, such as stale values, throttling, access errors, and rejected requests.

**Topics**
+ [Your application reads an old value](#cloud-extensions-ext-parameter-store-troubleshooting-your-application-reads-an-old-value)
+ [The extension returns ThrottlingException errors](#cloud-extensions-ext-parameter-store-troubleshooting-the-extension-returns-throttlingexception-errors)
+ [A parameter that you created isn't found](#cloud-extensions-ext-parameter-store-troubleshooting-a-parameter-that-you-created-isnt-found)
+ [Access denied or decryption failures](#cloud-extensions-ext-parameter-store-troubleshooting-access-denied-or-decryption-failures)
+ [You get the encrypted value of a SecureString](#cloud-extensions-ext-parameter-store-troubleshooting-you-get-the-encrypted-value-of-a-securestring)
+ [GetParameters lists a parameter in InvalidParameters](#cloud-extensions-ext-parameter-store-troubleshooting-getparameters-lists-a-parameter-in-invalidparameters)
+ [The extension returns InternalFailure or a credentials error](#cloud-extensions-ext-parameter-store-troubleshooting-the-extension-returns-internalfailure-or-a-credentials-error)
+ [The runtime refuses the signature of the request](#cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-refuses-the-signature-of-the-request)
+ [The runtime returns UNKNOWN\_OPERATION](#cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-returns-unknown_operation)
+ [The runtime returns BadGatewayException](#cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-returns-badgatewayexception)
+ [The runtime returns ServiceUnavailable](#cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-returns-serviceunavailable)

## Your application reads an old value
<a name="cloud-extensions-ext-parameter-store-troubleshooting-your-application-reads-an-old-value"></a>

**Symptom:** A parameter changed in Parameter Store, but your application still reads the old value.

The extension serves a cached value until the cache time to live (TTL) expires. Check the **Cache TTL** setting, and lower the value if your application needs newer values sooner:

```bash
aws cloudextensions get-profile-entry \
  --profile-identifier my-application \
  --identifier {{profile-entry-id}} \
  --query 'effectiveSettings'
```

A value of 0 makes the extension check Parameter Store on every read.

## The extension returns ThrottlingException errors
<a name="cloud-extensions-ext-parameter-store-troubleshooting-the-extension-returns-throttlingexception-errors"></a>

**Symptom:** Requests to the extension fail with `400 ThrottlingException`.

If Parameter Store throttles the calls of the extension, raise the **Cache TTL** setting or use GetParameters to read several parameters in one call. If the runtime throttles the requests, the extension might be near its memory limit. Lower the **Cache size** setting.

## A parameter that you created isn't found
<a name="cloud-extensions-ext-parameter-store-troubleshooting-a-parameter-that-you-created-isnt-found"></a>

**Symptom:** The extension reports that a parameter doesn't exist, although you created the parameter.

The extension caches a not-found result for one TTL. Wait for the TTL to expire, or lower the **Cache TTL** setting. The extension reads parameters in the AWS Region where the runtime runs, so also check that you created the parameter in that Region.

## Access denied or decryption failures
<a name="cloud-extensions-ext-parameter-store-troubleshooting-access-denied-or-decryption-failures"></a>

**Symptom:** Errors when the extension retrieves a parameter, or when it retrieves a SecureString parameter.

Check that the IAM execution role allows `ssm:GetParameter` and `ssm:GetParameters` on the parameter in the Region of the runtime. For SecureString parameters, check that the role allows `kms:Decrypt` on the AWS Key Management Service (AWS KMS) key:

```json
{
  "Effect": "Allow",
  "Action": "kms:Decrypt",
  "Resource": "arn:aws:kms:{{region}}:{{account-id}}:key/{{key-id}}"
}
```

For GetParameter, the extension caches access denied and unusable KMS key results for one TTL. After you fix the permissions, wait for the TTL to expire. GetParameters doesn't cache these results. It lists a SecureString whose KMS key is unusable in `InvalidParameters`, and it calls Parameter Store again on the next request.

If the policy of the role allows only some paths, Parameter Store also returns `AccessDeniedException` for a request that isn't valid, such as a missing or empty `Name`. Check the request too.

## You get the encrypted value of a SecureString
<a name="cloud-extensions-ext-parameter-store-troubleshooting-you-get-the-encrypted-value-of-a-securestring"></a>

**Symptom:** The value that the extension returns for a SecureString is encrypted.

Set `WithDecryption` to `true` in the request, for example with `--with-decryption` in the AWS CLI.

## GetParameters lists a parameter in InvalidParameters
<a name="cloud-extensions-ext-parameter-store-troubleshooting-getparameters-lists-a-parameter-in-invalidparameters"></a>

**Symptom:** GetParameters returns `200 OK`, but a name is in `InvalidParameters` instead of `Parameters`.

The parameter, or the version or label that you asked for, doesn't exist in the Region of the runtime or in that account. Or the KMS key of the SecureString is disabled. Check the name in the request.

## The extension returns InternalFailure or a credentials error
<a name="cloud-extensions-ext-parameter-store-troubleshooting-the-extension-returns-internalfailure-or-a-credentials-error"></a>

**Symptom:** The extension returns `500 InternalFailure` with the message `Error connecting to the service`, or an error such as `ExpiredTokenException`.

The extension can't get or use its credentials. Check the IAM execution role and its trust policy. The log of the extension has the cause.

## The runtime refuses the signature of the request
<a name="cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-refuses-the-signature-of-the-request"></a>

**Symptom:** Every request fails with `400 MissingAuthenticationTokenException`, `400 InvalidSignatureException`, or `400 UnrecognizedClientException`, and the response has a `cloudextensions-error-reason` header.

The runtime didn't accept the signature of the request. Check the reason in the header:
+ **`MISSING_AUTHENTICATION`** – The request isn't signed. Sign the request for the service `ssm`, or set the authentication of the profile to `none`.
+ **`SIGNATURE_MISMATCH`** – The signature doesn't match. Check the secret key, and sign for the service `ssm`.
+ **`IAM_CREDENTIAL_USED`** – The profile uses an extension key, and the request is signed with IAM credentials. Sign with the access key ID and the secret key of the profile.
+ **`UNKNOWN_ACCESS_KEY`** – The profile doesn't accept the access key ID. If the profile uses runtime credentials, sign with the credentials of the Lambda function or the container. If the profile uses an extension key, check the access key ID.

Parameter Store returns errors of the same names when it rejects the credentials of the call that the extension makes. For those errors, see [The extension returns InternalFailure or a credentials error](#cloud-extensions-ext-parameter-store-troubleshooting-the-extension-returns-internalfailure-or-a-credentials-error).

## The runtime returns UNKNOWN\_OPERATION
<a name="cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-returns-unknown_operation"></a>

**Symptom:** The runtime returns `400 ValidationError` or `400 ValidationException` with the reason `UNKNOWN_OPERATION` and the message `No operation matches the request`.

The request isn't a `POST` of `GetParameter` or `GetParameters` to the endpoint of the extension. Check the following:
+ The request names a served operation in `X-Amz-Target`: `AmazonSSM.GetParameter` or `AmazonSSM.GetParameters`. The extension doesn't serve other operations, such as `GetParametersByPath`.
+ The request is a `POST` to `http://localhost:5333/parameterstore`. A `GET` request returns `400 ValidationException` with the reason `UNKNOWN_OPERATION` in the JSON body.
+ The profile includes the extension.

## The runtime returns BadGatewayException
<a name="cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-returns-badgatewayexception"></a>

**Symptom:** The runtime returns `502 BadGatewayException`.

Check the message and the `reason` member of the body:
+ **`PROFILE_NOT_CONFIGURED`** – The runtime has no profile name. In Lambda, set the `AWS_CLOUDEXTENSIONS_PROFILE` environment variable of the function to the profile name or ID. For the steps, see [Connecting AWS Lambda functions to AWS Systems Manager Cloud Extensions](cloud-extensions-lambda.md).
+ **`PROFILE_NOT_FOUND`** – The profile doesn't exist. Check the profile name.
+ **`PROFILE_ACCESS_DENIED`** – The message is `The runtime's credentials aren't allowed to retrieve its profile.` Allow the `cloudextensions:SyncState` action for the role that the runtime runs as. For the action, see [Permissions for the runtime](cloud-extensions-security.md#cloud-extensions-security-permissions-for-the-runtime).
+ **Other causes** – The extension timed out or couldn't connect to Parameter Store, and it had no cached value for the parameter. Retry the request. If the error persists, check the network path from the runtime to the Parameter Store endpoint of the Region. Also check the log of the extension for the cause.

## The runtime returns ServiceUnavailable
<a name="cloud-extensions-ext-parameter-store-troubleshooting-the-runtime-returns-serviceunavailable"></a>

**Symptom:** The runtime returns `503 ServiceUnavailable`.

The extension is still loading, or it failed to load. Retry after the time in the `Retry-After` header, and check the log of the runtime.