

# Connect agentic coding tools and clients to Amazon Bedrock

Agentic coding tools run in your terminal or editor, read and edit files in your project, and call a model on every turn. Most of them can send those model calls to the `bedrock-runtime` endpoint instead of the vendor's own API. The tool then runs against models in your AWS account, under your IAM permissions, and the usage appears on your AWS bill.

Each tool speaks one API surface, and that choice decides which endpoint path and which credential it needs.


| **Tool** | **API it calls** | **Where you configure it** | **Credential** | 
| --- | --- | --- | --- | 
| [Claude Code](coding-tools-claude-code.md) | Amazon Bedrock Runtime, in Bedrock mode | settings.json or environment variables | AWS credentials | 
| [Codex](coding-tools-codex.md) | [Responses API](inference-responses-api.md#bedrock-mantle-responses) | \~/.codex/config.toml | Amazon Bedrock API key | 
| [OpenCode](coding-tools-opencode.md) | [Chat Completions API](inference-chat-completions.md) | opencode.json | Amazon Bedrock API key | 

Claude Code is the exception in the table: its Bedrock mode calls the Amazon Bedrock Runtime API directly and signs requests with your AWS credentials, so it needs no API key. Codex and OpenCode are built for OpenAI-shaped APIs, so they use the OpenAI-compatible paths under `/openai/v1` and authenticate with a Amazon Bedrock API key. To create a key, see [Amazon Bedrock API keys](api-keys.md).

Any other client that can target an OpenAI-compatible or Anthropic-compatible base URL can be configured the same way. Use the Codex page as the template for a Responses API client, and the OpenCode page as the template for a Chat Completions client.

**Note**  
These pages configure tools against the `bedrock-runtime` endpoint directly, which means each developer's own IAM identity or API key governs access. To put central controls in front of the same tools — model allowlists, spend limits, and shared authentication — point them at a gateway instead, as described in [Send requests through a gateway](gateway-send-requests.md). The settings differ between the two paths, so follow one or the other rather than combining them.

**Topics**
+ [Use Claude Code with Amazon Bedrock](coding-tools-claude-code.md)
+ [Use Codex with Amazon Bedrock](coding-tools-codex.md)
+ [Use OpenCode with Amazon Bedrock](coding-tools-opencode.md)