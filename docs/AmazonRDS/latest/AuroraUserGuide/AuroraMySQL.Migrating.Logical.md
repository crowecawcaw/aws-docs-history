

# Logical migration to Aurora MySQL by using MySQL Shell

A logical migration exports the data from the source and loads it into a new DB cluster, so you can change the major version as you migrate. The MySQL Shell utilities `util.dumpInstance` and `util.dumpSchemas` dump tables in parallel chunks. `util.loadDump` loads them in parallel and can build secondary indexes after the data. Before you start, run the checks in [Preparing to migrate to Aurora MySQL](AuroraMySQL.Migrating.Prepare.md). To install MySQL Shell on the client host, see [Installing MySQL Shell](https://dev.mysql.com/doc/mysql-shell/26.10/en/mysql-shell-install.html) in the MySQL Shell documentation.

## Step 1: Dump the source
<a name="AuroraMySQL.Migrating.Logical.Dump"></a>

Run MySQL Shell on an Amazon EC2 instance in the DB cluster's AWS Region that can reach the source. The following commands dump the whole instance, without user accounts, to a local directory or to an Amazon S3 prefix.

### Local directory
<a name="AuroraMySQL.Migrating.Logical.Dump.Local"></a>

The client host needs free space for the whole dump (see *Local disk space* in [Prechecks for all migrations](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Checks)).

```
mysqlsh {{admin}}@{{source-host}} -- util dump-instance {{/backup/dump1}} \
    --threads={{16}} --users=false --targetVersion={{mysql-compatible-version}}
```

### Amazon S3
<a name="AuroraMySQL.Migrating.Logical.Dump.S3"></a>

The dump goes straight to the bucket, so you don't need local space for it.

```
mysqlsh {{admin}}@{{source-host}} -- util dump-instance {{migration/dump1}} \
    --s3BucketName={{amzn-s3-demo-bucket}} --s3Region={{us-east-1}} \
    --threads={{16}} --users=false --targetVersion={{mysql-compatible-version}}
```

MySQL Shell finds AWS credentials the same way that the AWS CLI does: from environment variables, the `default` profile in `~/.aws/credentials` and `~/.aws/config`, or the IAM role of the Amazon EC2 instance. To use another profile, add `--s3Profile={{profile-name}}`. For the full list of credential sources and the order in which MySQL Shell checks them, see [S3-compatible Storage](https://dev.mysql.com/doc/mysql-shell/26.10/en/mysql-shell-cloud-service-configuration-s3api.html) in the MySQL Shell documentation.

Set `--s3Region` to the bucket's AWS Region for both the dump and the load. MySQL Shell doesn't get the Region from the IAM role. Without `--s3Region`, it uses `AWS_REGION` or `~/.aws/config`. Otherwise, it uses US East (N. Virginia), and it fails with a 301 error if the bucket is in another Region.

Set `--targetVersion` to the MySQL-compatible version of the Aurora MySQL version that you load into (see [Prechecks for all migrations](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Checks)). By default, MySQL Shell checks the dump and gives compatibility advice for its own version, not for the DB cluster.

To dump only some schemas, use `util dump-schemas {{sales,inventory}} --outputUrl={{output-location}}`.

The dump is consistent: it briefly takes a global read lock at the start, so start it when no long queries are running. If the dump user can't take a global read lock, for example on an RDS for MySQL source, MySQL Shell locks the tables that it dumps instead and reports a warning. Writes to those tables wait until it releases the lock.

The dump's `@.json` file records the binlog position and GTID set that you need to replicate after the load. To read it from a dump in Amazon S3, run `aws s3 cp s3://{{amzn-s3-demo-bucket}}/{{migration/dump1}}/@.json -` and look for the following fields:

```json
"binlogFile": "mysql-bin.000042",
"binlogPosition": 157,
"gtidExecuted": "3e11fa47-71ca-11e1-9e33-c80aa9429562:1-5243"
```

For information about how to start replication from these values, see [Replicating and cutting over to Aurora MySQL](AuroraMySQL.Migrating.Replicate.md).

**Definers and accounts.** Find the definers and accounts that won't work on the DB cluster as described in [Definers and privileges](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Definers). Either create those accounts on the DB cluster before the load, or adjust the dump with `--compatibility`. The master user's `rds_superuser_role` lets the load keep another account as the definer: `SET_USER_ID` on Aurora MySQL version 3, and `SET_ANY_DEFINER` and `ALLOW_NONEXISTENT_DEFINER` on version 8.4. If the definer accounts exist on the DB cluster, the load keeps the definers, and you don't need `strip_definers`. Otherwise, create the definer accounts first or use `strip_definers`:

```
mysqlsh {{admin}}@{{source-host}} -- util dump-instance {{migration/dump1}} \
    --s3BucketName={{amzn-s3-demo-bucket}} --s3Region={{us-east-1}} --threads={{16}} \
    --targetVersion={{mysql-compatible-version}} \
    --compatibility=strip_definers,skip_invalid_accounts,strip_tablespaces
```
+ `strip_definers` removes the `DEFINER` clause, so the loading account becomes the definer, and changes views and routines from `SQL SECURITY DEFINER` to `SQL SECURITY INVOKER`. Callers then need privileges on the underlying objects. If your security model depends on definer rights, change the definers yourself instead.
+ `skip_invalid_accounts` drops accounts that use unsupported authentication plugins or have no password. 
+ `strip_tablespaces` removes `TABLESPACE` clauses. Use it if any table is in a general tablespace, because the master user can't create tablespaces, and the load otherwise fails with MySQL error 3510. To find these tables, see [Additional prechecks for logical migration](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Logical).
+ These options don't remove privileges that the master user can't grant, such as `SUPER`, `FILE`, or `SHUTDOWN`. An account with those privileges is still valid, so `skip_invalid_accounts` keeps it. Handle those accounts when you load them, as described in [Step 2: Load the dump into the DB cluster](#AuroraMySQL.Migrating.Logical.Load).

## Step 2: Load the dump into the DB cluster
<a name="AuroraMySQL.Migrating.Logical.Load"></a>

Create the DB cluster with the parameter groups from [Preparing the target DB cluster](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Target) and the settings in [Configuring the DB cluster for the load](AuroraMySQL.BestPractices.BulkLoad.md#AuroraMySQL.BestPractices.BulkLoad.Target). Keep `local_infile` at its default of 1 in the DB cluster's parameter groups, because `util.loadDump` uses `LOAD DATA LOCAL INFILE`. If binary logging is on for the DB cluster, also set `log_bin_trust_function_creators` to 1 so that the load can create functions and triggers. Then load the dump from the location where you wrote it:

### Local directory
<a name="AuroraMySQL.Migrating.Logical.Load.Local"></a>

```
mysqlsh {{admin}}@{{cluster-endpoint}} -- util load-dump {{/backup/dump1}} \
    --threads={{16}} --deferTableIndexes=all --progressFile={{/tmp/load-progress.json}}
```

### Amazon S3
<a name="AuroraMySQL.Migrating.Logical.Load.S3"></a>

```
mysqlsh {{admin}}@{{cluster-endpoint}} -- util load-dump {{migration/dump1}} \
    --s3BucketName={{amzn-s3-demo-bucket}} --s3Region={{us-east-1}} --threads={{16}} \
    --deferTableIndexes=all --progressFile={{/tmp/load-progress.json}}
```

If you set `log_bin_trust_function_creators` to 1, decide after the load whether to keep it.

**Accounts.** To migrate accounts, dump without `--users=false`, and then load them with `loadUsers`. Exclude the DB cluster's master user and any other account that already exists on the DB cluster or that you don't want. Some source accounts might have privileges that the master user can't grant, such as `SUPER`, `FILE`, or `SHUTDOWN`. Find them with the query in [User accounts with unsupported privileges](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.ExtMySQL.Prechecks.Users). Then either change or exclude those accounts, or set `handleGrantErrors` to choose what the load does with them.

Instead of `loadUsers`, you can also print the accounts' `CREATE USER` and `GRANT` statements on the source with [pt-show-grants](https://docs.percona.com/percona-toolkit/pt-show-grants.html) (on the Percona website). Leave out the DB cluster's master user and the system accounts, for example `pt-show-grants --ignore {{admin}}@%,root@localhost,mysql.infoschema@localhost,mysql.session@localhost,mysql.sys@localhost`. Otherwise, the statements set the master user's password to the source account's password, and a password that Secrets Manager manages for the master user stops working. Remove the privileges that the master user can't grant, and then run the statements on the DB cluster before the load.

The `handleGrantErrors` option accepts the following values:
+ `abort` (the default) stops the load at the first `GRANT` that fails, with MySQL error 1045 (access denied). Objects that the load hasn't reached yet don't exist on the DB cluster.
+ `ignore` creates the account with only the privileges that the master user can grant, and continues the load.
+ `drop_account` drops the account and continues the load.

With `ignore` or `drop_account`, check the MySQL Shell log after the load for the accounts and grants that it skipped. The following example loads accounts and keeps each account with its grantable privileges:

```javascript
util.loadDump("{{migration/dump1}}", {s3BucketName: "{{amzn-s3-demo-bucket}}",
    s3Region: "{{us-east-1}}",
    threads: {{16}}, loadUsers: true, excludeUsers: ["'{{admin}}'"],
    handleGrantErrors: "{{ignore}}"})
```

The following table lists the options that you most often need.


| Option | Use | 
| --- | --- | 
| --threads | Parallel threads for dump and load, up to the client host's vCPUs. | 
| --deferTableIndexes=all | Load rows with only the primary key, then add secondary indexes. For when to defer and when not to, see [Secondary indexes: building them after or during the load](AuroraMySQL.BestPractices.BulkLoad.md#AuroraMySQL.BestPractices.BulkLoad.Indexes). | 
| --progressFile | After an interruption, run the same command again. The load skips the steps that it already completed. | 
| --dryRun=true | Check a dump or load without writing data. | 
| --ignoreVersion=true | Allow a load when the source and target major versions aren't consecutive, after you run the upgrade checker. | 
| --skipBinlog=true | If binary logging is on for the DB cluster, turn it off for the load sessions. The master user can do this. | 

Don't use `updateGtidSet`. It sets `gtid_purged` directly, which the master user can't do, so the load fails with an access denied error. On Aurora MySQL version 3 and higher, the master user can set `gtid_purged` only with the [mysql.rds\_gtid\_purged (Aurora MySQL version 3)](mysql-stored-proc-gtid.md#mysql_rds_gtid_purged) stored procedure. Instead, set the dump's `gtidExecuted` with that procedure and replicate with GTID auto-position, or start replication from the binlog file and position in the dump. See [Replicating and cutting over to Aurora MySQL](AuroraMySQL.Migrating.Replicate.md).

For all options, see [Instance Dump Utility, Schema Dump Utility, and Table Dump Utility](https://dev.mysql.com/doc/mysql-shell/26.10/en/mysql-shell-utilities-dump-instance-schema.html) and [Dump Loading Utility](https://dev.mysql.com/doc/mysql-shell/26.10/en/mysql-shell-utilities-load-dump.html) in the MySQL Shell documentation.

After the load, replicate and cut over. For more information, see [Replicating and cutting over to Aurora MySQL](AuroraMySQL.Migrating.Replicate.md). If the load fails, see [Troubleshooting Aurora MySQL migration errors](AuroraMySQL.Migrating.Troubleshooting.md).