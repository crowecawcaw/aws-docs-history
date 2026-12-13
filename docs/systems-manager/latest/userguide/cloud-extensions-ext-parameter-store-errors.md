

# Errors that the Parameter Store extension in AWS Systems Manager Cloud Extensions returns

The extension returns errors in the AWS JSON 1.1 protocol, as Parameter Store does, so an SDK raises them as the same exceptions. The error type is in the `X-Amzn-Errortype` header and in the `__type` member of the body. Depending on the error, the message is in `Message` or in `message`, as in the responses of Parameter Store.

Both operations return the same errors, except that only GetParameter returns `ParameterNotFound` and `ParameterVersionNotFound`. GetParameters lists a name that doesn't exist, or whose version or label doesn't exist, in `InvalidParameters` instead, with status `200`.

The following example shows an error response:

```
HTTP/1.1 400 Bad Request
Content-Type: application/x-amz-json-1.1
X-Amzn-Errortype: ParameterNotFound
{"__type":"ParameterNotFound","message":"service returned ParameterNotFound"}
```

**Topics**
+ [Errors from the runtime](#cloud-extensions-ext-parameter-store-errors-errors-from-the-runtime)
+ [Errors from the extension and Parameter Store](#cloud-extensions-ext-parameter-store-errors-errors-from-the-extension-and-parameter-store)
+ [Logs](#cloud-extensions-ext-parameter-store-errors-logs)

## Errors from the runtime
<a name="cloud-extensions-ext-parameter-store-errors-errors-from-the-runtime"></a>

The runtime returns the following errors before the extension calls Parameter Store. The `cloudextensions-error-reason` header holds the reason.


| Status | Error type | Meaning | 
| --- | --- | --- | 
| 400 | `MissingAuthenticationTokenException` | The request isn't signed, and the profile uses runtime credentials or an extension key. The reason is `MISSING_AUTHENTICATION`. | 
| 400 | `InvalidSignatureException` | The signature of the request doesn't match. For example, the secret key is wrong. The reason is `SIGNATURE_MISMATCH`. | 
| 400 | `UnrecognizedClientException` | The runtime doesn't accept the credentials that signed the request. The reason is `IAM_CREDENTIAL_USED` when the request is signed with IAM credentials and the profile uses an extension key. The reason is `UNKNOWN_ACCESS_KEY` when the profile doesn't accept the access key ID. For example, the request is signed with an extension key, and the profile uses runtime credentials. | 
| 400 | `ValidationError` | The request names an operation that the extension doesn't serve, or it has no `X-Amz-Target` header. The message is `No operation matches the request`, and the reason is `UNKNOWN_OPERATION`. | 
| 400 | `ValidationException` | The body can't be parsed as JSON, and the reason is `CANNOT_PARSE`. Or a member has the wrong type, such as a `WithDecryption` value that isn't a boolean, and the reason is `FIELD_VALIDATION_FAILED`. | 

A `GET` request to the endpoint of the extension returns `400 ValidationException` with `Content-Type: application/json`. The body holds the message `No operation matches the request` and the reason `UNKNOWN_OPERATION`.

## Errors from the extension and Parameter Store
<a name="cloud-extensions-ext-parameter-store-errors-errors-from-the-extension-and-parameter-store"></a>

The following table lists the other errors and what each error means.


| Status | Error type | Meaning | 
| --- | --- | --- | 
| 400 | `ValidationException` | Parameter Store rejected the request. For example, the request has more than 10 `Names`, a name with a space, or the ARN of a parameter in another Region. For an ARN in another Region, the message starts with `Incorrect region`. Parameter Store checks the request only after it authorizes the role of the extension. If the policy of the role allows only some paths, a missing or empty `Name` or `Names`, or a name with a space, returns `AccessDeniedException` instead. When Parameter Store sends a `ReasonCode`, the extension returns it. | 
| 400 | `AccessDeniedException` | Parameter Store refused the role of the extension. The role lacks `ssm:GetParameter` or `ssm:GetParameters`, or `kms:Decrypt` for a SecureString, or the resource policy of a cross-account parameter doesn't allow the role. | 
| 400 | `ThrottlingException` | Parameter Store throttled the call. Or the runtime throttled the request because too many calls are in flight. When Parameter Store sends a `QuotaCode` and a `ServiceCode`, the extension returns them. Retry after the time in the `Retry-After` header when it's present. | 
| 400 | `ParameterNotFound` | The parameter doesn't exist in the Region of the runtime or in that account. The message is `service returned ParameterNotFound`. | 
| 400 | `ParameterVersionNotFound` | The parameter exists, but not the `:version` or `:label` that you asked for. The message is the message of Parameter Store. | 
| 400 | `InvalidKeyId` | The AWS Key Management Service (AWS KMS) key of the SecureString is disabled, deleted, or unusable. GetParameters returns this error for the whole request only when Parameter Store can't use AWS KMS at the time. GetParameters lists a SecureString whose key is disabled or deleted in `InvalidParameters` instead. | 
| 400 | `ExpiredTokenException`, `UnrecognizedClientException`, `InvalidSignatureException`, `IncompleteSignatureException`, `MissingAuthenticationTokenException` | Parameter Store rejected the credentials or the signature of the call that the extension made. These errors don't depend on your request. | 
| 500 | `InternalFailure` | The runtime couldn't get the credentials to sign the call, so the extension didn't call Parameter Store. For example, the runtime can't assume the IAM execution role. The message is `Error connecting to the service`. The cause is in the log of the extension. | 
| 500 | `InternalServerError` | Parameter Store returned an internal error or an error that the extension doesn't declare, or the extension couldn't complete the call. For example, the call was canceled, or the extension failed during the request. | 
| 502 | `BadGatewayException` | The runtime has no profile to serve, or the call to Parameter Store failed. For the causes, see [BadGatewayException](#cloud-extensions-ext-parameter-store-errors-badgatewayexception). | 
| 503 | `ServiceUnavailable` | Parameter Store is unavailable, or the extension is still loading or is being replaced. Retry after the time in the `Retry-After` header when it's present. | 

The extension returns the other errors of Parameter Store under their own names, with their original message and status: `IncompleteSignature` (403), `MalformedHttpRequestException` (400), `NotAuthorized` (401), `OptInRequired` (403), `RequestAbortedException` (400), `RequestEntityTooLargeException` (413), `RequestTimeoutException` (408), `UnknownOperationException` (404), and `ValidationError` (400). When Parameter Store sends no message, the message is `service returned {{type}}`.

### BadGatewayException
<a name="cloud-extensions-ext-parameter-store-errors-badgatewayexception"></a>

The runtime returns `502 BadGatewayException` in the following cases. The `reason` member of the body holds the reason when the runtime has no profile to serve.
+ **No profile name** – The runtime has no profile configured. The message is `The runtime has no profile configured. Restart the runtime with a profile.`, and the reason is `PROFILE_NOT_CONFIGURED`. In Lambda, set the `AWS_CLOUDEXTENSIONS_PROFILE` environment variable of the function to the profile name or ID.
+ **The profile doesn't exist** – The message is `The runtime's profile doesn't exist. Check the profile the runtime is configured with.`, and the reason is `PROFILE_NOT_FOUND`. Check the profile name.
+ **The runtime can't retrieve the profile** – The message is `The runtime's credentials aren't allowed to retrieve its profile. Check the role the runtime runs as.`, and the reason is `PROFILE_ACCESS_DENIED`. Allow the `cloudextensions:SyncState` action for the role that the runtime runs as. For the action, see [Permissions for the runtime](cloud-extensions-security.md#cloud-extensions-security-permissions-for-the-runtime).
+ **The call to Parameter Store failed** – The call to Parameter Store, or getting its credentials, timed out. Or the extension couldn't connect to Parameter Store or couldn't read the response, and the cache held no value to serve. The error is transient, so retry the request.

## Logs
<a name="cloud-extensions-ext-parameter-store-errors-logs"></a>

The runtime logs the cause of a timeout, a connection error, or a credentials failure. The extension doesn't return the cause to the caller. The log lines of the extension name the parameters that failed, but they don't contain parameter values.

For how each error affects the cache, see [How the extension reacts to errors](cloud-extensions-ext-parameter-store-how-it-works.md#cloud-extensions-ext-parameter-store-how-it-works-how-the-extension-reacts-to-errors).