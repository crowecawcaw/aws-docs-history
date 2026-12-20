

# Use OpenCode with Amazon Bedrock

OpenCode ([opencode.ai](https://opencode.ai)) calls the [Chat Completions API](inference-chat-completions.md). You add Amazon Bedrock as a provider in its configuration file, using the OpenAI-compatible endpoint under `/openai/v1`, and OpenCode then lists your Amazon Bedrock models alongside any others you have configured.

OpenCode authenticates with a Amazon Bedrock API key, which it reads from an environment variable at startup. To create a key, see [API keys](api-keys.md).

## Configure OpenCode
<a name="coding-tools-opencode-configure"></a>

**To set up OpenCode with Amazon Bedrock**

1. Install OpenCode from [opencode.ai](https://opencode.ai).

1. Export your Amazon Bedrock API key:

   ```bash
   export AWS_BEARER_TOKEN_BEDROCK=<your Amazon Bedrock API key>
   ```

1. Add a provider to `~/.config/opencode/opencode.json`, replacing the model ID with a model that Amazon Bedrock serves on the Chat Completions API:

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
           "{{model-id}}": {
             "name": "{{Display name}}",
             "limit": { "context": 200000, "output": 32000 }
           }
         }
       }
     },
     "model": "bedrock-runtime/{{model-id}}"
   }
   ```

   Set `baseURL` to the Region you want to call. Add one entry under `models` for each model you want to appear in the picker, and set `limit` to that model's context window and maximum output.

1. Run `opencode` in your project folder. To change models during a session, type `/models` and choose one of the models you configured.

**Important**  
Each request reserves its full declared output limit against your account's token quota, whether or not the model produces that many tokens. Setting `limit.output` far higher than you need will exhaust your quota early and cause throttling. Keep it close to the longest response you expect. See [Quotas for Amazon Bedrock](quotas.md).