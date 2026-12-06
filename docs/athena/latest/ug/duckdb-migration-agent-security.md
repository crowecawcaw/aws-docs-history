

# Security for the migration agent

The Athena migration agent handles and retains your content, encrypts your data at rest, and logs its activity, as described in the following sections.

## Content and retention
<a name="athena-duckdb-migration-agent-security-data"></a>

AWS does not use your content to train models. The migration agent uses only the content it needs to perform translation work, and it doesn't perform that work without your authorization. You authorize it either by turning on the **Athena migration agent** setting for a workgroup, or by making a request to perform one of these activities through the migration agent skill.

Your content is retained as follows:
+ Translation content, including the source query, the translated query, the query changes, and the change summary, is retained for 45 days and is included with your query execution history data. Your query execution history data is deleted after this retention period.
+ The migration agent keeps assessment findings for 45 days. The migration assessment summary report is stored in your chosen Amazon S3 location.

## Encryption
<a name="athena-duckdb-migration-agent-security-encryption"></a>

The migration agent encrypts stored data at rest. When you don't provide your own key:
+ A translation uses a key that AWS manages.
+ An assessment uses the key that encrypts the workgroup's query results. If the workgroup has no usable key, the assessment uses a key that AWS manages.

The migration agent accepts only HTTPS requests that use TLS 1.2 or later.

## Logging
<a name="athena-duckdb-migration-agent-security-logging"></a>

AWS CloudTrail records the `Initialize` and `CallPrivilegedTool` calls to the migration agent as management events with the event source `sagemaker-unified-studio-mcp.amazonaws.com`. When the migration agent validates a query, CloudTrail records the Athena calls that it makes, such as `StartQueryExecution`, with `invokedBy` set to `{{region}}.dataprocessing-mcp.amazonaws.com`.