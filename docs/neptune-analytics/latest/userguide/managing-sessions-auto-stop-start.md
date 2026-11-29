

# Automatic stop and start for Neptune Graph Sessions

 Neptune Graph Sessions manage their compute for you. A session's graph data, vector indexes, and configuration are retained the whole time: 
+  **Running**: The session serves queries at full engine performance. You pay for compute per second, based on the memory that the session uses and never below its starting size, plus storage. The session emits metrics to CloudWatch only while it's running. 
+  **Stopped**: A session stops automatically after 15 minutes with no traffic. A stopped session has no compute charge; you pay only for storage of the retained graph data. See [How are graph sessions billed?](graph-sessions.md#graph-sessions-billing). 
+  **Started**: When a query arrives at a stopped session, the session starts automatically. There is no separate charge for starting. The session resumes in under 20 seconds. The first query waits for the resume; subsequent queries run at native engine latency. 

 A session can start automatically only when both of the following are true: 
+ The caller executing the query has the `neptune-graph:StartGraph` permission, in addition to the query permissions. See [IAM role mappings](query-APIs-IAM-role-mappings.md).
+ Your account is within the Max Active Graph Sessions quota. See [Quotas](analytics-limits.md#limits-quotas).

 `StopGraph` and `StartGraph` are supported for sessions, but we encourage you to use automatic stop and start instead. A session stops on its own when idle and resumes when the next query arrives. 

**Important**  
 A stopped session continues to incur storage charges until you delete it. If you no longer need a session's data, delete the session to stop billing entirely. 