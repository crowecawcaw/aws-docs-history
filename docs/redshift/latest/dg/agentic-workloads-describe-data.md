

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Describe your data for agents

Agents choose tables and apply filters based on the names and descriptions that they can read. The more your schema and catalog explain your data, the fewer wrong answers you are likely to get. The following recommendations improve what agents can read, whether or not you use a semantic layer.

## Use descriptive table and column names
<a name="agentic-workloads-describe-data-use-descriptive-table-and-column-names"></a>

Agents read names first, and a name is often all an agent has to choose between tables. Clear names reduce the chance that an agent chooses the wrong table or misreads a column.

## Describe how your tables relate
<a name="agentic-workloads-describe-data-describe-how-your-tables-relate"></a>

Write each join as a short, consistent sentence in the table or column description, for example *Join to* `customers` *on* `orders.customer_id = customers.customer_id`. Name both tables and both columns, so that an agent doesn't have to guess which side is which. To show joins in context, upload query examples. For more information, see [Upload query examples](https://docs.aws.amazon.com/context/latest/userguide/upload-query-examples.html) in the *AWS Context User Guide*.

## Explain what the values mean
<a name="agentic-workloads-describe-data-explain-what-the-values-mean"></a>

In the descriptions that you add in AWS Glue, state the units, ranges, formulas, and special values of a column, so that an agent doesn't have to guess. Remove as much ambiguity as you can. For example, a column named `discount_rate` that holds values such as 0.15 might mean 15% or 0.15%. A description such as *Discount as a fraction between 0 and 1. A value of 0.15 means 15%* removes the doubt. Do the same for units (such as dollars or cents), allowed ranges, formulas for derived columns, and special values (such as -1 for unknown).

## Use AWS Context as a semantic layer
<a name="agentic-workloads-describe-data-use-aws-context-as-a-semantic"></a>

To go further, add a semantic layer between your data and your agents. A semantic layer records what your data means: business terms and metrics, how they are calculated, the relationships between tables, and ontologies that describe your business concepts.

AWS Context builds this layer as a context graph from the metadata that Amazon Redshift publishes and the business context that you add in AWS Glue. AWS Context shares the graph with every agent. For more information, see [Best practices for AWS Context integration](agentic-workloads-aws-context.md) and [What is AWS Context and how it works](https://docs.aws.amazon.com/context/latest/userguide/what-is-service.html) in the *AWS Context User Guide*.