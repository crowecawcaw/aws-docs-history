

# Logging and monitoring lineage

## AWS CloudTrail
<a name="catalog-lineage-logging-cloudtrail"></a>

AWS CloudTrail records calls to the lineage APIs, including `PostLineageEvent`, `GetLineageNode`, `QueryGraph`, and `DeleteLineage`. Use CloudTrail to see who changed lineage settings and who read lineage.

Until you add the `glue:PostLineageEvent` permission to the runtime roles of your Amazon EMR and AWS Glue ETL jobs, each job or session attempts the `PostLineageEvent` call only a couple of times before it safely stops trying. As a result, the number of `AccessDenied` errors that CloudTrail records scales with the number of jobs or sessions, not with the number of queries within a job. For example, about 100 jobs produce roughly 200 `AccessDenied` errors, regardless of how many queries ran in each job. These errors are non-fatal and don't negatively impact your workloads. For details, see [Permissions to send lineage](catalog-lineage-permissions.md#permissions-to-send-lineage).

## Spark driver logs
<a name="catalog-lineage-logging-spark-driver"></a>

On Amazon EMR and AWS Glue, the OpenLineage listener writes to the Spark driver log. When an event can't be sent, the listener logs an error and stops sending lineage for the rest of the run. The error doesn't fail the job.
+ **Amazon EMR on EC2.** Driver logs are in the cluster's log location in Amazon S3, or on the primary node.
+ **Amazon EMR Serverless.** Driver logs are in the job run's log location.
+ **Amazon EMR on EKS.** Driver logs are in the driver pod log, or the configured log location.
+ **AWS Glue.** Driver logs are in Amazon CloudWatch Logs, in the `/aws-glue/jobs/error` log group.

To find dropped events, search the driver log for `ERROR PostLineageEventPublisher: Dropping lineage event:`. For jobs that use fine-grained access control, the user driver log shows `OpenLineage event delivery failed on the system driver`.

## Amazon CloudWatch metrics
<a name="catalog-lineage-logging-cloudwatch"></a>

No customer metrics sent to customer accounts.

## Crawler runs
<a name="catalog-lineage-logging-crawler"></a>

For Snowflake and Databricks lineage, check the crawler run status and logs in the AWS Glue console and in CloudWatch Logs.