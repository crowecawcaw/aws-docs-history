

# Using database cluster groups for Aurora

Database cluster groups for Aurora let you manage multiple Aurora DB clusters as a group, simplifying operations and scaling, while preserving the flexibility and control of independent DB clusters. You can coordinate operations across related member clusters, including rolling minor version upgrades, maintenance, backups, and monitoring, and restore related member clusters to a consistent point in time. For applications that partition data across DB clusters, you can enable an optional routing layer that evaluates and directs requests to the member cluster holding the data, using your chosen partitioning strategy. As demand changes, you can add member clusters to increase capacity, move data to balance demand, or consolidate member clusters to reduce costs. You can add Aurora MySQL DB clusters on version 8.4.900 and Aurora PostgreSQL DB clusters on version 19.0 to a database cluster group without copying data, and you can add DB instances to a cluster only after it joins the group.

**Note**  
Database cluster groups for Aurora are in preview release and are subject to change. For more information, see Betas and Previews in the [AWS Service Terms](https://aws.amazon.com/service-terms/) on the AWS website.  
At preview, database cluster groups for Aurora PostgreSQL are available only for Aurora PostgreSQL version 19.0 in the Amazon RDS preview environment. For more information, see [Working with the database preview environment](working-with-the-apg-database-preview-environment.md). A DB cluster can't be a member of a database cluster group for Aurora and have Aurora data groups enabled at the same time. For more information about data groups, see [Working with Aurora data groups](aurora-data-groups.md).

**Topics**
+ [Overview of database cluster groups for Aurora](databaseclustergroups-what-is.md)
+ [Architecture of a database cluster group for Aurora](databaseclustergroups-architecture.md)
+ [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md)
+ [Getting started with database cluster groups for Aurora](databaseclustergroups-getting-started.md)
+ [Designing data placement](databaseclustergroups-choosing-routing.md)
+ [Managing data placement](databaseclustergroups-placement.md)
+ [Connecting to the routing endpoint](databaseclustergroups-connecting.md)
+ [Managing a database cluster group for Aurora](databaseclustergroups-managing.md)
+ [Monitoring database cluster groups for Aurora](databaseclustergroups-monitoring.md)
+ [Running your first workload through the routing endpoint](databaseclustergroups-first-workload.md)
+ [Security in database cluster groups for Aurora](databaseclustergroups-security.md)
+ [Troubleshooting database cluster groups for Aurora](databaseclustergroups-troubleshooting.md)
+ [Database cluster groups for Aurora reference](databaseclustergroups-reference.md)