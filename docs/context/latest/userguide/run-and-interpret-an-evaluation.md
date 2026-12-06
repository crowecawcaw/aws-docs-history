

# Run and interpret an evaluation

This section describes how to run an evaluation and interpret the metrics it reports. You grant the caller the permissions that the run uses, start the evaluation, and read its results when it ends. The section also describes how an evaluation reads your data and how to resolve common errors.

Before you run an evaluation, check the following:
+ The Agent Context is active, has at least one connection, and contains entities from its first ingestion.
+ The Agent Context has no third-party connection, such as Snowflake or Databricks.
+ The caller has the permissions in [Permissions for evaluations](eval-permissions.md).
+ The caller doesn’t use a permission set session in the legacy experience of trusted identity propagation on an Agent Context with an AWS Glue Data Catalog connection.

**Topics**
+ [Permissions for evaluations](eval-permissions.md)
+ [Start an evaluation](eval-start-an-evaluation.md)
+ [Track and read results](eval-results.md)
+ [How an evaluation reads your data](eval-identity-and-data.md)
+ [List and delete evaluations](eval-manage-evaluations.md)
+ [Troubleshooting evaluations](eval-troubleshooting.md)