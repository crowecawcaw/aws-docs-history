

# Example workloads

The following examples use the dataset from [Preparing a test dataset](databaseclustergroups-fw-dataset.md) and `dbcg_load.lua` from [A sysbench script for a database cluster group for Aurora](databaseclustergroups-first-workload.md#databaseclustergroups-fw-sysbench-script). Each one gives its goal, the commands, and what to look for. Each command runs on the load generator host and connects to the routing endpoint with the options from [Connection options](databaseclustergroups-first-workload.md#databaseclustergroups-fw-sysbench-connection).

Run long workloads in a `tmux` session, and save each run's output with its start time in UTC. Before each workload, run a short check with a few threads, and confirm that it reports no errors:

------
#### [ Aurora MySQL ]

```bash
sysbench dbcg_load.lua --mysql-host={{ROUTING_ENDPOINT}} --mysql-port=3306 --mysql-user={{ROUTER_USER}} \
  --mysql-password={{PASSWORD}} --mysql-ssl=REQUIRED --mysql-db=lt \
  --tables=4 --table_size=1000000 --mysql-ignore-errors=63927,63923,63928,1412,1317,1180,1927,2013,2006 \
  --report-interval=10 \
  --threads=4 --time=10 run
```

------
#### [ Aurora PostgreSQL ]

```bash
sysbench dbcg_load.lua --db-driver=pgsql --pgsql-host={{ROUTING_ENDPOINT}} --pgsql-port=5432 --pgsql-user={{ROUTER_USER}} \
  --pgsql-password={{PASSWORD}} --pgsql-sslmode=require --pgsql-db=lt \
  --tables=4 --table_size=1000000 --retry_sqlstates=57014 \
  --report-interval=10 \
  --threads=4 --time=10 run
```

------

## Steady reads
<a name="databaseclustergroups-fw-examples-steady"></a>

**Goal.** Send a steady read load through the routing endpoint, with more reads on one table, and see the load land on the member clusters that the data mappings name.

One process reads only table 1. The other spreads its reads over tables 2, 3, and 4. Member cluster A holds tables 1 and 2, as the following diagram shows. The diagram uses Aurora MySQL names, and the layout is the same on Aurora PostgreSQL.

![Member cluster A holds tables lt.sbtest1 and lt.sbtest2, and member cluster B holds lt.sbtest3 and lt.sbtest4, each in its own collocation. (Aurora MySQL)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/dbcg-fw-dataset-layout.png)


------
#### [ Aurora MySQL ]

```bash
# hot table, on member cluster A
sysbench dbcg_load.lua --mysql-host={{ROUTING_ENDPOINT}} --mysql-port=3306 --mysql-user={{ROUTER_USER}} \
  --mysql-password={{PASSWORD}} --mysql-ssl=REQUIRED --mysql-db=lt \
  --tables=4 --table_size=1000000 --mysql-ignore-errors=63927,63923,63928,1412,1317,1180,1927,2013,2006 \
  --report-interval=10 \
  --table_set=1 --threads=32 --time=3600 run &
sleep 10
# the other tables
sysbench dbcg_load.lua --mysql-host={{ROUTING_ENDPOINT}} --mysql-port=3306 --mysql-user={{ROUTER_USER}} \
  --mysql-password={{PASSWORD}} --mysql-ssl=REQUIRED --mysql-db=lt \
  --tables=4 --table_size=1000000 --mysql-ignore-errors=63927,63923,63928,1412,1317,1180,1927,2013,2006 \
  --report-interval=10 \
  --table_set=2,3,4 --threads=32 --time=3600 run &
```

------
#### [ Aurora PostgreSQL ]

```bash
# hot table, on member cluster A
sysbench dbcg_load.lua --db-driver=pgsql --pgsql-host={{ROUTING_ENDPOINT}} --pgsql-port=5432 --pgsql-user={{ROUTER_USER}} \
  --pgsql-password={{PASSWORD}} --pgsql-sslmode=require --pgsql-db=lt \
  --tables=4 --table_size=1000000 --retry_sqlstates=57014 \
  --report-interval=10 \
  --table_set=1 --threads=32 --time=3600 run &
sleep 10
# the other tables
sysbench dbcg_load.lua --db-driver=pgsql --pgsql-host={{ROUTING_ENDPOINT}} --pgsql-port=5432 --pgsql-user={{ROUTER_USER}} \
  --pgsql-password={{PASSWORD}} --pgsql-sslmode=require --pgsql-db=lt \
  --tables=4 --table_size=1000000 --retry_sqlstates=57014 \
  --report-interval=10 \
  --table_set=2,3,4 --threads=32 --time=3600 run &
```

------

**Look for.** Each process reports steady transactions per second (`tps`) and no errors. Member cluster A, which holds tables 1 and 2, serves about two-thirds of the reads when the two processes report a similar `tps`. To compare the member clusters, see [Checking a run](#databaseclustergroups-fw-examples-check).

## Reads and writes
<a name="databaseclustergroups-fw-examples-readwrite"></a>

**Goal.** Run transactions and writes the way your application does. This workload changes the dataset.

------
#### [ Aurora MySQL ]

```bash
sysbench dbcg_load.lua --mysql-host={{ROUTING_ENDPOINT}} --mysql-port=3306 --mysql-user={{ROUTER_USER}} \
  --mysql-password={{PASSWORD}} --mysql-ssl=REQUIRED --mysql-db=lt \
  --tables=4 --table_size=1000000 --mysql-ignore-errors=63927,63923,63928,1412,1317,1180,1927,2013,2006 \
  --report-interval=10 \
  --point_selects=5 --write_pct=10 --threads=64 --time=1800 run
```

------
#### [ Aurora PostgreSQL ]

```bash
sysbench dbcg_load.lua --db-driver=pgsql --pgsql-host={{ROUTING_ENDPOINT}} --pgsql-port=5432 --pgsql-user={{ROUTER_USER}} \
  --pgsql-password={{PASSWORD}} --pgsql-sslmode=require --pgsql-db=lt \
  --tables=4 --table_size=1000000 --retry_sqlstates=57014 \
  --report-interval=10 \
  --point_selects=5 --write_pct=10 --threads=64 --time=1800 run
```

------

Each read event is a transaction of five point selects on one table, and 10 percent of events update one row. To test a scaleout table, add `--scaleout=sbtest`. The statements name `sbtest`, the scaleout table from [Creating and mapping the dataset](databaseclustergroups-fw-dataset.md#databaseclustergroups-fw-dataset-create), in the database that `--mysql-db=lt` or `--pgsql-db=lt` selects. The routing layer routes each statement by its `id`. On Aurora MySQL, `sbtest` is `lt.sbtest`.

**Look for.** No error `1235` on Aurora MySQL and no SQLSTATE `0A000` on Aurora PostgreSQL, because no transaction spans member clusters.

## A workload during a data move
<a name="databaseclustergroups-fw-examples-move"></a>

To see what your application sees while a collocation moves to another member cluster and cuts over, run reads, read transactions, and writes while you rebalance the dataset. For the steps and what to look for, see [Running a data movement operation](databaseclustergroups-fw-data-movement.md).

## Checking a run
<a name="databaseclustergroups-fw-examples-check"></a>

With `--report-interval=10`, sysbench prints a line every 10 seconds, for example:

```
[ 10s ] thds: 4 tps: 197.66 qps: 197.66 (r/w/o: 197.66/0.00/0.00) lat (ms,95%): 1.25 err/s: 0.00 reconn/s: 0.00
```

Check the following:
+ `tps` and the 95th percentile latency (`lat`) stay steady from one line to the next.
+ **Aurora MySQL:** `err/s` counts the errors in `--mysql-ignore-errors` that sysbench retried, except `2013` and `2006`, which sysbench counts in `reconn/s` after it reconnects. It stays at 0 except around a data movement cutover. Each retry also shows in `reconn/s`, because the script reopens the connection before it. Any other error stops the run. To find the cause, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

  **Aurora PostgreSQL:** `err/s` counts each failed statement that sysbench retried: the driver's own list (`40001`, `40P01`, and `23505`) and the SQLSTATEs in `--retry_sqlstates`. It stays at 0 except around a data movement cutover. `reconn/s` counts the reconnects that the script makes before each retry, so it rises with `err/s`. The script's scheduled reconnects every 90 to 120 seconds aren't counted. For a retried error outside the driver's own list, such as `57014`, sysbench still prints a `FATAL` line with the failed query, and the run goes on. Any other error stops the run. To find the cause, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).
+ **Aurora MySQL:** Connect directly to each member cluster and run `SHOW GLOBAL STATUS LIKE 'Questions';` twice, a minute apart, and compare the increase on each member cluster. The member cluster that holds the busier tables shows the larger increase. The counts include statements that the routing layer sends, so compare the member clusters with each other, not with sysbench's `qps`.

  **Aurora PostgreSQL:** Connect directly to each member cluster and run `SELECT sum(xact_commit + xact_rollback) FROM pg_stat_database;` twice, a minute apart, and compare the increase on each member cluster. The member cluster that holds the busier tables shows the larger increase. The routing endpoint refuses queries on `pg_stat_database`, so use a direct connection. The counts include every session on the member cluster, so compare the member clusters with each other, not with sysbench's `tps`.