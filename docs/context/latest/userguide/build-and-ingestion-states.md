

# Build and ingestion states

Two kinds of status tell you where a build is:
+  *Connection status* – A connection is **Creating**, **Active**, **Updating**, **Deleting**, or **Failed**. A connection must be active before you can map it, and a failed one shows the reason on its detail page. See [Check connection status](check-connection-status.md).
+  *Agent Context status* – An Agent Context is **Creating**, **Active**, **Updating**, **Deleting**, or **Failed**. Retrieval and curation need an active Agent Context.

To see what a build produced, open the Agent Context’s **Curation** tab. The **Changes** list shows every change by status and origin, so you can see which syncs applied (origin **Ingestion** or **Extraction**, status **Published**) and which changes are waiting under **Changes to review**. Each change names the connection that produced it.

Through the API, `ListChangeSets` takes a `status` and, optionally, a `generatedBy` activity, and `GetChangeSet` returns the producing connection in `connectionArn`. `GetAgentContext` and `GetConnection` return the statuses as `CREATING`, `ACTIVE`, `UPDATING`, `DELETING`, or `FAILED`.