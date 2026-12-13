

# Override system behavior

Modifies how specific flow actions behave during test execution. This allows you to mock external dependencies, substitute resources, or simulate specific scenarios without modifying the actual flow.

## InvokeLambdaFunction
<a name="testing-language-actions-override-lambda"></a>

Override Lambda function behavior by substituting with a different function or mocking the response.

### Substitute resource strategy
<a name="testing-language-actions-override-lambda-substitute"></a>

Redirects Lambda invocations to a different function ARN.

#### Parameters
<a name="testing-language-actions-override-lambda-substitute-parameters"></a>
+ Identifier: Unique identifier for the action
+ Type: Must be `OverrideSystemBehavior`
+ Parameters:
  + ActionType: Must be `OverrideSystemBehavior`
  + Behavior: Object defining the behavior to override
    + Type: Must be `FlowAction`
    + Properties:
      + ActionType: Must be `InvokeLambdaFunction`
      + ActionParameters:
        + LambdaFunctionARN: The ARN of the Lambda function to override
      + Strategy: Object defining the override strategy
        + Type: Must be `SubstituteResource`
        + SubstituteArn: ARN of the replacement Lambda function to use
+ Transitions:
  + NextAction: The unique identifier for the next action

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType" : "InvokeLambdaFunction",
                "ActionParameters": { 
                    "LambdaFunctionARN" : "string"
                },
                "Strategy": { 
                    "Type": "SubstituteResource",
                    "SubstituteArn": "string"
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```

#### Mock response strategy - Success
<a name="testing-language-actions-override-lambda-mock-success"></a>

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType" : "InvokeLambdaFunction",
                "ActionParameters": { 
                    "LambdaFunctionARN" : "string"
         
                },
                "Strategy": { 
                    "Type": "MockResponse",
                    "Response": {
                        "Type" : "ExecutionResult", 
                        "ExecutionResult" : {
                            "DelaySeconds" : Number,
                            "LoadedData" : "serialized JSON"
                        }
                    }
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```

#### Mock response strategy - Error
<a name="testing-language-actions-override-lambda-mock-error"></a>

Simulates a Lambda function error without actual invocation.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType" : "InvokeLambdaFunction",
                "ActionParameters": { 
                    "LambdaFunctionARN" : "lambda-arn-to-mock"
                },
                "Strategy": { 
                    "Type": "MockResponse",
                    "Response": {
                        "Type" : "Error", 
                        "Error" : {
                            "DelaySeconds" :  Number,
                            "Value" : "TimeLimitExceeded|NoMatchingError"
                        }
                    }
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```

## CheckHoursOfOperation
<a name="testing-language-actions-override-hours"></a>

Override hours of operation checks to test different time-based scenarios.

### Substitute resource strategy
<a name="testing-language-actions-override-hours-substitute"></a>

Redirects hours of operation checks to a different hours of operation configuration.

#### Parameters
<a name="testing-language-actions-override-hours-substitute-parameters"></a>
+ Identifier - Unique identifier for the action
+ Type - Must be `OverrideSystemBehavior`
+ Parameters:
  + ActionType: Must be `OverrideSystemBehavior`
  + Behavior: Object defining the behavior to override
    + Type: Must be `FlowAction`
    + Properties
      + ActionType: Must be `CheckHoursOfOperation`
      + ActionParameters:
        + HoursOfOperationId: The ID/ARN of the hours of operation to override
      + Strategy:
        + Type: Must be `SubstituteResource`
        + SubstituteArn: ARN of the replacement hours of operation resource
+ Transitions:
  + NextAction: The unique identifier for the next action

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType" : "CheckHoursOfOperation",
                "ActionParameters": { 
                    "HoursOfOperationId" : "string"
                },
                "Strategy": { 
                    "Type": "SubstituteResource",
                    "SubstituteArn": "string"
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```

#### Mock response strategy - Success
<a name="testing-language-actions-override-hours-mock-success"></a>

Returns a predefined hours of operation check result.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "CheckHoursOfOperation",
                "ActionParameters": {
                    "HoursOfOperationId": "string"
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "ExecutionResult",
                        "ExecutionResult": {
                            "Value": "InHours|OutOfHours"
                        }
                    }
                }
            }
        }
    },
    "Transitions": {
        "NextAction": "string"
    }
}
```

#### Mock response strategy - Error
<a name="testing-language-actions-override-hours-mock-error"></a>

Simulates an error during hours of operation check.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "CheckHoursOfOperation",
                "ActionParameters": {
                    "HoursOfOperationId": "arn:aws:connect:us-west-2:489887583805:instance/0b6b36d4-add8-4fc2-bb5b-72b8e4042838/operating-hours/90d61ae9-79b5-4940-91e5-3e38f8383958"
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "Error",
                        "Error": {
                            "Value": "NoMatchingError"
                        }
                    }
                }
            }
        }
    },
    "Transitions": {
        "NextAction": "string"
    }
}
```

## ConnectParticipantWithLexBot
<a name="testing-language-actions-override-lex"></a>

Override Lex bot behaviors to use a different bot for testing or mock responses.

### Substitute resource strategy
<a name="testing-language-actions-override-lex-substitute"></a>

#### Parameters
<a name="testing-language-actions-override-lex-substitute-parameters"></a>
+ Identifier - Unique identifier for the action
+ Type - Must be `OverrideSystemBehavior`
+ Parameters
  + ActionType - Must be `OverrideSystemBehavior`
  + Behavior:
    + Type: Must be `FlowAction`
    + Properties:
      + ActionType - Must be `ConnectParticipantWithLexBot`
      + ActionParameters:
        + LexV2Bot: Object containing the bot to override
          + AliasArn: ARN of the Lex bot alias to override
      + Strategy:
        + Type: Must be `SubstituteResource`
        + SubstituteArn: ARN of the replacement Lex bot alias
+ Transitions:
  + NextAction: The unique identifier for the next action

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType" : "ConnectParticipantWithLexBot",
                "ActionParameters" : {
                    "LexV2Bot": {
                       "AliasArn": "string"
                    }
                },
                "Strategy": {
                    "Type": "SubstituteResource",
                    "SubstituteArn": "string"
                }
             }
         }
    },
    "Transitions": { "NextAction": "string" }
}
```

#### Mock response strategy - Success
<a name="testing-language-actions-override-lex-mock-success"></a>

Returns a predefined successful response without invoking the actual Lex bot.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "ConnectParticipantWithLexBot",
                "ActionParameters": {
                    "LexV2Bot": {
                        "AliasArn": "string"
                    }
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "ExecutionResult",
                        "ExecutionResult": {
                            "DelaySeconds": Number,
                            "LoadedData": "serialized JSON"
                        }
                    }
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```

#### Mock response strategy - Error
<a name="testing-language-actions-override-lex-mock-error"></a>

Simulates a Lex bot with error without actual invocation.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "ConnectParticipantWithLexBot",
                "ActionParameters": {
                    "LexV2Bot": {"AliasArn": "string"}
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "Error",
                        "Error": {
                            "DelaySeconds": Number,
                            "Value": "TimeLimitExceeded|NoMatchingError"
                        }
                    }
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```

## TransferContactToQueue
<a name="testing-language-actions-override-transfer"></a>

Override queue transfer behavior to substitute queues or simulate transfer failures.

### Substitute resource strategy
<a name="testing-language-actions-override-transfer-substitute"></a>

Redirects queue transfers to a different queue.

#### Parameters
<a name="testing-language-actions-override-transfer-substitute-parameters"></a>
+ Identifier - Unique identifier for the action
+ Type - Must be `OverrideSystemBehavior`
+ Parameters
  + ActionType - Must be `OverrideSystemBehavior`
  + Behavior
    + Type: `FlowAction`
    + Properties
      + ActionType - Must be `TransferContactToQueue`
      + ActionParameters:
        + QueueId: ID/ARN of the queue to override
      + Strategy:
        + Type: Must be `SubstituteResource`
        + SubstituteArn: ARN of the replacement queue
+ Transitions:
  + NextAction: The unique identifier for the next action

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType" : "TransferContactToQueue",
                "ActionParameters" : {
                    "QueueId": "string"
                },
                "Strategy": {
                    "Type": "SubstituteResource",
                    "SubstituteArn": "string"
                }
             }
         }
    },
    "Transitions": { "NextAction": "string" }
}
```

#### Mock response strategy - Error
<a name="testing-language-actions-override-transfer-mock-error"></a>

Simulates queue transfer failures for testing error paths.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "TransferContactToQueue",
                "ActionParameters": {
                    "QueueId": "string"
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "Error",
                        "Error": {
                            "Value": "QueueAtCapacity|NoMatchingError"
                        }
                    }
                }
            }
        }
    },
    "Transitions": {
        "NextAction": "string"
    }
}
```

## DequeueAndTransferToQueue
<a name="testing-language-actions-override-dequeue"></a>

Override behavior when dequeuing a contact and transferring to another queue.

### Substitute resource strategy
<a name="testing-language-actions-override-dequeue-substitute"></a>

#### Parameters
<a name="testing-language-actions-override-dequeue-substitute-parameters"></a>
+ Identifier - Unique identifier for the action
+ Type - Must be `OverrideSystemBehavior`
+ Parameters
  + ActionType - Must be `OverrideSystemBehavior`
  + Behavior:
    + Type: `FlowAction`
    + Properties:
      + ActionType - Must be `DequeueAndTransferToQueue`
      + ActionParameters:
        + QueueId: ID/ARN of the queue to override
      + Strategy:
        + Type: Must be `SubstituteResource`
        + SubstituteArn: ARN of the replacement queue
+ Transitions
  + NextAction: The unique identifier for the next action

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType" : "DequeueAndTransferToQueue",
                "ActionParameters" : {
                    "QueueId": "string"
                },
                "Strategy": {
                    "Type": "SubstituteResource",
                    "SubstituteArn": "string"
                }
             }
         }
    },
    "Transitions": { "NextAction": "string" }
}
```

#### Mock response strategy - Error
<a name="testing-language-actions-override-dequeue-mock-error"></a>

Simulates dequeue and transfer failures.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "DequeueAndTransferToQueue",
                "ActionParameters": {
                    "QueueId": "string"
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "Error",
                        "Error": {
                            "Value": "QueueAtCapacity|NoMatchingError"
                        }
                    }
                }
            }
        }
    },
    "Transitions": {
        "NextAction": "string"
    }
}
```

## InvokeAIAgentTool
<a name="testing-language-actions-override-ai-agent-tool"></a>

Override a tool that an AI agent calls by mocking the tool response. When a mock applies, the tool doesn't run, and the AI agent receives the mocked result or error instead. Only the mock response strategy is supported, and `DelaySeconds` isn't supported.

Add the action to an observation that matches before the AI agent calls the tool, such as [Test initiated](testing-language-events-test-initiated.md). The `Usage` of that observation sets how many tool calls the mock applies to. For example, with `"Usage": { "Type": "Exactly", "Times": 1 }` the mock applies to one call, and later calls run the tool. If more than one mock matches a tool call, the mock that was added first applies.

### Parameters
<a name="testing-language-actions-override-ai-agent-tool-parameters"></a>
+ Identifier – Unique identifier for the action.
+ Type – Must be `OverrideSystemBehavior`.
+ Parameters:
  + ActionType – Must be `OverrideSystemBehavior`.
  + Behavior – Object defining the behavior to override.
    + Type – Must be `FlowAction`.
    + Properties:
      + ActionType – Must be `InvokeAIAgentTool`.
      + ActionParameters:
        + AgentArn – The ARN of the AI agent that calls the tool, including the AI agent version. For example, `arn:aws:wisdom:aa-example-1:111122223333:ai-agent/{{assistant-id}}/{{ai-agent-id}}:2`. The ARN takes one of these forms:
          + A versioned ARN, which must exactly match the AI agent version that the flow invokes.
          + An ARN that ends in `$LATEST` or has no version, which never matches a call from a numbered version.
        + ToolName – The name of the tool to override. The name is case-sensitive.
        + ToolInput (Optional) – An array of conditions on the tool input. The mock applies only to tool calls that meet all conditions. For more information, see [Tool input conditions](testing-language-events-flow-action-started.md#testing-language-events-flow-action-started-invoke-ai-agent-tool-input).
      + Strategy – Object defining the override strategy.
        + Type – Must be `MockResponse`.
        + Response – The mocked tool response. For the format, see the following examples.
+ Transitions:
  + NextAction – The unique identifier for the next action.

### Mock response strategy - Success
<a name="testing-language-actions-override-ai-agent-tool-mock-success"></a>

Returns a mocked tool result to the AI agent without running the tool. `LoadedData` must be a string that contains serialized JSON, not a JSON object.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "InvokeAIAgentTool",
                "ActionParameters": {
                    "AgentArn": "string",
                    "ToolName": "string",
                    "ToolInput": [ // Optional. The mock applies only when all conditions are true.
                        {
                            "Namespace": "string",
                            "Operator": "string",
                            "Operand": "string"
                        }
                    ]
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "ExecutionResult",
                        "ExecutionResult": {
                            "LoadedData": "serialized JSON"
                        }
                    }
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```

### Mock response strategy - Error
<a name="testing-language-actions-override-ai-agent-tool-mock-error"></a>

Returns a mocked tool error to the AI agent without running the tool. `Value` is required and can be any non-empty string.

```
{
    "Identifier": "ActionId",
    "Type": "OverrideSystemBehavior",
    "Parameters": {
        "ActionType": "OverrideSystemBehavior",
        "Behavior": {
            "Type": "FlowAction",
            "Properties": {
                "ActionType": "InvokeAIAgentTool",
                "ActionParameters": {
                    "AgentArn": "string",
                    "ToolName": "string"
                },
                "Strategy": {
                    "Type": "MockResponse",
                    "Response": {
                        "Type": "Error",
                        "Error": {
                            "Value": "string"
                        }
                    }
                }
            }
        }
    },
    "Transitions": { "NextAction": "string" }
}
```