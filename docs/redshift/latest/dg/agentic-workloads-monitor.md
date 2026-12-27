

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Monitor agent activity

To understand how agents use your Amazon Redshift data warehouse, query the system tables and keep their history. Agent behavior changes as prompts, tools, and models change, so monitor it the way you monitor any other workload.

## Tag agent queries so you can tell agents apart
<a name="agentic-workloads-monitor-tag-agent-queries-so-you-can"></a>

Agent queries mix with your other workloads in the system tables and in workload management. Tag them so that you can separate them:

**Database user** – Connect each agent as its own database user. `SYS_QUERY_HISTORY` then shows which agent ran each query, and you can route the agent's queries to a queue by its user role. For more information, see [SYS\_QUERY\_HISTORY](SYS_QUERY_HISTORY.md).

**Query group** – Set a query group in the agent's session. The label is recorded with each query, in the `query_label` column of `SYS_QUERY_HISTORY`, and workload management can route queries to a queue by query group. For example, `SET query_group TO 'agents';` sends the queries to the queue that you configure for the query group `agents`. With the Data API, the query group applies only to statements that run in the same session. For more information, see [query\_group](r_query_group.md) and [Workload management](cm-c-implementing-workload-management.md).

**Application name** – If the agent connects through a JDBC, ODBC, or Python driver, set the application name in the connection, for example to `sales-agent`. It is recorded for each session in `SYS_CONNECTION_LOG`, so you can tell the agent's connections apart from those of your BI tools or ETL jobs. The Data API doesn't support application names. For agents that use the Data API, use the agent's database user and query group instead. For more information, see the application name option for the [JDBC driver](https://docs.aws.amazon.com/redshift/latest/mgmt/jdbc20-configuration-options.html#jdbc20-applicationname-option), the [ODBC driver](https://docs.aws.amazon.com/redshift/latest/mgmt/odbc20-configuration-options.html#odbc20-application_name-option), and the [Python connector](https://docs.aws.amazon.com/redshift/latest/mgmt/python-configuration-options.html#python-application_name-option) in the *Amazon Redshift Management Guide*.

## Keep system table history with the Amazon S3 Tables integration
<a name="agentic-workloads-monitor-keep-system-table-history-with-the"></a>

Amazon Redshift keeps system table data in the cluster for 7 days. To keep the history of agent activity for audits and investigations over weeks or months, turn on the system table integration with Amazon S3 Tables. It retains the history in open Apache Iceberg format, and you can query it from Amazon Redshift, Amazon Athena, or any Iceberg-compatible engine. For more information, see [System table integration with S3 Tables](https://docs.aws.amazon.com/redshift/latest/mgmt/system-table-s3-tables.html) in the *Amazon Redshift Management Guide*.

## Consider AWS CloudTrail when you need an API-level record
<a name="agentic-workloads-monitor-consider-ctlong-when-you-need-an"></a>

Use AWS CloudTrail in addition when you need to show which IAM role called the Data API, from which IP address, and when. Each event shows the IAM identity, the source IP address, and the time of the call. Create a trail to keep the events beyond the CloudTrail event history. For more information, see [Logging with CloudTrail](https://docs.aws.amazon.com/redshift/latest/mgmt/logging-with-cloudtrail.html) in the *Amazon Redshift Management Guide*.