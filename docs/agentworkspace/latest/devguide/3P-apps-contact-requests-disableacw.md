

# Disable after contact work for a contact in Connect Customer agent workspace

Disables after contact work (ACW) for a contact. When the contact ends, it does not enter ACW. You can call this operation only while the contact is in the Connected state.

When the agent's ACW mode for the contact's channel is `ON_DEMAND`, ACW is off for each contact by default. The contact enters ACW only if ACW is enabled for it before it ends, for example with [enableACW()](3P-apps-contact-requests-enableacw.md) from your application, from another application, or by the agent in the agent workspace. Use this operation to turn ACW off again, however it was enabled. If ACW was never enabled for the contact, the call resolves successfully and the contact ends the same way it would if you did not call it.

**Note**  
This operation applies only when the agent's ACW mode for the contact's channel is `ON_DEMAND`. To read the agent's ACW mode for each channel, use [getACWConfigurations()](3P-apps-agent-requests-getacwconfigurations.md). For voice, chat, task, and email contacts, its result is keyed by the uppercase form of the contact type that [getChannelType()](3P-apps-contact-requests-getchanneltype.md) returns, for example `"VOICE"` for a `"voice"` contact.

The agent is normally shown a confirmation notification when the call resolves, and a failure notification when it rejects, including when the change could not be confirmed but might still have been applied. Delivery of these notifications is best effort, so if your app needs guaranteed feedback, reflect the result of the promise in your own UI.

 **Signature** 

```typescript
disableACW(contactId: string): Promise<void>
```

 **Usage** 

```typescript
// Turn ACW off for the contact so that it does not enter ACW when it ends.
try {
  await contactClient.disableACW(contactId);
} catch (error) {
  // The change might still have been applied. To read the current state,
  // call isACWEnabled() while the agent is still handling the contact.
  console.error(error);
}
```

 **Input** 


|  **Parameter**  |  **Type**  |  **Description**  | 
| --- | --- | --- | 
| contactId Required | string | The unique identifier for the contact | 

 **Error Handling** 

The promise rejects in the following cases:
+ The contact is not handled by the current agent.
+ The contact is not in the Connected state.
+ The agent's ACW mode for the contact's channel is not `ON_DEMAND`.
+ The change cannot be confirmed, because it is not confirmed in time or the contact ends first. In this case the change might still have been applied. To read the current state while the agent is still handling the contact, call [isACWEnabled()](3P-apps-contact-requests-isacwenabled.md).

 **Contact scope:** 

Requires an instance that is scoped to the contact that you pass in `contactId`, or an instance without a contact scope. For details, see [Connect Customer SDK Contact API](api-reference-3P-apps-contact-client.md).

 **Permissions required:** 

```typescript
*
```