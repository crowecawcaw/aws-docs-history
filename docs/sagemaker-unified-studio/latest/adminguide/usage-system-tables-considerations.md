

# Considerations and limitations for usage system tables

Consider the following when you use the Amazon SageMaker Unified Studio usage system tables.

## Availability and scope
<a name="usage-system-tables-considerations-availability"></a>
+ You can turn on system table integration for all domain types, in every AWS Region where Amazon SageMaker Unified Studio is available.
+ Data is scoped to a single domain, account, and Region. To analyze several domains, combine their namespaces at query time. To analyze across accounts, use AWS Glue Data Catalog sharing.

## Delivery behavior
<a name="usage-system-tables-considerations-delivery"></a>
+ **Delivery frequency**: Amazon SageMaker Unified Studio delivers snapshots once a day. When you turn on the integration, Amazon SageMaker Unified Studio assigns the domain a fixed time of day, a random hour and minute in UTC, so different domains export at different times. Daylight saving time doesn't change the schedule.
+ **First snapshot**: Amazon SageMaker Unified Studio delivers the first snapshot on the first scheduled run after the domain is at least 24 hours old. For a domain older than 24 hours, the first snapshot arrives on the next scheduled run, within about 24 hours.
+ **Full snapshots, append only**: Every snapshot contains all entities in the domain at that time. Amazon SageMaker Unified Studio appends rows and never updates them in place. If a snapshot is retried, only that snapshot's rows are replaced, so each row key appears once for each snapshot.
+ **No activity events**: The tables don't capture changes that start and end between two snapshots, and they don't record user sign-ins or other activity events.
+ **Immutable data**: You can't modify or delete individual rows.
+ **Schema changes**: AWS can add columns and `extended_metadata` keys to the tables, but never removes or renames existing columns. Use `schema_version` to read results that span a schema change.

## Lifecycle
<a name="usage-system-tables-considerations-lifecycle"></a>
+ **Turning the integration off and on again**: While the integration is off, Amazon SageMaker Unified Studio doesn't take snapshots. Turning it on again resumes daily snapshots and doesn't backfill the gap.
+ **Deleting a domain**: When you delete a domain, Amazon SageMaker Unified Studio deletes its system table configuration and stops writing snapshots. The domain's namespace, tables, and data remain in your account. If you no longer need that data, delete the namespace and tables with the Amazon S3 Tables API.
+ **Dropping a table**: You can drop the tables with the S3 Tables API. This permanently deletes all data in them and stops delivery. To resume, turn on the integration again, which creates new tables and delivers new snapshots going forward. Turning the integration on again doesn't restore deleted data. For more information, see [Deleting an Amazon S3 table](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-delete.html) in the *Amazon S3 User Guide*.
+ **Encryption**: Amazon SageMaker Unified Studio sets the tables' encryption when it creates them, and you can't change it.