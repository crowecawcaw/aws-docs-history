

# Database cluster groups for Aurora reference

Use this reference to find the exact syntax, columns, values, or limits for a database cluster group for Aurora. The pages cover the group's SQL statements and functions, the system tables and session variables of the routing layer, the error codes and SQLSTATE codes that the routing endpoint returns, statement compatibility, and quotas and limits. Each topic covers Aurora MySQL and, where it applies, Aurora PostgreSQL.

The reference has the following pages:
+ [Scaleout SQL reference](databaseclustergroups-sql-reference.md): the syntax and parameters of each statement, and on Aurora PostgreSQL each function, that belongs to a database cluster group for Aurora.
+ [System tables for database cluster groups for Aurora](databaseclustergroups-system-views.md): the tables, and on Aurora PostgreSQL a view, that you query at the routing endpoint for member clusters, data mappings, sessions, router users, and data movement jobs.
+ [Variables, character sets, and statements the routing layer answers](databaseclustergroups-session-variables.md): the session variables (Aurora MySQL) or session parameters (Aurora PostgreSQL) that the routing layer reads, holds, or forwards, its character set or encoding rules, and the statements that it answers itself.
+ [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md): the error codes (Aurora MySQL) and SQLSTATE codes (Aurora PostgreSQL) that the routing endpoint returns, with their message texts and causes, by error family.
+ [Routing layer metrics reference for database cluster groups for Aurora](databaseclustergroups-metrics-reference.md): the CloudWatch routing layer metrics that a database cluster group for Aurora publishes, with the description, unit, and statistic for each one.
+ [Statement compatibility](databaseclustergroups-compatibility.md): the Aurora MySQL and Aurora PostgreSQL statements that work through the routing endpoint, and how drivers, ORMs, and tools work with it.
+ [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md): requirements, quotas, limits, and supported versions.

Each member cluster is an Aurora DB cluster, so the Aurora reference and quotas also apply to it. For the Aurora quotas, see [Quotas and constraints for Amazon Aurora](CHAP_Limits.md). For the concepts behind these pages, see [Architecture of a database cluster group for Aurora](databaseclustergroups-architecture.md).

**Topics**
+ [Scaleout SQL reference](databaseclustergroups-sql-reference.md)
+ [System tables for database cluster groups for Aurora](databaseclustergroups-system-views.md)
+ [Variables, character sets, and statements the routing layer answers](databaseclustergroups-session-variables.md)
+ [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md)
+ [Routing layer metrics reference for database cluster groups for Aurora](databaseclustergroups-metrics-reference.md)
+ [Statement compatibility](databaseclustergroups-compatibility.md)
+ [Drivers, ORMs, and tools](databaseclustergroups-drivers-orms.md)