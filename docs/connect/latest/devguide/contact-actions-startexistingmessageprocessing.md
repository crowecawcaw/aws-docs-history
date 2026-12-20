

# StartExistingMessageProcessing

Starts conversational analytics on content that already exists on the contact, an email message or a voicemail recording, and waits for the analysis to finish. Use it after an UpdateContactRecordingAndAnalyticsBehavior action that turns on analytics for the same channel.

## Parameter object
<a name="startexistingmessageprocessing-parameter"></a>

```json
"Parameters": {
    "MediaChannel": [Optional] "Voicemail" for a voicemail task contact. Omit for an email contact.
        MediaChannel only sets the minimum timeout. Without it, a ProcessingTimeoutSeconds
        below 60 takes the NoMatchingError branch.
    "ProcessingTimeoutSeconds": Required. How long the flow waits for the analysis to finish, in seconds.
        A static integer or a single valid JSONPath identifier.
        Email: 60 to 3600. Voicemail: 0 to 3600. With 0, the analysis starts and the flow continues without waiting.
}
```

## Results and conditions
<a name="startexistingmessageprocessing-results"></a>

None.

## Errors
<a name="startexistingmessageprocessing-errors"></a>
+ TimeLimitExceeded - the analysis didn't finish within `ProcessingTimeoutSeconds`. Must be defined.
+ NoMatchingError - if no other Error matches. Must be defined.

## Restrictions
<a name="startexistingmessageprocessing-restrictions"></a>
+ Supported in contact flows, flow modules, customer queue flows, customer hold flows, customer whisper flows, outbound whisper flows, agent hold flows, agent whisper flows, transfer to agent flows, transfer to queue flows, and `QUEUE_CALL_BACK` flows. Not supported in flow modules used as tools.
+ For voicemail, if a flow's UpdateContactRecordingAndAnalyticsBehavior action turns on `VoicemailBehavior` analytics, the flow must also contain this action with `"MediaChannel": "Voicemail"`. Otherwise, you can't publish the flow.
+ Supported only for email contacts and voicemail task contacts.
+ For voicemail, available only when next generation Connect Customer is enabled for the instance.

## Corresponding block in the UI
<a name="startexistingmessageprocessing-ui"></a>

None. When the **Set recording, analytics, and processing behavior** block turns on conversational analytics for **Email** or **Voicemail (Task)**, the flow designer adds this action after the block and shows its timeout as the block's **Initiate conversational analytics** setting.