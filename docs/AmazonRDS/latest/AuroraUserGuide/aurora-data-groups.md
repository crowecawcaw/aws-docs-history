

# Working with Aurora data groups

Aurora data groups give developers of multi-tenant applications control over each tenant's data inside an Aurora DB cluster. This makes multi-tenant architectures easier to manage and to run cost-efficiently on a DB cluster. Each tenant can be represented as a data group. You can encrypt each data group with its own KMS key and monitor its load. You can also move a data group to another DB cluster, and restore it from a backup, either on its own or with other data groups. With data group endpoints, applications keep the same endpoint when a data group moves.

**Note**  
Aurora data groups is in preview release and is subject to change. At preview, data groups are available only for Aurora PostgreSQL version 19 Beta 4 in the Amazon RDS preview environment. For more information, see [Working with the database preview environment](working-with-the-apg-database-preview-environment.md).

**Topics**
+ [Overview of Aurora data groups](aurora-data-groups-overview.md)
+ [Prerequisites for using Aurora data groups](aurora-data-groups-prereqs.md)
+ [Getting started with Aurora data groups](aurora-data-groups-getting-started.md)
+ [Aurora data groups requirements and considerations](aurora-data-groups-reqs-limits.md)
+ [Managing roles for data groups](aurora-data-groups-users.md)
+ [Creating or migrating databases in a data group](aurora-data-groups-using.md)
+ [Data group endpoints](aurora-data-groups-endpoints.md)
+ [Creating a data group](aurora-data-groups-creating.md)
+ [Viewing data groups](aurora-data-groups-viewing.md)
+ [Moving a data group to another DB cluster](aurora-data-groups-moving.md)
+ [Deleting a data group](aurora-data-groups-deleting.md)
+ [Encrypting data groups in Amazon Aurora](aurora-data-groups-encrypting.md)
+ [Backing up and restoring DB clusters with data groups](aurora-data-groups-backup.md)
+ [Monitoring data groups](aurora-data-groups-monitoring.md)
+ [Aurora data groups reference](aurora-data-groups-reference.md)