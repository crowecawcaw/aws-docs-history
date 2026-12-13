

# Using the Parameter Store extension in AWS Systems Manager Cloud Extensions

The extension serves the Systems Manager API of Parameter Store at the endpoint `http://localhost:5333/parameterstore`. Every request is an HTTP `POST` to that endpoint in the AWS JSON 1.1 protocol of Systems Manager. The `X-Amz-Target` header names the operation, such as `AmazonSSM.GetParameter`, and the body is the JSON input of the operation. The Systems Manager client of an AWS SDK, and the AWS CLI, send these requests for you when you give them the endpoint.

The extension reads parameters in the AWS Region where the runtime runs. To read a parameter in another Region, call Parameter Store in that Region directly from your application.

**Topics**
+ [Authentication](#cloud-extensions-ext-parameter-store-using-authentication)
+ [Operations](#cloud-extensions-ext-parameter-store-using-operations)
+ [Request parameters](#cloud-extensions-ext-parameter-store-using-request-parameters)
+ [Response shapes](#cloud-extensions-ext-parameter-store-using-response-shapes)
+ [AWS CLI examples](#cloud-extensions-ext-parameter-store-using-aws-cli-examples)

## Authentication
<a name="cloud-extensions-ext-parameter-store-using-authentication"></a>

How you sign a request depends on the authentication setting of the profile:
+ **Runtime credentials** – The default. Sign each request with Signature Version 4 (SigV4) for the service `ssm`, with the AWS credentials of the Lambda function or the container. An SDK client or the AWS CLI does this when it uses its default credentials.
+ **Extension key** – Sign each request with SigV4 for the service `ssm`. Use the access key ID and the secret key of the profile as the credentials.
+ **None** – Send each request without a signature.

For curl, use the `--aws-sigv4` option. Sign for the Region where the runtime runs. The Region in the signature doesn't change the Region that the extension reads. The runtime checks the signature, and the extension then calls Parameter Store with its own role. For the authentication settings, see [Authentication](cloud-extensions-security.md#cloud-extensions-security-authentication).

When the runtime refuses a request, it returns one of the following errors. The `cloudextensions-error-reason` header holds the reason.


| Status | Error type | Reason | Cause | 
| --- | --- | --- | --- | 
| 400 | `MissingAuthenticationTokenException` | `MISSING_AUTHENTICATION` | The request isn't signed, and the profile uses runtime credentials or an extension key. | 
| 400 | `InvalidSignatureException` | `SIGNATURE_MISMATCH` | The signature doesn't match. For example, the secret key is wrong. | 
| 400 | `UnrecognizedClientException` | `IAM_CREDENTIAL_USED` | The request is signed with IAM credentials, and the profile uses an extension key. | 
| 400 | `UnrecognizedClientException` | `UNKNOWN_ACCESS_KEY` | The request is signed with an access key ID that the profile doesn't accept. For example, the request is signed with an extension key, and the profile uses runtime credentials. | 

An SDK raises these errors as exceptions of the same names.

## Operations
<a name="cloud-extensions-ext-parameter-store-using-operations"></a>

The extension has two read-only operations. They share the same cache entries, so a value that one operation fetches serves the other.


| Operation | `X-Amz-Target` | Returns | Use it when | 
| --- | --- | --- | --- | 
| **GetParameter** | `AmazonSSM.GetParameter` | The Parameter Store `GetParameter` response: `{"Parameter": {...}}` | You read one parameter. | 
| **GetParameters** | `AmazonSSM.GetParameters` | The Parameter Store `GetParameters` response: `{"Parameters": [...], "InvalidParameters": [...]}` | You read up to 10 parameters at once. | 

The extension serves no other operation of Systems Manager. A request for another operation, such as `PutParameter` or `GetParametersByPath`, fails with `400 ValidationError` and the message `No operation matches the request`. A request without the `X-Amz-Target` header fails the same way. The `cloudextensions-error-reason` header is `UNKNOWN_OPERATION`.

GetParameter calls Parameter Store `GetParameter` only on a cache miss. A cache miss means that the parameter isn't cached yet or that its cached entry is stale. The extension returns a fresh cached entry without calling Parameter Store. The call to Parameter Store can fail for a transient reason, such as throttling. If the cache holds a value for the parameter, the extension then returns the cached value instead, even after its time to live (TTL), and treats it as fresh for another TTL.

GetParameters answers from the cache without calling Parameter Store only when every name in the request is fresh in the cache. Otherwise, the extension sends every name in the request, the fresh ones too, to Parameter Store in one `GetParameters` call. The extension returns the answer of Parameter Store. The call can fail for a transient reason, such as throttling. If every name has a cached value, the extension then returns the cached values instead, even values past their TTL, and treats them as fresh for another TTL. For more information, see [How GetParameters uses the cache](cloud-extensions-ext-parameter-store-how-it-works.md#cloud-extensions-ext-parameter-store-how-it-works-how-getparameters-uses-the-cache).

## Request parameters
<a name="cloud-extensions-ext-parameter-store-using-request-parameters"></a>

The request parameters are those of Parameter Store, in the JSON body of the request.

GetParameter takes the following parameters:


| Parameter | Type | Required | Default | Constraints | Description | 
| --- | --- | --- | --- | --- | --- | 
| `Name` | string | Yes | None | At least 1 character. Parameter Store sets the maximum length. | The parameter name, such as `/my-app/db-host`, or its full ARN. You can add a version, such as `/my-app/db-host:3`, or a label, such as `/my-app/db-host:prod`. | 
| `WithDecryption` | boolean | No | `false` | `true` or `false` | Return a SecureString value decrypted. Without this parameter, you get the encrypted value. The role needs `kms:Decrypt` on the key. The parameter has no effect on `String` or `StringList` parameters. For a Secrets Manager reference, set the parameter to `true`. | 

GetParameters takes the following parameters:


| Parameter | Type | Required | Default | Constraints | Description | 
| --- | --- | --- | --- | --- | --- | 
| `Names` | list of strings | Yes | None | 1 to 10 names. Each name has at least 1 character. | The parameter names, ARNs, or names with a `:version` or `:label` selector. A duplicate name counts toward the limit of 10, and the extension answers it once. | 
| `WithDecryption` | boolean | No | `false` | `true` or `false` | Return every SecureString value decrypted. The role needs `kms:Decrypt` on each key. | 

The runtime checks the JSON body and the type of each member. For example, it rejects a `WithDecryption` value that isn't a boolean. Parameter Store checks the names and the number of names. Parameter Store checks them only after it authorizes the IAM execution role. If the policy of the role allows only some paths, a missing or empty `Name` or `Names` returns `AccessDeniedException` instead of `ValidationException`. For the errors, see [Errors that the Parameter Store extension in AWS Systems Manager Cloud Extensions returns](cloud-extensions-ext-parameter-store-errors.md).

## Response shapes
<a name="cloud-extensions-ext-parameter-store-using-response-shapes"></a>

The status of a successful response is `200 OK`, and the `Content-Type` is `application/x-amz-json-1.1`. The body is the response of Parameter Store, with its member names and types. For example, `ARN` is in capital letters, and `LastModifiedDate` is a number of epoch seconds with milliseconds. An SDK turns `LastModifiedDate` into the date type of its language.

### GetParameter
<a name="cloud-extensions-ext-parameter-store-using-getparameter"></a>

The following example shows the body of a GetParameter response:

```json
{
  "Parameter": {
    "ARN": "arn:aws:ssm:us-east-1:111122223333:parameter/my-app/db-host",
    "DataType": "text",
    "LastModifiedDate": 1796324272.857,
    "Name": "/my-app/db-host",
    "Type": "String",
    "Value": "db.example.com",
    "Version": 1
  }
}
```

The `Parameter` object has the following members:


| Member | Type | Always present | Notes | 
| --- | --- | --- | --- | 
| `Name` | string | Yes | The name of the parameter. | 
| `Value` | string | Yes | The value of the parameter. A `StringList` is the comma-separated string of Parameter Store. A SecureString that you read without `WithDecryption` is the encrypted value. For a Secrets Manager reference, the value is the secret. | 
| `Type` | string | No | `String`, `StringList`, or `SecureString` | 
| `Version` | long | No | The version of the parameter. | 
| `Selector` | string | No | The `:version` or `:label` from the request, such as `:1`. | 
| `SourceResult` | string | No | For a Secrets Manager reference through `/aws/reference/secretsmanager/`, a JSON string with the details of the secret, as Parameter Store returns them. The string includes the secret value in `secretString`. Don't log or return `SourceResult`. | 
| `LastModifiedDate` | timestamp | No | Epoch seconds with a fraction, such as `1796324272.857`. | 
| `ARN` | string | No | The ARN of the parameter. | 
| `DataType` | string | No | `text` or another data type. For example, `aws:ec2:image`. | 

If Parameter Store leaves a member out of its response, the extension leaves the member out too.

### GetParameters
<a name="cloud-extensions-ext-parameter-store-using-getparameters"></a>

The body is the `GetParameters` response of Parameter Store, with nothing added. Both lists are always present.

```json
{
  "InvalidParameters": [
    "/my-app/does-not-exist"
  ],
  "Parameters": [
    {
      "ARN": "arn:aws:ssm:us-east-1:111122223333:parameter/my-app/api-url",
      "DataType": "text",
      "LastModifiedDate": 1796324277.797,
      "Name": "/my-app/api-url",
      "Type": "String",
      "Value": "https://api.example.com",
      "Version": 1
    },
    {
      "ARN": "arn:aws:ssm:us-east-1:111122223333:parameter/my-app/db-host",
      "DataType": "text",
      "LastModifiedDate": 1796324272.857,
      "Name": "/my-app/db-host",
      "Type": "String",
      "Value": "db.example.com",
      "Version": 1
    }
  ]
}
```

The response has the following members:


| Member | Type | Notes | 
| --- | --- | --- | 
| `Parameters` | list of parameters | The parameters that the extension read, sorted by `Name`. Each parameter has the members of the `Parameter` object of GetParameter. For a name with a selector, `Name` is the name without the selector, and `Selector` holds the selector, such as `:1` or `:prod`. | 
| `InvalidParameters` | list of strings | The requested names without a value, sorted. These names are the names that Parameter Store reports as not valid. For example, a parameter that doesn't exist, a version or label that doesn't exist, or a SecureString whose AWS Key Management Service (AWS KMS) key is disabled. | 

A name that doesn't exist doesn't fail the request. The extension lists the name in `InvalidParameters`, and the status is still `200 OK`.

## AWS CLI examples
<a name="cloud-extensions-ext-parameter-store-using-aws-cli-examples"></a>

The following examples read the parameters `/my-app/db-host` and `/my-app/api-url`, which are `String` parameters, and `/my-app/db-password`, which is a `SecureString` parameter. Replace them with the names of your own parameters. Run the examples on the compute where the runtime runs, while the runtime serves the extension.

With runtime credentials, the AWS CLI signs each request with its default credentials, which are the credentials of the Lambda function or the container. The AWS CLI signs for the Region in its configuration, such as the `AWS_REGION` environment variable that Lambda sets. Set the endpoint of the extension:

```bash
E=http://localhost:5333/parameterstore
```

Then run the following commands:

```bash
# One parameter (GetParameter)
aws ssm get-parameter --endpoint-url $E --name /my-app/db-host
# Only the value
aws ssm get-parameter --endpoint-url $E --name /my-app/db-host --query Parameter.Value --output text
# Several parameters (GetParameters)
aws ssm get-parameters --endpoint-url $E --names /my-app/db-host /my-app/api-url
# A SecureString, decrypted
aws ssm get-parameter --endpoint-url $E --name /my-app/db-password --with-decryption
```

If the profile uses an extension key, set the extension key as the credentials of the AWS CLI before you run the commands:

```bash
export AWS_ACCESS_KEY_ID={{extension-access-key-id}}
export AWS_SECRET_ACCESS_KEY={{extension-secret-key}}
```

For examples with curl, see [Examples with curl for the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-curl-examples.md). For an example with the AWS SDK for Python (Boto3), see [Lambda function example for the Parameter Store extension in AWS Systems Manager Cloud Extensions](cloud-extensions-ext-parameter-store-lambda-example.md).