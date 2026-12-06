

# Document history

The following table describes the important changes to the documentation since the last release of Amazon MWAA Serverless. For notification about updates to this documentation, you can subscribe to an RSS feed.

| Change | Description | Date | 
| --- |--- |--- |
| [Trusted identity propagation for Amazon MWAA Serverless workflows](doc-history.md) | You can now run workflows with the identity of a workforce user from IAM Identity Center or IAM federation. This applies to on-demand runs and to scheduled runs on behalf of the user who created or last updated the workflow. | November 29, 2026 | 
| [Event-driven workflow runs](doc-history.md) | Added documentation for starting workflow runs from Amazon EventBridge events by using a Custom Event Bus subscriber with a universal target. The topic covers event sources for AWS service events, passing event data as parameters, batching, avoiding duplicate runs, cross-account events, and troubleshooting. | November 17, 2026 | 
| [DuckDB code examples](doc-history.md) | Added a Code examples chapter with DuckDB examples. The examples run DuckDB SQL in YAML workflow definitions to query data in memory and to read and write data in Amazon S3. | November 9, 2026 | 
| [Environment variables, connections and variables, and custom operators](doc-history.md) | Added documentation for setting environment variables for workflows. Added a new Managing connections and variables chapter covering AWS Secrets Manager and AWS Systems Manager Parameter Store secrets backends, custom secrets backends, and cross-account secrets. Added support for operators from provider packages and custom operators on the consolidated custom code page. | November 6, 2026 | 
| [Python and Bash operator support](doc-history.md) | Added documentation for running custom Python code and shell scripts as workflow tasks using `PythonOperator` and `BashOperator`, including code packaging, pre-installed packages in the Amazon MWAA Serverless execution environment, and code versioning. Also added a code storage quota to the quotas page. | August 17, 2026 | 
| [Minor Updates](doc-history.md) | Updated service quota to reflect the correct Max Xcom default value. | January 14, 2026 | 
| [Initial release](doc-history.md) | Initial release of the Amazon MWAA Serverless service and user guide. | November 17, 2025 | 