

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Best practices for agentic workloads in Amazon Redshift

Agents use data warehouses such as Amazon Redshift differently than people do. One question to an agent can turn into a long chain of queries that the agent runs on its own, without a person reviewing each step. Many agents can run at the same time, so their load is harder to predict than the load from people. Agentic workloads add complexity and security considerations that you should address from the start. If your cluster or workgroup isn't configured for them, agents can access restricted data, and agent queries can also affect the performance of your existing workloads.

You can tell an agent in its prompt to follow specific rules, and prompts do improve its behavior. But a model is non-deterministic by nature and decides whether to follow them, so prompts aren't guaranteed. Enforce the controls that matter in Amazon Redshift, where they always apply.

An agent also knows only what you tell it about your business, so how well it answers depends on what you provide. To give agents that information, use AWS Context, which builds a context graph from the metadata that Amazon Redshift publishes with the Metadata Discovery feature and the business context that you add, such as business terms and metrics.

The following sections describe best practices for running agentic workloads with Amazon Redshift, so that agents find the right data with the right context, interpret it correctly, and run within the guardrails that you set.

**Topics**
+ [Secure agent access](agentic-workloads-secure-access.md)
+ [Isolate agent workloads](agentic-workloads-isolate.md)
+ [Control cost](agentic-workloads-cost.md)
+ [Optimize for agent query patterns](agentic-workloads-query-patterns.md)
+ [Monitor agent activity](agentic-workloads-monitor.md)
+ [Describe your data for agents](agentic-workloads-describe-data.md)
+ [Best practices for AWS Context integration](agentic-workloads-aws-context.md)