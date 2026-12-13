

# Flow action started

Observes when a specific flow action begins execution. This allows you to detect when particular flow actions are executed during the simulation.

To observe when an action completes and reference the data it produced, see [Flow action completed](testing-language-events-flow-action-completed.md).

## Invoke Lambda function
<a name="testing-language-events-flow-action-started-invoke-lambda"></a>

Observes when a Lambda function invocation action starts.

### Parameters
<a name="testing-language-events-flow-action-started-invoke-lambda-parameters"></a>
+ Identifier - Unique identifier for the event (In preview, API need to specify this identifier in order for the UI to render properly)
+ Type - Must always be `FlowActionStarted`.
+ Actor - Must always be `System`. This indicates that the event originates from the testing system.
+ Properties:
  + ActionType - Must always be `InvokeLambdaFunction`.
  + ActionParameters:
    + LambdaFunctionARN: The ARN of the Lambda function being invoked

```
{
    "Identifier": "unique identifier",  
    "Type": "FlowActionStarted",  
    "Actor": "System", 
    "Properties": { 
        "ActionType": "InvokeLambdaFunction", // V2 JSON action type.
        "ActionParameters": { // V2 JSON action parameters.
            "LambdaFunctionARN": "string"
        }
    }
}
```

## Check hours of operation
<a name="testing-language-events-flow-action-started-check-hours-of-operation"></a>

Observes when the flow checks hours of operation.

### Parameters
<a name="testing-language-events-flow-action-started-check-hours-of-operation-parameters"></a>
+ Identifier - Unique identifier for the event (API need to specify this identifier in order for the UI to render properly)
+ Type - Must always be `FlowActionStarted`.
+ Actor - Must always be `System`. This indicates that the event originates from the testing system.
+ Properties:
  + ActionType - Must always be `CheckHoursOfOperation`.
  + ActionParameters:
    + HoursOfOperationId: The ID or ARN of the hours of operation resource being checked

```
{
    "Identifier": "unique identifier",  
    "Type": "FlowActionStarted",  
    "Actor": "System", 
    "Properties": { 
        "ActionType": "CheckHoursOfOperation", // V2 JSON action type.
        "ActionParameters": { // V2 JSON action parameters.
            "HoursOfOperationId": "string"
        }
    }
}
```

## Transfer contact to queue
<a name="testing-language-events-flow-action-started-transfer-to-contact-queue"></a>

Observes when a contact is being transferred to a queue.

### Parameters
<a name="testing-language-events-flow-action-started-transfer-to-contact-queue-parameters"></a>
+ Identifier - Unique identifier for the event (API need to specify this identifier in order for the UI to render properly)
+ Type - Must always be `FlowActionStarted`.
+ Actor - Must always be `System`. This indicates that the event originates from the testing system.
+ Properties:
  + ActionType - Must always be `TransferContactToQueue`.
  + ActionParameters:
    + QueueId: The ID or ARN of the target queue
    + AgentId (Optional): Specific agent ID if transferring to a particular agent

```
{
    "Identifier": "unique identifier",  
    "Type": "FlowActionStarted",  
    "Actor": "System", 
    "Properties": { 
        "ActionType": "TransferContactToQueue", // V2 JSON action type.
        "ActionParameters": { // V2 JSON action parameters.
            "QueueId": "string",
            "AgentId": "string"
        }
    }
}
```

## Connect participant with Lex bot
<a name="testing-language-events-flow-action-started-connect-participant-with-lex-bot"></a>

Observes when a participant is being connected to a Lex bot.

### Parameters
<a name="testing-language-events-flow-action-started-connect-participant-with-lex-bot-parameters"></a>
+ Identifier - Unique identifier for the event (API need to specify this identifier in order for the UI to render properly)
+ Type - Must always be `FlowActionStarted`.
+ Actor - Must always be `System`. This indicates that the event originates from the testing system.
+ Properties:
  + ActionType - Must always be `ConnectParticipantWithLexBot`.
  + ActionParameters:
    + LexV2Bot: Object containing bot details
      + AliasArn: The ARN of the Lex V2 bot alias

```
{
    "Identifier": "unique identifier",
    "Type": "FlowActionStarted",  
    "Actor": "System",
    "Properties": {
        "ActionType": "ConnectParticipantWithLexBot",
        "ActionParameters": {
            "LexV2Bot": {
                "AliasArn": "string"
            }
        }
    }
}
```

## Invoke AI agent tool
<a name="testing-language-events-flow-action-started-invoke-ai-agent-tool"></a>

Observes when an AI agent that the flow invokes calls a tool. You can match the tool call on the AI agent, the tool name, and the tool input.

### Parameters
<a name="testing-language-events-flow-action-started-invoke-ai-agent-tool-parameters"></a>
+ Identifier – Unique identifier for the event. The API must specify this identifier for the UI to render it properly.
+ Type – Must always be `FlowActionStarted`.
+ Actor – Must always be `System`. This indicates that the event originates from the testing system.
+ Properties:
  + ActionType – Must always be `InvokeAIAgentTool`
  + ActionParameters:
    + AgentArn – The Amazon Resource Name (ARN) of the AI agent that calls the tool, including the AI agent version. For example, `arn:aws:wisdom:aa-example-1:111122223333:ai-agent/{{assistant-id}}/{{ai-agent-id}}:2`. The ARN takes one of these forms:
      + A versioned ARN, which must exactly match the AI agent version that the flow invokes.
      + An ARN that ends in `$LATEST` or has no version, which never matches a call from a numbered version.
    + ToolName – The name of the tool that the AI agent calls. The name is case-sensitive.
    + ToolInput (Optional) – An array of conditions on the input that the AI agent sends to the tool. The observation matches only when all conditions are true. If you omit `ToolInput`, the observation matches any input. For more information, see [Tool input conditions](#testing-language-events-flow-action-started-invoke-ai-agent-tool-input).

```
{
    "Identifier": "unique identifier",
    "Type": "FlowActionStarted",
    "Actor": "System",
    "Properties": {
        "ActionType": "InvokeAIAgentTool",
        "ActionParameters": {
            "AgentArn": "string",
            "ToolName": "string",
            "ToolInput": [ // Optional. All conditions must be true.
                {
                    "Namespace": "string", // Top-level key in the tool input.
                    "Operator": "string", // Comparison operator.
                    "Operand": "string" // Expected value to compare.
                }
            ]
        }
    }
}
```

### Tool input conditions
<a name="testing-language-events-flow-action-started-invoke-ai-agent-tool-input"></a>

Each condition in `ToolInput` compares one value in the tool input against an expected value.
+ Namespace – The name of a top-level key in the tool input. Paths into nested values aren't supported.
+ Operator – The comparison operator to use (case-sensitive). Valid values:
  + `Equals` – The value equals the operand.
  + `TextStartsWith` – The value starts with the operand.
  + `TextEndsWith` – The value ends with the operand.
  + `TextContains` – The value contains the operand.
  + `NumberGreaterThan` – The value is greater than the operand.
  + `NumberGreaterOrEqualTo` – The value is greater than or equal to the operand.
  + `NumberLessThan` – The value is less than the operand.
  + `NumberLessOrEqualTo` – The value is less than or equal to the operand.
+ Operand – The expected value to compare against.

The operators compare values as follows:
+ Equals – The value equals the operand. When the tool input value isn't a string, a string operand is read as JSON. For example, `"10"` matches the number `10`, `"true"` matches the boolean `true`, and `"{\"verbose\": true}"` matches an object with the same keys and values in any order. Arrays must contain the same elements in the same order. Strings must match exactly, including case and spaces. Numbers are compared as double-precision floating-point values, so integers larger than 2<sup>53</sup> and decimals that differ only after about 15 significant digits can compare as equal.
+ NumberGreaterThan, NumberGreaterOrEqualTo, NumberLessThan, NumberLessOrEqualTo – The value and the operand are compared as exact decimal numbers. A string that contains a number, such as `"10"`, is treated as a number. Values that aren't numbers never match.
+ TextStartsWith, TextEndsWith, TextContains – The value is compared as case-sensitive text. Numbers and booleans are compared as their JSON text, and objects and arrays as compact JSON with no spaces. A null value never matches.

The following rules apply to all conditions:
+ A condition on a key that isn't in the tool input never matches.
+ Keys in the tool input that have no condition are ignored.
+ You can specify more than one condition on the same key, for example to check that a number is within a range.

```
{
    "Identifier": "unique identifier",
    "Type": "FlowActionStarted",
    "Actor": "System",
    "Properties": {
        "ActionType": "InvokeAIAgentTool",
        "ActionParameters": {
            "AgentArn": "arn:aws:wisdom:aa-example-1:111122223333:ai-agent/assistant-id/ai-agent-id:2",
            "ToolName": "LookupReservation",
            "ToolInput": [
                { "Namespace": "reservationId", "Operator": "TextStartsWith", "Operand": "R-" },
                { "Namespace": "guests", "Operator": "NumberGreaterOrEqualTo", "Operand": "1" },
                { "Namespace": "guests", "Operator": "NumberLessOrEqualTo", "Operand": "4" }
            ]
        }
    }
}
```

A single tool call matches every observation whose conditions are all true, regardless of how many conditions each observation has. To observe two separate calls to the same tool, use conditions that can't both be true for the same call.