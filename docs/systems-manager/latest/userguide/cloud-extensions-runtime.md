

# Installing the AWS Systems Manager Cloud Extensions runtime

The AWS Systems Manager Cloud Extensions runtime (aws-cloudx-rt) manages extension lifecycle, permissions, updates, and telemetry. Cloud Extensions supports two installation methods: as an AWS Lambda layer, and as a container image from Amazon ECR. The Systems Manager console doesn't install the runtime. You install the runtime yourself, in each Lambda function or container that uses Cloud Extensions.

**Topics**
+ [Installing for Lambda functions](#cloud-extensions-runtime-installing-for-lambda-functions)
+ [Installing for containers](#cloud-extensions-runtime-installing-for-containers)
+ [Permissions for the runtime](#cloud-extensions-runtime-permissions-for-the-runtime)
+ [Configuring the runtime in Lambda](#cloud-extensions-runtime-configuring-the-runtime-in-lambda)
+ [Runtime behavior](#cloud-extensions-runtime-runtime-behavior)
+ [Next steps](#cloud-extensions-runtime-next-steps)

## Installing for Lambda functions
<a name="cloud-extensions-runtime-installing-for-lambda-functions"></a>

Cloud Extensions publishes the ARNs of its Lambda layers as public parameters in AWS Systems Manager Parameter Store. Use the ARN for the architecture of your Lambda function.

### Step 1: Getting the layer ARN
<a name="cloud-extensions-runtime-step-1-getting-the-layer-arn"></a>

For x86\_64 functions, run the following command:

```bash
aws ssm get-parameter \
  --name /aws/service/aws-cloudextensions/lambda-layer-x86_64 \
  --query 'Parameter.Value' \
  --output text
```

For arm64 functions, run the following command:

```bash
aws ssm get-parameter \
  --name /aws/service/aws-cloudextensions/lambda-layer-arm64 \
  --query 'Parameter.Value' \
  --output text
```

The parameter holds the ARN of the layer in the AWS Region that you query.

### Step 2: Adding the layer to your function
<a name="cloud-extensions-runtime-step-2-adding-the-layer-to-your-function"></a>

Add the ARN as a layer on your Lambda function:

```bash
aws lambda update-function-configuration \
  --function-name my-function \
  --layers {{layer-arn}}
```

To add the layer when you create the function, run the following command:

```bash
aws lambda create-function \
  --function-name my-function \
  --runtime python3.12 \
  --role arn:aws:iam::111122223333:role/my-function-role \
  --handler index.handler \
  --zip-file fileb://function.zip \
  --layers {{layer-arn}}
```

To choose the profile that the runtime loads, set the `AWS_CLOUDEXTENSIONS_PROFILE` environment variable of the function. For more information, see [Connecting profiles to your resources](cloud-extensions-profiles.md#cloud-extensions-profiles-connecting-profiles-to-your-resources).

### Step 3: Verifying that the runtime is running
<a name="cloud-extensions-runtime-step-3-verifying-that-the-runtime-is-running"></a>

The layer installs the runtime in your function at `/opt/extensions/aws-cloudx-rt`. Lambda starts the runtime as an extension when it starts an execution environment.

After you invoke your Lambda function, check the logs of the function. The line `EXTENSION Name: aws-cloudx-rt` shows that Lambda started the runtime. The startup messages from the runtime show that it retrieved the profile and loaded the extensions.

### Infrastructure as code
<a name="cloud-extensions-runtime-infrastructure-as-code"></a>

**AWS CloudFormation:**

```yaml
Resources:
  MyFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: my-function
      Runtime: python3.12
      Role: !GetAtt MyFunctionRole.Arn
      Handler: index.handler
      Code:
        ZipFile: |
          def handler(event, context):
            return {"statusCode": 200}
      Layers:
        - !Sub
          - "{{resolve:ssm:/aws/service/aws-cloudextensions/lambda-layer-x86_64}}"
          - {}
  MyFunctionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
      Policies:
        - PolicyName: CloudExtensionsSyncState
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: cloudextensions:SyncState
                Resource: "*"
```

**AWS Cloud Development Kit (AWS CDK):**

```typescript
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as ssm from 'aws-cdk-lib/aws-ssm';
const layerArn = ssm.StringParameter.valueForStringParameter(
  this,
  '/aws/service/aws-cloudextensions/lambda-layer-x86_64'
);
const fn = new lambda.Function(this, 'MyFunction', {
  runtime: lambda.Runtime.PYTHON_3_12,
  handler: 'index.handler',
  code: lambda.Code.fromAsset('lambda'),
  layers: [
    lambda.LayerVersion.fromLayerVersionArn(this, 'CloudExtensionsLayer', layerArn)
  ],
});
```

## Installing for containers
<a name="cloud-extensions-runtime-installing-for-containers"></a>

For containerized applications, pull the Cloud Extensions runtime image from Amazon ECR, and run it as a sidecar container.

### Pulling the runtime image
<a name="cloud-extensions-runtime-pulling-the-runtime-image"></a>

```bash
docker pull public.ecr.aws/aws-cloudextensions/cloudextensions-runtime:latest
```

The image includes the Cloud Extensions runtime (aws-cloudx-rt). The entrypoint of the image is the runtime. To pass options to the runtime, such as `--profile`, add them to the command of the container.

### Using a sidecar container
<a name="cloud-extensions-runtime-using-a-sidecar-container"></a>

For orchestrators that support sidecar containers, run the runtime alongside your application container. The following Docker Compose example runs the runtime next to an application and loads the profile `my-application`:

```yaml
services:
  app:
    image: my-app:latest
  cloud-extensions-runtime:
    image: public.ecr.aws/aws-cloudextensions/cloudextensions-runtime:latest
    network_mode: "service:app"
    command: ["--profile", "my-application"]
```

## Permissions for the runtime
<a name="cloud-extensions-runtime-permissions-for-the-runtime"></a>

The runtime retrieves the state of its profile with the credentials that it uses for AWS calls. Those credentials need the `cloudextensions:SyncState` action. For the policy, see [Permissions for the runtime](cloud-extensions-security.md#cloud-extensions-security-permissions-for-the-runtime).

## Configuring the runtime in Lambda
<a name="cloud-extensions-runtime-configuring-the-runtime-in-lambda"></a>

In Lambda, you configure the runtime with environment variables of the function. The following variables are the ones that most customers need:
+ `AWS_CLOUDEXTENSIONS_PROFILE` - The name or ID of the profile to load.
+ `AWS_CLOUDEXTENSIONS_LOG_LEVEL` - The verbosity of the runtime logs. The valid values are `debug`, `info`, `warn`, `error`, and `none`. The default is `info`.

## Runtime behavior
<a name="cloud-extensions-runtime-runtime-behavior"></a>

When the runtime starts, it takes the following actions:

1. **Profile retrieval** – The runtime retrieves the configured profile from the Cloud Extensions service.

1. **Extension loading** – The runtime loads each extension that you configured in the profile.

1. **HTTP routes** – The runtime registers HTTP routes for each extension. In Lambda, the routes are at `localhost:5333/{{extension-path}}`.

1. **Polling** – The runtime polls for profile changes every 45 seconds.

1. **Automatic updates** – When you add, remove, or update extensions in the profile, the runtime applies the changes automatically.

### Profile synchronization
<a name="cloud-extensions-runtime-profile-synchronization"></a>

The runtime checks for profile updates every 45 seconds. When you add or remove an extension from the profile, or update extension configuration, the runtime applies those changes without restarting. In a container, a change applies within about 45 seconds. In Lambda, a change applies in the first invocation after the 45 seconds pass.

### Extension hash verification
<a name="cloud-extensions-runtime-extension-hash-verification"></a>

When the runtime loads an extension, it compares the SHA-256 hash of the extension with the hash in the profile state. If the hashes don't match, the runtime logs a warning, downloads the extension again, and loads the extension that matches. If the hash still doesn't match, the runtime doesn't load that version. For more information, see [Integrity checks of extensions](cloud-extensions-security.md#cloud-extensions-security-integrity-checks-of-extensions).

## Next steps
<a name="cloud-extensions-runtime-next-steps"></a>
+ [Getting started with AWS Systems Manager Cloud Extensions](cloud-extensions-getting-started.md)
+ [Working with AWS Systems Manager Cloud Extensions profiles](cloud-extensions-profiles.md)
+ [Monitoring AWS Systems Manager Cloud Extensions](cloud-extensions-monitoring.md)
+ [Installation issues](cloud-extensions-troubleshooting.md#cloud-extensions-troubleshooting-installation-issues)