

# TransferToVoicemail

Plays a greeting to the caller, records a voicemail, and creates a task that delivers the voicemail. You configure the task the same way as in the CreateTask action.

## Parameter object
<a name="transfertovoicemail-parameter"></a>

```json
"Parameters": {
    "MaxDurationSeconds": [Optional] Maximum length of the recording, in seconds. An integer from 1 to 1800. Can be set statically or as a single valid JSONPath identifier. Default: 120.
    "GreetingMessage": { Required. The greeting to play before recording. Exactly one of:
        "PromptId": The prompt to play, as a prompt ID or prompt ARN. Fully static or a single valid JSONPath identifier.
        "Text": Plain text to play with text to speech.
        "SSML": SSML-formatted text to play with text to speech.
        "Media": { "Uri": ..., "SourceType": "S3", "MediaType": "Audio" }
    },
    "TaskConfiguration": { Required. The task that delivers the voicemail.
        "Name": Required. The name of the task.
        "ContactFlowId": A flow ID or flow ARN for the task. Required if TaskTemplateId isn't specified. Fully static or a single valid JSONPath identifier.
        "Description": [Optional] A description of the task.
        "Attributes": [Optional] Attributes to set on the task. "Key": "Value"
        "References": [Optional] References to set on the task. "Name": { "Type": one of "URL", "NUMBER", "STRING", "DATE", "EMAIL". "Value": Required. }
        "SegmentAttributes": [Optional] Segment attributes to set on the task.
        "TaskTemplateId": [Optional] The ID of the task template to use. Must be static.
    }
}
```

## Results and conditions
<a name="transfertovoicemail-results"></a>

None.

## Errors
<a name="transfertovoicemail-errors"></a>
+ TimeLimitExceeded - the recording reached `MaxDurationSeconds`. The voicemail is still delivered. Must be defined.
+ NoMatchingError - if no other Error matches, for example the contact isn't a voice contact or the voicemail couldn't be captured. Must be defined.

## Restrictions
<a name="transfertovoicemail-restrictions"></a>
+ Supported only on the voice channel.
+ Supported in contact flows, customer queue flows, customer hold flows, customer whisper flows, outbound whisper flows, agent hold flows, agent whisper flows, transfer to agent flows, and transfer to queue flows. Not supported in flow modules.
+ `References` can't use system types such as `VOICEMAIL_RECORDING`, `ATTACHMENT` or `CONTACT_ANALYSIS`. You can't set segment attributes that Connect Customer owns.
+ A task template that requires a Schedule field causes voicemail delivery to fail.
+ If automated interaction recording is on, it also captures the voicemail audio. To exclude it, add an UpdateContactRecordingAndAnalyticsBehavior action that turns off automated interaction recording before this action, and another that turns it back on after it.
+ Available only when next generation Connect Customer is enabled for the instance.

## Corresponding block in the UI
<a name="transfertovoicemail-ui"></a>

[Transfer to voicemail](https://docs.aws.amazon.com/connect/latest/adminguide/transfer-to-voicemail.html) 