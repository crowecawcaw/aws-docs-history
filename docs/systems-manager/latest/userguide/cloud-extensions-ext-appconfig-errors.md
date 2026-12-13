

# Errors that the AWS AppConfig extension in AWS Systems Manager Cloud Extensions returns

The AWS AppConfig extension returns errors in a standard format.

Every error response has an `X-Amzn-Errortype` header with the name of the error, and a JSON body with `__type`, `message`, and, for most errors, `reason`:

```json
{"__type":"{{error}}","message":"{{text}}","reason":"{{reason}}"}
```

A request without an `X-Amz-Target` header and a `GET` request return a body without `__type`. The `X-Amzn-Errortype` header names `ValidationException`, and the body looks like the following:

```json
{"message":"No operation matches the request","reason":"UNKNOWN_OPERATION"}
```


| Error | HTTP status | Reason | Retryable | When | 
| --- | --- | --- | --- | --- | 
| `ValidationException` | 400 | `FIELD_VALIDATION_FAILED` | No | A parameter is missing or doesn't meet its constraints (`errors[].fieldConstraint`), or the request names something that doesn't exist or can't be read (`errors[].semanticError`). The problems follow this table. | 
| `ValidationException` | 400 | `CANNOT_PARSE` | No | The body isn't JSON, or doesn't have the shape of the input. | 
| `ValidationException` | 400 | `UNKNOWN_OPERATION` | No | The request doesn't match an operation of an extension in the profile. The `X-Amz-Target` header is missing or names an operation that the extension doesn't have, the method isn't `POST`, the path is wrong, or the content type isn't `application/x-amz-json-1.1`. A request to the path of an extension that the profile doesn't include returns the same error. | 
| `AccessDeniedException` | 403 | `ACCESS_DENIED_BY_REMOTE` | No | AWS AppConfig refused the role of the extension, or rejected its credentials. With a policy that names each configuration, AWS AppConfig also returns this error for a name that doesn't exist. | 
| `AccessDeniedException` | 403 | `MISSING_AUTHENTICATION`, `SIGNATURE_EXPIRED`, `UNKNOWN_ACCESS_KEY`, `IAM_CREDENTIAL_USED`, `SIGNATURE_MISMATCH` | No | The profile requires signed requests, and the request isn't signed with credentials that the profile accepts. | 
| `ThrottlingException` | 429 | `THROTTLED_BY_REMOTE` | Yes | AWS AppConfig throttled the call. | 
| `BadGatewayException` | 502 | `PROFILE_NOT_CONFIGURED`, `PROFILE_NOT_FOUND`, `PROFILE_ACCESS_DENIED`, `EXTENSION_INITIALIZE_FAILED` | No | The runtime has no profile to serve, or the extension didn't start. For the causes, see [BadGatewayException](#cloud-extensions-ext-appconfig-errors-badgatewayexception). | 
| `InternalServerException` | 500 | None | Yes | AWS AppConfig returned an internal error, or the extension couldn't read the flag data. The extension also returns this error, with the message `Unable to call AWS AppConfig`, when it can't reach AWS AppConfig or can't get credentials. For example, the **AWS region** setting isn't the code of an AWS Region. | 
| `ServiceUnavailableException` | 503 | `EXTENSION_LOADING`, `EXTENSION_RELOADED` | Yes | The extension is still loading, or a settings update replaced it during the call. | 

The `problem` of a `semanticError` is one of the following:


| Problem | `item` | When | 
| --- | --- | --- | 
| `RESOURCE_NOT_FOUND` | The type that AWS AppConfig didn't find: `Application`, `Environment`, `ConfigurationProfile`, or `Deployment` | The application, environment, or configuration profile doesn't exist, or you haven't deployed anything to the environment. For a name that doesn't exist, you get this problem only if the IAM execution role allows the name. Otherwise, you get `AccessDeniedException`. | 
| `FLAG_NOT_FOUND` | `flag`, with the key in `value` | `GetFlag` names a flag that the configuration doesn't have. | 
| `FLAG_UNREADABLE` | `flag`, with the key in `value` | `GetFlag` names a configuration that isn't a feature flag profile. | 
| `REJECTED_BY_REMOTE` | None | AWS AppConfig rejected the request for another reason. The message is the message of AWS AppConfig. | 

**Topics**
+ [BadGatewayException](#cloud-extensions-ext-appconfig-errors-badgatewayexception)

## BadGatewayException
<a name="cloud-extensions-ext-appconfig-errors-badgatewayexception"></a>

The runtime returns `502 BadGatewayException` in the following cases. The `reason` member of the body holds the reason.
+ **No profile name** – The message is `The runtime has no profile configured. Restart the runtime with a profile.`, and the reason is `PROFILE_NOT_CONFIGURED`. In Lambda, set the `AWS_CLOUDEXTENSIONS_PROFILE` environment variable of the function to the profile name or ID.
+ **The profile doesn't exist** – The message is `The runtime's profile doesn't exist. Check the profile the runtime is configured with.`, and the reason is `PROFILE_NOT_FOUND`. Check the profile name.
+ **The runtime can't retrieve the profile** – The message is `The runtime's credentials aren't allowed to retrieve its profile. Check the role the runtime runs as.`, and the reason is `PROFILE_ACCESS_DENIED`. Allow the `cloudextensions:SyncState` action for the role that the runtime runs as. For the action, see [Permissions for the runtime](cloud-extensions-security.md#cloud-extensions-security-permissions-for-the-runtime).
+ **The extension didn't start** – The reason is `EXTENSION_INITIALIZE_FAILED`. The Cloud Extensions API rejects setting values that don't meet the setting definitions, so a value outside a range doesn't cause this error. Check the log of the runtime for the cause.