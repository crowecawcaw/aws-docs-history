

# How DynamoDB global tables work

Global tables automatically replicate DynamoDB table data across AWS Regions. This topic explains the concepts, capacity settings, and management behavior shared by global tables. For mode-specific replication and feature behavior, see [Multi-Region eventual consistency (MREC)](global-tables-mrec.md) or [Multi-Region strong consistency (MRSC)](global-tables-mrsc.md).

## Concepts
<a name="V2globaltables_HowItWorks.KeyConcepts"></a>

A global table contains two or more replica tables in different AWS Regions. A *replica* is a DynamoDB table that functions as part of a global table. Each global table has at most one replica per Region. All replicas use the same table name and primary key schema, and each one holds a full copy of the same items. When an application writes to a replica, DynamoDB propagates the change to the other replicas according to the selected consistency mode.

## Versions
<a name="V2globaltables_HowItWorks.versions"></a>

DynamoDB global tables are available in version 2019.11.21 (Current) and [version 2017.11.29 (Legacy)](globaltables.V1.md). Use the current version for new global tables. The guidance on these pages applies to the current version. For more information, see [Determining the version of a global table](V2globaltables_versions.md#globaltables.DetermineVersion).

## Availability
<a name="V2globaltables_HowItWorks.availability"></a>

Global tables support applications that must operate across AWS Regions. If application processing is interrupted in one Region, you can route requests to an available replica in another Region. The consistency mode determines which reads and writes that replica can serve during a Regional impairment.

Each replica provides the durability and availability of a single-Region DynamoDB table. Global tables offer a 99.999% availability [Service Level Agreement (SLA)](https://aws.amazon.com/dynamodb/sla/).

## Consistency modes
<a name="V2globaltables_HowItWorks.consistency-modes"></a>

When creating a global table, choose multi-Region eventual consistency (MREC) or multi-Region strong consistency (MRSC). MREC is the default if you do not specify a mode. A global table cannot contain replicas with different consistency modes, and you cannot change its consistency mode in place. To use a different consistency mode, first return a replica to a single-Region table, then create a new global table with the desired consistency mode.

### Multi-Region eventual consistency (MREC)
<a name="V2globaltables_HowItWorks.consistency-modes.mrec"></a>

MREC asynchronously replicates writes between Regions and uses last-writer-wins conflict resolution for concurrent updates to an item. For replication, read consistency, replica management, and feature behavior, see [Multi-Region eventual consistency (MREC)](global-tables-mrec.md).

### Multi-Region strong consistency (MRSC)
<a name="V2globaltables_HowItWorks.consistency-modes.mrsc"></a>

MRSC replicates each item change to at least one other participating Region before returning a successful write response. It provides strongly consistent reads across Regions. It uses three participating Regions, configured as three replicas or two replicas and a witness. For Region support, witness encryption, and feature behavior, see [Multi-Region strong consistency (MRSC)](global-tables-mrsc.md).

## Choosing a consistency mode
<a name="V2globaltables_HowItWorks.choosing-consistency-mode"></a>

Choose MREC when your application prioritizes lower latency for writes and strongly consistent reads, can tolerate reads of older data from other Regions, and can accept a recovery point objective (RPO) greater than zero.

Choose MRSC when your application requires strongly consistent reads across Regions or an RPO of zero for acknowledged writes and can accommodate the additional cross-Region request latency.

## Fault injection testing
<a name="fault-injection-testing"></a>

Both consistency modes, MREC and MRSC, integrate with [AWS Fault Injection Service](https://docs.aws.amazon.com/fis/latest/userguide/) (AWS FIS). You can simulate Region isolation, including pausing replication to and from a selected replica, to test error handling, recovery, and application traffic shifts. For supported operations and permissions, see the [DynamoDB global tables actions reference](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html#dynamodb-actions-reference).

For experiment design and setup, see [Planning your AWS FIS experiments](https://docs.aws.amazon.com/fis/latest/userguide/getting-started-planning.html). MRSC-specific behavior during these experiments is described on the [Multi-Region strong consistency (MRSC)](global-tables-mrsc.md) page.

## Read and write throughput
<a name="V2globaltables_HowItWorks.Throughput"></a>

### Provisioned mode
<a name="gt_throughput.provisioned"></a>

Replication consumes write capacity. Provisioned replicas can throttle requests if application and replication writes together exceed available write capacity. Write-capacity settings and auto scaling are synchronized across replicas. Read-capacity settings can be overridden for an individual replica with [`ProvisionedThroughputOverride`](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_ProvisionedThroughputOverride.html); otherwise, updates to the shared read-capacity setting are propagated across replicas.

### On-demand mode
<a name="gt_throughput.on-demand"></a>

On-demand replicas automatically adjust capacity with traffic. The global table synchronizes its write-related maximum-throughput settings; provisioned read and write capacity values are not managed for on-demand tables.

## Settings synchronization
<a name="V2globaltables_HowItWorks.setting-synchronization"></a>

Global tables synchronize some settings across replicas, allow per-replica overrides for others, and leave some settings local to each replica. Mode-specific settings, such as TTL and DynamoDB Streams, are described in the [Multi-Region eventual consistency (MREC)](global-tables-mrec.md) and [Multi-Region strong consistency (MRSC)](global-tables-mrsc.md) topics.

The following settings are always synchronized across replicas:
+ Capacity mode (provisioned or on-demand)
+ Table provisioned write capacity and write auto scaling
+ Primary key attribute definitions
+ Global secondary index (GSI) definitions, provisioned write capacity, and write auto scaling
+ Server-side encryption (SSE) type
+ Warm Throughput
+ On-demand maximum write throughput

The following settings are synchronized across replicas but can be overridden per replica:
+ Table provisioned read capacity and read auto scaling
+ GSI provisioned read capacity and read auto scaling
+ Table class
+ On-demand maximum read throughput

**Note**  
When a shared setting is updated on any replica, the new value can also replace an override configured on another replica. For example, updating a table's read capacity in one Region can replace a different read-capacity setting previously applied through an override in another Region.

The following settings are not synchronized across replicas:
+ Deletion protection
+ Point-in-time recovery (PITR)
+ Tags
+ CloudWatch Contributor Insights enablement for tables and GSIs
+ Kinesis Data Streams settings
+ Resource-based policies

DynamoDB Streams definitions and TTL settings have consistency-mode-specific synchronization behavior; see [Multi-Region eventual consistency (MREC)](global-tables-mrec.md) and [Multi-Region strong consistency (MRSC)](global-tables-mrsc.md). Other settings are not automatically synchronized between replicas unless otherwise documented.

## DynamoDB Accelerator (DAX)
<a name="V2globaltables_HowItWorks.dax"></a>

Writes to global table replicas bypass DynamoDB Accelerator (DAX) and update DynamoDB directly. A DAX cache associated with a replica can therefore serve stale data until its cached item expires and is refreshed.

## Considerations for managing global tables
<a name="management-considerations"></a>

You cannot delete a table used as the source for adding a new global table replica until 24 hours after the new replica was created. Replica removal, Region disablement, and other mode-specific lifecycle behavior are described on the [Multi-Region eventual consistency (MREC)](global-tables-mrec.md) and [Multi-Region strong consistency (MRSC)](global-tables-mrsc.md) pages. While DynamoDB is adding a replica, changes to encryption-key settings remain blocked until the operation completes, even if a new replica reports `ACTIVE`.