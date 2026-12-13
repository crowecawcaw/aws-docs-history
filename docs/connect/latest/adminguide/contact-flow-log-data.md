

# Data in flow logs stored in an Amazon CloudWatch log group

Log entries for flows include details about the block associated with the log entry, the contact ID, and the action taken after the steps in the block were completed. Any contact interaction that occurs outside of the flow is not logged, such as time spent in a queue or interactions with an agent. 

You can set the properties of the block to disable logging during the parts of your flow that interact with or capture sensitive data or customers’ personal information.

If you use Amazon Lex or AWS Lambda in your flows, the logs show the entry and exit of the flow going to them, and include any information about the interaction that is sent or received during entry or exit.

Because the logs also include the flow ID, and the flow ID stays the same when you change a flow, you can use the logs to compare the interactions with different versions of the flow.

The following example log entry shows a **Set working queue** block of an inbound flow.

```json
{
    "ContactId": "11111111-2222-3333-4444-555555555555",
    "ContactFlowId": "arn:aws:connect:us-west-2:0123456789012:instance/nnnnnnnnnnn-3333-4444-5555-111111111111/contact-flow/123456789000-aaaa-bbbbbbbbb-cccccccccccc",
    "ContactFlowModuleType": "SetQueue",
    "Timestamp": "2021-04-13T00:14:31.581Z",
    "Parameters": {
        "Queue": "arn:aws:connect:us-west-2:0123456789012:instance/nnnnnnnnnnn-3333-4444-5555-111111111111/queue/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
    }
}
```

Log entries for outbound campaigns and journeys don't include a `ContactId`. For more information, see [Flow logs for outbound campaigns and journeys](contact-flow-logs.md#campaign-flow-logs). They include the following fields instead:
+ `CustomerProfileId` – The ID of the recipient's customer profile.
+ `RuntimeContext` – An object that contains the `CampaignId` of the campaign and the `CampaignRunId` of the campaign run.

The following example log entry shows a **Send communication** block that sends an SMS message in a campaign flow.

```json
{
    "CustomerProfileId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
    "ContactFlowId": "arn:aws:connect:us-west-2:0123456789012:instance/nnnnnnnnnnn-3333-4444-5555-111111111111/contact-flow/123456789000-aaaa-bbbbbbbbb-cccccccccccc",
    "ContactFlowName": "Payment reminder campaign flow",
    "ContactFlowModuleType": "SendSMS",
    "Identifier": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
    "Timestamp": "2026-11-16T15:04:12.312Z",
    "RuntimeContext": {
        "CampaignId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE33333",
        "CampaignRunId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE33333#2026-11-16T15-00-00Z"
    }
}
```