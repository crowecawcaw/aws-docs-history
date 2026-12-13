

# Set up permissions and prerequisites

BMA runs the agent loop and calls the model in the service. This section creates the IAM resources your account needs. Example templates for AgentCore Runtime and other resources come with each example ([Reference examples](bedrock-managed-agents-openai-examples.md)).

## Prerequisites
<a name="bedrock-managed-agents-openai-prerequisites-prerequisites"></a>
+ An AWS account with access to the OpenAI models you plan to use in Amazon Bedrock, in your Region.
+ AWS CLI version 2, including `aws configure export-credentials`; curl with `--aws-sigv4` support; and jq.
+ Python 3.10 or later with boto3, to run the examples.
+ For self-hosted environments, `codex` 0.154.0 or later, which includes `codex exec-server`. For more information, see [Get the examples and the Codex exec server](#bedrock-managed-agents-openai-prerequisites-get-the-examples-and-the-codex-exec-server).
+ For AgentCore Runtime, Docker with buildx and the Linux ARM64 build of `codex`.
+ Permission to deploy CloudFormation stacks that create IAM roles.

Work in one Region. Your Runtime, Gateways, and API calls must be in the same Region.

## Get the examples and the Codex exec server
<a name="bedrock-managed-agents-openai-prerequisites-get-the-examples-and-the-codex-exec-server"></a>

Download the BMA examples bundle, [`bedrock-managed-agents-examples.zip`](https://docs.aws.amazon.com/bedrock/latest/userguide/samples/bedrock-managed-agents-examples.zip), and unzip it. The setup script in this section and the tutorials in [Run your first agents](bedrock-managed-agents-openai-first-agents.md) use it. Additional resources and examples are available in the [BMA repository on GitHub](https://github.com/openai-on-aws/bedrock-managed-agents).

Download `codex` 0.154.0 or later from the [Codex releases on GitHub](https://github.com/openai/codex/releases). Choose the build for the host where the exec server runs. The following table lists the Codex build to use for each host.


| Where the exec server runs | Codex build | 
| --- | --- | 
| Self-hosted on macOS (Apple silicon) | macOS ARM64 | 
| Self-hosted on Linux x86-64 | Linux x86-64 | 
| AgentCore Runtime or Linux ARM64 | Linux ARM64 (`codex-aarch64-unknown-linux-musl`) | 

For AgentCore Runtime, always use the Linux ARM64 build, also when you build the image on a Mac or an x86-64 machine. If you test both self-hosted and AgentCore Runtime from one machine, keep the two builds at separate paths. Set `CODEX` to your host's build if it isn't on your `PATH`, and `CODEX_ARM64` to the Linux ARM64 build. Replace each placeholder with the path on your machine:

```bash
export CODEX={{<path to codex for this machine>}}
export CODEX_ARM64={{<path to codex for linux/arm64>}}
```

## Configure AWS credentials and Region
<a name="bedrock-managed-agents-openai-prerequisites-configure-aws-credentials-and-region"></a>

Configure an AWS profile using your organization's authentication method. For IAM Identity Center, see [Configure the AWS CLI with IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html). Select the profile that you use to create resources:

```bash
export AWS_PROFILE=my-deployment-profile
export AWS_REGION=us-west-2
aws sts get-caller-identity
```

Check that the returned account is the one where you intend to create resources. An existing `AWS_REGION` or `AWS_DEFAULT_REGION` variable can override a profile's Region.

## Understand the IAM roles
<a name="bedrock-managed-agents-openai-prerequisites-understand-the-iam-roles"></a>

The following table describes the identities and roles that BMA uses.


| Identity or role | Purpose | 
| --- | --- | 
| Deployment identity | Creates the roles, policies, and stacks. It can differ from the caller. | 
| Caller | Signs your application's API requests. It must be an IAM role session, with permission to call the BMA API and to pass the session role (`iam:PassRole`). | 
| Session role | BMA assumes it to call the model, your AgentCore Gateways and Runtimes, and S3 for images. | 
| Runtime execution role | The role your AgentCore Runtime's exec server runs as. It registers and connects the environment to BMA. | 
| Exec server role (self-hosted) | A role that may only register and connect an environment, used to sign the exec server's connection. | 

## Step 1: Create the session role
<a name="bedrock-managed-agents-openai-prerequisites-step-1-create-the-session-role"></a>

Create a role with the following trust policy. Replace 111122223333 with your account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "bedrock.amazonaws.com"},
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": {"aws:SourceAccount": "111122223333"},
      "ArnLike": {"aws:SourceArn": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-session/*"}
    }
  }]
}
```

Tag the role `ManagedAgentsExecutionRole=enabled`. BMA assumes only roles that carry this tag, so it cannot use your other roles that trust Amazon Bedrock.

```bash
aws iam tag-role --role-name BedrockManagedAgentsSessionRole \
  --tags Key=ManagedAgentsExecutionRole,Value=enabled
```

Add an inline policy that lets the role call OpenAI models. The grant covers the account's default project (`project/default`) as well as the inference profile and the foundation model.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "CallTheModel",
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:us-west-2:111122223333:project/default",
      "arn:aws:bedrock:*:111122223333:inference-profile/*openai.*",
      "arn:aws:bedrock:*::foundation-model/openai.*",
      "arn:aws:bedrock:::foundation-model/openai.*"
    ]
  }]
}
```

The last Amazon Resource Name (ARN), with no Region, is what a `global.` inference profile invokes. Add these statements only if your sessions use them:
+ AgentCore Runtime: `bedrock-agentcore:InvokeAgentRuntime` and `bedrock-agentcore:StopRuntimeSession` on your Runtime ARN and its endpoint ARNs.
+ AgentCore Gateway: `bedrock-agentcore:InvokeGateway` on the gateway ARN.
+ Images from S3: `s3:GetObject` on the objects.

## Step 2: Give your applications permission to call the API
<a name="bedrock-managed-agents-openai-prerequisites-step-2-give-your-applications-permission-to-call-the-api"></a>

Create a customer managed policy and attach it to the IAM roles your applications run as:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManagedAgents",
      "Effect": "Allow",
      "Action": "bedrock:*OpenAI*",
      "Resource": [
        "arn:aws:bedrock:us-west-2:111122223333:project/default",
        "arn:aws:bedrock:us-west-2:111122223333:project/default/*",
        "arn:aws:bedrock:us-west-2:111122223333:inference-profile/*",
        "arn:aws:bedrock-agentcore:us-west-2:111122223333:gateway/*"
      ]
    },
    {
      "Sid": "PassTheSessionRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/BedrockManagedAgentsSessionRole",
      "Condition": {
        "StringEquals": {"iam:PassedToService": "bedrock.amazonaws.com"},
        "ArnLike": {"iam:AssociatedResourceArn": [
          "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-session/*",
          "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-agent/*"
        ]}
      }
    }
  ]
}
```

`bedrock:*OpenAI*` grants every BMA action and any added later. Use explicit actions when a policy must limit access. Granting only `project/default` doesn't allow creating sessions or agents. Creating or updating a saved agent is also authorized on the inference profile and gateway ARNs. A session that overrides a saved agent's model or tools is authorized on them too. That's why the policy names them. A session with an inline agent isn't checked against them. For more information, see [Security and IAM](bedrock-managed-agents-openai-security.md).

**Important**  
The API accepts only IAM role credentials. If your application doesn't already run as a role, create one, attach this policy, and configure a profile that assumes it. Keep permissions to create IAM roles and stacks on the deployment identity, not the caller role.

## Set it up with the example script
<a name="bedrock-managed-agents-openai-prerequisites-set-it-up-with-the-example-script"></a>

The examples include `common/setup-account.sh`. It creates the session role (with its trust policy and tag), the `BedrockManagedAgentsCaller` managed policy, and a private bucket for the images example:

```bash
bash common/setup-account.sh
```

The examples create the session role as `BedrockManagedAgentsSessionRole`. If you set up an account with an earlier version of the examples, its role was named `BedrockManagedAgentsPreviewInferenceServiceRole`. Running `setup-account.sh` again creates the new role beside it and leaves the old one alone.

## Select a model
<a name="bedrock-managed-agents-openai-prerequisites-select-a-model"></a>

Name models by a Amazon Bedrock system (cross-Region) inference profile ID. BMA refuses a foundation model ID that has no geography prefix, such as `openai.gpt-5.4`. BMA doesn't support application inference profile ARNs.

The following table lists the inference profile prefixes and where each one can serve a request.


| Prefix | Where the request can be served | 
| --- | --- | 
| `us.` (for example `us.openai.gpt-5.4`) | US Regions only | 
| `in.` (for example `in.openai.gpt-5.6-terra`) | Asia Pacific (Mumbai) only | 
| `global.` (for example `global.openai.gpt-5.4`) | Any commercial Region | 

Choose the prefix that fits your needs. Most OpenAI models don't offer a geographic cross-Region inference option for Europe or Asia Pacific. For the OpenAI models available in Amazon Bedrock, see [OpenAI](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-openai.html) in the model cards. Use a model that Amazon Bedrock offers in your Region, named by its inference profile ID. The examples use `global.openai.gpt-5.4`.

**Note**  
A `us.` profile is served only in US Regions, so `us.openai.gpt-5.4` fails the first turn in a non-US Region such as Asia Pacific (Mumbai). Outside the US, use a `global.` profile. Asia Pacific (Mumbai) offers only `global.` profiles plus the `in.openai.gpt-5.6-terra` and `in.openai.gpt-5.6-luna` profiles.

BMA doesn't check a model's capabilities when you create a session. A model ID that Amazon Bedrock doesn't recognize is accepted at create and fails the first turn with an `invalid_request` error.

## Check your setup
<a name="bedrock-managed-agents-openai-prerequisites-check-your-setup"></a>

Use a profile for a role that has the caller policy. Create a conversation-only session (for the bma shell function, see [Run your first agents, Step 1](bedrock-managed-agents-openai-first-agents.md#bedrock-managed-agents-openai-first-agents-step-1-set-up-a-shell)):

```bash
bma POST agents/sessions -d '{
  "role_arn": "arn:aws:iam::111122223333:role/BedrockManagedAgentsSessionRole",
  "agent": {"model": "us.openai.gpt-5.4"},
  "environment": {"type": "none"},
  "input": "Reply with the word ready."
}' | jq '{id, status}'
```

This example uses `us.openai.gpt-5.4`, which is served only in US Regions. In a non-US Region such as Asia Pacific (Mumbai), use `global.openai.gpt-5.4` instead, or it fails the first turn.

The following table lists the responses you can get and their causes.


| Response | Cause | 
| --- | --- | 
| 401 | The request isn't signed, or it uses an Amazon Bedrock API key. A signed request from an account that isn't eligible for the preview also returns 401, with `not available for this account`. | 
| 403 | The caller isn't an IAM role session, lacks the caller policy, or can't pass the session role. | 
| 404 `No route matches this request.` | Check the Region, the endpoint, and the path. | 
| 400 naming the role | The session role doesn't exist, its trust policy doesn't match, or it lacks the `ManagedAgentsExecutionRole` tag. | 
| 400 about the model | The model ID has no inference profile prefix. | 