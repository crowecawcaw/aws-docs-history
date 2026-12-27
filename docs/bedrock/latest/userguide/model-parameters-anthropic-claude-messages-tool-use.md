

# Anthropic Claude tool use

**Warning**  
Several functions below are offered in beta as indicated. These features are made available to you as a "Beta Service" as defined in the AWS Service Terms. It is subject to your Agreement with AWS and the AWS Service Terms, and the applicable model EULA.

With Anthropic Claude models, you can specify a tool that the model can use to answer a message. For example, you could specify a tool that gets the most popular song on a radio station. If the user passes the message *What's the most popular song on WZPZ?*, the model determines that the tool you specified can help answer the question. In its response, the model requests that you run the tool on its behalf. You then run the tool and pass the tool result to the model, which then generates a response for the original message. For more information, see [Tool use (function calling)](https://docs.anthropic.com/en/docs/tool-use) in the Anthropic Claude documentation.

**Tip**  
We recommend that you use the Responses API or Messages API for integrating tool use into your application. For more information, see [Use a tool to complete an Amazon Bedrock model response](tool-use.md). 

**Important**  
Claude Sonnet 4.5 now preserves intentional formatting in tool call string parameters. Previously, trailing newlines in string parameters were sometimes incorrectly stripped. This fix ensures that tools requiring precise formatting (like text editors) receive parameters exactly as intended. This is a behind-the-scenes improvement with no API changes required. However, tools with string parameters may now receive values with trailing newlines that were previously stripped.

**Note**  
Claude Sonnet 4.5 includes automatic optimizations to improve model performance. These optimizations may add small amounts of tokens to requests, but you are not billed for these system-added tokens.

You specify the tools that you want to make available to a model in the `tools` field. The following example is for a tool that gets the most popular songs on a radio station. 

```json
[
    {
        "name": "top_song",
        "description": "Get the most popular song played on a radio station.",
        "input_schema": {
            "type": "object",
            "properties": {
                "sign": {
                    "type": "string",
                    "description": "The call sign for the radio station for which you want the most popular song. Example calls signs are WZPZ and WKRP."
                }
            },
            "required": [
                "sign"
            ]
        }
    }
]
```

When the model needs a tool to generate a response to a message, it returns information about the requested tool, and the input to the tool, in the message `content` field. It also sets the stop reason for the response to `tool_use`.

```json
{
    "id": "msg_bdrk_01USsY5m3XRUF4FCppHP8KBx",
    "type": "message",
    "role": "assistant",
    "model": "claude-3-sonnet-20240229",
    "stop_sequence": null,
    "usage": {
        "input_tokens": 375,
        "output_tokens": 36
    },
    "content": [
        {
            "type": "tool_use",
            "id": "toolu_bdrk_01SnXQc6YVWD8Dom5jz7KhHy",
            "name": "top_song",
            "input": {
                "sign": "WZPZ"
            }
        }
    ],
    "stop_reason": "tool_use"
}
```

In your code, you call the tool on the tools behalf. You then pass the tool result (`tool_result`) in a user message to the model.

```json
{
    "role": "user",
    "content": [
        {
            "type": "tool_result",
            "tool_use_id": "toolu_bdrk_01SnXQc6YVWD8Dom5jz7KhHy",
            "content": "Elemental Hotel"
        }
    ]
}
```

In its response, the model uses the tool result to generate a response for the original message.

```json
{
    "id": "msg_bdrk_012AaqvTiKuUSc6WadhUkDLP",
    "type": "message",
    "role": "assistant",
    "model": "claude-3-sonnet-20240229",
    "content": [
        {
            "type": "text",
            "text": "According to the tool, the most popular song played on radio station WZPZ is \"Elemental Hotel\"."
        }
    ],
    "stop_reason": "end_turn"
}
```

## Fine-grained tool streaming
<a name="model-parameters-anthropic-claude-messages-fine-grained-tool-streaming"></a>

Fine-grained tool streaming is an Anthropic Claude model capability. With fine-grained tool streaming, Claude developers can stream tool use parameters without buffering or JSON validation, reducing the latency to begin receiving large parameters.

**Note**  
When using fine-grained tool streaming, you may potentially receive invalid or partial JSON inputs. Please make sure to account for these edge cases in your code.

To use this feature, set `eager_input_streaming` to `true` on each user-defined tool that you want to stream this way, and stream the response. The field is optional and applies per tool: a tool that omits it gets standard buffered streaming, in which each parameter value is buffered and validated before it is streamed back.

The following example turns on fine-grained tool streaming for a `make_file` tool:

```json
{
  "anthropic_version": "bedrock-2023-05-31",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Can you write a long poem and make a file called poem.txt?"
    }
  ],
  "tools": [
    {
      "name": "make_file",
      "description": "Write text to a file",
      "eager_input_streaming": true,
      "input_schema": {
        "type": "object",
        "properties": {
          "filename": {
            "type": "string",
            "description": "The filename to write text to"
          },
          "lines_of_text": {
            "type": "array",
            "description": "An array of lines of text to write to the file"
          }
        },
        "required": [
          "filename",
          "lines_of_text"
        ]
      }
    }
  ]
}
```

In this example, fine-grained tool streaming enables Claude to stream the lines of a long poem into the tool call `make_file` without buffering to validate if the `lines_of_text` parameter is valid JSON. This means you can see the parameter stream as it arrives, without having to wait for the entire parameter to buffer and validate.

With fine-grained tool streaming, tool use chunks start streaming faster, and are often longer and contain fewer word breaks. This is due to differences in chunking behavior.

For example, without fine-grained streaming (15s delay):

```
Chunk 1: '{"'
Chunk 2: 'query": "Ty'
Chunk 3: 'peScri'
Chunk 4: 'pt 5.0 5.1 '
Chunk 5: '5.2 5'
Chunk 6: '.3'
Chunk 8: ' new f'
Chunk 9: 'eatur'
...
```

With fine-grained streaming (3s delay):

```
Chunk 1: '{"query": "TypeScript 5.0 5.1 5.2 5.3'
Chunk 2: ' new features comparison'
```

**Note**  
Because fine-grained streaming sends parameters without buffering or JSON validation, there is no guarantee that the resulting stream will complete in a valid JSON string. Particularly, if the stop reason `max_tokens` is reached, the stream may end midway through a parameter and may be incomplete. You will generally have to write specific support to handle when `max_tokens` is reached.

### Legacy fine-grained tool streaming header
<a name="model-parameters-anthropic-claude-messages-fine-grained-tool-streaming-legacy"></a>

Before `eager_input_streaming` was available, you turned this feature on for a whole request by adding `fine-grained-tool-streaming-2025-05-14` to `anthropic_beta`. The per-tool field replaces that header. The header still works, and it enables fine-grained streaming for any tool that leaves `eager_input_streaming` unset, so setting the field to `false` keeps buffered streaming for that tool even when the request carries the header.

**Important**  
You can't combine the header with a bundled client toolset. A request that sends both is rejected, for example with `the fine-grained-tool-streaming-2025-05-14 beta header cannot be combined with a computer_toolset_20260801`. Use `eager_input_streaming` on your user-defined tools instead, which works alongside a toolset. For more information about toolsets, see [Client toolsets](#model-parameters-anthropic-claude-messages-computer-use-toolsets).

Claude Sonnet 4.5 supports the header but not `eager_input_streaming`, which it rejects with `tools.0.custom.eager_input_streaming: Extra inputs are not permitted`. Use the header for that model.

## Computer use
<a name="model-parameters-anthropic-claude-messages-computer-use"></a>

Computer use lets Anthropic Claude models automate graphical user interface (GUI) tasks. The client toolsets (`computer_toolset_20260801` and `browser_toolset_20260801`) are generally available on the newer Claude models and require no beta value. The `computer_20251124` and `computer_20250124` computer tools are in beta and require the matching beta value. For an overview, the Amazon Bedrock-specific request shape, and an end-to-end example, see [Use computer use tools to automate GUI tasks with Amazon Bedrock models](computer-use.md). To find which models support computer use on each endpoint, see the *Capabilities and Features* table in each [Models at a glance](model-cards.md).

To enable computer use on a request, set `anthropic_beta` to a computer-use version and include a tool entry whose `type` matches that version. The valid pairings are:


| Beta header | Computer tool type | 
| --- | --- | 
| computer-use-2025-11-24 | computer\_20251124 | 
| computer-use-2025-01-24 | computer\_20250124 | 

The beta value is required for `computer_*` tool types. A request that includes a `computer_*` tool without the matching `anthropic_beta` value, or with a beta value for a different version (for example, `computer_20251124` with `computer-use-2025-01-24`), returns a `400 invalid_request_error`.

Each tool type works only with a specific subset of models. Submitting a tool type that a model does not support returns a `400 invalid_request_error` with a message such as `'claude-sonnet-4-5-20250929' does not support tool types: computer_20251124`. The `computer_20241022` tool type isn't accepted by any current Claude model. Claude Opus 5.6 and Claude Sonnet 5.6 accept only `computer_toolset_20260801` and `browser_toolset_20260801` for computer use, and return this error for `computer_20251124`. For the tool type that each model accepts, see [Supported models and tool types](computer-use.md#computer-use-model-support).

For the underlying tool protocol, the full action vocabulary, and prompt-engineering guidance, see [Computer use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) in the Anthropic documentation.

### Client toolsets
<a name="model-parameters-anthropic-claude-messages-computer-use-toolsets"></a>

Some Claude models accept two bundled client toolsets as `tools[].type` values. A toolset bundles a related group of client tools under a single type, so you don't have to declare each tool individually. No `anthropic_beta` value is required.


| **Toolset type** | **Description** | 
| --- | --- | 
| computer\_toolset\_20260801 | Bundled computer-use tools for desktop interaction. | 
| browser\_toolset\_20260801 | Bundled browser-automation tools. | 

A toolset entry contains only the `type` field. Don't include a `name`; a toolset entry with a `name` returns a `400 invalid_request_error`, because the names of the tools in a toolset are fixed by the toolset type. In its response, the model calls each tool in the toolset by that tool's own name, for example `screenshot` from `computer_toolset_20260801` or `navigate` from `browser_toolset_20260801`, rather than through a single `computer` tool with an `action` field.

As with individual client tools, the model requests actions but does not run them. You execute each requested action and return a `tool_result`. Submitting a toolset type that a model does not support returns a `400 invalid_request_error`. For the models that accept toolsets, see [Supported models and tool types](computer-use.md#computer-use-model-support).

## Anthropic defined tools
<a name="model-parameters-anthropic-anthropic-defined-tools"></a>

Anthropic provides a set of pre-defined tools that Claude models can use to interact with computers. When specifying an Anthropic-defined tool, the `description` and `tool_schema` fields are not necessary or allowed. The model does not execute these tools automatically; you must run each requested action and return a `tool_result` to Claude. To find which of these tools each model accepts, see the *Capabilities and Features* table in the model's [Models at a glance](model-cards.md); submitting a tool type that a model does not support returns a `400 invalid_request_error`.


| Tool | Notes | 
| --- | --- | 
|  <pre>{ <br />    "type": "computer_20251124", <br />    "name": "computer" <br />}</pre>  | Latest computer-use tool. Use with `"anthropic_beta": ["computer-use-2025-11-24"]`. | 
|  <pre>{ <br />    "type": "computer_20250124", <br />    "name": "computer" <br />}</pre>  | Use with `"anthropic_beta": ["computer-use-2025-01-24"]`. | 
|  <pre>{ <br />    "type": "text_editor_20250728", <br />    "name": "str_replace_based_edit_tool" <br />}</pre>  | Latest text editor tool. No `anthropic_beta` value is required. | 
|  <pre>{ <br />    "type": "text_editor_20250124", <br />    "name": "str_replace_editor" <br />}</pre>  | Earlier text editor tool. The `name` must be `str_replace_editor`. Accepted by older models such as Claude Opus 4.1; newer models, including Claude Sonnet 4.5, reject this type. Use `text_editor_20250728` instead. | 
|  <pre>{ <br />    "type": "text_editor_20241022", <br />    "name": "str_replace_editor" <br />}</pre>  | Legacy. Use with `"anthropic_beta": ["computer-use-2024-10-22"]`. | 
|  <pre>{ <br />    "type": "bash_20250124", <br />    "name": "bash" <br />}</pre>  | No `anthropic_beta` value is required. If you send `bash_20250124` in the same request as a computer tool, include the beta value for that computer tool. Claude Opus 4.1 rejects the `computer-use-2025-11-24` value. | 
|  <pre>{ <br />    "type": "memory_20250818", <br />    "name": "memory" <br />}</pre>  | Memory tool. No `anthropic_beta` value is required. Not accepted by Claude Sonnet 4.5 or Claude Opus 4.1. | 
|  <pre>{ <br />    "type": "bash_20241022", <br />    "name": "bash" <br />}</pre>  | Legacy. Use with `"anthropic_beta": ["computer-use-2024-10-22"]`. | 

The `type` field identifies the tool and its parameters for validation purposes; the `name` field is the tool name exposed to the model.

If you want to prompt the model to use one of these tools, you can explicitly refer the tool by the `name` field. The `name` field must be unique within the tool list; you cannot define a tool with the same `name` as an Anthropic-defined tool in the same API call.

## Automatic tool call clearing (Beta)
<a name="model-parameters-anthropic-claude-automatic-tool-call-clearing"></a>

**Warning**  
Automatic tool call clearing is made available as a "Beta Service" as defined in the AWS Service Terms.

**Note**  
This feature is currently supported on Claude Sonnet 4/4.5, Claude Haiku 4.5, and Claude Opus 4/4.1/4.5.

Automatic tool call clearing is an Anthropic Claude model capability (in beta). With this feature, Claude can automatically clear old tool use results as you approach token limits, allowing for more efficient context management in multi-turn tool use scenarios. To use tool use clearing, you need to add `context-management-2025-06-27` to the list of beta headers on the anthropic\_beta request parameter. You will also need to specify the use of `clear_tool_uses_20250919` and choose from the following configuration options.

These are the available controls for the `clear_tool_uses_20250919` context management strategy. All are optional or have defaults:


| **Configuration Option** | **Description** | 
| --- | --- | 
| `trigger`<br />default: 100,000 input tokens | Defines when the context editing strategy activates. Once the prompt exceeds this threshold, clearing will begin. You can specify this value in either input\_tokens or tool\_uses. | 
| `keep`<br />default: 3 tool uses | Defines how many recent tool use/result pairs to keep after clearing occurs. The API removes the oldest tool interactions first, preserving the most recent ones. Helpful when the model needs access to recent tool interactions to continue the conversation effectively. | 
| `clear_at_least` (optional) | Ensures a minimum number of tokens are cleared each time the strategy activates. If the API can't clear at least the specified amount, the strategy will not be applied. This is useful for determining whether context clearing is worth breaking your prompt cache for. | 
| `exclude_tools` (optional) | List of tool names whose tool uses and results should never be cleared. Useful for preserving important context. | 
| `clear_tool_inputs` (optional, default False) | Controls whether the tool call parameters are cleared along with the tool results. By default, only the tool results are cleared while keeping Claude's original tool calls visible, so Claude can see what operations were performed even after the results are removed. | 

**Note**  
Tool clearing will invalidate your cache if your prefixes contain your tools.

**Important**  
The Anthropic `web_search_20250305` server tool is not supported on Amazon Bedrock.

------
#### [ Request ]

```python
from anthropic import Anthropic
from aws_bedrock_token_generator import provide_token

token = provide_token(region="us-east-1")

client = Anthropic(
    base_url="https://bedrock-runtime.us-east-1.amazonaws.com/anthropic",
    api_key=token,
)

response = client.beta.messages.create(
    betas=["context-management-2025-06-27"],
    model="global.anthropic.claude-sonnet-4-20250514-v1:0",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Create a simple command line calculator app using Python"
       }
    ],
    tools=[
        {
            "type": "text_editor_20250728",
            "name": "str_replace_based_edit_tool",
            "max_characters": 10000
        }
    ],
    extra_body={
        "context_management": {
            "edits": [
                {
                    "type": "clear_tool_uses_20250919",
                # The below parameters are OPTIONAL:
                    # Trigger clearing when threshold is exceeded
                    "trigger": {
                        "type": "input_tokens",
                        "value": 30000
                    },
                    # Number of tool uses to keep after clearing
                    "keep": {
                        "type": "tool_uses",
                        "value": 3
                    },
                    # Optional: Clear at least this many tokens
                    "clear_at_least": {
                        "type": "input_tokens",
                        "value": 5000
                    },
                    # Exclude these tools uses from being cleared
                    "exclude_tools": ["str_replace_based_edit_tool"]
                }
            ]
       }
    }
 )
```

------
#### [ Response ]

```json
{
    "id": "msg_123",
    "type": "message",
    "role": "assistant",
    "content": [
        {
            "type": "tool_use",
            "id": "toolu_456",
            "name": "data_analyzer",
            "input": {
                "data": "sample data"
            }
        }
    ],
    "context_management": {
        "applied_edits": [
            {
                "type": "clear_tool_uses_20250919",
                "cleared_tool_uses": 8,  # Number of tool use/result pairs that were cleared
                "cleared_input_tokens": 50000  # Total number of input tokens removed from the prompt
            }
        ]
    }
    "stop_reason": "tool_use",
    "usage": {
        "input_tokens": 150,
        "output_tokens": 50
    }
}
```

------
#### [ Streaming Response ]

```json
data: {"type": "message_start", "message": {"id": "msg_123", "type": "message", "role": "assistant"}}

data: {"type": "content_block_start", "index": 0, "content_block": {"type": "tool_use", "id": "toolu_456", "name": "data_analyzer", "input": {}}}

data: {"type": "content_block_delta", "index": 0, "delta": {"type": "input_json_delta", "partial_json": "{\"data\": \"sample"}}

data: {"type": "content_block_delta", "index": 0, "delta": {"type": "input_json_delta", "partial_json": " data\"}"}}

data: {"type": "content_block_stop", "index": 0}

data: {"type": "message_delta", "delta": {"stop_reason": "tool_use"}}

data: {"type": "message_stop"}

{
  "type": "message_delta",
  "delta": {
    "stop_reason": "end_turn",
    "stop_sequence": null,
  },
  "usage": {
    "output_tokens": 1024
  },
  "context_management": {
    "applied_edits": [...],
  }
}
```

------

**Differences on Claude Opus 5.6 and Claude Sonnet 5.6**
+ With an `input_tokens` trigger, the API counts the tokens of tool results, including images, instead of estimating them. As a result, these models can clear different tool results than earlier models, and `cleared_input_tokens` can differ. Adding later messages doesn't bring a cleared tool result back. Changing the clearing settings or earlier messages can. The `tool_uses` trigger is unchanged.
+ The model isn't warned shortly before tool results are cleared, as it is on earlier models.

**Note**  
Bedrock does not currently support `clear_tool_uses_20250919` context management on the CountTokens API.

## Memory Tool (Beta)
<a name="model-parameters-anthropic-claude-memory-tool"></a>

**Warning**  
Memory Tool is made available as a "Beta Service" as defined in the AWS Service Terms.

Claude Sonnet 4.5 includes a new memory tool. This tool provides you a way to manage memory across conversations. With this feature, you can allow Claude to retrieve information outside the context window by providing access to a local directory. This feature is available in beta. To use this feature, you must include `context-management-2025-06-27` in the `anthropic_beta` parameter.

Tool definition:

```json
{
  "type": "memory_20250818",
  "name": "memory"
}
```

Example Request:

```json
{
    "max_tokens": 2048,
    "anthropic_version": "bedrock-2023-05-31",
    "anthropic_beta": ["context-management-2025-06-27"],
    "tools": [{
        "type": "memory_20250818",
        "name": "memory"
    }],
    "messages": [
        {
            "role": "user",
            "content": [{"type": "text", "text": "Remember that my favorite color is blue and I work at Amazon?"}]
        }
    ]
}
```

Example Response:

```json
{
    "id": "msg_vrtx_014mQ5ficCRB6PEa5k5sKqHd",
    "type": "message",
    "role": "assistant",
    "model": "claude-sonnet-4-20250514",
    "content": [
        {
            "type": "text",
            "text": "I'll start by checking your memory directory and then record this important information about you."
        },
        {
            "type": "tool_use",
            "id": "toolu_vrtx_01EU1UrCDigyPMRntr3VYvUB",
            "name": "memory",
            "input": {
                "command": "view",
                "path": "/memories"
            }
        }
    ],
    "stop_reason": "tool_use",
    "stop_sequence": null,
    "usage": {
        "input_tokens": 1403,
        "cache_creation_input_tokens": 0,
        "cache_read_input_tokens": 0,
        "output_tokens": 87
    },
    "context_management": {
        "applied_edits": []
    }
}
```

## Cost considerations for tool use
<a name="model-parameters-anthropic-claude-tool-use-cost"></a>

Tool use requests are priced based on the following factors:

1. The total number of input tokens sent to the model (including in the tools parameter).

1. The number of output tokens generated.

Tools are priced the same as all other Claude API requests, but do include additional tokens per request. The additional tokens from tool use come from the following:
+ The `tools` parameter in the API requests. For example, tool names, descriptions, and schemas.
+ Any `tool_use` content blocks in API requests and responses.
+ Any `tool_result` content blocks in API requests.

When you use tools, the Anthropic models automatically include a special system prompt that enables tool use. The number of tool use tokens required for each model is listed in the following table. This table excludes the additional tokens described previously. Note that this table assumes at least one tool is provided. If no tools are provided, then a tool choice of none uses 0 additional system prompt tokens.


| Model | Tool choice | Tool use system prompt token count | 
| --- | --- | --- | 
| Claude Opus 4.5<br />Claude Opus 4.1<br />Claude Opus 4<br />Claude Sonnet 4.5<br />Claude Haiku 4.5<br />Claude Sonnet 4<br />Claude 3.7 Sonnet<br />Claude 3.5 Sonnet v2 | auto or none | 346 | 
| Claude Opus 4.5<br />Claude Opus 4.1<br />Claude Opus 4<br />Claude Sonnet 4.5<br />Claude Haiku 4.5<br />Claude Sonnet 4<br />Claude 3.7 Sonnet<br />Claude 3.5 Sonnet v2 | any or tool | 313 | 
| Claude 3.5 Sonnet | auto or none | 294 | 
| Claude 3.5 Sonnet | any or tool | 261 | 
| Claude 3 Opus | auto or none | 530 | 
| Claude 3 Opus | any or tool | 281 | 
| Claude 3 Sonnet | auto or none | 159 | 
| Claude 3 Sonnet | any or tool | 235 | 
| Claude 3 Haiku | auto or none | 264 | 
| Claude 3 Haiku | any or tool | 340 | 

## Tool search tool
<a name="model-parameters-anthropic-claude-tool-search-tool"></a>

With tool search, Claude can work with hundreds or even thousands of tools without loading all of their definitions into the context window upfront. You mark tools with `defer_loading: true`, and Claude searches your tool catalog (tool names, descriptions, argument names, and argument descriptions) and loads only the tools it needs.

Tool search is generally available. No `anthropic_beta` value is required. Requests that still include the earlier `tool-search-tool-2025-10-19` beta value continue to work. Tool search is available through the [InvokeModel](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) and [InvokeModelWithResponseStream](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithResponseStream.html) APIs and the `bedrock-mantle` endpoint. It is not available through the [Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) API. To find which models support tool search, see the *Capabilities and Features* table in each [Models at a glance](model-cards.md). Claude Opus 4.1 and earlier models don't support tool search and return a `400` error.

The following table describes the two tool search variants.


| Tool type | Tool name | How Claude searches | 
| --- | --- | --- | 
| `tool_search_tool_regex_20251119` | `tool_search_tool_regex` | Claude writes a case-insensitive Python regular expression, sent in the `pattern` field. | 
| `tool_search_tool_bm25_20251119` | `tool_search_tool_bm25` | Claude writes a natural language query, sent in the `query` field. | 

**Note**  
The undated tool types `tool_search_tool_regex` and `tool_search_tool_bm25` are still accepted. Use the dated types in new code.

When you use tool search, follow these rules:
+ Send the full definition of every tool in the `tools` array on every request, including deferred tools. Amazon Bedrock needs the definitions to run the search and to expand the tools that Claude finds.
+ Don't set `defer_loading: true` on the tool search tool. At least one tool must be non-deferred, and you can defer up to 10,000 tools in each request. Keep your three to five most frequently used tools non-deferred so that Claude can call them without searching first.
+ A tool with `defer_loading: true` can't also have `cache_control`. To cache your tool definitions, put the cache checkpoint on a non-deferred tool.

Request example:

```json
{
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 4096,
    "tools": [{
            "type": "tool_search_tool_regex_20251119",
            "name": "tool_search_tool_regex"
        },
        {
            "name": "get_weather",
            "description": "Get current weather for a location",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string"
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"]
                    }
                },
                "required": ["location"]
            },
            "defer_loading": true
        },
        {
            "name": "search_files",
            "description": "Search through files in the workspace",
            "input_schema": {
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string"
                    },
                    "file_types": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    }
                },
                "required": ["query"]
            },
            "defer_loading": true
        }
    ],
    "messages": [{
        "role": "user",
        "content": "What's the weather in Seattle?"
    }]
}
```

Response example:

```json
{
    "role": "assistant",
    "content": [{
            "type": "text",
            "text": "I'll search for a tool that can get the weather."
        },
        {
            "type": "server_tool_use",
            "id": "srvtoolu_bdrk_01ABC123",
            "name": "tool_search_tool_regex",
            "input": {
                "pattern": "weather|forecast"
            }
        },
        {
            "type": "tool_search_tool_result",
            "tool_use_id": "srvtoolu_bdrk_01ABC123",
            "content": {
                "type": "tool_search_tool_search_result",
                "tool_references": [{
                    "type": "tool_reference",
                    "tool_name": "get_weather"
                }]
            }
        },
        {
            "type": "tool_use",
            "id": "toolu_bdrk_01XYZ789",
            "name": "get_weather",
            "input": {
                "location": "Seattle, WA"
            }
        }
    ],
    "stop_reason": "tool_use"
}
```

In the response, `server_tool_use` is Claude's call to the tool search tool, which Amazon Bedrock runs for you. `tool_search_tool_result` contains the matching tools as `tool_reference` blocks, which Amazon Bedrock expands into full tool definitions for Claude. `tool_use` is Claude's call to a tool that it found. You run that tool and return a `tool_result` as in standard tool use.

On the next request, send the assistant content back unchanged, including the `server_tool_use` and `tool_search_tool_result` blocks, and send the same `tools` array. Don't return a `tool_result` for the `srvtoolu_` ID. Amazon Bedrock rejects the request. Claude can call tools that it found in earlier turns without searching again.

Streaming example ([InvokeModelWithResponseStream](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithResponseStream.html)):

```json
# The server_tool_use block starts, and the search input streams as input_json_delta events
{
    "type": "content_block_start",
    "index": 0,
    "content_block": {
        "type": "server_tool_use",
        "id": "srvtoolu_bdrk_01ABC123",
        "name": "tool_search_tool_regex",
        "input": {}
    }
}
{
    "type": "content_block_delta",
    "index": 0,
    "delta": {
        "type": "input_json_delta",
        "partial_json": "{\"pattern\": \"weather|forecast\"}"
    }
}
{
    "type": "content_block_stop",
    "index": 0
}

# The search result arrives complete in a single content_block_start event
{
    "type": "content_block_start",
    "index": 1,
    "content_block": {
        "type": "tool_search_tool_result",
        "tool_use_id": "srvtoolu_bdrk_01ABC123",
        "content": {
            "type": "tool_search_tool_search_result",
            "tool_references": [{
                "type": "tool_reference",
                "tool_name": "get_weather"
            }]
        }
    }
}
{
    "type": "content_block_stop",
    "index": 1
}

# Claude then calls the discovered tool in a tool_use block
```

**Tip**  
If Claude answers without searching, add a sentence to your system prompt that describes the tool categories it can search for. For example: `You can search for tools to get weather data and search workspace files.`

**Custom tool search tools**  
You can implement your own tool search (for example, using embeddings or semantic search) by defining a regular tool that returns `tool_reference` blocks. Leave your search tool non-deferred, and set `defer_loading: true` on the tools that it can find. When Claude calls your search tool, return a standard `tool_result` whose `content` contains a `tool_reference` block for each tool to load. Each `tool_name` must match a tool defined in the request. Amazon Bedrock expands the references into full tool definitions, and Claude can then call those tools.

Request example with a custom tool search tool:

```json
{
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 4096,
    "tools": [{
            "name": "semantic_tool_search",
            "description": "Search for available tools using semantic similarity. Returns the most relevant tools for the given query.",
            "input_schema": {
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string",
                        "description": "Natural language description of what kind of tool is needed"
                    },
                    "top_k": {
                        "type": "integer",
                        "description": "Number of tools to return (default: 5)"
                    }
                },
                "required": ["query"]
            }
        },
        {
            "name": "get_weather",
            "description": "Get current weather for a location",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string"
                    }
                },
                "required": ["location"]
            },
            "defer_loading": true
        },
        {
            "name": "search_flights",
            "description": "Search for available flights between locations",
            "input_schema": {
                "type": "object",
                "properties": {
                    "origin": {
                        "type": "string"
                    },
                    "destination": {
                        "type": "string"
                    },
                    "date": {
                        "type": "string"
                    }
                },
                "required": ["origin", "destination", "date"]
            },
            "defer_loading": true
        }
    ],
    "messages": [{
        "role": "user",
        "content": "What's the weather forecast in Seattle?"
    }]
}
```

Claude calls your search tool:

```json
{
    "role": "assistant",
    "content": [{
        "type": "tool_use",
        "id": "toolu_bdrk_01ABC123",
        "name": "semantic_tool_search",
        "input": {
            "query": "weather forecast"
        }
    }],
    "stop_reason": "tool_use"
}
```

You run the search and return the matching tools as `tool_reference` blocks in a standard `tool_result`:

```json
{
    "role": "user",
    "content": [{
        "type": "tool_result",
        "tool_use_id": "toolu_bdrk_01ABC123",
        "content": [{
            "type": "tool_reference",
            "tool_name": "get_weather"
        }]
    }]
}
```

Claude then calls the tool that you returned:

```json
{
    "role": "assistant",
    "content": [{
        "type": "tool_use",
        "id": "toolu_bdrk_01DEF456",
        "name": "get_weather",
        "input": {
            "location": "Seattle"
        }
    }],
    "stop_reason": "tool_use"
}
```

**Note**  
The `tool_search_tool_result` block is only for the built-in tool search tools. If you send it as the result of a custom search tool, the request is rejected.

The following list describes requests that return a `400` `ValidationException` error, and the error message for each.

Every tool, including the tool search tool, has `defer_loading: true`  
`At least one tool must have defer_loading=false. All tools cannot be deferred.`

More than 10,000 tools have `defer_loading: true`  
`No more than 10,000 tools can have defer_loading=true. Found {{count}} deferred tools.`

A `tool_reference` names a tool that isn't defined in the request  
`Tool reference '{{name}}' not found in available tools`

A deferred tool also has `cache_control`  
`Tool '{{name}}' cannot have both defer_loading=true and cache_control set.`

The model doesn't support tool search  
`Input tag 'tool_search_tool_regex_20251119' found using 'type' does not match any of the expected tags`

For more information, see [Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) on the Claude Developer Platform website.

## Tool use examples (beta)
<a name="model-parameters-anthropic-claude-tool-use-examples"></a>

Claude Opus 4.5 supports user-provided examples in tool definitions to increase Claude's tool use performance. You can provide examples as full function calls, formatted exactly as real LLM outputs would be, without needing translation into another format. To use this feature, you must include `tool-examples-2025-10-29` in the `anthropic_beta` parameter.

Tool definition example:

```json
{
    "name": "get_weather",
    "description": "Get the current weather in a given location",
    "input_schema": {
        "type": "object",
        "properties": {
            "location": {
                "type": "string",
                "description": "The city and state, e.g. San Francisco, CA"
            },
            "unit": {
                "type": "string",
                "enum": ["celsius", "fahrenheit"],
                "description": "Temperature unit"
            }
        },
        "required": ["location"]
    },
    "input_examples": [{
            "location": "San Francisco, CA",
            "unit": "fahrenheit"
        },
        {
            "location": "Tokyo, Japan",
            "unit": "celsius"
        },
        {
            "location": "New York, NY"
        }
    ]
}
```

**Validation rules**
+ Schema conformance: Each example in `input_examples` must be valid according to the tool's `input_schema`.
  + Required fields must be present in at least one example.
  + Field types must match the schema.
  + Enum values must be from the allowed set.
  + If validation fails, return a 400 error with details about which example failed validation.
+ Array requirements: `input_examples` must be an array (can be empty).
  + Empty array `[]` is valid and equivalent to omitting the field.
  + Single example must still be wrapped in an array: `[{...}]`
  + Length limit: start with a limit of 20 examples per tool definition.

Error examples:

```json
// Invalid: Example doesn't match schema (missing required field)
{
    "type": "invalid_request_error",
    "message": "tools.0.custom: Example at index 0 is invalid: \"location\" is a required property. Each example must match the tool's input_schema."
}

// Invalid: Example has wrong type for field
{
    "type": "invalid_request_error",
    "message": "tools.0.custom: Example at index 1 is invalid: \"cheap\" is not of type \"number\". Each example must match the tool's input_schema."
}

// Invalid: input_examples on server-side tool
{
    "type": "invalid_request_error",
    "message": "input_examples is not supported for server-side tool"
}
```

## Mid-conversation tool changes (Beta)
<a name="model-parameters-anthropic-claude-mid-conversation-tool-changes"></a>

**Note**  
By-reference tool changes (the `tool_reference` and MCP variants described in the following section) require the beta flag `mid-conversation-tool-changes-2026-07-01` in `anthropic_beta`. By-value tool definitions (see [Inline tool definitions (Beta)](#model-parameters-anthropic-claude-mid-conversation-tool-changes-inline-definitions)) additionally require `inline-tools-2026-09-15`. Sending `inline-tools-2026-09-15` also enables the by-reference blocks, so it can be sent alone or alongside `mid-conversation-tool-changes-2026-07-01`.  
Tool changes are supported on Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.5, Claude Sonnet 5.5, Claude Mythos 5.1, Claude Fable 5.1, Claude Opus 5, Claude Mythos 5, Claude Fable 5, and Claude Opus 4.8.  
Claude Sonnet 5, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 4.6, and the Claude 4.5 models return a `400`.

Supported models add and remove tools mid-conversation through `tool_addition` and `tool_removal` content blocks on `role: "system"` messages, instead of re-sending the full top-level `tools` array (which would invalidate the prompt cache).

### Request shape
<a name="model-parameters-anthropic-claude-mid-conversation-tool-changes-request"></a>

`tool_addition` and `tool_removal` blocks appear in the `content` array of a `role: "system"` message, alongside optional `text` blocks. Each block references **one** tool through its `tool` field. Multiple blocks are allowed and are processed in content order.

```json
{
  "role": "system",
  "content": [
    {"type": "tool_removal", "tool": {"type": "tool_reference", "name": "get_weather"}},
    {"type": "tool_addition", "tool": {"type": "tool_reference", "name": "search_docs"}},
    {"type": "text", "text": "Tool set updated for phase 2."}
  ]
}
```

Both block types support `cache_control` for prompt caching.

### Inline tool definitions (Beta)
<a name="model-parameters-anthropic-claude-mid-conversation-tool-changes-inline-definitions"></a>

Instead of a `tool_reference`, a `tool_addition` block in a `role: "system"` message can carry the tool itself as `{"type": "tool_definition", "definition": {…}}` — the same object a `tools[]` entry holds. The tool is available from that position onward, exactly as if it had been declared in `tools[]`, and the model's `tool_use` is parsed against the definition's `input_schema`. Later turns carry only the definition in history, so adding a tool never invalidates the cached prefix or earlier thinking.

**Note**  
Claude Haiku 5.5 supports inline tool definitions (`inline-tools-2026-09-15`), but does not support by-reference mid-conversation tool changes.

The following request declares one tool (`get_time`) in `tools[]`, then adds a second tool (`convert_length`) by value through a `tool_addition` block on a `role: "system"` message, and asks the model to use it:

```json
{
  "anthropic_version": "bedrock-2023-05-31",
  "max_tokens": 1024,
  "anthropic_beta": ["inline-tools-2026-09-15"],
  "tools": [
    {
      "name": "get_time",
      "description": "Get the current time in a given time zone.",
      "input_schema": {
        "type": "object",
        "properties": {
          "timezone": {"type": "string"}
        },
        "required": ["timezone"]
      }
    }
  ],
  "messages": [
    {
      "role": "user",
      "content": "What time is it in Tokyo?"
    },
    {
      "role": "assistant",
      "content": [
        {
          "type": "tool_use",
          "id": "toolu_bdrk_01aBcDget_time",
          "name": "get_time",
          "input": {"timezone": "Asia/Tokyo"}
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_bdrk_01aBcDget_time",
          "content": "2026-09-19T14:30:00+09:00"
        }
      ]
    },
    {
      "role": "system",
      "content": [
        {
          "type": "tool_addition",
          "tool": {
            "type": "tool_definition",
            "definition": {
              "name": "convert_length",
              "description": "Convert meters to feet.",
              "input_schema": {
                "type": "object",
                "properties": {
                  "meters": {"type": "integer"}
                },
                "required": ["meters"]
              }
            }
          }
        }
      ]
    },
    {
      "role": "assistant",
      "content": "I can convert lengths now."
    },
    {
      "role": "user",
      "content": "Convert 5 meters to feet."
    }
  ]
}
```

**Semantics**
+ An equal re-definition of the same name is a no-op, so idempotent retries are safe.
+ A different definition of the same name replaces the earlier one from that position onward.
+ `tool_removal.tool` is always a reference, never a `tool_definition`.
+ `computer_*` tools and the `computer_toolset_*` and `browser_toolset_*` toolsets cannot be defined by value; declare them in `tools[]` and reference them.
+ MCP references and `mcp_toolset` definitions are not available on this platform.
+ `cache_control` can sit on the block **or** inside `definition`, but not both. It is one prompt-cache breakpoint after the rendered definition, and is not allowed with `defer_loading: true`.

**Limits**
+ 10,000 deferred tools.
+ 10,000 tools defined after the first user message.
+ 4,194,304 bytes of definitions.
+ 4,194,304 bytes of rendered tool text in messages.

Under `inline-tools-2026-09-15`, these limits replace the 512 `tool_addition` cap described in [Semantics](#model-parameters-anthropic-claude-mid-conversation-tool-changes-semantics).


| **Condition** | **Error (400 invalid\_request\_error)** | 
| --- | --- | 
| tool\_definition sent without inline-tools-2026-09-15 | ...tool\_addition.tool: Input tag 'tool\_definition' found using 'type' does not match any of the expected tags ... | 
| Tool definitions disabled on the platform | tool definitions in tool\_addition are not available on this platform | 
| Model does not support tool changes | tool\_addition/tool\_removal is not supported on this model / ...requires a model that supports mid-conversation system content; this model does not | 
| A definition that would be invalid in tools[] | Fails with the same message it would produce in tools[], reported at the block's path | 

### Tool reference variants
<a name="model-parameters-anthropic-claude-mid-conversation-tool-changes-references"></a>

The `tool` field is a discriminated union on `type`:


| **type** | **Fields** | **Refers to** | **Additional beta required** | 
| --- | --- | --- | --- | 
| tool\_reference | name (string, pattern ^[a-zA-Z0-9\_-]{1,128}$) | A tool declared directly in top-level tools[] | — | 
| mcp\_tool\_reference | server\_name, name | A single MCP tool | An mcp-client-\* beta | 
| mcp\_toolset\_reference | server\_name | Every tool in the named MCP server's toolset | An mcp-client-\* beta | 
| tool\_definition | definition — any entry valid in this platform's tools[] (custom, bash\_\*, text\_editor\_\*, memory\_\*, tool\_search\_tool\_\*) | The tool defined in place, available from that position onward | inline-tools-2026-09-15 (a dated tool type inside the definition needs its own beta, as in tools[]) | 

`tool_reference` does **not** accept the composed `{server}_{name}` form assigned to MCP-resolved tools; use one of the MCP variants for those.

### Semantics
<a name="model-parameters-anthropic-claude-mid-conversation-tool-changes-semantics"></a>
+ The available-tool set starts as everything in `tools[]` (after MCP resolution). Each `tool_removal` subtracts the referenced tool(s); each `tool_addition` re-adds them. A tool removed and later re-added is available at the end.
+ `tool_removal` renders a brief in-context notice so the model stops planning around the removed tool.
+ Mid-conversation tool changes do **not** trigger constrained decoding; `tool_choice` remains the only control for that.
+ Maximum 512 `tool_addition` blocks per request. Under `inline-tools-2026-09-15`, this 512-addition cap is replaced by the limits described in [Inline tool definitions (Beta)](#model-parameters-anthropic-claude-mid-conversation-tool-changes-inline-definitions).

### Error responses (400 invalid\_request\_error)
<a name="model-parameters-anthropic-claude-mid-conversation-tool-changes-errors"></a>


| **Condition** | **Error** | 
| --- | --- | 
| Beta flag missing | Block type rejected as an unknown discriminator | 
| Block outside role: "system" | 'tool\_addition'/'tool\_removal' blocks are only permitted within role: "system" messages | 
| tool\_reference.name not in tools[], or names an MCP-resolved tool | tool\_addition/tool\_removal references unknown tool '<name>' | 
| MCP variant with undeclared server\_name | tool\_addition/tool\_removal references unknown server '<name>' | 
| MCP variant where server has tool\_configuration.enabled: false | tool\_addition/tool\_removal references disabled server '<name>' | 
| mcp\_tool\_reference in a tool\_addition where server has no such tool | Error listing all unresolved tool names for that server | 

**Note**  
`mcp_tool_reference` in a `tool_removal` is lenient — if the server has since dropped that tool, the removal is a no-op (so historical conversations remain replayable).

## Forced tool use
<a name="model-parameters-anthropic-claude-forced-tool-use"></a>

Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.1, and Claude Mythos 5.1 do not support forced tool use. A request that sets `tool_choice` to `{"type": "any"}` or `{"type": "tool", "name": "..."}` returns a `400 invalid_request_error`:

```
tool_choice: type "tool" and "any" are not supported for this model.
```

This applies to the `InvokeModel`, `InvokeModelWithResponseStream`, and `CountTokens` operations. The default `tool_choice` values `{"type": "auto"}` and `{"type": "none"}` are unaffected and work as before. In the Converse API, the equivalent `toolChoice` settings (`tool` and `any`) surface the same error.