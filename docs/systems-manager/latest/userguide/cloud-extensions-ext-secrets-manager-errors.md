

# Errors that the Secrets Manager extension in AWS Systems Manager Cloud Extensions returns

Learn about the errors that the Secrets Manager extension returns, with their HTTP status codes and meanings. The error type is in the `X-Amzn-Errortype` header. On query and path requests, the body of an error looks like `{"message": "..."}`. When the runtime refuses the caller authentication, matches no operation, or has no profile to serve, the body also has a `reason` member, such as `{"message": "...", "reason": "MISSING_AUTHENTICATION"}`.

The following table lists the errors of query and path requests:


| Status | Error type | Meaning | 
| --- | --- | --- | 
| 400 | `BadRequestException` | A missing `secretId`, a parameter value that isn't valid, such as `refreshNow=yes`, or an `X-Forwarded-For` header. The extension ignores query parameters that it doesn't know. | 
| 400 | `ValidationException` | The request matches no operation of the extension. The reason is `UNKNOWN_OPERATION`. | 
| 400 | `ThrottlingException` | Too many calls in flight. The limit is 100, or fewer under memory pressure. The message is `The extension 'secretsmanager' has too many calls in progress. Retry the call.` Retry after the time in the `Retry-After` header. | 
| 403 | `AccessDeniedException` | The runtime refused the caller authentication of the request. The `reason` member names the cause. For the reasons, see the following list. | 
| 403 | `InvalidSsrfTokenException` | A missing or wrong server-side request forgery (SSRF) token. The body is `{"message":"Bad Token"}`. | 
| 500 | `InternalFailure` | An internal error. The body is `{}`. For example, the **Region** setting names a Region that has no Secrets Manager endpoint. | 
| 502 | `BadGatewayException` | The runtime has no profile to serve, or Secrets Manager returned an error that the extension doesn't declare. When the runtime has no profile to serve, the reason is `PROFILE_NOT_CONFIGURED`, `PROFILE_NOT_FOUND`, or `PROFILE_ACCESS_DENIED`. For the fixes, see [The runtime returns BadGatewayException](cloud-extensions-ext-secrets-manager-troubleshooting.md#cloud-extensions-ext-secrets-manager-troubleshooting-the-runtime-returns-badgatewayexception). | 
| 503 | `ServiceUnavailableException` | The extension is still loading or isn't loaded, the extension stopped during the call, or the runtime couldn't check caller authentication | 

The `reason` member of a `403 AccessDeniedException` has one of the following values:
+ `MISSING_AUTHENTICATION` - The request isn't signed, and the profile uses runtime credentials or an extension key.
+ `SIGNATURE_MISMATCH` - The signature doesn't match. For example, the secret key is wrong.
+ `UNKNOWN_ACCESS_KEY` - The profile doesn't accept the access key ID of the signature. For example, the request is signed with an extension key, and the profile uses runtime credentials.
+ `IAM_CREDENTIAL_USED` - The request is signed with IAM credentials, and the profile uses an extension key.
+ `SIGNATURE_EXPIRED` - The request time is more than 5 seconds before or after the clock of the runtime.

The extension returns Secrets Manager errors, such as `ResourceNotFoundException` and `AccessDeniedException`, with their original message and status `400`. The extension returns the Secrets Manager `ThrottlingException` with status `400` too. To tell a Secrets Manager `AccessDeniedException` from an error of the runtime, check the status. The runtime returns `AccessDeniedException` with status `403` and a `reason` member.

The `serviceSdk` interface returns errors in the AWS JSON 1.1 protocol. The body has the error type in `__type` and the message in `Message`. For a runtime error, the `cloudextensions-error-reason` header holds the reason. On this interface, the runtime returns the following errors when it refuses the caller authentication:
+ `403 MissingAuthenticationTokenException` - The request isn't signed. The reason is `MISSING_AUTHENTICATION`.
+ `400 InvalidSignatureException` - The signature doesn't match. The reason is `SIGNATURE_MISMATCH`.
+ `400 UnrecognizedClientException` - The profile doesn't accept the access key ID of the signature. The reason is `UNKNOWN_ACCESS_KEY`.