

# Completing the data migration

Completing the migration is the cutover step. ElastiCache stops replicating from your source. It then promotes your ElastiCache cluster to primary. After that, your application reads from and writes to ElastiCache instead of your source.

Complete the migration when all of the following are true:
+ The data is in sync. The **Primary Link Health Status** metric is 1 for each ElastiCache primary node. For more information about checking sync status, see [Verifying the data migration progress](Migration-Verify.md).
+ The replication lag that the `INFO` command reports on your source is low.
+ Your application is ready to send reads and writes to the ElastiCache cluster endpoint.

ElastiCache doesn't copy writes that reach your source after the migration completes. To avoid losing writes, stop writes to your source, wait for the data to sync, and then complete the migration.

To complete the migration on the ElastiCache console, choose **Stop data migration**. For instructions on the console steps, see [Performing online data migration using the Console](Migration-Console.md).

When you are ready to cut over to your node-based ElastiCache cluster, use the `complete-migration` CLI command with the following parameters:
+ `--replication-group-id` – The identifier for the replication group.
+ `--force` – A value that forces the migration to stop without ensuring that data is in sync.

The following is an example.

```
aws elasticache complete-migration --replication-group-id test-cluster
```

As you run this command, the ElastiCache primary node (in each shard) stops replicating from your Valkey or Redis OSS instance and promotes it to primary. This promotion typically completes within minutes. To confirm the promotion to primary, check for the event `Complete Migration successful for test-cluster`. At this point, you can direct your application to ElastiCache writes and reads. ElastiCache cluster status should change from **migrating** to **available**.

If the promotion to primary fails, the ElastiCache primary node continues to replicate from your Valkey or Redis OSS instance. The ElastiCache cluster continues to be in **migrating** status, and a replication group event message about the failure is sent. To troubleshoot this failure, look at the following:
+ Check the replication group event. Use specific information from the event to fix the failure.
+ You might get an event message about data not in sync. If so, make sure that the ElastiCache primary can replicate from your Valkey or Redis OSS instance and both are in sync. If you still want to stop the migration, you can run the preceding command with the `--force` option.
+ You might get an event message if one of the ElastiCache nodes is undergoing a replacement. You can retry completing the migration after the replacement is complete.