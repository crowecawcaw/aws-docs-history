

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Optimize for agent query patterns

Agents send many short, repetitive queries, often several for a single question. How an agent writes and submits its queries, and which tables it reads, affect how quickly it answers. Use the following best practices to optimize for agent queries.

## Give your agent Amazon Redshift-specific guidance
<a name="agentic-workloads-query-patterns-give-your-agent-rslong-specific-guidance"></a>

Agents write their own SQL, and the large language model behind an agent might not know the specific SQL syntax or database nuances of Amazon Redshift. For example, Amazon Redshift uses distribution and sort keys instead of indexes, doesn't enforce primary and foreign key constraints, and has system views that differ between provisioned clusters and Amazon Redshift Serverless. If the model writes an incorrect query, the query fails and the agent retries it. A query can also be valid but not optimized for Amazon Redshift. Retries and unoptimized queries add load on your warehouse, increase response latency, and lower the agent's efficiency. Give your agent a skill or other guidance that describes how Amazon Redshift works. For more information, see [Agent Toolkit for AWS](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/what-is-agent-toolkit.html) in the *Agent Toolkit for AWS User Guide*.

## Guide your agent to troubleshoot query and workload performance
<a name="agentic-workloads-query-patterns-guide-your-agent-to-troubleshoot-query"></a>

A slow query can have several causes, and each cause needs a different fix. For example, a new sort key doesn't help a query that waits in a queue, and a rewrite doesn't help a query that waits for a lock. An agent without specific knowledge of Amazon Redshift troubleshooting can change the wrong thing, and the query stays slow. Give your agent a skill or other guidance that teaches it how to troubleshoot slow queries and workload performance on Amazon Redshift, such as how to tell where a query spends its time and how to read a query plan. For more information, see [Agent Toolkit for AWS](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/what-is-agent-toolkit.html) in the *Agent Toolkit for AWS User Guide*.

## Let Amazon Redshift tune the tables that agents read most
<a name="agentic-workloads-query-patterns-let-rslong-tune-the-tables-that"></a>

Set sort and distribution keys, or use automatic table optimization, on the tables that agents query most often. Use automatic table optimization, which observes how queries use your tables and applies the sort and distribution keys that suit the workload. Tables that use the `AUTO` distribution style or sort key are already enabled, and for an existing table with manual keys, you can alter it to use `AUTO`. Set keys manually only when you know how a table is queried. For more information, see [Automatic table optimization](t_Creating_tables.md).

## Limit how many rows a tool returns
<a name="agentic-workloads-query-patterns-limit-how-many-rows-a-tool"></a>

Agents often send exploratory queries without a `LIMIT` clause. A large result fills the model's context and slows the answer. Make the tool that runs the query cap the result, for example by adding a `LIMIT` clause to the query. As a backstop, set a limit on the number of rows returned: a query monitoring rule on a provisioned cluster, or a query limit on an Amazon Redshift Serverless workgroup. If your agents use AWS Context, agentic retrieval already reads at most 50 rows of each result. For more information, see [WLM query monitoring rules](cm-c-wlm-query-monitoring-rules.md), [Setting query limits](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-query-limits.html) in the *Amazon Redshift Management Guide*, and [How AWS Context answers questions over structured data](https://docs.aws.amazon.com/context/latest/userguide/how-aws-context-answers-questions-over-structured-data.html) in the *AWS Context User Guide*.

## Run agent queries through the Amazon Redshift Data API, and use long polling
<a name="agentic-workloads-query-patterns-run-agent-queries-through-the-rslong"></a>

The Data API lets an agent run SQL with an AWS API call over HTTPS, so your agent's tools don't need a database driver, a persistent connection, or a network path to the cluster or workgroup. This suits agents that run in short-lived environments. Agents send many short queries, so use long polling to wait for a statement to finish in a single call, instead of repeatedly checking its status. This reduces the number of API calls that your agent's tools make for each query. For more information, see [Using the Amazon Redshift Data API](https://docs.aws.amazon.com/redshift/latest/mgmt/data-api.html) and [Reduce API calls with long polling](https://docs.aws.amazon.com/redshift/latest/mgmt/data-api-calling-considerations-long-polling.html) in the *Amazon Redshift Management Guide*.