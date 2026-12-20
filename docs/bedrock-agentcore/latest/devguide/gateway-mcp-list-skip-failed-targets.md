

# Skip failed MCP server targets during list operations

When a Model Context Protocol (MCP) server target in DYNAMIC listing mode fails during a list operation, the gateway stops listing by default. The response contains an error and no pagination cursor, so you can’t request the targets that come after the failed one. On a gateway that combines MCP servers owned by different teams, one failed server can hide the tools, prompts, and resources of every target listed after it.

To keep listing the other targets, set the gateway’s listing failure mode to `SKIP_FAILED`. The gateway then skips a failed target and continues with the next one.

The setting applies to these MCP operations:
+  `tools/list` 
+  `prompts/list` 
+  `resources/list` 
+  `resources/templates/list` 

It applies only to MCP server targets in DYNAMIC listing mode, because the gateway calls those targets on each list request. For targets in DEFAULT listing mode, the gateway lists capabilities that it stored during synchronization. For more information about listing modes, see [MCP servers targets](gateway-target-MCPservers.md).

The setting doesn’t change `tools/call` or other operations. The gateway still sends calls to tools on a skipped target.

## Configure the listing failure mode
<a name="gateway-mcp-list-skip-failed-targets-configure"></a>

Set `listingFailureMode` in the `protocolConfiguration.mcp` field of a [CreateGateway](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreateGateway.html) or [UpdateGateway](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_UpdateGateway.html) request. The setting applies to all MCP server targets on the gateway.
+  `FAIL_FAST` – The gateway stops listing at the failed target. This is the default when you don’t set a value.
+  `SKIP_FAILED` – The gateway skips the failed target and continues listing.

The following example creates a gateway that skips failed targets:

```json
{
  "name": "platform-gateway",
  "protocolType": "MCP",
  "protocolConfiguration": {
    "mcp": {
      "supportedVersions": ["2025-06-18"],
      "listingFailureMode": "SKIP_FAILED"
    }
  },
  ...
}
```

**Note**  
You can set or change `listingFailureMode` on an existing gateway with `UpdateGateway`. `UpdateGateway` replaces the whole `protocolConfiguration` field, so include `listingFailureMode` with your other MCP settings in every update request. If you leave it out, the gateway resets it to `FAIL_FAST`.

## How a skipped target appears in the response
<a name="gateway-mcp-list-skip-failed-targets-response"></a>

The gateway returns one DYNAMIC target on each page. When a target fails, the gateway returns a page with no items for that target. The page includes a `nextCursor` and lists the skipped target in `result._meta.skippedTargets`. To list the next target, send `nextCursor` in your next request, the same as for any other page.

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "tools": [],
    "nextCursor": "eyJ...",
    "_meta": {
      "skippedTargets": [
        {
          "targetId": "ABCD1234EF",
          "targetName": "sharepoint-m365",
          "reason": "TARGET_ERROR",
          "message": "..."
        }
      ]
    }
  }
}
```

**Important**  
A page can have no items and still have a `nextCursor`. Keep requesting pages until the response has no `nextCursor`. A client that stops at the first empty page misses the targets after the skipped one.

If you turned off pagination for `tools/list` with `disableMcpListToolsPagination`, the gateway returns all tools in one response, and `skippedTargets` lists every target that it skipped. When no target is skipped, the response has no `_meta` field.

Each entry in `skippedTargets` has these fields:
+  `targetId` – The ID of the skipped target.
+  `targetName` – The name of the skipped target, when available.
+  `reason` – Why the gateway skipped the target. See the following table.
+  `message` – The error text, when the gateway includes it. See the following table.


| Reason | When it happens |  `message` included | What to do | 
| --- | --- | --- | --- | 
|  `TARGET_ERROR`  | The target returned an error, timed out, or couldn’t be reached. The failure might be temporary. | Always | Retry the target. It might succeed on a later request. | 
|  `TARGET_CONFIGURATION_ERROR`  | Outbound authorization failed, the Transport Layer Security (TLS) connection failed, the target’s host is blocked, or the target returned a response that the gateway couldn’t read. | Only when the gateway’s `exceptionLevel` is `DEBUG`  | Fix the target or its configuration, and then retry it. | 
|  `TARGET_NOT_FOUND`  | The target was deleted while you were listing pages. | Never | Don’t retry. The target no longer exists. | 

**Note**  
If a request fails before it reaches the targets, for example because of an invalid cursor or an internal timeout, the request still fails, and the response has no `nextCursor`.

## Retry a skipped target
<a name="gateway-mcp-list-skip-failed-targets-retry"></a>

The `nextCursor` in the page that skipped a target continues with the next target, so following it doesn’t retry the skipped target. To retry a skipped target:
+ Check `reason` in `skippedTargets`, and follow the **What to do** column in the preceding table.
+ Resend the cursor that you sent in the request that skipped the target. If the skipped target was on the first page, send the request with no cursor.
+ Keep following `nextCursor` from that response. The gateway lists the skipped target again, and then continues with the targets after it. You can’t request a single target on its own.
+ If the cursor no longer works, start again with no cursor. A cursor stops working after one day, or after the gateway is updated.