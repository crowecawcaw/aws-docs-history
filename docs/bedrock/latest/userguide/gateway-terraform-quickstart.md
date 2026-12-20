

# Deploy a Bedrock gateway with Terraform

Use Terraform to deploy a gateway in `us-east-1`, activate a policy for one model, and verify your first response. The Terraform module deploys a CloudFormation stack in your account.

## Check your account and model access
<a name="gateway-terraform-quickstart-prerequisites"></a>

Use an account with [Gateway preview access](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html) in `us-east-1`. The examples use Bash, AWS CLI v2, curl, unzip, and jq. For Terraform, also configure your project's HashiCorp AWS provider (version 5 or later) for the same account and Region. If you use a named CLI profile, set `AWS_PROFILE` in your shell. Confirm your deployment account and role before continuing.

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
<a name="gateway-terraform-quickstart-deploy"></a>

Download the [gateway quickstart (ZIP)](samples/gateway-quickstart.zip) and extract it in your project root. Run the commands in the same Bash session.

```bash
unzip gateway-quickstart.zip
```

Save this configuration as `gateway-quickstart.tf` in the project root. Set `client` to `cursor`, `codex`, `claude-code`, `pi`, or `opencode`. If you use an aliased provider, pass it to the module with the Terraform `providers` argument.

```
module "gateway_quickstart" {
  source = "./gateway-quickstart"
  client = "codex"
}

output "gateway_connection" {
  value = module.gateway_quickstart.connection
}
```

Initialize the module and review the plan before approving the apply. Terraform outputs the gateway base URL, API, and model alias after the policy is active.

```bash
terraform init
terraform apply
connection=$(terraform output -json gateway_connection)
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
<a name="gateway-terraform-quickstart-cleanup"></a>

When you finish testing, remove the API key from your shell.

```bash
unset BEDROCK_API_KEY
```

Deleting the stack removes the gateway, its policy versions, and the Lambda function and role created by the template.

Remove `gateway-quickstart.tf` from your project and run `terraform apply`. Review the planned deletion of the quickstart stack before approving it. After deletion, remove the extracted module directory.