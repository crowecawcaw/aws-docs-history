

# Deduplication and backup storage size

For recovery points created through a backup appliance (see [Using AWS Backup for on-premises and self-managed resources](backup-onprem.md)), AWS Backup deduplicates your backup data. The appliance compresses data in transit to reduce the bytes it sends. *Deduplication* stores identical blocks of data, called *chunks*, only once, no matter how many backups or resources contain them. This reduces the amount of storage your backups consume.

For more information about AWS Backup pricing, see [Pricing](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html#pricing).

## How storage size is measured
<a name="local-vault-dedupe-measured"></a>

AWS Backup measures cloud storage for these recovery points on *back-end terabytes* (BETB), the bytes stored after deduplication, measured at their uncompressed size.
+ **Raw size (also called front-end, or logical, size)** – The total size of your data before deduplication.
+ **Back-end terabytes (BETB)** – The storage actually consumed after duplicate chunks are removed. This is the basis that AWS Backup meters.
+ **Deduplication ratio** – The raw size divided by the back-end size. A higher ratio means greater savings.

For example, at a 2:1 deduplication ratio, your data consumes half as many back-end bytes as its raw size.

## Shared chunks are counted once
<a name="local-vault-dedupe-shared-chunks"></a>

When a chunk is shared across resources or recovery points in a vault, AWS Backup counts it exactly once and attributes it to a single recovery point.

Deduplication works within one vault and one resource type. If you copy the same resource into two vaults, each vault stores its own copy of the data.

For example, suppose two virtual machines share some of their data. Without deduplication, a 2 MB backup and a 1.5 MB backup consume 3.5 MB. With deduplication across the two resources, you are measured on 2.5 MB total, a saving of 1 MB.