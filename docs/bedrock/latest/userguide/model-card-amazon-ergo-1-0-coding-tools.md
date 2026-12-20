

# Use Amazon Ergo-1.0 with coding tools

You can use Amazon Ergo-1.0 with popular coding tools including Claude Code, Codex CLI, OpenCode, and Kiro. This page explains how to configure each tool to call Amazon Ergo-1.0 through Amazon Bedrock. For more information, see [Amazon Ergo-1.0](model-card-amazon-ergo-1-0.md).

## Prerequisites
<a name="model-card-amazon-ergo-1-0-coding-tools-prereqs"></a>

Complete the following steps before you configure a coding tool.

### Create an AWS account
<a name="model-card-amazon-ergo-1-0-coding-tools-prereqs-account"></a>

If you already have an AWS account, skip this step. To create a new account, go to [Sign up for AWS](https://portal.aws.amazon.com/billing/signup).

### Required IAM permissions
<a name="model-card-amazon-ergo-1-0-coding-tools-prereqs-iam"></a>

Attach a policy that allows invoking Amazon Ergo-1.0 to the IAM identity that makes calls. The following policy allows invoking Amazon Ergo-1.0 through the US and Global cross-Region inference profiles.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:*:*:inference-profile/us.amazon.ergo-1.0",
        "arn:aws:bedrock:*:*:inference-profile/global.amazon.ergo-1.0",
        "arn:aws:bedrock:*::foundation-model/amazon.ergo-1.0",
        "arn:aws:bedrock:::foundation-model/amazon.ergo-1.0"
      ]
    }
  ]
}
```

Amazon Bedrock authorizes Converse API calls as `bedrock:InvokeModel` and ConverseStream calls as `bedrock:InvokeModelWithResponseStream`.

### Generate an API key
<a name="model-card-amazon-ergo-1-0-coding-tools-prereqs-apikey"></a>

To generate a long-term API key, go to the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/home#/api-keys/long-term/create) and choose **API keys**, then choose **Create long-term key**. Store the key value as the environment variable `AWS_BEARER_TOKEN_BEDROCK`.

As an alternative, you can generate a short-term key programmatically using `aws-bedrock-token-generator`:

```python
from aws_bedrock_token_generator import provide_token
token = provide_token(region="us-west-2")
```

Short-term keys expire; you must regenerate them when expired.

### Install the SDKs
<a name="model-card-amazon-ergo-1-0-coding-tools-prereqs-sdks"></a>

Install the SDKs for the APIs you plan to use.

```bash
# Responses and Chat Completions APIs (OpenAI SDK)
pip install -U openai aws-bedrock-token-generator

# Converse and InvokeModel APIs (AWS SDK for Python)
pip install -U boto3
```

## Model IDs and endpoint
<a name="model-card-amazon-ergo-1-0-coding-tools-modelids"></a>

Use an inference profile ID, not the base model ID, in all API calls. The base model ID `amazon.ergo-1.0` cannot be called directly.


| **Inference profile ID** | **Regions served** | 
| --- | --- | 
| global.amazon.ergo-1.0 | Any commercial AWS Region | 
| us.amazon.ergo-1.0 | US Regions only | 

The endpoint URL is `https://bedrock-runtime.<region>.amazonaws.com`. The examples in this topic use `us-west-2`.

**Note**  
Amazon Ergo-1.0 always reasons at a fixed effort level. Reasoning effort values from `low` to `max` are accepted but don't change how much the model reasons. A reasoning effort of `none` returns a 400 error. Set an output limit of at least 8,192 tokens. Amazon Ergo-1.0 uses some of that limit for reasoning before it answers.

## Getting started with the APIs
<a name="model-card-amazon-ergo-1-0-coding-tools-apis"></a>

Amazon Ergo-1.0 is available through four APIs on the Amazon Bedrock Runtime endpoint.


| **API** | **Request** | 
| --- | --- | 
| Responses (OpenAI-compatible) | POST /openai/v1/responses with "model": "global.amazon.ergo-1.0" | 
| Chat Completions (OpenAI-compatible) | POST /openai/v1/chat/completions with "model": "global.amazon.ergo-1.0" | 
| Converse / ConverseStream | POST /model/global.amazon.ergo-1.0/converse (/converse-stream) | 
| InvokeModel | POST /model/global.amazon.ergo-1.0/invoke with a Chat Completions-style body | 

Save any of the following examples as `bedrock-first-request.py` and run it with `python bedrock-first-request.py`.

------
#### [ Responses API ]

```python
import os
from openai import OpenAI

region = "us-west-2"
client = OpenAI(
    api_key=os.environ["AWS_BEARER_TOKEN_BEDROCK"],  # or provide_token(region=region), see Prerequisites
    base_url=f"https://bedrock-runtime.{region}.amazonaws.com/openai/v1",
)

resp = client.responses.create(
    model="global.amazon.ergo-1.0",
    input="Can you explain the features of Amazon Bedrock?",
    max_output_tokens=8192,
)
print(resp.output_text)
```

------
#### [ Chat Completions API ]

```python
import os
from openai import OpenAI

region = "us-west-2"
client = OpenAI(
    api_key=os.environ["AWS_BEARER_TOKEN_BEDROCK"],
    base_url=f"https://bedrock-runtime.{region}.amazonaws.com/openai/v1",
)

resp = client.chat.completions.create(
    model="global.amazon.ergo-1.0",
    messages=[{"role": "user", "content": "Can you explain the features of Amazon Bedrock?"}],
    max_completion_tokens=8192,
)
print(resp.choices[0].message.content)
```

------
#### [ Converse API ]

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-west-2")
response = client.converse(
    modelId="global.amazon.ergo-1.0",
    messages=[{"role": "user", "content": [{"text": "Can you explain the features of Amazon Bedrock?"}]}],
    inferenceConfig={"maxTokens": 8192},
)
# The assistant message holds a reasoning block followed by the answer text.
for block in response["output"]["message"]["content"]:
    if "text" in block:
        print(block["text"])
```

------
#### [ InvokeModel API ]

```python
import json
import boto3

client = boto3.client("bedrock-runtime", region_name="us-west-2")
response = client.invoke_model(
    modelId="global.amazon.ergo-1.0",
    body=json.dumps({
        "messages": [{"role": "user", "content": "Can you explain the features of Amazon Bedrock?"}],
        "max_tokens": 8192,
    }),
)
print(json.loads(response["body"].read()))
```

------

boto3 uses `AWS_BEARER_TOKEN_BEDROCK` when it's set. Otherwise it uses your AWS credentials.

The following table shows the parameter names for common settings across each API.


| **Parameter** | **Responses** | **Chat Completions** | **Converse** | **InvokeModel** | 
| --- | --- | --- | --- | --- | 
| Max output tokens | max\_output\_tokens | max\_completion\_tokens | inferenceConfig.maxTokens | max\_tokens | 
| Reasoning effort (low, medium, high, xhigh, max) | reasoning.effort | reasoning\_effort | additionalModelRequestFields.reasoning\_config | — | 
| Streaming | stream=True | stream=True | converse\_stream() | invoke\_model\_with\_response\_stream() | 

Reasoning effort values from `low` to `max` are accepted but don't change how much the model reasons.

## Set up OpenCode with Amazon Ergo-1.0
<a name="model-card-amazon-ergo-1-0-coding-tools-opencode"></a>

OpenCode ([opencode.ai](https://opencode.ai)) uses the Chat Completions API to connect directly to Amazon Bedrock.

**To set up OpenCode with Amazon Ergo-1.0**

1. Install OpenCode from [opencode.ai](https://opencode.ai).

1. Add Amazon Ergo-1.0 to `~/.config/opencode/opencode.json`:

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "provider": {
       "bedrock-runtime": {
         "npm": "@ai-sdk/openai-compatible",
         "name": "Amazon Bedrock",
         "options": {
           "baseURL": "https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1",
           "apiKey": "{env:AWS_BEARER_TOKEN_BEDROCK}"
         },
         "models": {
           "global.amazon.ergo-1.0": {
             "name": "Ergo 1.0",
             "limit": { "context": 1048568, "output": 32000 },
             "options": { "reasoningEffort": "medium" }
           }
         }
       }
     },
     "model": "bedrock-runtime/global.amazon.ergo-1.0"
   }
   ```

   Each request reserves its full output limit against your account's quota, so keep `limit.output` close to what you need.

   The `reasoningEffort` value is accepted but doesn't change how much the model reasons.

1. Run `opencode` in your project folder. To switch models, type `/models` and choose Amazon Ergo-1.0.

## Set up Codex CLI with Amazon Ergo-1.0
<a name="model-card-amazon-ergo-1-0-coding-tools-codex"></a>

Codex CLI (`@openai/codex`) uses the Responses API to connect directly to Amazon Bedrock.

**To set up Codex CLI with Amazon Ergo-1.0**

1. Install Codex CLI:

   ```bash
   npm i -g @openai/codex
   ```

   Alternatively, install with Homebrew: `brew install codex`.

1. Add the following to `~/.codex/config.toml`:

   ```toml
   model = "global.amazon.ergo-1.0"
   model_provider = "bedrock-runtime"
   model_reasoning_effort = "medium"   # accepted value; effort is fixed
   model_context_window = 1048568
   
   [model_providers.bedrock-runtime]
   name = "Amazon Bedrock"
   base_url = "https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1"
   env_key = "AWS_BEARER_TOKEN_BEDROCK"
   wire_api = "responses"
   ```

   Codex uses Amazon Bedrock web search by default. It sends `external_web_access: false`, so searches come from the Amazon Bedrock web index and cache and stay within AWS. Web search requires the `bedrock-websearch:InvokeSearch` and `bedrock-websearch:InvokeFetch` IAM permissions. The `AmazonBedrockFullAccess` and `AmazonBedrockLimitedAccess` managed policies include these permissions. Web search works from `us-east-1`, `us-east-2`, and `us-west-2`. To turn web search off, add `web_search = "disabled"` to `config.toml`.

   Codex also requires `AWS_REGION` set to the Region in `base_url`. It does not read the Region from your AWS CLI profile. Add it to `~/.zshrc` or `~/.bashrc`:

   ```bash
   export AWS_REGION=us-west-2
   ```

1. Run `codex` in your project folder, or run `codex exec "your prompt"`. Add `--skip-git-repo-check` outside a git repo or trusted folder.

**Note**  
Codex might print "Model metadata for `global.amazon.ergo-1.0` not found" at startup. You can ignore this message.

## Set up Claude Code with Amazon Ergo-1.0
<a name="model-card-amazon-ergo-1-0-coding-tools-claudecode"></a>

Claude Code uses the Anthropic Messages API. To use it with Amazon Ergo-1.0, run a local LiteLLM proxy. The proxy translates Claude Code requests into Amazon Bedrock Responses API calls.

**To set up Claude Code with Amazon Ergo-1.0**

1. Install Claude Code from [code.claude.com](https://code.claude.com/docs) and install `uv` from [docs.astral.sh/uv](https://docs.astral.sh/uv/getting-started/installation/).

1. Save the following LiteLLM configuration as `~/ergo-claude-code/litellm.yaml`:

   ```yaml
   model_list:
     - model_name: global.amazon.ergo-1.0
       litellm_params:
         model: openai/global.amazon.ergo-1.0
         api_base: https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1
         api_key: os.environ/AWS_BEARER_TOKEN_BEDROCK
         extra_body:
           reasoning:
             effort: medium        # accepted value; effort is fixed
   litellm_settings:
     drop_params: true             # drop parameters the model doesn't accept
   general_settings:
     master_key: sk-ergo-local     # any string; Claude Code sends it as its auth token
   ```

   The value `sk-ergo-local` is a user-chosen local placeholder string for the proxy, not a real credential. You can use any string as long as the value here matches `ANTHROPIC_AUTH_TOKEN` in the launcher script in the following step. The proxy reads `AWS_BEARER_TOKEN_BEDROCK` at startup; restart the proxy after a key change.

1. Start the LiteLLM proxy:

   ```bash
   uv tool run --from 'litellm[proxy]' litellm \
     --config ~/ergo-claude-code/litellm.yaml --host 127.0.0.1 --port 4000
   ```

1. Save the following launcher script as `~/ergo-claude-code/claude-ergo` and make it executable with `chmod +x ~/ergo-claude-code/claude-ergo`:

   ```bash
   #!/usr/bin/env bash
   export ANTHROPIC_BASE_URL="http://127.0.0.1:4000"
   export ANTHROPIC_AUTH_TOKEN="sk-ergo-local"                     # must match master_key in litellm.yaml
   export ANTHROPIC_MODEL="global.amazon.ergo-1.0"
   export ANTHROPIC_DEFAULT_OPUS_MODEL="global.amazon.ergo-1.0"
   export ANTHROPIC_DEFAULT_SONNET_MODEL="global.amazon.ergo-1.0"
   export ANTHROPIC_DEFAULT_HAIKU_MODEL="global.amazon.ergo-1.0"
   export CLAUDE_CODE_SUBAGENT_MODEL="global.amazon.ergo-1.0"
   export CLAUDE_CODE_MAX_CONTEXT_TOKENS="1048568"
   unset CLAUDE_CODE_USE_BEDROCK                                    # this setup uses the proxy, not Bedrock mode
   exec claude "$@"
   ```

1. Run `~/ergo-claude-code/claude-ergo` in your project folder.

**Note**  
If `~/.claude/settings.json` has an `env` block that sets `CLAUDE_CODE_USE_BEDROCK` or `ANTHROPIC_MODEL`, those values override the launcher. Use `--setting-sources project,local` to skip user settings.

## Troubleshooting
<a name="model-card-amazon-ergo-1-0-coding-tools-troubleshooting"></a>

Use the following table to diagnose common errors.


| **Error** | **Fix** | 
| --- | --- | 
| 400 Invocation of model ID amazon.ergo-1.0 with in-region isn't supported | Use global.amazon.ergo-1.0 or us.amazon.ergo-1.0 instead of the base model ID. | 
| 400 The provided model identifier is invalid | Call from a supported Region, and confirm that your account has access to Amazon Ergo-1.0. | 
| 403 AccessDeniedException | Add the permissions in the IAM permissions step to the IAM identity, or to the IAM user associated with your API key. | 
| 403 UnrecognizedClientException | Confirm that AWS\_BEARER\_TOKEN\_BEDROCK is set and the key hasn't expired. | 
| 429 ThrottlingException | Your account's quota is used up. Retry later, lower the output limit, or request a quota increase. | 
| Empty answer (finish\_reason: "length", status: "incomplete", stopReason: "max\_tokens") | Raise the output limit to at least 8,192 tokens. | 
| Codex: error about the web\_search tool | Set web\_search = "disabled" in config.toml. | 
| Codex: Amazon Bedrock bearer token auth requires ... AWS\_REGION | Set AWS\_REGION to the Region in base\_url (see the Codex CLI section). | 
| Claude Code: authentication error from the proxy | Confirm that ANTHROPIC\_AUTH\_TOKEN matches master\_key in litellm.yaml. | 