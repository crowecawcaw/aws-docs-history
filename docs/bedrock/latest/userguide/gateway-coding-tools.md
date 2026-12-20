

# Connect a coding tool to a Bedrock gateway

Point your coding tool at a model served by your gateway. The examples below use a Amazon Bedrock API key. Use the settings for your client and the API that serves your model. The Claude Code and Codex procedures also cover persistent configuration.

## Send a prompt from your coding tool
<a name="gateway-quickstart-agent"></a>

If you used either quickstart, read the base URL and model alias from its output in the same Bash session.

```bash
base_url=$(jq -er '.base_url' <<<"$connection")
model=$(jq -er '.model' <<<"$connection")
```

If you already have a gateway, set `base_url` to the URL your gateway owner provided and `model` to a model alias the gateway serves. Use a base URL ending in `/anthropic` for Claude Code or `/openai/v1` for the other examples. If you haven't already exported `BEDROCK_API_KEY` in this shell, enter a short-term key for the gateway's Region.

```bash
read -rsp 'Short-term Bedrock API key: ' BEDROCK_API_KEY
echo
export BEDROCK_API_KEY
```

Choose your client to send a test prompt.

------
#### [ Cursor ]

Print the two values you need for Cursor's model settings.

```bash
printf 'OpenAI base URL: %s\nModel: %s\n' "$base_url" "$model"
```

Enable the OpenAI base URL override and paste the printed URL. Enter your Amazon Bedrock API key in the OpenAI API key field. Add or select the printed model name, open a chat with that model, and enter **Reply with OK.**

------
#### [ Codex ]

Run Codex 0.166.0 or later with a provider for this session. The provider reads the key from `BEDROCK_API_KEY`.

```bash
codex -c 'model_provider="bedrock-gateway"' \
  -c "model=\"$model\"" -c 'web_search="disabled"' \
  -c "model_providers.bedrock-gateway={name=\"Bedrock Gateway\",base_url=\"$base_url\",wire_api=\"responses\",env_key=\"BEDROCK_API_KEY\",requires_openai_auth=false}" \
  exec --skip-git-repo-check 'Reply with OK.'
```

To save the provider in your configuration, see [Use Codex with a gateway](#gateway-send-requests-codex).

------
#### [ Claude Code ]

Run Claude Code in gateway mode. The following command sets its default models to the alias in your policy for this session.

```bash
ANTHROPIC_BASE_URL="$base_url" ANTHROPIC_AUTH_TOKEN="$BEDROCK_API_KEY" \
  ANTHROPIC_MODEL="$model" ANTHROPIC_DEFAULT_OPUS_MODEL="$model" \
  ANTHROPIC_DEFAULT_SONNET_MODEL="$model" ANTHROPIC_DEFAULT_HAIKU_MODEL="$model" \
  CLAUDE_CODE_USE_GATEWAY=1 CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1 \
  env -u ANTHROPIC_API_KEY -u CLAUDE_CODE_USE_BEDROCK -u CLAUDE_CODE_USE_VERTEX -u CLAUDE_CODE_USE_FOUNDRY \
  claude -p 'Reply with OK.'
```

For persistent settings, see [Use Claude Code with a gateway](#gateway-send-requests-claude-code).

------
#### [ Pi ]

Use Pi's `openai-completions` provider API to call Chat Completions. This example creates a temporary Pi configuration and reads the bearer token from `BEDROCK_API_KEY`. It was tested with Pi 1.10.0.

```bash
(
  export PI_CODING_AGENT_DIR
  PI_CODING_AGENT_DIR=$(mktemp -d) || exit 1
  trap 'rm -rf "$PI_CODING_AGENT_DIR"' EXIT
  jq -n --arg url "$base_url" --arg model "$model" '{
    providers: {"bedrock-gateway": {
      baseUrl: $url, api: "openai-completions",
      apiKey: "$BEDROCK_API_KEY", authHeader: true,
      models: [{id: $model}]
    }}
  }' > "$PI_CODING_AGENT_DIR/models.json"
  pi --provider bedrock-gateway --model "$model" --no-session -p 'Reply with OK.'
)
```

------
#### [ OpenCode ]

Run OpenCode with an OpenAI-compatible provider for this request. OpenCode reads the key from `BEDROCK_API_KEY` and sends the prompt to the gateway's Chat Completions endpoint. This example was tested with OpenCode 1.19.6.

```bash
OPENCODE_CONFIG_CONTENT=$(jq -n --arg url "$base_url" --arg model "$model" '{
  provider: {"bedrock-gateway": {
    npm: "@ai-sdk/openai-compatible", name: "Bedrock Gateway",
    options: {baseURL: $url, apiKey: "{env:BEDROCK_API_KEY}"},
    models: {($model): {name: $model}}
  }}
}') opencode run --model "bedrock-gateway/$model" 'Reply with OK.'
```

------

When you finish testing, remove the key from your shell.

```bash
unset BEDROCK_API_KEY
```

## Use Claude Code with a gateway
<a name="gateway-send-requests-claude-code"></a>

Claude Code calls the gateway's Anthropic namespace. It adds `/v1/messages` and `/v1/models` to the base URL you give it.

Before you start, make sure of the following:
+ The gateway's authorizer accepts the credential Claude Code will send. That is either a Amazon Bedrock API key (`AWS_IAM` with `api_key`) or an OIDC token from your identity provider (`CUSTOM_JWT`).
+ The caller is allowed `bedrock:InvokeModel` and `bedrock:ListGatewayModels` on the gateway, and `bedrock:InvokeModel` on the models.
+ The policy defines aliases, or turns on passthrough, for the Claude models you want to use. Claude Code lists only model IDs that contain `claude` or `anthropic`. An Amazon Bedrock model ID such as `us.anthropic.claude-sonnet-4-5-20250929-v1:0` satisfies that and Claude Code resolves it to the model behind it, so aliases that keep the Amazon Bedrock ID need nothing further. For an alias named anything else, list it in a `modelPicker` row or in `ANTHROPIC_CUSTOM_MODEL_OPTION` rather than renaming the alias, because the alias name also appears in the gateway's model listing for every client, in gateway log records, and in the `ProviderId` and `TargetModelId` metric dimensions.

**To configure Claude Code**

1. List the gateway's Anthropic models and choose which ones Claude Code should use:

   ```bash
   curl -sS -H "x-api-key: $BEDROCK_API_KEY" -H "anthropic-version: 2023-06-01" \
     "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic/v1/models"
   ```

1. Add the settings to `.claude/settings.json` in your project, or to `~/.claude/settings.json`:

   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic",
       "ANTHROPIC_AUTH_TOKEN": "<your Amazon Bedrock API key>",
       "ANTHROPIC_MODEL": "us.anthropic.claude-sonnet-4-5-20250929-v1:0",
       "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-4-7",
       "ANTHROPIC_DEFAULT_SONNET_MODEL": "us.anthropic.claude-sonnet-4-5-20250929-v1:0",
       "ANTHROPIC_DEFAULT_HAIKU_MODEL": "us.anthropic.claude-haiku-4-5",
       "CLAUDE_CODE_USE_GATEWAY": "1",
       "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
       "CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"
     }
   }
   ```

   Replace the model names with names from the list in step 1.

1. Don't set `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`, or `CLAUDE_CODE_USE_FOUNDRY`. Each of them selects a provider's own API: Bedrock mode calls the Amazon Bedrock Runtime InvokeModel API, which doesn't go through a gateway. `CLAUDE_CODE_USE_GATEWAY`, in step 2, selects no provider.

1. Don't also set `ANTHROPIC_API_KEY`. If it holds a different value, the gateway sees two credentials and refuses the request with `401`. Run `/logout` to remove any stored Anthropic Console key.

1. Start Claude Code and send a prompt, for example `claude -p "reply with OK"`.
+ **Set every default model.** Claude Code sends some requests, including background ones, on its default models. Set `ANTHROPIC_MODEL` and the three `ANTHROPIC_DEFAULT_*_MODEL` variables to names the gateway serves. Claude Code's built-in model IDs are bare model IDs, which the gateway refuses with `400 gateway_model_not_served`.
+ **Disable experimental betas.** Without `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`, Claude Code can send `anthropic-beta` values that Amazon Bedrock models refuse with `400`.
+ **Use a token from your identity provider.** If the gateway uses a `CUSTOM_JWT` authorizer, replace `ANTHROPIC_AUTH_TOKEN` with an `apiKeyHelper` script that prints a current token from your identity provider. Set `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` shorter than the token's lifetime. Claude Code sends the helper's value in both `Authorization` and `x-api-key`, which the gateway accepts as one credential.
+ **Model list caching.** Claude Code caches the model list in `~/.claude/cache/gateway-models.json` and keeps it if a later fetch fails. After the administrator changes the policy, delete that file to refresh the list.
+ **Aliases Claude Code doesn't recognize.** For a model ID it can't resolve to a Claude model, Claude Code assumes a context window of 1M tokens and compacts the conversation to fit, and it doesn't assume the model's capabilities. To give an alias the window and capabilities of the model behind it, map that model's Anthropic ID to your alias with a `modelOverrides` entry in the settings you distribute, such as `"claude-opus-4-6": "my-gateway-opus"`, or set `behavesAs` on the alias's `modelPicker` row. Use an Anthropic model ID as the key, not a family name such as `opus`.
+ **Check limit usage.** Run `/usage` to see how much of your individual gateway spend limit you've used. See [Check your spend limit in a coding tool](gateway-spend.md#gateway-spend-coding-tools).
+ **Limit refusals.** When a spend or rate limit is used up, Claude Code shows a rate-limit error. The `retry-after` value can be long for a daily limit.

## Use Codex with a gateway
<a name="gateway-send-requests-codex"></a>

Codex calls the gateway's OpenAI namespace with the Responses API. Use Codex 0.166.0 or later.

**To configure Codex**

1. Add a custom model provider to `~/.codex/config.toml`. Put the top-level `model` and `model_provider` keys before the first table:

   ```toml
   model = "<a model name the gateway lists>"
   model_provider = "bedrock-gateway"
   
   [model_providers.bedrock-gateway]
   name = "Amazon Bedrock Gateway"
   base_url = "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/openai/v1"
   model_catalog_url = "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/openai/v1/models"
   wire_api = "responses"
   requires_openai_auth = false
   env_key = "BEDROCK_API_KEY"
   http_headers = { "x-amzn-mantle-client-agent" = "codex" }
   ```

1. Export your Amazon Bedrock API key in the variable that `env_key` names, then start Codex:

   ```bash
   read -rsp 'Short-term Bedrock API key: ' BEDROCK_API_KEY
   echo
   export BEDROCK_API_KEY
   codex
   ```
+ **Provider ID.** Don't use a reserved provider ID such as `openai`, `amazon-bedrock`, or `ollama`.
+ **One credential.** Use either `env_key` or an `[auth]` command, not both. Don't add `x-api-key` to `http_headers`, or the gateway sees two credentials. Short-term Amazon Bedrock API keys expire, so supply them through an `[auth]` command with `refresh_interval_ms`.
+ **Model picker.** With `model_catalog_url` set, Codex's picker lists the models the gateway serves to you. It only lists models that have a Codex catalog entry. Other models that the gateway serves on the Responses API still work when you name them. Catalog changes appear within about 5 minutes. Remove any `model_catalog_json` setting, which overrides the gateway's catalog.
+ **Web search.** Set `web_search = "disabled"`. Hosted tools aren't run on third-party endpoint targets.
+ **Usage limits.** The `x-amzn-mantle-client-agent = "codex"` header makes the gateway report its binding limit to Codex in the `x-codex-primary-*` headers. When a limit is used up, Codex shows its usage-limit message.