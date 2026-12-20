

# Resilience in Amazon Aurora DSQL

The AWS global infrastructure is built around AWS Regions and Availability Zones (AZ). AWS Regions provide multiple physically separated and isolated Availability Zones, which are connected with low-latency, high-throughput, and highly redundant networking. With Availability Zones, you can design and operate applications and databases that automatically fail over between zones without interruption. Availability Zones are more highly available, fault tolerant, and scalable than traditional single or multiple data center infrastructures. Aurora DSQL is designed so that you can take advantage of AWS Regional infrastructure while providing the highest database availability. By default, single-Region clusters in Aurora DSQL have Multi-AZ availability, providing tolerance to major component failures and infrastructure disruptions that might impact access to a full AZ. Multi-Region clusters provide all of the benefits from Multi-AZ resiliency while still providing the strongly consistent database availability, even in cases in which AWS Region is inaccessible to application clients.

For more information about AWS Regions and Availability Zones, see [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/).

In addition to the AWS global infrastructure, Aurora DSQL offers several features to help support your data resiliency and backup needs.

## Backup and restore
<a name="disaster-recovery-resiliency-backup-and-restore"></a>

Aurora DSQL supports backup and restore with AWS Backup console. You can perform a full backup and restore for your single-Region and multi-Region clusters. For more information about AWS Backup, see [Using AWS Backup with Amazon Aurora DSQL](aws-backup.md).

With point-in-time recovery, you can restore a cluster to any point in time within its recovery window, up to 35 days. For more information about point-in-time recovery, see [Point-in-time recovery for Amazon Aurora DSQL](point-in-time-recovery.md).

## Replication
<a name="disaster-recovery-resiliency-replication"></a>

By design, Aurora DSQL commits all write transactions to a distributed transaction log and synchronously replicates all committed log data to user storage replicas in three AZs. Multi-Region clusters provide full cross-Region replication capabilities between read and write Regions.

In a cluster with two peer Regions and a witness Region, a designated witness Region supports transaction log-only writes and doesn't consume storage. Witness Regions store encrypted transaction log, do not store encryption keys, have no managed endpoints, and do not make data accessible to users. If the witness Region becomes impaired, there is no impact to cluster availability. Write transactions might experience a temporary increase in latency until the witness Region recovers. The size of this increase depends on the geographic distance between the Regions in your cluster.

Aurora DSQL transaction logs and user storage are distributed with all data presented to Aurora DSQL query processors as a single logical volume. Aurora DSQL automatically splits, merges, and replicates data based on database primary key range and access patterns. Aurora DSQL automatically scales read replicas, both up and down, based on read access frequency.

Cluster storage replicas are distributed across a multi-tenant storage fleet. If a component or AZ becomes impaired, Aurora DSQL automatically redirects access to surviving components and asynchronously repairs missing replicas. Once Aurora DSQL fixes the impaired replicas, Aurora DSQL automatically adds them back to the storage quorum and makes them available to your cluster.

## High availability
<a name="disaster-recovery-resiliency-high-availability"></a>

By default, single-Region and multi-Region clusters in Aurora DSQL are active-active, and you don't need to manually provision, configure, or reconfigure any clusters. Aurora DSQL fully automates cluster recovery, which eliminates the need for traditional primary-secondary failover operations. Replication is always synchronous and done in multiple AZs, so there is no risk of data loss due to replication lag or failover to an asynchronous secondary database during failure recovery.

Single-Region clusters provide a Multi-AZ redundant endpoint that automatically enables concurrent access with strong data consistency across three AZs. This means that user storage replicas on any of these three AZs always return the same result to one or more readers and are always available to receive writes. This strong consistency and Multi-AZ resiliency is available across all Regions for Aurora DSQL multi-Region clusters. This means that multi-Region clusters provide a strongly consistent Regional endpoint in each peer Region, so clients can read or write to any peer Region with zero replication lag on commit. 

Aurora DSQL commits writes synchronously across the active Regions of a multi-Region cluster. Write latency depends on the geographic distance between those Regions. When you choose the peer and witness Regions, you balance greater geographic separation against lower write latency. Greater separation increases the isolation of failure domains.

Aurora DSQL provides 99.99% availability for single-Region clusters and 99.999% for multi-Region clusters.

## Ephemeral clusters
<a name="disaster-recovery-resiliency-ephemeral-clusters"></a>

Use ephemeral clusters for short-lived testing of early-access features. Ephemeral clusters have Multi-AZ availability like other single-Region clusters, with the following considerations:
+ Aurora DSQL permanently deletes the cluster and its data after the lifetime expires, regardless of deletion protection.
+ Ephemeral clusters are single-Region clusters only.
+ Ephemeral clusters don't support data protection features such as backups.

For more information, see [Early-access features and ephemeral clusters in Aurora DSQL](ephemeral-clusters.md).

## Fault injection testing
<a name="fault-injection-testing"></a>

Amazon Aurora DSQL integrates with AWS Fault Injection Service (AWS FIS), a fully managed service for running controlled fault injection experiments to improve an application's resilience. Using AWS FIS, you can:
+ Create experiment templates that define specific failure scenarios
+ Inject failures (elevated cluster connection error rates) to validate application error handling and recovery mechanisms
+ Test multi-Region application behavior to validate application traffic shift between AWS Regions when one AWS Region is experiencing high connection error rates

 For example, in a multi-Region cluster spanning US East (N. Virginia) and US East (Ohio), you can run an experiment in US East (Ohio) to test failures there while US East (N. Virginia) continues normal operations. This controlled testing helps you identify and resolve potential issues before they affect production workloads. 

See [Action targets](https://docs.aws.amazon.com/fis/latest/userguide/action-sequence.html#action-targets) in the *AWS FIS user guide* for a complete list of AWS FIS supported actions.

For information about Amazon Aurora DSQL actions available in AWS FIS, see [Aurora DSQL actions reference](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html#dsql-actions-reference) in the *AWS FIS User Guide*.

To get started running fault injection experiments, see [Planning your AWS FIS experiments](https://docs.aws.amazon.com/fis/latest/userguide/getting-started-planning.html) in the *AWS FIS User Guide*. 