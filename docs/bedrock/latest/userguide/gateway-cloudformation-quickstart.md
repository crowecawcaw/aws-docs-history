

# Deploy a Bedrock gateway with CloudFormation

Use CloudFormation to deploy a gateway in `us-east-1`, activate a policy for one model, and verify your first response. The stack creates the gateway and its policy through a Lambda-backed custom resource.

## Check your account and model access
<a name="gateway-cloudformation-quickstart-prerequisites"></a>

Use an account with [Gateway preview access](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html) in `us-east-1`. The examples use Bash, AWS CLI v2, curl, unzip, and jq. If you use a named CLI profile, set `AWS_PROFILE` in your shell. Confirm your deployment account and role before continuing.

```bash
aws sts get-caller-identity --region us-east-1
```

For Cursor, Codex, Pi, or OpenCode, you need access to `us.openai.gpt-5.4`. For Claude Code, you need access to `us.anthropic.claude-sonnet-4-5-20250929-v1:0`. The caller needs a short-term Amazon Bedrock API key for this Region, permission to use it, `bedrock:ListGatewayModels` on the gateway, and `bedrock:InvokeModel` on the gateway, inference profile, and foundation model. The Responses API also requires `bedrock:InvokeModel` on the default project. See [Generate a short-term API key](api-keys.md#api-keys-gen-short) and [Identity and access management for gateways](gateway-iam.md).

Check that the inference profile is available in your Region. For Claude Code, set `profile_id` to `us.anthropic.claude-sonnet-4-5-20250929-v1:0` in this command. The lookup requires `bedrock:GetInferenceProfile`.

```bash
profile_id=us.openai.gpt-5.4
aws bedrock get-inference-profile --region us-east-1 \
  --inference-profile-identifier "$profile_id" --query status --output text
```

The sample provisions the gateway through a CloudFormation custom resource. Your deployment role needs permission to manage the stack, its Lambda function and its execution role, including permission to pass that role to Lambda. The template supplies the function's gateway permissions.

## Deploy the gateway and send a prompt
<a name="gateway-cloudformation-quickstart-deploy"></a>

Download the [gateway quickstart (ZIP)](samples/gateway-quickstart.zip) and extract it. Run the commands in the same Bash session.

```bash
unzip gateway-quickstart.zip
```

Choose a new stack name in your account. For Cursor, Codex, Pi, or OpenCode, use the GPT model shown below. For Claude Code, set `model` to `anthropic.claude-sonnet-4-5-20250929-v1:0`. The template creates the gateway and activates a policy for that model. `CAPABILITY_IAM` acknowledges creation of the Lambda execution role.

```bash
stack_name=bedrock-gateway-quickstart
model=openai.gpt-5.4
aws cloudformation deploy --region us-east-1 \
  --stack-name "$stack_name" \
  --template-file gateway-quickstart/stack.yaml \
  --parameter-overrides "Model=$model" \
  --capabilities CAPABILITY_IAM
```

After deployment completes, read the `Connection` stack output. It contains the client base URL, model alias, and API.

```bash
connection=$(aws cloudformation describe-stacks --region us-east-1 \
  --stack-name "$stack_name" \
  --query "Stacks[0].Outputs[?OutputKey=='Connection'].OutputValue | [0]" --output text)
```

Enter a short-term Amazon Bedrock API key for the gateway's Region at the prompt. The request script uses the connection settings from your deployment and sends the prompt "Reply with OK." It prints the model's reply and the gateway ARN from the response. Compare the gateway ID at the end of the ARN with the ID in your deployment's base URL to confirm which gateway handled the request. The script allows up to a minute for a newly activated policy to reach the runtime.

```bash
read -rsp 'Short-term Bedrock API key: ' BEDROCK_API_KEY
echo
export BEDROCK_API_KEY
bash gateway-quickstart/first-request.sh "$connection"
```

If the request returns HTTP 401, check that the key is current and belongs to `us-east-1`. For `gateway_model_not_served`, check the alias and API in the deployment output. See [Troubleshoot gateway errors](gateway-troubleshooting.md).

To use the same gateway from a coding tool before cleaning up, continue to [Connect a coding tool to a Bedrock gateway](gateway-coding-tools.md) in this shell.

## Delete the quickstart resources
<a name="gateway-cloudformation-quickstart-cleanup"></a>

When you finish testing, remove the API key from your shell.

```bash
unset BEDROCK_API_KEY
```

Deleting the stack removes the gateway, its policy versions, and the Lambda function and role created by the template.

Use the name of the stack you created and wait for deletion to finish.

```bash
aws cloudformation delete-stack --region us-east-1 --stack-name "$stack_name"
aws cloudformation wait stack-delete-complete --region us-east-1 --stack-name "$stack_name"
```