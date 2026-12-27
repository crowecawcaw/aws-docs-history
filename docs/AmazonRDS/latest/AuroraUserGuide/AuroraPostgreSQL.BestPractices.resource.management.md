

# Improved resource management in Aurora PostgreSQL

Aurora PostgreSQL includes several protections that keep a DB instance available when a workload consumes more memory or CPU than the instance can sustain. Each protection acts on the specific activity causing the pressure. You can configure each one independently.

These features are available in the following Aurora PostgreSQL versions:


| Feature | Provisioned instances | Aurora serverless instances | 
| --- | --- | --- | 
| Memory management | 11.20, 12.15, 13.11, 14.8, 15.3 and higher versions | 13.15, 14.12, 15.7, 16.3 and higher versions | 
| Connection resource limits | 15.20, 16.16, 17.12, 18.7 and higher versions | 15.20, 16.16, 17.12, 18.7 and higher versions | 
| Availability protection | 15.20, 16.16, 17.12, 18.7 and higher versions | 15.20, 16.16, 17.12, 18.7 and higher versions | 

The key features of resource management are as follows:
+ Cancelling database transactions that request more memory when the system is approaching critical memory pressure.
+ Cancelling the transaction of a connection that exceeds its configured memory limit.
+ Cancelling the transaction of a connection that exceeds its configured CPU limit.
+ Reducing load on a DB instance that cannot complete writes to storage, so that it can recover without a failover.
+ Essential PostgreSQL launchers and background workers such as autovacuum workers are always protected.

## Memory management
<a name="AuroraPostgreSQL.BestPractices.resource.management.memory"></a>

When customer workloads use up all available free memory, the operating system may restart the database to protect resources, leading to temporary unavailability. Memory management in Aurora PostgreSQL proactively cancels certain transactions when the system experiences high memory pressure, helping to maintain database stability.

The system is said to be under critical memory pressure, when it exhausts all the physical memory and is about to exhaust the swap. In these circumstances, any transaction that requests memory will be cancelled in an effort to immediately reduce memory pressure in the DB instance.

An error message is displayed when a transaction is cancelled due to insufficient memory as shown in the following example:

```
ERROR:  out of memory
DETAIL:  Failed on request of size 16777216.
```

SQLSTATE: `53200` (`out_of_memory`)

## Connection resource limits
<a name="AuroraPostgreSQL.BestPractices.resource.management.connection.limits"></a>

Aurora PostgreSQL can limit the memory and CPU that a single database connection uses. Each limit cancels the transaction of a connection that exceeds it, leaving all other connections unaffected.

An error message is displayed when a transaction is cancelled, as shown in the following examples:

```
ERROR:  connection memory limit exceeded
DETAIL:  Transaction canceled because the connection's memory allocation would reach 379623 kB, greater than the rds.aurora_connection_max_memory_limit setting of 131072 kB.
```

SQLSTATE: `53200` (`out_of_memory`)

```
ERROR:  connection CPU limit exceeded
DETAIL:  Transaction canceled because the connection's CPU usage reached 96% of a core, greater than the rds.aurora_connection_max_cpu_limit setting of 80%.
```

SQLSTATE: `53400` (`configuration_limit_exceeded`)

## Availability protection
<a name="AuroraPostgreSQL.BestPractices.resource.management.availability.protection"></a>

When a DB instance cannot complete writes to storage, the instance can become unresponsive, leading to a failover. Availability protection detects this condition and reduces load on the instance by blocking new transactions or cancelling transactions that are contributing to the condition.

An error message is displayed when a transaction is blocked or cancelled, as shown in the following examples:

```
ERROR:  new transaction blocked due to degraded database performance
DETAIL:  Database write progress is stalled. New transactions are temporarily blocked to allow recovery.
```

SQLSTATE: `53P01` (`transaction_blocked_for_availability`)

```
ERROR:  transaction cancelled due to degraded database performance
DETAIL:  Database write progress is stalled. Transaction has been cancelled to allow recovery.
```

SQLSTATE: `53P02` (`transaction_cancelled_for_availability`)

## Handling resource management parameters
<a name="AuroraPostgreSQL.BestPractices.resource.management.configuring"></a>

**To turn off memory management**  
This feature is turned on by default. To turn it off, connect to the Aurora PostgreSQL DB cluster with `psql` and use the `SET` statement for the parameter values as mentioned below.

**Note**  
We recommend that you keep memory management enabled. This helps prevent potential out-of-memory errors that may lead to workload-induced database restarts due to memory exhaustion.


| Aurora PostgreSQL versions | Parameter | Default | Command to turn off memory management at session level | 
| --- | --- | --- | --- | 
| 11.20, 11.21, 12.15, 12.16, 13.11, 13.12, 14.8, 14.9, 15.3, 15.4 | `rds.memory_allocation_guard` | `false` | `SET rds.memory_allocation_guard = true;` | 
| 12.17, 13.13, 14.10, 15.5, and higher versions | `rds.enable_memory_management` | `true` | `SET rds.enable_memory_management = false;` | 

**Note**  
The `rds.memory_allocation_guard` parameter has been deprecated in Aurora PostgreSQL 12.17, 13.13, 14.10, 15.5, and higher versions.

Setting the values of these parameters in the DB cluster parameter group prevents the queries from being canceled. For more information about DB cluster parameter group, see [Parameter groups for Amazon Aurora](USER_WorkingWithParamGroups.md).

**To turn on connection resource limits**  
Both limits are turned off by default. To turn them on, set the parameters in the DB cluster parameter group. The limits apply to all connections in the DB cluster. The memory limit is in kilobytes and must be `-1` or at least `131072` (128 MB). The CPU limit is a percentage of one CPU core, not of the whole DB instance. CPU usage is measured every second.


| Aurora PostgreSQL versions | Parameter | Default | Example value in the DB cluster parameter group | 
| --- | --- | --- | --- | 
| 15.20, 16.16, 17.12, 18.7 and higher versions | `rds.aurora_connection_max_memory_limit` | `-1` (Disabled) | `131072` | 
| 15.20, 16.16, 17.12, 18.7 and higher versions | `rds.aurora_connection_max_cpu_limit` | `-1` (Disabled) | `80` | 

**Note**  
These limits can only be set by a user with the `rds_superuser` role, and don't apply to users with that role.

**To turn off availability protection**  
This feature is turned on by default. The following table shows how to turn off the availability protection feature:


| Aurora PostgreSQL versions | Parameter | Default | Command to turn off availability protection at session level | 
| --- | --- | --- | --- | 
| 15.20, 16.16, 17.12, 18.7 and higher versions | `rds.enable_availability_protection` | `true` | `SET rds.enable_availability_protection = false;` | 

## Limitations
<a name="AuroraPostgreSQL.BestPractices.resource.management.limitations"></a>
+ Memory management is not supported in the db.t3.medium instance class.
+ On Aurora serverless, availability protection takes effect only when the DB instance has scaled to its maximum *Aurora capacity unit* (ACU) setting.