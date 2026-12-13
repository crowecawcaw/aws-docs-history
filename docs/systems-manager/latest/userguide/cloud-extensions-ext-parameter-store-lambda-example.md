

# Lambda function example for the Parameter Store extension in AWS Systems Manager Cloud Extensions

The following example in Python reads parameters through the extension in an AWS Lambda function. It uses the SSM client of the AWS SDK for Python (Boto3), which the Lambda Python runtime includes. The client uses the extension as its endpoint. With runtime credentials, which are the default, the client signs each request with the credentials of the function.

Before you begin, complete the following tasks:
+ Install the Cloud Extensions runtime as a layer of your function. For the steps, see [Installing for Lambda functions](cloud-extensions-runtime.md#cloud-extensions-runtime-installing-for-lambda-functions). To choose the profile that the runtime loads, set the `AWS_CLOUDEXTENSIONS_PROFILE` environment variable of the function to the profile name or ID. For more information, see [Connecting AWS Lambda functions to AWS Systems Manager Cloud Extensions](cloud-extensions-lambda.md).
+ Add the Parameter Store extension to that profile, and approve the `parameterStoreRead` capability. For the steps, see [Adding the extension to a profile](cloud-extensions-ext-parameter-store-add-to-profile.md#cloud-extensions-ext-parameter-store-add-to-profile-adding-the-extension-to-a-profile).
+ Keep the default authentication of the profile, runtime credentials. For a profile that uses an extension key, see [Using an extension key](#cloud-extensions-ext-parameter-store-lambda-example-using-an-extension-key).
+ Make sure that the IAM execution role of the extension allows `ssm:GetParameter` and `ssm:GetParameters` on the parameters. Also make sure that the role allows `kms:Decrypt` on the key that encrypts the SecureString parameters. For the policy, see [Required IAM permissions](cloud-extensions-ext-parameter-store-prerequisites.md#cloud-extensions-ext-parameter-store-prerequisites-required-iam-permissions).
+ In the trust policy of the IAM execution role, allow the role of the function to assume the role. For the trust policy, see [IAM execution role](cloud-extensions-security.md#cloud-extensions-security-iam-execution-role).

The function itself needs no Parameter Store permissions. The extension calls Parameter Store with the execution role of the extension. The role of the function needs the permissions to write logs, which the `AWSLambdaBasicExecutionRole` managed policy provides. The role also needs the `cloudextensions:SyncState` action on all resources, which the runtime uses to retrieve the profile. For the action, see [Permissions for the runtime](cloud-extensions-security.md#cloud-extensions-security-permissions-for-the-runtime).

```python
import boto3
from botocore.config import Config
# The extension serves the SSM API of Parameter Store on the local port of the runtime.
# The client signs the requests with the credentials of the function.
ssm = boto3.client(
    "ssm",
    endpoint_url="http://localhost:5333/parameterstore",
    config=Config(retries={"mode": "standard"}),
)
def lambda_handler(event, context):
    # GetParameter: one parameter
    db_host = ssm.get_parameter(Name="/my-app/db-host")["Parameter"]["Value"]
    # GetParameter with decryption: a SecureString parameter
    db_password = ssm.get_parameter(Name="/my-app/db-password", WithDecryption=True)["Parameter"]
    # GetParameters: up to 10 parameters in one request
    batch = ssm.get_parameters(Names=["/my-app/db-host", "/my-app/api-url", "/my-app/does-not-exist"])
    return {
        "dbHost": db_host,
        "dbPasswordVersion": db_password["Version"],  # never return or log a decrypted value
        "batch": {p["Name"]: p["Value"] for p in batch["Parameters"]},
        "invalidParameters": batch["InvalidParameters"],
    }
```

The code works as follows:
+ The client is the standard SSM client of Boto3. Only `endpoint_url` differs from a client that calls Parameter Store. The client signs for the Region in the `AWS_REGION` environment variable, which Lambda sets.
+ The handler reads `/my-app/db-host` with GetParameter and `/my-app/db-password` with GetParameter and decryption. It reads three names with GetParameters, one of which doesn't exist.
+ When the extension returns an error, Boto3 raises it as it does for Parameter Store, for example `ssm.exceptions.ParameterNotFound`. The code and message are in `error.response["Error"]`.

The function returns output similar to the following:

```json
{
  "dbHost": "db.example.com",
  "dbPasswordVersion": 1,
  "batch": {
    "/my-app/api-url": "https://api.example.com",
    "/my-app/db-host": "db.example.com"
  },
  "invalidParameters": [
    "/my-app/does-not-exist"
  ]
}
```

If the runtime isn't running in the function, the invocation fails with an `EndpointConnectionError`. Check that the layer is attached and that the runtime started. If the function doesn't set `AWS_CLOUDEXTENSIONS_PROFILE`, the invocation fails with a `BadGatewayException` and the message `The runtime has no profile configured. Restart the runtime with a profile.`

Each Lambda execution environment runs its own copy of the runtime and its own cache.

**Topics**
+ [Using an extension key](#cloud-extensions-ext-parameter-store-lambda-example-using-an-extension-key)

## Using an extension key
<a name="cloud-extensions-ext-parameter-store-lambda-example-using-an-extension-key"></a>

If the profile uses an extension key, the client signs the requests with the access key ID and the secret key of the profile. Keep the secret key in a Secrets Manager secret, and read it once for each execution environment. Replace the `ssm` client in the example with the following code:

```python
import os
import boto3
from botocore.config import Config
# Read the secret key of the profile from Secrets Manager.
secret_key = boto3.client("secretsmanager").get_secret_value(
    SecretId=os.environ["EXTENSION_SECRET_KEY_SECRET_ID"]
)["SecretString"]
# Sign the requests with the extension key of the profile, not with the credentials of the function.
ssm = boto3.client(
    "ssm",
    endpoint_url="http://localhost:5333/parameterstore",
    aws_access_key_id=os.environ["EXTENSION_ACCESS_KEY_ID"],
    aws_secret_access_key=secret_key,
    config=Config(retries={"mode": "standard"}),
)
```

Set the `EXTENSION_ACCESS_KEY_ID` environment variable of the function to the access key ID of the profile. Set `EXTENSION_SECRET_KEY_SECRET_ID` to the ARN of the secret. The role of the function also needs `secretsmanager:GetSecretValue` on that secret. For more information about the secret, see [Using a Secrets Manager secret](cloud-extensions-security.md#cloud-extensions-security-using-a-secrets-manager-secret).