

# Optimize system prompts and tools

With a structured `promptTemplate`, you can optimize the system prompt and the tool descriptions of an application that sends conversations to a model. A structured template is a JSON object in the request format of the Converse API or the Responses API.

The optimizer can change the following parts of a structured template:
+ The text of the system prompt (`system` in a Converse template, `instructions` in a Responses template)
+ The description of each tool
+ The description of each tool parameter, including nested parameters

If the system prompt, a tool description, or a parameter description has no text yet, the optimizer can add it.

The optimizer does not change the conversations in your samples, tool names, the parameter names and types, the tool choice, or other fields of the template. It does not remove the description of a tool. The optimized template is in the same format as your input template.

You can use `<advpo:optimize>` and `<advpo:exclude>` tags in the system prompt and in tool and parameter descriptions. For more information, see [Selective optimization](advanced-prompt-optimization-selective.md). Prompt shortening and all evaluation methods are also available for structured templates.

## How the service evaluates a sample
<a name="advanced-prompt-optimization-structured-how"></a>

For each evaluationSample, the service sends the template and the conversation of the evaluationSample to the target model. The model answers the last turn of the conversation, and then your evaluation method will score the answer.
+ For Converse evaluationSamples, the result will be a list of Converse content blocks:

  ```json
  [{"text": "Let me check that order."}, {"toolUse": {"toolUseId": "tooluse_1", "name": "get_order", "input": {"order_id": "#W1001"}}}]
  ```
+ For Responses evaluationSamples, the result will be a list of Responses output items:

  ```json
  [{"type": "message", "role": "assistant", "content": [{"type": "output_text", "text": "Let me check that order."}]}, {"type": "function_call", "call_id": "call_1", "name": "get_order", "arguments": "{\"order_id\": \"#W1001\"}"}]
  ```

## Converse template
<a name="advanced-prompt-optimization-structured-converse"></a>

```json
{
"version": "bedrock-2026-05-14",
"templateId": "string",
"promptTemplate": {
    "system": [{"text": "string"}],
    "toolConfig": {
        "tools": [
            {
                "toolSpec": {
                    "name": "string",
                    "description": "string",
                    "inputSchema": {
                        "json": {
                            "type": "object",
                            "properties": {
                                "parameterName": {"type": "string", "description": "string"}
                            }
                        }
                    }
                }
            }
        ],
        "toolChoice": {"auto": {}}
    }
},
"evaluationSamples": [
    {
        "messages": [
            {"role": "user", "content": [{"text": "string"}]}
        ],
        "referenceResponse": "string"
    }
]
}
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| promptTemplate.system | list of objects | Yes (if there is no toolConfig) | The system prompt, as Converse system content blocks. If you don't have one yet, use an empty list, [], or leave out the field, and the optimizer will add one. | 
| promptTemplate.toolConfig | object | No | The tools that the model can call. Contains tools and an optional toolChoice. | 
| promptTemplate.toolConfig.tools | list of objects | Yes (if toolConfig is present) | Each entry is a toolSpec or a cachePoint. | 
| toolSpec.name | string | Yes | The tool name. The optimizer does not change it. | 
| toolSpec.description | string | No | The tool description. The optimizer can change it, or add one if it is absent. | 
| toolSpec.inputSchema.json | object | Yes | A JSON schema with "type": "object". The optimizer can change or add the description of each parameter. | 
| promptTemplate.toolConfig.toolChoice | object | No | {"auto": {}}, {"any": {}}, or {"tool": {"name": "toolName"}}. | 
| evaluationSamples[].messages | list of objects | Yes | The conversation of the sample, as Converse messages. | 
| evaluationSamples[].referenceResponse | string | No | The expected answer to the last turn. | 

## Responses template
<a name="advanced-prompt-optimization-structured-responses"></a>

```json
{
"version": "bedrock-2026-05-14",
"templateId": "string",
"promptTemplate": {
    "instructions": "string",
    "tools": [
        {
            "type": "function",
            "name": "string",
            "description": "string",
            "parameters": {
                "type": "object",
                "properties": {
                    "parameterName": {"type": "string", "description": "string"}
                }
            }
        }
    ],
    "tool_choice": "auto"
},
"evaluationSamples": [
    {
        "input": [
            {"role": "user", "content": [{"type": "input_text", "text": "string"}]}
        ],
        "referenceResponse": "string"
    }
]
}
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| promptTemplate.instructions | string | Yes (if there are no tools) | The system prompt. If you don't have one yet, use an empty string, "", or leave out the field, and the optimizer will add one. | 
| promptTemplate.tools | list of objects | No | The tools that the model can call. Only function tools ("type": "function") are optimized. Other tool types are returned unchanged. | 
| tools[].name | string | Yes | The function name. The optimizer does not change it. | 
| tools[].description | string | No | The function description. The optimizer can change it, or add one if it is absent. | 
| tools[].parameters | object | No | A JSON schema with "type": "object". The optimizer can change or add the description of each parameter. | 
| promptTemplate.tool\_choice | string or object | No | "auto", "required", "none", or {"type": "function", "name": "toolName"}. | 
| evaluationSamples[].input | list of objects | Yes | The conversation of the sample, as a list of Responses input items. | 
| evaluationSamples[].referenceResponse | string | No | The expected answer to the last turn. | 

## Examples
<a name="advanced-prompt-optimization-structured-examples"></a>

### Example 1: Converse template with tool history, an image, a document, and steering criteria
<a name="advanced-prompt-optimization-structured-ex1"></a>

This example optimizes the system prompt and the tool descriptions of an order-support assistant. The sample contains an earlier tool call and its result.

```json
{
"version": "bedrock-2026-05-14",
"templateId": "converse-order-support",
"promptTemplate": {
    "system": [
        {
            "text": "You are a support agent for Example Corp. Use the tools to look up orders, then answer the customer in two sentences or fewer."
        }
    ],
    "toolConfig": {
        "tools": [
            {
                "toolSpec": {
                    "name": "get_order",
                    "description": "Get the status of an order.",
                    "inputSchema": {
                        "json": {
                            "type": "object",
                            "properties": {
                                "order_id": {
                                    "type": "string",
                                    "description": "The order ID, for example #W1001."
                                }
                            },
                            "required": [
                                "order_id"
                            ]
                        }
                    }
                }
            }
        ],
        "toolChoice": {
            "auto": {}
        }
    }
},
"steeringCriteria": [
    "Apologize for the damage",
    "State the refund amount"
],
"optimizationConfig": {
    "shortenPrompt": true
},
"evaluationSamples": [
    {
        "messages": [
            {
                "role": "user",
                "content": [
                    {
                        "text": "My order arrived damaged. Here is a photo of the box and my receipt. Can I get a refund?"
                    },
                    {
                        "image": {
                            "format": "png",
                            "source": {
                                "s3Location": {
                                    "uri": "s3://amzn-s3-demo-bucket/images/box-photo.png"
                                }
                            }
                        }
                    },
                    {
                        "document": {
                            "format": "pdf",
                            "name": "Receipt",
                            "source": {
                                "s3Location": {
                                    "uri": "s3://amzn-s3-demo-bucket/docs/receipt.pdf"
                                }
                            }
                        }
                    }
                ]
            },
            {
                "role": "assistant",
                "content": [
                    {
                        "toolUse": {
                            "toolUseId": "tooluse_1",
                            "name": "get_order",
                            "input": {
                                "order_id": "#W1001"
                            }
                        }
                    }
                ]
            },
            {
                "role": "user",
                "content": [
                    {
                        "toolResult": {
                            "toolUseId": "tooluse_1",
                            "content": [
                                {
                                    "json": {
                                        "order_id": "#W1001",
                                        "status": "delivered",
                                        "delivered_on": "2026-11-05",
                                        "total": 84.0,
                                        "refund_eligible": true
                                    }
                                }
                            ]
                        }
                    }
                ]
            }
        ],
        "referenceResponse": "I'm sorry your order arrived damaged. Order #W1001 was delivered on 2026-11-05 and is eligible for a full refund of USD $84.00."
    }
]
}
```

### Example 2: Responses template with a developer message and LLM-as-a-judge
<a name="advanced-prompt-optimization-structured-ex2"></a>

This example uses the Responses format.

```json
{
"version": "bedrock-2026-05-14",
"templateId": "responses-order-support",
"promptTemplate": {
    "instructions": "You are a support agent for Example Corp. Use the tools to look up orders, then answer the customer in two sentences or fewer.",
    "tools": [
        {
            "type": "function",
            "name": "get_order",
            "description": "Get the status of an order.",
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {
                        "type": "string",
                        "description": "The order ID, for example #W1001."
                    }
                },
                "required": [
                    "order_id"
                ]
            }
        }
    ],
    "tool_choice": "auto"
},
"customEvaluationMetricLabel": "refundaccuracy",
"customLLMJConfig": {
    "customLLMJPrompt": "Compare the response with the reference answer. Prompt: {{prompt}} Response: {{response}} Reference: {{referenceResponse}} Evaluate how well the response states the order status and the refund amount.",
    "customLLMJModelId": "us.anthropic.claude-sonnet-4-6"
},
"evaluationSamples": [
    {
        "input": [
            {
                "role": "developer",
                "content": [
                    {
                        "type": "input_text",
                        "text": "The customer is a premium member. Offer free return shipping."
                    }
                ]
            },
            {
                "role": "user",
                "content": [
                    {
                        "type": "input_text",
                        "text": "My order #W1001 arrived damaged. Can I get a refund?"
                    }
                ]
            },
            {
                "type": "function_call",
                "call_id": "call_1",
                "name": "get_order",
                "arguments": "{\"order_id\": \"#W1001\"}"
            },
            {
                "type": "function_call_output",
                "call_id": "call_1",
                "output": "{\"order_id\": \"#W1001\", \"status\": \"delivered\", \"total\": 84.0, \"refund_eligible\": true}"
            }
        ],
        "referenceResponse": "I'm sorry your order arrived damaged. Order #W1001 is eligible for a full refund of USD $84.00, and return shipping is free for you as a premium member."
    }
]
}
```

### Example 3: Multi-turn Converse template with selective optimization
<a name="advanced-prompt-optimization-structured-ex3"></a>

This example uses `<advpo:optimize>` tags in the system prompt and in the tool description.

```json
{
"version": "bedrock-2026-05-14",
"templateId": "converse-cancel-selective",
"promptTemplate": {
    "system": [
        {
            "text": "You are a support agent for Example Corp. Never cancel an order that has shipped.\n\n<advpo:optimize>When a customer asks to cancel an order, confirm the order ID, then call cancel_order.</advpo:optimize>"
        }
    ],
    "toolConfig": {
        "tools": [
            {
                "toolSpec": {
                    "name": "cancel_order",
                    "description": "<advpo:optimize>Cancel an order.</advpo:optimize>",
                    "inputSchema": {
                        "json": {
                            "type": "object",
                            "properties": {
                                "order_id": {
                                    "type": "string",
                                    "description": "The order ID, for example #W1001."
                                }
                            },
                            "required": [
                                "order_id"
                            ]
                        }
                    }
                }
            }
        ]
    }
},
"customEvaluationMetricLabel": "toolcallmatch",
"evaluationMetricLambdaArn": "arn:aws:lambda:us-west-2:111122223333:function:tool-call-match",
"evaluationSamples": [
    {
        "messages": [
            {
                "role": "user",
                "content": [
                    {
                        "text": "I want to cancel an order."
                    }
                ]
            },
            {
                "role": "assistant",
                "content": [
                    {
                        "text": "I can help with that. What is the order ID?"
                    }
                ]
            },
            {
                "role": "user",
                "content": [
                    {
                        "text": "It is #W1002."
                    }
                ]
            }
        ],
        "referenceResponse": "[{\"toolUse\": {\"toolUseId\": \"tooluse_1\", \"name\": \"cancel_order\", \"input\": {\"order_id\": \"#W1002\"}}}]"
    }
]
}
```

### Example 4: Converse template with an empty system prompt
<a name="advanced-prompt-optimization-structured-ex4"></a>

This example uses `{"system": []}` to let the optimizer write a system prompt from the samples and the steering criteria.

```json
{
"version": "bedrock-2026-05-14",
"templateId": "converse-write-system-prompt",
"promptTemplate": {
    "system": []
},
"steeringCriteria": [
    "Answer in one sentence",
    "Use a friendly tone"
],
"evaluationSamples": [
    {
        "messages": [
            {
                "role": "user",
                "content": [
                    {
                        "text": "What are your store hours on Sunday?"
                    }
                ]
            }
        ],
        "referenceResponse": "We are open from 10 AM to 6 PM on Sunday."
    },
    {
        "messages": [
            {
                "role": "user",
                "content": [
                    {
                        "text": "Do you sell gift cards?"
                    }
                ]
            },
            {
                "role": "assistant",
                "content": [
                    {
                        "text": "Yes, we sell gift cards in the store and online."
                    }
                ]
            },
            {
                "role": "user",
                "content": [
                    {
                        "text": "Can I use one online?"
                    }
                ]
            }
        ],
        "referenceResponse": "Yes, you can use a gift card for online orders."
    }
]
}
```