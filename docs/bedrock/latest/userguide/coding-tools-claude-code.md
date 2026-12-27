

# Use Claude Code with Amazon Bedrock

Claude Code has built-in support for Amazon Bedrock, which it calls Bedrock mode. In Bedrock mode, Claude Code calls the Amazon Bedrock Runtime API in your account and signs each request with your AWS credentials, so you don't need an Anthropic account or a Amazon Bedrock API key. Your IAM permissions decide which models it can use, and the usage appears on your AWS bill.

Bedrock mode works with the Claude models that Amazon Bedrock serves. To use Claude Code with a model from another provider, see [Use a model that isn't a Claude model](#coding-tools-claude-code-other-models).

## Prerequisites
<a name="coding-tools-claude-code-prereqs"></a>
+ Claude Code is installed. See [code.claude.com](https://code.claude.com/docs).
+ To use Claude Opus 5.6 or Claude Sonnet 5.6, you have Claude Code version 2.1.323 or later.
+ Your AWS credentials are available to the tool through the standard credential chain — an AWS AWS CLI profile, environment variables, or an instance or container role.
+ The caller is allowed `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` on the Claude models you intend to use. Claude Code streams every response, so it needs both.
+ You have access to those models in the AWS Region you plan to call. See [Request access to models](model-access.md).

## Turn on Bedrock mode
<a name="coding-tools-claude-code-configure"></a>

You can set Bedrock mode with environment variables or in a Claude Code settings file. A settings file is the better choice for a project, because everyone who clones the repository picks up the same models.

**To configure Claude Code for Amazon Bedrock**

1. Add an `env` block to `.claude/settings.json` in your project, or to `~/.claude/settings.json` for all projects:

   ```json
   {
     "env": {
       "CLAUDE_CODE_USE_BEDROCK": "1",
       "AWS_REGION": "us-west-2",
       "ANTHROPIC_MODEL": "us.anthropic.claude-sonnet-4-5",
       "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-4-7",
       "ANTHROPIC_DEFAULT_SONNET_MODEL": "us.anthropic.claude-sonnet-4-5",
       "ANTHROPIC_DEFAULT_HAIKU_MODEL": "us.anthropic.claude-haiku-4-5"
     }
   }
   ```

   The equivalent shell configuration exports the same names:

   ```bash
   export CLAUDE_CODE_USE_BEDROCK=1
   export AWS_REGION=us-west-2
   export ANTHROPIC_MODEL=us.anthropic.claude-sonnet-4-5
   ```

1. Don't set `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN`. Those belong to the Anthropic API path, not to Bedrock mode. If Claude Code has a stored Anthropic Console key, run `/logout` to remove it.

1. Start Claude Code in your project folder and send a prompt, for example `claude -p "reply with OK"`.

**Note**  
An `env` block in the user-level `~/.claude/settings.json` overrides values exported in your shell. If a variable doesn't seem to take effect, check that file, or start Claude Code with `--setting-sources project,local` to skip user settings.

## Set every model Claude Code uses
<a name="coding-tools-claude-code-models"></a>

Claude Code doesn't send every request on the model you pick in the interface. It runs background work — conversation titles, file summaries, and subagent turns — on its own default models, and its built-in defaults are bare Anthropic model names that Amazon Bedrock doesn't serve. Set all four variables, so no request falls back to a name Amazon Bedrock rejects:
+ `ANTHROPIC_MODEL` — the main model for your turns.
+ `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, and `ANTHROPIC_DEFAULT_HAIKU_MODEL` — the models Claude Code substitutes when it asks for a tier by name.

You can also set `CLAUDE_CODE_SUBAGENT_MODEL` to send subagent turns to a cheaper model than your main one.

The example values above begin with `us.`, which denotes a cross-Region inference profile. A profile spreads requests across several Regions, which reduces throttling during long agent sessions. See [Route model inference requests across AWS Regions with cross-Region inference](cross-region-inference.md).

## Use a model that isn't a Claude model
<a name="coding-tools-claude-code-other-models"></a>

Bedrock mode speaks the Anthropic Messages API, so it only works with Claude models. To drive a different Amazon Bedrock model from Claude Code, run a local proxy that translates Messages API requests into calls on an OpenAI-compatible Amazon Bedrock API, point Claude Code at the proxy with `ANTHROPIC_BASE_URL`, and leave `CLAUDE_CODE_USE_BEDROCK` unset.

For a worked example of that setup, including the proxy configuration and a launcher script, see [Use Amazon Ergo-1.0 with coding tools](model-card-amazon-ergo-1-0-coding-tools.md).