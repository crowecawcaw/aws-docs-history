

# AGENTSEC01-BP01 Implement memory isolation and integrity controls

 Shared agent memory is the shortest path for a single affected session to contaminate every other one. Partitioning memory along the boundaries that matter for the workload, and verifying what comes back out, contains the scope of memory poisoning to the partition it touched. 

 **Desired outcome:** 
+  You partition agent memory along the isolation axes that match the workload (session, user, tenant, agent, or group), with no cross-contamination between contexts. 
+  You detect unauthorized modifications to stored memories through integrity checks and keep a tamper-evident history of state changes. 
+  You scope memory access per agent through least-privilege IAM policies, so each agent can read or write only the namespaces it is authorized for. 

 **Common anti-patterns:** 
+  Sharing memory across agents or sessions by default, so an affected session can read or overwrite another's context and poisoning spreads laterally. 
+  Storing agent memory in plaintext without encryption at rest, exposing reasoning context, intermediate tool results, and user data if the underlying storage is reached through a misconfigured IAM policy or storage exposure. 
+  Skipping integrity checks on memory reads, letting silently corrupted or injected memories influence decisions and compound across sessions. 
+  Granting every agent broad read/write access to the full memory store, producing a flat trust model where any affected agent reaches unrelated workflows. 

 **Benefits of establishing this best practice:** 
+  Per-session and per-agent memory partitioning contains the scope of any single affected agent. 
+  Cryptographic integrity verification on memory reads catches poisoning attempts before affected data influences decisions. 
+  IAM-scoped memory access limits each agent to only the partitions it requires, reducing lateral movement. 

 **Level of risk exposed if this best practice is not established:** High 

## Implementation guidance
<a name="implementation-guidance"></a>

 Memory poisoning is a lateral-movement problem. If every agent reads from the same pool, one affected write becomes every agent's input, and the cost of a single successful injection is the correctness of the entire system. The design shift is to treat memory like a tenant-aware data store from the start. Partition it along the boundaries that actually matter for the workload: 
+  Session 
+  User 
+  Tenant 
+  Agent 
+  Group 

 Block cross-partition access by default, and allow it only where you explicitly grant it. 

 [Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) implements this partitioning with a hierarchical namespace system built on actorId and sessionId identifiers. Dynamic placeholders such as {actorId} and {sessionId} resolve at call time, so a namespace template like /support-agent/{actorId}/preferences gives each user an automatically scoped partition without hardcoding identifiers. The invoking session determines which namespace the agent reads from or writes to. The IAM policy on the agent's role limits which namespace prefixes the agent can access, so the authorization layer denies the request even when the agent constructs a namespace incorrectly. 

 Shared namespaces are not an anti-pattern when you design and authorize them. Legitimate shared partitions include a common product knowledge base that every support agent reads, a team-scoped working context, and a coordination memory where cooperating agents exchange intermediate results. Model each one as a named namespace (for example, /support-agent/shared/product-knowledge or /team-{teamId}/shared/working-context), and scope each agent role's IAM policy to the specific shared namespaces that agent is authorized to reach. Sharing by default is the failure mode to avoid. 

 Integrity, the other half of the pattern, needs its own controls because AgentCore Memory doesn't keep a readable history of records. When consolidation replaces a record, the old record no longer appears in any read API, and [memory record streaming](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-record-streaming.html) reports it as a deletion that contains only record identifiers. A history you record from the stream is then the only change record, so the history itself must be tamper-evident. Write each version once, and separate signing from write access so that no single role can rewrite an entry and sign it again. AgentCore Memory writes long-term records itself during extraction and consolidation, so you can't sign them on write. Signing each version as you record it gives you a reference to check live records against. For sensitive reasoning context, pair this with customer-managed AWS KMS keys on the memory resource itself (set through the encryptionKeyArn parameter). The built-in memory strategies also filter personally identifiable information (PII) from long-term records by default. 

 Monitor memory access as well. Route memory access events to Amazon CloudWatch Logs, alarm on cross-namespace retrieval attempts and on high-frequency writes from a single agent, and run red-team exercises that simulate memory poisoning to verify that isolation controls hold during an attack. 

### Implementation steps
<a name="implementation-steps"></a>

1.  **Create the memory resource with customer-managed encryption:** Provision an [Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) resource, specify encryptionKeyArn with a customer-managed AWS KMS key for sensitive workloads, and set eventExpiryDuration to match your data retention requirements. 

1.  **Design a hierarchical namespace schema:** Use dynamic placeholders ({actorId}, {sessionId}) to partition memory per user and per session automatically, for example /support-agent/{actorId}/preferences for user-scoped data and /support-agent/shared/product-knowledge for intentional shared context. 

1.  **Configure memory strategies at the correct isolation level:** Apply semantic, user preferences, summary, or custom strategies with namespaces scoped to the partition you want, and use custom strategy overrides where domain-specific extraction and consolidation prompts are needed. 

1.  **Scope IAM roles to authorized namespaces only:** Give each agent a dedicated IAM role with resource-based policies that allow only the namespace prefixes it requires, denying all other namespaces by default. 

1.  **Enforce namespace-scoped retrieval in agent code:** Call retrieve\_memory\_records and list\_events within the agent's authorized namespaces only, so cross-tenant data is blocked at the application layer as well as the authorization layer. 

1.  **Record memory changes from the stream:** Configure [memory record streaming](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-record-streaming.html) to Amazon Kinesis Data Streams with the content level set to FULL\_CONTENT, and store every created record, keyed by record ID and event time, in Amazon DynamoDB. Write each version with a conditional put so it can't be overwritten, and give the recorder no update or delete permission. Keep the content of records that are later deleted, encrypt the store with a customer-managed AWS KMS key, limit read access to an operator role, and include the store in your erasure process. Alarm on the StreamPublishingFailure and StreamUserError metrics, because each failed publish is a record change that never reaches the history. 

1.  **Layer HMAC integrity verification on sensitive records:** For workloads that need tamper detection on individual records, store a KMS-generated HMAC of each record version in the history you record from the stream, keyed by record ID, and grant kms:GenerateMac only to the signing role, not to roles that can write the history. On read, recompute it over the live record and compare before the content influences agent decisions. A record that was recently changed by consolidation can fail the check until the stream event is recorded. On a mismatch, wait for the history to catch up and check again before treating it as tampering. 

1.  **Alarm on memory access anomalies:** Configure Amazon CloudWatch alarms for cross-namespace retrieval attempts, high-frequency writes from a single agent, and spikes in memory extraction failures, and route alerts through Amazon EventBridge for automated incident response. 

1.  **Audit strategies and run red-team exercises:** Periodically review extraction and consolidation patterns with list\_memories and retrieve\_memory\_records to verify strategies are capturing the right information and that PII filtering is working, and simulate memory poisoning scenarios to check that your isolation controls are sufficient. 

## Resources
<a name="resources"></a>

 **Related best practices:** 
+  [AGENTSEC01-BP02 Validate and sanitize memory inputs](agentsec01-bp02.html) 
+  [AGENTSEC01-BP03 Monitor for hallucination propagation](agentsec01-bp03.html) 
+  [AGENTSEC03-BP03 Implement least privilege with dynamic boundaries](agentsec03-bp03.html) 

 **Related documents:** 
+  [Amazon Bedrock AgentCore Memory documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) 
+  [Memory record streaming](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-record-streaming.html) 
+  [Amazon Bedrock AgentCore Memory: Building context-aware agents](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-memory-building-context-aware-agents/) 
+  [Building smarter AI agents: AgentCore long-term memory deep dive](https://aws.amazon.com/blogs/machine-learning/building-smarter-ai-agents-agentcore-long-term-memory-deep-dive/) 
+  [AWS IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) 

 **Related services:** 
+  [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) 
+  [Amazon Kinesis Data Streams](https://aws.amazon.com/kinesis/data-streams/) 
+  [AWS Key Management Service](https://aws.amazon.com/kms/) 
+  [AWS Identity and Access Management](https://aws.amazon.com/iam/) 
+  [Amazon DynamoDB](https://aws.amazon.com/dynamodb/) 
+  [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) 