

# How Data Hub returns query results and row limits

By default, answers show totals, not individual rows. For example, if you ask which resources drove a cost increase, the answer lists the resources that explain the change, not every line item.

A query returns up to 10,000 rows, inline in the answer. When your question matches more than 10,000 rows, AWS Ops Agent for FinOps answers with totals that cover every row. It tells you when a list stops at 10,000 rows. To see the individual rows, narrow your question, for example to one account or one day. For quotas, see [Quotas and restrictions](billing-limits.md).

**Note**  
To get complete AWS Cost and Usage Report (CUR) 2.0 files in your own Amazon S3 bucket, use AWS Data Exports.