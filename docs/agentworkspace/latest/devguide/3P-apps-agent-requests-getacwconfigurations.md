

# Get the after contact work configuration of the agent in Connect Customer agent workspace

Returns the after contact work (ACW) configuration of the agent currently logged in to the Connect Customer agent workspace, for every channel or for a single channel. The result is keyed by uppercase channel name. For voice, chat, task, and email contacts, this is the uppercase form of the contact type that [getChannelType()](3P-apps-contact-requests-getchanneltype.md) returns, for example `"VOICE"` for a `"voice"` contact.

Use this operation to check whether the agent's ACW mode for a channel is `ON_DEMAND` before you call [enableACW()](3P-apps-contact-requests-enableacw.md) or [disableACW()](3P-apps-contact-requests-disableacw.md) on a contact in that channel.

**Note**  
If a channel key is absent from the result, the agent has no ACW configuration for that channel. If the agent's mode for a channel is not set, the channel is reported as `ON`. Treat both an absent key and `ON` as meaning that the channel is not known to be `ON_DEMAND`.

 **Signature** 

```typescript
getACWConfigurations(channel?: AgentRoutingProfileChannelTypes): Promise<ACWConfigurations>
```

 **Usage** 

```typescript
// All channels
const configs: ACWConfigurations = await agentClient.getACWConfigurations();
// {
//   "VOICE": { "acwMode": "ON_DEMAND", "callbackConfig": { "acwMode": "OFF" } },
//   "CHAT": { "acwMode": "ON" }
// }

// A single channel. Channel names must be uppercase.
const voiceConfigs = await agentClient.getACWConfigurations("VOICE");
const isOnDemand = voiceConfigs.VOICE?.acwMode === "ON_DEMAND";
```

 **Input** 


| **Parameter** | **Type** | **Description** | 
| --- | --- | --- | 
| channel | AgentRoutingProfileChannelTypes (optional) | The channel to return the configuration for. One of "VOICE", "CHAT", "TASK", or "EMAIL". The value must be uppercase. If you omit it, the operation returns the configuration for every channel that the agent has a configuration for. | 

 **Output - ACWConfigurations** 

An object keyed by uppercase channel name. Each key is present only if the agent has an ACW configuration for that channel. When you pass `channel`, the object contains at most that one key.


| **Parameter** | **Type** | **Description** | 
| --- | --- | --- | 
| VOICE | ChannelACWConfig (optional) | The agent's ACW configuration for the voice channel. This is the only entry that can include callbackConfig. | 
| CHAT | ChannelACWConfig (optional) | The agent's ACW configuration for the chat channel. | 
| TASK | ChannelACWConfig (optional) | The agent's ACW configuration for the task channel. | 
| EMAIL | ChannelACWConfig (optional) | The agent's ACW configuration for the email channel. | 

 **ChannelACWConfig** 


| **Parameter** | **Type** | **Description** | 
| --- | --- | --- | 
| acwMode | ACWMode | The agent's ACW mode for the channel. | 
| callbackConfig | CallbackACWConfig (optional) | The ACW configuration for agent-first callback contacts. Present only on the VOICE entry, and only when a mode is configured for agent-first callback contacts. | 

 **CallbackACWConfig** 


| **Parameter** | **Type** | **Description** | 
| --- | --- | --- | 
| acwMode | ACWMode | The ACW mode for agent-first callback contacts. It is reported separately from the acwMode of the VOICE entry and can differ from it. | 

 **ACWMode** 


| **Value** | **Description** | 
| --- | --- | 
| "ON" | Contacts enter ACW automatically when they end. This is the default behavior. | 
| "ON\_DEMAND" | Contacts enter ACW only if ACW is enabled for the contact before it ends, for example with [enableACW()](3P-apps-contact-requests-enableacw.md). Otherwise the contact ends without ACW. | 
| "OFF" | Contacts never enter ACW. | 

 **Error Handling** 

The promise rejects if you pass a non-empty `channel` value that is not one of the uppercase channel names `"VOICE"`, `"CHAT"`, `"TASK"`, or `"EMAIL"`. For example, `"voice"` is rejected.

 **Permissions required:** 

```typescript
*
```