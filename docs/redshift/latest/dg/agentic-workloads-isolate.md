

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Isolate agent workloads

Agent workloads can vary and be unpredictable. They can affect your existing workloads and slow other queries that run at the same time. To protect those workloads, either run agent queries on separate compute, or limit their impact on the compute that they share with your other workloads. Choose based on whether agents read tables that are protected by row-level security or dynamic data masking:
+ **Agents read protected tables** – Keep the agents on the producer cluster or workgroup, and limit their impact with a dedicated workload management queue. Row-level security and dynamic data masking don't work with data sharing. For more information, see [Considerations and limitations using RLS policies](https://docs.aws.amazon.com/redshift/latest/dg/t_rls_usage.html) and [Considerations when using dynamic data masking](t_ddm-considerations.md).
+ **Agents don't read protected tables** – Run the agents on separate compute with data sharing.

## Give agents their own compute with data sharing
<a name="agentic-workloads-isolate-give-agents-their-own-compute-with"></a>

Share the data that agents need from your producer cluster or workgroup to a separate consumer, and point agents at the consumer. Agent workloads are intermittent and hard to predict, so an Amazon Redshift Serverless workgroup works well as the consumer. With AI-driven scaling and optimization, Amazon Redshift Serverless adjusts compute to the workload and works to keep queries within the price-performance target that you choose. The consumer runs the agent queries on its own compute, so agent load doesn't affect the producer, and you can size and limit the consumer independently. For more information, see [Data sharing in Amazon Redshift](datashare-overview.md) and [AI-driven scaling and optimization](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html#serverless-auto-optimization) in the *Amazon Redshift Management Guide*.

## Alternatively, use a dedicated workload management queue
<a name="agentic-workloads-isolate-alternatively-use-a-dedicated-workload-management"></a>

If you run agents on the same cluster or workgroup as other workloads, create a queue for agent queries, and route the agents' database users to it with a user role (or a user group on a provisioned cluster). On a provisioned cluster with automatic workload management (WLM), adjust the priority of the agent queue to match your needs. For more information, see [Workload management](cm-c-implementing-workload-management.md) and [Query priority](query-priority.md).

## Stop runaway queries with limits
<a name="agentic-workloads-isolate-stop-runaway-queries-with-limits"></a>

An agent can produce a query with a missing filter, an unintended join, or no `LIMIT` clause, and it can retry the query when it fails. One such query can run for a long time, return a very large result, or write large intermediate results to disk. Meanwhile, it uses capacity that your other workloads need and, on Amazon Redshift Serverless, adds to your cost.

Limits stop these queries automatically. Use query monitoring rules on a provisioned cluster, or query limits on an Amazon Redshift Serverless workgroup, to cancel or log queries that run too long, return too many rows, or spill to disk. For more information, see [WLM query monitoring rules](cm-c-wlm-query-monitoring-rules.md) and [Setting query limits](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-query-limits.html) in the *Amazon Redshift Management Guide*.

## Move metadata discovery from the warehouse to the AWS Glue Data Catalog
<a name="agentic-workloads-isolate-move-metadata-discovery-from-the-warehouse"></a>

To find the right table, an agent usually runs metadata queries, such as `SHOW` commands or queries against `information_schema`. A single question can trigger dozens of these queries, and an agent has to repeat them on each cluster or workgroup it searches. They run on the same compute as your dashboards and ETL, so they compete with your production queries for resources, and the load grows with the number of agents and warehouses.

Publish your metadata to the AWS Glue Data Catalog by turning on auto-discovery in AWS Glue, so that agents search the catalog instead. Searching the catalog doesn't use your warehouse compute, and one search covers every cluster and workgroup in your account and Region. For more information, see [Metadata Discovery](https://docs.aws.amazon.com/redshift/latest/mgmt/metadata-discovery.html) in the *Amazon Redshift Management Guide*.