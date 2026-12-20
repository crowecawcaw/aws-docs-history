

# Use Codex with Amazon Bedrock

Codex CLI calls the [Responses API](inference-responses-api.md#bedrock-mantle-responses). Because Amazon Bedrock serves an OpenAI-compatible Responses endpoint under `/openai/v1`, you can add Amazon Bedrock as a custom model provider and keep using Codex unchanged.

Codex authenticates with a Amazon Bedrock API key rather than your AWS credentials, because it expects a bearer token in an environment variable. To create a key, see [API keys](api-keys.md).

## Configure Codex
<a name="coding-tools-codex-configure"></a>

**To set up Codex CLI with Amazon Bedrock**

1. Install Codex CLI:

   ```bash
   npm i -g @openai/codex
   ```

   Alternatively, install it with Homebrew: `brew install codex`.

1. Add a custom model provider to `~/.codex/config.toml`. Put the top-level `model` and `model_provider` keys before the first table, or TOML reads them as part of that table:

   ```toml
   model = "<a model that the Responses API serves>"
   model_provider = "bedrock-runtime"
   
   [model_providers.bedrock-runtime]
   name = "Amazon Bedrock"
   base_url = "https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1"
   env_key = "AWS_BEARER_TOKEN_BEDROCK"
   wire_api = "responses"
   ```

   Set `base_url` to the Region you want to call. For models that accept a reasoning effort, you can also set `model_reasoning_effort`, and `model_context_window` to the model's context window.

1. Export your Amazon Bedrock API key in the variable that `env_key` names:

   ```bash
   export AWS_BEARER_TOKEN_BEDROCK=<your Amazon Bedrock API key>
   ```

1. Export `AWS_REGION` as well, set to the same Region as `base_url`. Codex doesn't read the Region from your AWS AWS CLI profile. Add it to `~/.zshrc` or `~/.bashrc` so it persists:

   ```bash
   export AWS_REGION=us-west-2
   ```

1. Run `codex` in your project folder, or run `codex exec "your prompt"` for a single turn. Add `--skip-git-repo-check` when you run it outside a git repository or a trusted folder.

**Note**  
Codex might print `Model metadata for <model> not found` at startup. The message is harmless and you can ignore it.

## Web search
<a name="coding-tools-codex-web-search"></a>

Codex uses web search by default, and against Amazon Bedrock those searches are served by the Amazon Bedrock web index and cache rather than the public internet. Codex sends `external_web_access: false`, so the requests stay within AWS.

Web search requires the `bedrock-websearch:InvokeSearch` and `bedrock-websearch:InvokeFetch` IAM permissions. The `AmazonBedrockFullAccess` and `AmazonBedrockLimitedAccess` managed policies both include them. To turn web search off, add `web_search = "disabled"` to `config.toml`.

For more about this capability, see [Web Search](web-search.md).