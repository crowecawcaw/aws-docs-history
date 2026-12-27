

# Check whether after contact work is enabled for a contact in Connect Customer agent workspace

Returns whether after contact work (ACW) has been enabled for the given contact with [enableACW()](3P-apps-contact-requests-enableacw.md). A contact that ACW was never enabled for, or that ACW was disabled for with [disableACW()](3P-apps-contact-requests-disableacw.md), reports `enabled: false`.

The result is a point-in-time read. The agent or another app can also change the setting while the contact is connected.

**Note**  
The result reports only the per-contact setting, so it is meaningful only when the agent's ACW mode for the contact's channel is `ON_DEMAND`. When the mode is `ON`, the contact enters ACW without `enableACW()`. When the mode is `OFF`, the contact never enters ACW. In both cases the result is `enabled: false`. To read the agent's ACW mode for each channel, use [getACWConfigurations()](3P-apps-agent-requests-getacwconfigurations.md).

 **Signature** 

```typescript
isACWEnabled(contactId: string): Promise<IsACWEnabledResult>
```

 **Usage** 

```typescript
const result = await contactClient.isACWEnabled(contactId);
// { enabled: true }
```

 **Input** 


|  **Parameter**  |  **Type**  |  **Description**  | 
| --- | --- | --- | 
| contactId Required | string | The unique identifier for the contact | 

 **Output - IsACWEnabledResult** 


|  **Parameter**  |  **Type**  |  **Description**  | 
| --- | --- | --- | 
| enabled | boolean | true if ACW has been enabled for the contact with enableACW(), otherwise false. | 

 **Error Handling** 

The promise rejects if the contact is not handled by the current agent, for example after the contact has been cleared. A contact that is in ACW is still handled by the agent.

This operation only reads the contact's ACW setting. If it fails, nothing changes for the contact: it still enters or skips ACW when it ends, according to the agent's ACW mode for the channel and whether ACW is enabled for the contact.

 **Contact scope:** 

Requires an instance that is scoped to the contact that you pass in `contactId`, or an instance without a contact scope. For details, see [Connect Customer SDK Contact API](api-reference-3P-apps-contact-client.md).

 **Permissions required:** 

```typescript
*
```