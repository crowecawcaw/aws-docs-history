

# Stored procedures for databases for RDS for Db2

The built-in stored procedures described in this topic manage databases for Amazon RDS for Db2. To run these procedures, the master user must first connect to the `rdsadmin` database.

These stored procedures are used in a variety of tasks. This list isn't exhaustive.
+ [Common tasks for databases](db2-managing-databases.md)
+ [Creating databases with EBCDIC collation](db2-ebcdic.md)
+ [Collecting information about databases](db2-managing-databases.md#db2-collecting-info-db)
+ [Modifying database configuration parameters](db2-supported-parameters.md#db2-modifying-parameters-db2-commands)
+ [Migrating from Linux to Linux](db2-migration-linux-linux.md)

Refer to the following built-in stored procedures for information about their syntax, parameters, usage notes, and examples.

**Topics**
+ [rdsadmin.create\_database](#db2-sp-create-database)
+ [rdsadmin.copy\_active\_logs](#db2-sp-copy-active-logs)
+ [rdsadmin.deactivate\_database](#db2-sp-deactivate-database)
+ [rdsadmin.activate\_database](#db2-sp-activate-database)
+ [rdsadmin.reactivate\_database](#db2-sp-reactivate-database)
+ [rdsadmin.drop\_database](#db2-sp-drop-database)
+ [rdsadmin.rename\_database](#db2-sp-rename-database)
+ [rdsadmin.update\_db\_param](#db2-sp-update-db-param)
+ [rdsadmin.set\_configuration](#db2-sp-set-configuration)
+ [rdsadmin.show\_configuration](#db2-sp-show-configuration)
+ [rdsadmin.backup\_database](#db2-sp-backup-database)
+ [rdsadmin.restore\_database](#db2-sp-restore-database)
+ [rdsadmin.rollforward\_database](#db2-sp-rollforward-database)
+ [rdsadmin.rollforward\_status](#db2-sp-rollforward-status)
+ [rdsadmin.complete\_rollforward](#db2-sp-complete-rollforward)
+ [rdsadmin.db2pd\_command](#db2-sp-db2pd-command)
+ [rdsadmin.force\_application](#db2-sp-force-application)
+ [rdsadmin.set\_archive\_log\_retention](#db2-sp-set-archive-log-retention)
+ [rdsadmin.show\_archive\_log\_retention](#db2-sp-show-archive-log-retention)
+ [rdsadmin.list\_archive\_log\_information](#db2-sp-list-archive-log-information)
+ [rdsadmin.enable\_archive\_log\_copy](#db2-sp-enable_archive_log_copy)
+ [rdsadmin.disable\_archive\_log\_copy](#db2-sp-disable_archive_log_copy)
+ [rdsadmin.fgac\_command](#db2-sp-fgac-command)
+ [rdsadmin.db2support\_command](#db2-sp-db2support-command)
+ [rdsadmin.alter\_stogroup](#db2-sp-alter-stogroup)
+ [rdsadmin.enable\_database\_insights](#db2-sp-enable-database-insights)
+ [rdsadmin.disable\_database\_insights](#db2-sp-disable-database-insights)

## rdsadmin.create\_database
<a name="db2-sp-create-database"></a>

Creates a database.

### Syntax
<a name="db2-sp-create-database-syntax"></a>

```
db2 "call rdsadmin.create_database(
    '{{database_name}}',
    '{{database_page_size}}',
    '{{database_code_set}}',
    '{{database_territory}}',
    '{{database_collation}}',
    '{{database_autoconfigure_str}}',
    '{{database_non-restrictive}}')"
```

### Parameters
<a name="db2-sp-create-database-parameters"></a>

**Note**  
This stored procedure doesn't validate the combination of required parameters. When you call [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status), the user-defined function could return an error because of a combination of `database_codeset`, `database_territory`, and `database_collation` that is not valid. For more information, see [Choosing the code page, territory, and collation for your database](https://www.ibm.com/docs/en/db2/11.5?topic=support-choosing-code-page-territory-collation-your-database) in the IBM Db2 documentation.

The following parameter is required:

{{database\_name}}  
The name of the database to create. The data type is `varchar`.

The following parameters are optional:

{{database\_page\_size}}  
The default page size of the database. Valid values: `4096`, `8192`, `16384`, `32768`. The data type is `integer`. The default is `8192`.  
Amazon RDS supports write atomicity for 4 KiB, 8 KiB, and 16 KiB pages. In contrast, 32 KiB pages risk *torn writes*, or partial data being written to the disk. If you use 32 KiB pages, we recommend that you enable point-in-time recovery and automated backups. Otherwise, you run the risk of being unable to recover from torn pages. For more information, see [Introduction to backups](USER_WorkingWithAutomatedBackups.md) and [Restoring a DB instance to a specified time for Amazon RDS](USER_PIT.md).

{{database\_code\_set}}  
The code set for the database. The data type is `varchar`. The default is `UTF-8`.

{{database\_territory}}  
The two-letter country code for the database. The data type is `varchar`. The default is `US`.

{{database\_collation}}  
The collation sequence that determines how character strings stored in the database are sorted and compared. The data type is `varchar`.  
Valid values:   
+ `COMPATIBILITY` – An IBM Db2 Version 2 collation sequence.
+ `EBCDIC_819_037` – ISO Latin code page, collation; CCSID 037 (EBCDIC US English).
+ `EBCDIC_819_500` – ISO Latin code page, collation; CCSID 500 (EBCDIC International).
+ `EBCDIC_850_037` – ASCII Latin code page, collation; CCSID 037 (EBCDIC US English).
+ `EBCDIC_850_500` – ASCII Latin code page, collation; CCSID 500 (EBCDIC International).
+ `EBCDIC_932_5026` – ASCII Japanese code page, collation; CCSID 5026 (EBCDIC US English).
+ `EBCDIC_932_5035` – ASCII Japanese code page, collation; CCSID 5035 (EBCDIC International).
+ `EBCDIC_1252_037` – Windows Latin code page, collation; CCSID 037 (EBCDIC US English).
+ `EBCDIC_1252_500` – Windows Latin code page, collation; CCSID 500 (EBCDIC International).
+ `IDENTITY` – Default collation. Strings are compared byte for byte.
+ `IDENTITY_16BIT` – The Compatibility Encoding Scheme for UTF-16: 8-bit (CESU-8) collation sequence. For more information, see [Unicode Technical Report \#26](https://www.unicode.org/reports/tr26/tr26-4.html) on the Unicode Consortium website.
+ `NLSCHAR` – Only for use with the Thai code page (CP874).
+ `SYSTEM` – If you use `SYSTEM`, the database uses the collation sequence automatically for `database_codeset` and `database_territory`.
The default is `IDENTITY`.  
Additionally, RDS for Db2 supports the following groups of collations: `language-aware-collation` and `locale-sensitive-collation`. For more information, see [Choosing a collation for a Unicode database](https://www.ibm.com/docs/en/db2/11.5?topic=collation-choosing-unicode-database) in the IBM Db2 documentation.

{{database\_autoconfigure\_str}}  
The `AUTOCONFIGURE` command syntax, for example, `'AUTOCONFIGURE APPLY DB'`. The data type is `varchar`. The default is an empty string or null.  
For more information, see [AUTOCONFIGURE command](https://www.ibm.com/docs/en/db2/11.5?topic=cc-autoconfigure) in the IBM Db2 documentation.

{{database\_non-restrictive}}  
The granting of default authorities and privileges within the database. The data type is `varchar`. The default is `N`.  
Valid values:  
+ `N` – The created database is restrictive and doesn't grant authorities or privileges.
+ `Y` – The created database is non-restrictive and grants a set of permissions to the special group `PUBLIC`. For more information, see [Default privileges granted on creating a database](https://www.ibm.com/docs/en/db2/11.5.x?topic=ownership-default-privileges-granted-creating-database) in the IBM Db2 documentation.

### Usage notes
<a name="db2-sp-create-database-usage-notes"></a>

If you plan on modifying the `db2_compatibility_vector` parameter, modify the parameter before creating a database. For more information, see [Setting the db2\_compatibility\_vector parameter](db2-known-issues-limitations.md#db2-known-issues-limitations-db2-compatibility-vector).

Special considerations:
+ The `CREATE DATABASE` command sent to the Db2 instance uses the `RESTRICTIVE` option.
+ RDS for Db2 only uses `AUTOMATIC STORAGE` tablespaces.
+ RDS for Db2 uses the default values for `NUMSEGS` and `DFT_EXTENT_SZ`.
+ RDS for Db2 uses storage encryption and doesn't support database encryption.

For more information about these considerations, see [CREATE DATABASE command](https://www.ibm.com/docs/en/db2/11.5?topic=commands-create-database#:~:text=in%20the%20database.-,RESTRICTIVE,-If%20the%20RESTRICTIVE) in the IBM Db2 documentation.

Before calling `rdsadmin.create_database`, you must connect to the `rdsadmin` database. In the following example, replace {{master\_username}} and {{master\_password}} with your RDS for Db2 DB instance information:

```
db2 connect to rdsadmin user {{master_username}} using {{master_password}}
```

For information about checking the status of creating a database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.create_database`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-create-database-examples"></a>

The following example creates a database called `TESTJP` with a correct combination of the {{database\_code\_set}}, {{database\_territory}}, and {{database\_collation}} parameters for Japan:

```
db2 "call rdsadmin.create_database('TESTJP', 4096, 'IBM-437', 'JP', 'SYSTEM')"
```

## rdsadmin.copy\_active\_logs
<a name="db2-sp-copy-active-logs"></a>

Copies RDS for Db2 database active logs to Amazon S3. The logs are uploaded to a directory under the location that you configured for `ARCHIVE_LOG_COPY_TARGET_S3_ARN`.

### Syntax
<a name="db2-sp-copy-active-logs-syntax"></a>

```
db2 "call rdsadmin.copy_active_logs(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-copy-active-logs-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to copy active logs for. The data type is `varchar`.

### Usage notes
<a name="db2-sp-copy-active-logs-usage-notes"></a>

Before calling `rdsadmin.copy_active_logs`, you must configure archive log copy for the database. For more information, see [Copying archive logs to Amazon S3](db2-managing-databases.md#db2-copying-archive-logs-to-s3).

Active log files are uploaded to your Amazon S3 bucket under {{s3\_prefix}}`rds-archive-log-copy/`{{dbi\_resource\_id}}`/`{{database\_name}}`-`{{database\_unique\_id}}`/active_logs_task_`{{task\_id}}`/`. The Amazon S3 prefix uses the configuration for `ARCHIVE_LOG_COPY_TARGET_S3_ARN`.

For information about checking the status of copying active logs, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

### Examples
<a name="db2-sp-copy-active-logs-examples"></a>

The following example copies active logs for a database called `TESTDB`.

```
db2 "call rdsadmin.copy_active_logs(?, 'TESTDB')"
```

## rdsadmin.deactivate\_database
<a name="db2-sp-deactivate-database"></a>

Deactivates a database.

### Syntax
<a name="db2-sp-deactivate-database-syntax"></a>

```
db2 "call rdsadmin.deactivate_database(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-deactivate-database-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to deactivate. The data type is `varchar`.

### Usage notes
<a name="db2-sp-deactivate-database-usage-notes"></a>

You can deactivate databases to conserve memory resources or to make other database configuration changes. To bring deactivated databases back online, call the [rdsadmin.activate\_database](#db2-sp-activate-database) stored procedure.

You can't deactivate a database on a source DB instance during replication by calling the `rdsadmin.deactivate_database` stored procedure.

For information about checking the status of deactivating a database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.deactivate_database`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-deactivate-database-examples"></a>

The following example deactivates a database called `TESTDB`.

```
db2 "call rdsadmin.deactivate_database(?, 'TESTDB')"
```

## rdsadmin.activate\_database
<a name="db2-sp-activate-database"></a>

Activates a database.

For information about the differences between [rdsadmin.reactivate\_database](#db2-sp-reactivate-database) and `rdsadmin.activate_database`, see [Usage notes](#db2-sp-activate-database-usage-notes).

### Syntax
<a name="db2-sp-activate-database-syntax"></a>

```
db2 "call rdsadmin.activate_database(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-activate-database-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to activate. The data type is `varchar`.

### Usage notes
<a name="db2-sp-activate-database-usage-notes"></a>

All databases are activated by default when they are created. If you [deactivate]() a database on a standalone DB instance to conserve memory resources or to make other database configuration changes, call the `rdsadmin.activate_database` stored procedure to activate the database again.

This stored procedure only activates a database that is on a standalone DB instance and that was deactivated by calling the [rdsadmin.deactivate\_database](#db2-sp-deactivate-database) stored procedure. To activate a database on a replica source DB instance, you must call the [rdsadmin.reactivate\_database](#db2-sp-reactivate-database) stored procedure.

For information about checking the status of activating a database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.activate_database`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-activate-database-examples"></a>

The following example activates a database called `TESTDB`.

```
db2 "call rdsadmin.activate_database(?, 'TESTDB')"
```

## rdsadmin.reactivate\_database
<a name="db2-sp-reactivate-database"></a>

Reactivates a database.

For information about differences between [rdsadmin.activate\_database](#db2-sp-activate-database) and `rdsadmin.reactivate_database`, see [Usage notes](#db2-sp-reactivate-database-usage-notes).

### Syntax
<a name="db2-sp-reactivate-database-syntax"></a>

```
db2 "call rdsadmin.reactivate_database(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-reactivate-database-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to reactivate. The data type is `varchar`.

### Usage notes
<a name="db2-sp-reactivate-database-usage-notes"></a>

When you call the `rdsadmin.reactivate_database` stored procedure, the stored procedure first deactivates the database by calling the [rdsadmin.deactivate\_database](#db2-sp-deactivate-database) stored procedure, and then activates the database by calling the [rdsadmin.activate\_database](#db2-sp-activate-database) stored procedure.

After you make changes to database configurations, you might need to reactivate a database on an RDS for Db2 DB instance. To determine if you need to reactivate a database, connect to the database and run `db2 get db cfg show detail`.

For a database on a standalone DB instance, you can use the `rdsadmin.reactivate_database` store procedure to reactivate the database. Or, if you already called the [rdsadmin.deactivate\_database](#db2-sp-deactivate-database) stored procedure, you can call the [rdsadmin.activate\_database](#db2-sp-activate-database) stored procedure instead.

For a database on a replica source DB instance, you must use the `rdsadmin.reactivate_database` stored procedure to reactivate the database.

For information about checking the status of reactivating a database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.reactivate_database`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-reactivate-database-examples"></a>

The following example reactivates a database called `TESTDB`.

```
db2 "call rdsadmin.reactivate_database(?, 'TESTDB')"
```

## rdsadmin.drop\_database
<a name="db2-sp-drop-database"></a>

Drops a database.

### Syntax
<a name="db2-sp-drop-database-syntax"></a>

```
db2 "call rdsadmin.drop_database('{{database_name}}')"
```

### Parameters
<a name="db2-sp-drop-database-parameters"></a>

The following parameter is required:

{{database\_name}}  
The name of the database to drop. The data type is `varchar`.

### Usage notes
<a name="db2-sp-drop-database-usage-notes"></a>

You can drop a database by calling `rdsadmin.drop_database` only if the following conditions are met:
+ You didn't specify the name of the database when you created your RDS for Db2 DB instance by using either the Amazon RDS console or the AWS CLI. For more information, see [Creating a DB instance](USER_CreateDBInstance.md#USER_CreateDBInstance.Creating).
+ You created the database by calling the [rdsadmin.create\_database](#db2-sp-create-database) stored procedure.
+ You restored the database from an offline or backed-up image by calling the [rdsadmin.restore\_database](#db2-sp-restore-database) stored procedure.

Before calling `rdsadmin.drop_database`, you must connect to the `rdsadmin` database. In the following example, replace {{master\_username}} and {{master\_password}} with your RDS for Db2 DB instance information:

```
db2 connect to rdsadmin user {{master_username}} using {{master_password}}
```

For information about checking the status of dropping a database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.drop_database`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-drop-database-examples"></a>

The following example drops a database called `TESTDB`:

```
db2 "call rdsadmin.drop_database('TESTDB')"
```

## rdsadmin.rename\_database
<a name="db2-sp-rename-database"></a>

The `rdsadmin.rename_database` stored procedure renames a database on your Amazon RDS for Db2 DB instance. The database keeps its data, so you don't need to back it up and restore it under a new name.

Before you call `rdsadmin.rename_database`, connect to the `rdsadmin` database with your master username and master password. In the following command, replace {{master\_username}} and {{master\_password}} with your own values.

```sql
db2 connect to rdsadmin user {{master_username}} using {{master_password}}
```

### Syntax
<a name="db2-sp-rename-database-syntax"></a>

Use this syntax:

```sql
db2 "call rdsadmin.rename_database(
    ?,
    '{{current_database_name}}',
    '{{new_database_name}}')"
```

### Parameters
<a name="db2-sp-rename-database-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter accepts only `?`.

The following input parameters are required:

{{current\_database\_name}}  
The name of the database to rename. The data type is `varchar`.

{{new\_database\_name}}  
The new name for the database. The data type is `varchar`.

### Usage notes
<a name="db2-sp-rename-database-usage-notes"></a>

For instructions on renaming a database, see [Renaming a database without restoring it](db2-managing-databases.md#db2-renaming-database).

#### Naming rules
<a name="db2-sp-rename-database-naming-rules"></a>

Both names must follow these rules:
+ Each name is 1 to 8 characters long.
+ Each name starts with a letter.
+ Each name contains only letters, digits, and underscores.

Amazon RDS for Db2 changes both names to uppercase.

#### Checking when you can rename a database
<a name="db2-sp-rename-database-refusals"></a>

The stored procedure doesn't rename the database in these cases. Instead, it returns the reason in the output parameter:
+ The DB instance has a read replica.
+ A read replica of the DB instance is being created.
+ You named the database when you created the DB instance.
+ Either name is `rdsadmin`.
+ The new name is the same as the current name.
+ A task that uses either name is running.
+ Another rename is running on the DB instance.
+ The database doesn't exist.
+ The database isn't ready.
+ The new name is already in use.

To rename a database on a DB instance that has a read replica, delete the read replica first. If a read replica is being created, wait for it to finish, and then delete it.

If a backup is running, then the rename task fails. Try again after the backup finishes.

For instructions on resolving the errors that `rdsadmin.rename_database` returns, see [Resolving rdsadmin.rename\_database errors](db2-troubleshooting.md#db2-troubleshooting-rename-database-sp-errors).

#### Accessing the database during a rename
<a name="db2-sp-rename-database-during"></a>

While a rename runs, other stored procedures that use either name don't run. Most of them return one of the following messages:

```text
A rename involving this database is in progress. Try again later.
A rename involving database {{database_name}} is in progress. Try again later.
```

When you rename a database, all connections to it end, and the rename rolls back any work that isn't committed. Commit your work before you start.

Connections to the old name fail first with `SQL1042C`. After the rename finishes, they fail with `SQL30061N`. This is expected.

For information about checking the status of a rename, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

#### Updating scripts and standby databases after a rename
<a name="db2-sp-rename-database-after"></a>

After the rename finishes, do the following:
+ If you have scripts or jobs that read archive logs from Amazon Simple Storage Service (Amazon S3), then update them. The database name in the Amazon S3 prefix changes, but the unique ID stays the same, as the following prefixes show:

  ```text
  Before: {{old_database_name}}-{{database_unique_id}}/
  After:  {{new_database_name}}-{{database_unique_id}}/
  ```
+ If you have scripts or jobs that read database-level audit logs from Amazon S3, then update them. New audit logs upload to a folder that has the new database name. Earlier audit logs stay in folders that have the old name.
+ If you use reverse log shipping to apply archive logs to an on-premises standby database, then rename the standby database to match.

#### Restoring to a point in time near a rename
<a name="db2-sp-rename-database-pitr"></a>

If automated backups are on, then each rename takes a snapshot of your DB instance. Until the snapshot finishes, the latest restorable time might fall behind. If you rename several databases in a row, then the gap grows.

A point-in-time restore uses the last snapshot before the restore time. If the restore time is after a rename but before the next snapshot finishes, then the restore uses a snapshot from before the rename, and the database has its old name. To use the new name, rename the database again on the restored DB instance.

### Example – Renaming a database
<a name="db2-sp-rename-database-examples"></a>

The following `db2` command renames `TESTDB` to `PRODDB`:

```sql
db2 "call rdsadmin.rename_database(?, 'TESTDB', 'PRODDB')"
```

## rdsadmin.update\_db\_param
<a name="db2-sp-update-db-param"></a>

Updates database parameters.

### Syntax
<a name="db2-sp-update-db-param-syntax"></a>

```
db2 "call rdsadmin.update_db_param(
    '{{database_name}}', 
    '{{parameter_to_modify}}', 
    '{{changed_value}}',
    '{{restart_database}}')"
```

### Parameters
<a name="db2-sp-update-db-param-parameters"></a>

The following parameters are required:

{{database\_name}}  
The name of the database to run the task for. The data type is `varchar`.

{{parameter\_to\_modify}}  
The name of the parameter to modify. The data type is `varchar`. For more information, see [Amazon RDS for Db2 parameters](db2-supported-parameters.md).

{{changed\_value}}  
The value to change the parameter value to. The data type is `varchar`.

The following parameter is optional:

{{restart\_database}}  
Specifies whether RDS restarts the database if a restart is necessary. The data type is `varchar`. To modify `logprimary` and `logfilsiz`, set this parameter to `'YES'`.

### Usage notes
<a name="db2-sp-update-db-param-usage-notes"></a>

For information about checking the status of updating database parameters, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.update_db_param`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-update-db-param-examples"></a>

**Example 1: Updating a parameter**

The following example updates the `archretrydelay` parameter to `100` for a database called `TESTDB`:

```
db2 "call rdsadmin.update_db_param(
    'TESTDB', 
    'archretrydelay', 
    '100')"
```

**Example 2: Deferring validation of objects**

The following example defers the validation of created objects on a database called `TESTDB` to avoid dependency checking:

```
db2 "call rdsadmin.update_db_param(
    'TESTDB', 
    'auto_reval', 
    'deferred_force')"
```

## rdsadmin.set\_configuration
<a name="db2-sp-set-configuration"></a>

Configures specific settings for the database.

### Syntax
<a name="db2-sp-set-configuration-syntax"></a>

```
db2 "call rdsadmin.set_configuration(
    '{{name}}',  
    '{{value}}')"
```

### Parameters
<a name="db2-sp-set-configuration-parameters"></a>

The following parameters are required:

{{name}}  
The name of the configuration setting. The data type is `varchar`.

{{value}}  
The value for the configuration setting. The data type is `varchar`.

### Usage notes
<a name="db2-sp-set-configuration-usage-notes"></a>

The following table shows the configuration settings that you can control with `rdsadmin.set_configuration`.


| Name | Description | 
| --- | --- | 
| `ARCHIVE_LOG_COPY_TARGET_S3_ARN` | Specifies the S3 bucket ARN where archive logs are copied. This setting applies to all databases on the DB instance that have [Copying archive logs to Amazon S3](db2-managing-databases.md#db2-copying-archive-logs-to-s3) enabled. | 
| `RDS_PASSWORD_MAX_LENGTH` | Specifies the maximum password length. The value must be between 8 and 128 characters. Default value is 128. | 
| `RDS_PASSWORD_MIN_LENGTH` | Specifies the minimum password length. The value must be between 8 and 128 characters. Default value is 8. | 
| `RDS_PASSWORD_MIN_NUMERIC` | Specifies the minimum number of numeric characters required in a password. The value must be between 0 and 128. Default value is 0. | 
| `RDS_PASSWORD_MIN_UPPER_CASE_CHAR` | Specifies the minimum number of uppercase characters required in a password. The value must be between 0 and 128. Default value is 0. | 
| `RDS_PASSWORD_MIN_LOWER_CASE_CHAR` | Specifies the minimum number of lowercase characters required in a password. The value must be between 0 and 128. Default value is 0. | 
| `RDS_PASSWORD_RULES` | Specifies the password rules configuration. Valid values are `DEFAULT` or `CUSTOM`. | 
| `RESTORE_DATABASE_NUM_BUFFERS` | The number of buffers to create during a restore operation. This value must be less than the total memory size of the DB instance class. If this setting isn't configured, Db2 determines the value to use during the restore operation. For more information, see [RESTORE DATABASE command](https://www.ibm.com/docs/en/db2/11.5?topic=commands-restore-database) in the IBM Db2 documentation. | 
| `RESTORE_DATABASE_NUM_MULTI_PATHS` | The number of paths (or I/O streams) to use during a restore from Amazon S3 operation. To use this configuration setting, you must have multiple backup files. This value can improve performance when restoring databases with large volumes of data because it restores multiple database backup files in parallel. We recommend that you set this value to match the number of your database backup files. For more information, see [BACKUP DATABASE command](https://www.ibm.com/docs/en/db2/11.5?topic=commands-backup-database) in the IBM Db2 documentation. | 
| `RESTORE_DATABASE_PARALLELISM` | The number of buffer manipulators to create during a restore operation. This value must be less than double the number of vCPUs for the DB instance. If this setting isn't configured, Db2 determines the value to use during the restore operation. For more information, see [RESTORE DATABASE command](https://www.ibm.com/docs/en/db2/11.5?topic=commands-restore-database) in the IBM Db2 documentation. | 
| `USE_STREAMING_RESTORE` | Specifies whether to stream backup data directly during restoration rather than first downloading the entire backup to your RDS for Db2 DB instance and then extracting it. Setting `USE_STREAMING_RESTORE` to `TRUE` significantly reduces storage requirements and can improve restore performance. This setting requires IBM Db2 engine version 11.5.9.0.sb00063198.r1 or higher, and Amazon S3 connectivity through your database's elastic network interface (ENI). For more information, see [Remote storage](https://www.ibm.com/docs/en/db2/11.5.x?topic=databases-remote-storage) in the IBM Db2 documentation. | 

**Note**  
The following behavior applies to the password configuration parameters:  
RDS for Db2 automatically sets `RDS_PASSWORD_RULES` to `CUSTOM` when any password parameter is set.
When you set `RDS_PASSWORD_RULES` to `DEFAULT`, RDS for Db2 resets all password parameters to their defaults.
You cannot set a password parameter to `NULL`. To reset all password parameters to their defaults, use `set_configuration('RDS_PASSWORD_RULES', 'DEFAULT')`.

### Examples
<a name="db2-sp-set-configuration-examples"></a>

**Example 1: Specifying number of buffers to create**

The following example sets the `RESTORE_DATABASE_NUM_BUFFERS` configuration to `150`.

```
db2 "call rdsadmin.set_configuration(
    'RESTORE_DATABASE_NUM_BUFFERS', 
    '150')"
```

**Example 2: Specifying number of buffer manipulators to create**

The following example sets the `RESTORE_DATABASE_PARALLELISM` configuration to `8`.

```
db2 "call rdsadmin.set_configuration(
    'RESTORE_DATABASE_PARALLELISM', 
    '8')"
```

**Example 3: Specifying number of paths or I/O streams to use during restore**

The following example sets the `RESTORE_DATABASE_NUM_MULTI_PATHS` configuration to `5`.

```
db2 "call rdsadmin.set_configuration(
    'RESTORE_DATABASE_NUM_MULTI_PATHS', 
    '5')"
```

**Example 4: Setting restoration to stream backup data**

The following example sets the `USE_STREAMING_RESTORE` configuration to `TRUE`.

```
db2 "call rdsadmin.set_configuration(
    'USE_STREAMING_RESTORE', 
    'TRUE')"
```

## rdsadmin.show\_configuration
<a name="db2-sp-show-configuration"></a>

Returns the current settings that you can set by using the stored procedure `rdsadmin.set_configuration`.

### Syntax
<a name="db2-sp-show-configuration-syntax"></a>

```
db2 "call rdsadmin.show_configuration(
    '{{name}}')"
```

### Parameters
<a name="db2-sp-show-configuration-parameters"></a>

The following parameter is optional:

{{name}}  
The name of the configuration setting to return information about. The data type is `varchar`.  
The following configuration names are valid:  
+ `RESTORE_DATABASE_NUM_BUFFERS` – The number of buffers to create during a restore operation.
+ `RESTORE_DATABASE_PARALLELISM` – The number of buffer manipulators to create during a restore operation.
+ `RESTORE_DATABASE_NUM_MULTI_PATHS` – The number of paths (or I/O streams) to use during a restore from Amazon S3 operation.
+ `USE_STREAMING_RESTORE` – Specifies whether to stream backup data directly during restoration rather than first downloading the entire backup data to your RDS for Db2 DB instance and then extracting it.

### Usage notes
<a name="db2-sp-show-configuration-usage-notes"></a>

If you don't specify the name of a configuration setting, `rdsadmin.show_configuration` returns information for all configuration settings that you can set by using the stored procedure `rdsadmin.set_configuration`.

### Examples
<a name="db2-sp-show-configuration-examples"></a>

The following example returns information about the current `RESTORE_DATABASE_PARALLELISM` configuration.

```
db2 "call rdsadmin.show_configuration(
    'RESTORE_DATABASE_PARALLELISM')"
```

## rdsadmin.backup\_database
<a name="db2-sp-backup-database"></a>

Backs up a database from an RDS for Db2 DB instance to an Amazon S3 bucket.

### Syntax
<a name="db2-sp-backup-database-syntax"></a>

```
db2 "call rdsadmin.backup_database(
    ?,
    '{{database_name}}', 
    '{{s3_bucket_name}}', 
    '{{s3_prefix}}', 
    '{{backup_type}}',
    '{{compression_option}}',
    '{{util_impact_priority}}', 
    '{{num_files}}',
    '{{parallelism}}',
    '{{num_buffers}}')"
```

### Parameters
<a name="db2-sp-backup-database-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameters are required:

{{database\_name}}  
The name of the target database on an RDS for Db2 DB instance to back up. The data type is `varchar`.  
The database must exist in the DB instance. You can't back up the `rdsadmin` database.

{{s3\_bucket\_name}}  
The name of the Amazon S3 bucket where you want your backup to reside. The data type is `varchar`.  
The S3 bucket must exist before calling `rdsadmin.backup_database`, be in the same AWS Region as the target database in the RDS for Db2 DB instance that you want to back up, and be accessible through the IAM role attached to the DB instance.

{{s3\_prefix}}  
The prefix of the path to Amazon S3 where RDS for Db2 uploads the backup files. The data type is `varchar`.  
The prefix is limited to 1024 characters. It must not include a leading or trailing slash (/). Because of a limitation with IBM  streaming to Amazon S3, we recommend that the prefix includes subdirectories.  
For better file management, RDS for Db2 creates extra directories after {{s3\_prefix}}. RDS for Db2 uploads all backup files to {{s3\_prefix/dbi\_resource\_id/db\_name}}. If you set {{num\_files}} higher than `1`, the {{db\_name}} directory will contain more than one backup file.  
The following is an example Amazon S3 location for backup files. In the example, `backups/daily` is the value set for the {{s3\_prefix}} parameter.  

```
backups/daily/db-5N7FXOY4GDP7RG2NSH2ZTAI2W4/SAMPLEDB
```

{{backup\_type}}  
The type of backup that determines if the database remains available during backup. The data type is `varchar`.  
Valid values:  
+ `OFFLINE` – The database is unavailable during backup. This type is faster, but it causes downtime. 
+ `ONLINE` – The database remains available during backup. By default, `ONLINE` is set to `INCLUDE LOGS`.

The following parameters are optional:

{{compression\_option}}  
The type of compression algorithm used that impacts backup time, CPU usage, and storage costs. The data type is `varchar`. The default is `NONE`.  
Valid values:  
+ `NONE` – The largest file size, the least CPU usage, and cheapest storage costs.
+ `STANDARD` – Standard Db2 compression. Uses `libdb2compr.so`.
+ `ZLIB` – Enhanced Db2 compression. Uses `libdb2zcompr.so`, but is more CPU-intensive and most expensive storage cost.

{{util\_impact\_priority}}  
The setting that controls the impact of the backup on the system resources. The data type is `integer`. Valid values: `1`–`100` (from low to high). The default is `50`.  
Lower values reduce the impact of the backup on the system resources, but might increase the time it takes to back up the database. Higher values might complete the backup of the database faster, but could affect other operations. The actual impact depends on the overall system utilization and the `util_impact_lim` setting. You can view and modify the `util_impact_lim` setting in parameter groups. For more information, see [Amazon RDS for Db2 parameters](db2-supported-parameters.md).

{{num\_files}}  
The number of parallel upload streams to Amazon S3. The data type is `integer`. Valid values: `1`–`256`.  
We recommend that you only set this parameter after observing the backup performance at the default that Amazon RDS automatically calculates. Higher values could improve performance for large backups, especially with high-bandwidth connections, but at a certain point, higher values degrade performance. Also, make sure to take into account your available system resources and network capacity.

{{parallelism}}  
The number of tablespaces that the backup utility can read in parallel. The data type is `integer`. Valid values: `1`–`256`.  
We recommend that you only set this parameter after observing the backup performance at the default that the Db2 engine automatically calculates as the optimal value. If you set this parameter, Amazon RDS validates against the available processors and won't execute the backup request if processing power is insufficient.

{{num\_buffers}}  
The number of buffers to use. The data type is `integer`. Valid values: `1`–`268435456`.  
We recommend that you only set this parameter after observing the backup performance at the default that Amazon RDS automatically calculates based on memory. If you set this parameter, Amazon RDS validates against the available memory and won't execute the backup request if available memory is insufficient. If you are backing up to multiple locations (`num_files` is set to more than `1`), then a higher number of buffers could improve performance. If you don't set `compression_option` to `NONE`, then you can improve performance by increasing `num_buffers` and `parallelism`.

### Usage notes
<a name="db2-sp-backup-database-usage-notes"></a>

This stored procedure creates asynchronous backup tasks that stream the backup of your database directly to your Amazon S3 bucket by using the Amazon S3 integration. You can make backups both from your local server or from an RDS for Db2 DB instance, stream them to Amazon S3, and then restore them wherever you want. For information about restoring a database to an RDS for Db2 DB instance, see [rdsadmin.restore\_database](#db2-sp-restore-database).

Before calling the stored procedure, review the following considerations:
+ You can only back up one database at a time.
+ You can't perform a backup and restore together on a DB instance.
+ Amazon S3 server-side encryption with AWS KMS (SSE-KMS) isn't supported. Even if the S3 bucket is set to SSE-KMS, the files uploaded to the S3 bucket won't use SSE-KMS encryption.
+ To stream the backup files to Amazon S3, you must have already configured the integration. For more information, see [Integrating an Amazon RDS for Db2 DB instance with Amazon S3](db2-s3-integration.md).
+ For an RDS for Db2 DB instance to be able to interact with Amazon S3, you must have a VPC and an Amazon S3 gateway endpoint for private subnets to use. For more information, see [Step 1: Create a VPC gateway endpoint for Amazon S3](db2-troubleshooting.md#db2-creating-endpoint) and [Step 2: Confirm that your VPC gateway endpoint for Amazon S3 exists](db2-troubleshooting.md#db2-confirming-endpoint).

Before calling `rdsadmin.backup_database`, you must connect to the `rdsadmin` database. In the following example, replace {{master\_username}} and {{master\_password}} with your RDS for Db2 DB instance information:

```
db2 connect to rdsadmin user {{master_username}} using {{master_password}}
```

After you back up your database, be sure to terminate the connection.

```
terminate
```

For information about checking the status of backing up a database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.backup_database`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-backup-database-examples"></a>

All the examples back up a database called `MYDB` to the Amazon S3 bucket called `amzn-s3-demo-bucket` and set the {{s3\_prefix}} to `backups/daily`.

**Example \#1: Specifying database offline and unavailable with median utilization and a single upload stream**

In the following example, the database is offline, which is faster but means that the database is unavailable during backup. The example performs no compression of the files, has median impact on system resources, and uses a single upload stream to Amazon S3.

```
db2 call "rdsadmin.backup_database(
    ?, 
    'MYDB',
    'amzn-s3-demo-bucket', 
    'backups/daily',
    'OFFLINE',
    'NONE', 
    50, 
    1)"
```

**Example \#2: Specifying database online and available with enhanced compression, median utilization, and few parallel upload streams**

In the following example, the database in online and available during backup. The example performs enhanced compression, which results in a small file size, but is CPU-intensive. It has a slightly higher than median impact on system resources and uses five upload streams to Amazon S3.

```
db2 call "rdsadmin.backup_database(
    ?, 
    'MYDB',
    'amzn-s3-demo-bucket', 
    'backups/daily',
    'ONLINE',
    'ZLIB', 
    60, 
    5)"
```

**Example \#3: Specifying database offline and unavailable with defaults and system calculations**

In the following example, the database is offline, which is faster but means that the database is unavailable during backup. The example uses the default compression of the files and impact on system resources. It also allows RDS for Db2 to calculate the number of parallel upload streams to Amazon S3, tablespaces to read in parallel, and buffers to use.

```
db2 "call rdsadmin.backup_database(
    ?, 
    'MYDB', 
    'amzn-s3-demo-bucket',
    'backups/daily', 
    'OFFLINE')"
```

**Example \#4: Specifying database offline and unavailable with no compression, high utilization, and custom calculations**

In the following example, the database is offline, which is faster but means that the database is unavailable during backup. The example performs no compression of the files, has a high impact on system resources, and uses 20 upload streams to Amazon S3. It sets the maximum number of tablespaces to read in parallel, which can cause the backup request to fail if processing power is insufficient. It also sets the maximum number of buffers to use, which can cause the backup request to fail if memory is insufficient.

```
db2 "call rdsadmin.backup_database(
    ?, 
    'MYDB', 
    'amzn-s3-demo-bucket', 
    'backups/daily', 
    'OFFLINE', 
    'NONE', 
    90, 
    20, 
    256, 
    268435456)"
```

## rdsadmin.restore\_database
<a name="db2-sp-restore-database"></a>

Restores a database from an Amazon S3 bucket to your RDS for Db2 DB instance.

### Syntax
<a name="db2-sp-restore-database-syntax"></a>

```
db2 "call rdsadmin.restore_database(
    ?,
    '{{database_name}}', 
    '{{s3_bucket_name}}', 
    '{{s3_prefix}}', 
    {{restore_timestamp}}, 
    '{{backup_type}}')"
```

### Parameters
<a name="db2-sp-restore-database-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameters are required:

{{database\_name}}  
The name of the target database to restore in RDS for Db2. The data type is `varchar`.  
For example, if the source database name was `TESTDB` and you set {{database\_name}} to `NEWDB`, then Amazon RDS restores `NEWDB` as the source database.

{{s3\_bucket\_name}}  
The name of the Amazon S3 bucket where your backup resides. The data type is `varchar`.

{{s3\_prefix}}  
The prefix to use for file matching during download. The data type is `varchar`.  
If this parameter is empty, then all files in the Amazon S3 bucket will be processed. The following is an example prefix:  

```
backupfolder/SAMPLE.0.rdsdb.DBPART000.20230615010101
```

{{restore\_timestamp}}  
The timestamp of the database backup image. The data type is `varchar`.  
The timestamp is included in the backup file name. For example, `20230615010101` is the timestamp for the file name `SAMPLE.0.rdsdb.DBPART000.20230615010101.001`.

{{backup\_type}}  
The type of backup. The data type is `varchar`. Valid values: `OFFLINE`, `ONLINE`.  
Use `ONLINE` for near-zero downtime migrations. For more information, see [Migrating from Linux to Linux for Amazon RDS for Db2](db2-migration-linux-linux.md).

### Usage notes
<a name="db2-sp-restore-database-usage-notes"></a>

You can use this stored procedure to migrate a Db2 database to an RDS for Db2 DB instance. For more information, see [Using AWS services to migrate data from Db2 to Amazon RDS for Db2](db2-migration-approaches.md). You can also use this stored procedure to create multiple copies of the same database with different database names that use the same restore image.

Before calling the stored procedure, review the following considerations: 
+ Before restoring a database, you must provision storage space for your RDS for Db2 DB instance that is greater than the original Db2 database on disk. If you enabled `USE_STREAMING_RESTORE`, then when you restore your backup, Amazon RDS streams the backup files directly from your S3 bucket to your RDS for Db2 DB instance. If you don't enable `USE_STREAMING_RESTORE`, you must provision storage space for your RDS for Db2 DB instance that is equal to or greater than the sum of the backup size plus the original Db2 database on disk. For more information, see [Insufficient disk space](db2-troubleshooting.md#restore-database-sp-insufficient-disk-space).
+ When you restore the backup, Amazon RDS extracts the backup file on your RDS for Db2 DB instance. Each backup file must be 5 TB or smaller. If a backup file exceeds 5 TB, then you must split the backup file into smaller files. 
+ To restore all files using the `rdsadmin.restore_database` stored procedure, don't include the file number suffix after the timestamp in the file names. For example, the {{s3\_prefix}} `backupfolder/SAMPLE.0.rdsdb.DBPART000.20230615010101` restores the following files:

  ```
  SAMPLE.0.rdsdb.DBPART000.20230615010101.001
  SAMPLE.0.rdsdb.DBPART000.20230615010101.002
  SAMPLE.0.rdsdb.DBPART000.20230615010101.003
  SAMPLE.0.rdsdb.DBPART000.20230615010101.004
  SAMPLE.0.rdsdb.DBPART000.20230615010101.005
  ```
+ RDS for Db2 doesn't support non-automatic storage. For more information, see [Tablespaces not restored](db2-troubleshooting.md#restore-database-sp-tablespaces-not-restored).
+ RDS for Db2 doesn't support non-fenced routines. For more information, see [Non-fenced routines not allowed](db2-troubleshooting.md#restore-database-sp-non-fenced-routines).
+ To improve the performance of database restore operations, you can configure the number of buffers, buffer manipulators, and the number of multiple backup paths for RDS to use. To optimize storage usage and to potentially improve performance, you can also directly stream a backup from Amazon S3. To check the current configuration, use [rdsadmin.show\_configuration](#db2-sp-show-configuration). To change the configuration, use [rdsadmin.set\_configuration](#db2-sp-set-configuration).

To bring the database online and apply additional transaction logs after restoring the database, see [rdsadmin.rollforward\_database](#db2-sp-rollforward-database).

For information about checking the status of restoring your database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

For error messages returned when calling `rdsadmin.restore_database`, see [Stored procedure errors](db2-troubleshooting.md#db2-troubleshooting-stored-procedures).

### Examples
<a name="db2-sp-restore-database-examples"></a>

The following example restores an offline backup with a single file or multiple files that have the {{s3\_prefix}} `backupfolder/SAMPLE.0.rdsdb.DBPART000.20230615010101`:

```
db2 "call rdsadmin.restore_database(
    ?,
    'SAMPLE',
    'amzn-s3-demo-bucket',
    'backupfolder/SAMPLE.0.rdsdb.DBPART000.20230615010101',
    20230615010101,
    'OFFLINE')"
```

## rdsadmin.rollforward\_database
<a name="db2-sp-rollforward-database"></a>

Brings the database online and applies additional transaction logs after restoring a database by calling [rdsadmin.restore\_database](#db2-sp-restore-database).

### Syntax
<a name="db2-sp-rollforward-database-syntax"></a>

```
db2 "call rdsadmin.rollforward_database(
    ?,
    '{{database_name}}',
    '{{s3_bucket_name}}', 
    {{s3_prefix}}, 
    '{{rollforward_to_option}}', 
    '{{complete_rollforward}}')"
```

### Parameters
<a name="db2-sp-rollforward-database-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameters are required:

{{database\_name}}  
The name of the database to perform the operation on. The data type is `varchar`.

{{s3\_bucket\_name}}  
The name of the Amazon S3 bucket where your backup resides. The data type is `varchar`.

{{s3\_prefix}}  
The prefix to use for file matching during download. The data type is `varchar`.  
If this parameter is empty, then all files in the S3 bucket will be downloaded. The following is an example prefix:  

```
logsfolder/
```
The S3 prefix must point to a location that contains only Db2 archive log files in the standard naming format (`S{{sequence}}.LOG`, for example `S0000001.LOG`). If the prefix contains non-archive-log files, such as backup images, metadata files, or other objects, the rollforward operation fails with an error. Use a dedicated S3 prefix for archive logs that is separate from your backup files.

The following input parameters are optional:

{{rollforward\_to\_option}}  
The point to which you want to roll forward. The data type is `varchar`. Valid values: `END_OF_LOGS`, `END_OF_BACKUP` with the timestamp in the format `YYYY-MM-DD-HH.MM.SS`. The default is `END_OF_LOGS`.

{{complete\_rollforward}}  
Specifies whether to complete the roll-forward process. The data type is `varchar`. The default is `TRUE`.  
If `TRUE`, then after completion, the database is online and accessible. If `FALSE`, then the database remains in a `ROLL-FORWARD PENDING` state.

### Usage notes
<a name="db2-sp-rollforward-database-usage-notes"></a>

You can use `rds.rollforward_database` for an online backup with include logs that are produced on-premises in many different scenarios.

**Scenario 1: Restoring the database, rolling forward the included logs, and bringing the database online**

After `rdsadmin.restore_database()` completes, use the syntax in [Example 1](#db2-sp-rollforward-database-examples) to bring the database with transaction logs online.

**Scenario 2: Bringing the database online but not rolling forward the included logs. **

After `rdsadmin.restore_database()` completes, use the syntax in [Example 2](#db2-sp-rollforward-database-examples) to bring the database without the transaction logs online.

**Scenario 3: Rolling forward the included logs in the backup, and applying additional transaction logs as they are produced on-premises**

After `rdsadmin.restore_database()` completes, use the syntax in [Example 3 or Example 4](#db2-sp-rollforward-database-examples) to rollforward logs without bringing the database online.

If you set `complete_rollforward` to `FALSE`, then your database is in a `ROLL-FORWARD PENDING` state and offline. To bring the database online, you must call [rdsadmin.complete\_rollforward](#db2-sp-complete-rollforward).

For information about checking the status of rolling forward the database, see [rdsadmin.rollforward\_status](#db2-sp-rollforward-status).

**Important**  
The S3 prefix that you specify for `rdsadmin.rollforward_database` must contain only archive log files in the `S{{sequence}}.LOG` format. Don't place backup images, metadata files, or other non-log objects at the same S3 prefix that you use for rollforward. If non-archive-log files are present in the prefix, the rollforward operation fails. Store your archive logs in a dedicated prefix that is separate from your database backup files.

### Examples
<a name="db2-sp-rollforward-database-examples"></a>

**Example 1: Bringing database with transaction logs online**

The following example rolls forward to an online backup of the database with transaction logs and then brings the database online:

```
db2 "call rdsadmin.rollforward_database(
    ?,
    null,
    null,
    'END_OF_LOGS',
    'TRUE')"
```

**Example 2: Bringing database without transaction logs online **

The following example rolls forward to an online backup of the database without transaction logs, and then brings the database online:

```
db2 "call rdsadmin.rollforward_database(
    ?,
    'TESTDB',
    'amzn-s3-demo-bucket',
    'archiveLogs/',
    'END_OF_BACKUP',
    'TRUE')"
```

**Note**  
The `archiveLogs/` prefix must contain only archive log files in the `S{{sequence}}.LOG` format.

**Example 3: Not bringing database with transaction logs online **

The following example rolls forward to an online backup of the database with transaction logs, and then doesn't bring the database online:

```
db2 "call rdsadmin.rollforward_database(
    ?,
    'TESTDB',
    null,
    'archiveLogs/TESTDB',
    'END_OF_LOGS',
    'FALSE')"
```

**Note**  
When `s3_bucket_name` is null, the rollforward uses log files already present on the DB instance from a previous restore with included logs. When you specify an `s3_prefix`, ensure that it contains only archive log files.

**Example 4: Not bringing database with additional transaction logs online **

The following example rolls forward to an online backup of the database with additional transaction logs, and then doesn't bring the database online:

```
db2 "call rdsadmin.rollforward_database(
    ?,
    'TESTDB',
    'amzn-s3-demo-bucket',
    'logsfolder/S0000155.LOG',
    'END_OF_LOGS',
    'FALSE')"
```

## rdsadmin.rollforward\_status
<a name="db2-sp-rollforward-status"></a>

Returns the output of `ROLLFORWARD DATABASE {{database_name}} QUERY STATUS`.

### Syntax
<a name="db2-sp-rollforward-status-syntax"></a>

```
db2 "call rdsadmin.rollforward_status(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-rollforward-status-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to perform the operation on. The data type is `varchar`.

### Usage notes
<a name="db2-sp-rollforward-status-usage-notes"></a>

After you call [rdsadmin.rollforward\_database](#db2-sp-rollforward-database), you can call `rdsadmin.rollforward_status` to check on the status of the rollforward in the database.

For information about checking the status of this stored procedure, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

## rdsadmin.complete\_rollforward
<a name="db2-sp-complete-rollforward"></a>

Brings database online from a `ROLL-FORWARD PENDING` state.

### Syntax
<a name="db2-sp-complete-rollforward-syntax"></a>

```
db2 "call rdsadmin.complete_rollforward(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-complete-rollforward-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database that you want to bring online. The data type is `varchar`.

### Usage notes
<a name="db2-sp-complete-rollforward-usage-notes"></a>

If you called [rdsadmin.rollforward\_database](#db2-sp-rollforward-database) with `complete_rollforward` set to `FALSE`, then your database is in a `ROLL-FORWARD PENDING` state and offline. To complete the roll-forward process and bring the database online, call `rdsadmin.complete_rollforward`.

For information about checking the status of completing the rollforward process, see [rdsadmin.rollforward\_status](#db2-sp-rollforward-status).

### Examples
<a name="db2-sp-complete-rollforward-examples"></a>

The following example brings the TESTDB database online:

```
db2 "call rdsadmin.complete_rollforward(
    ?,
    'TESTDB')"
```

## rdsadmin.db2pd\_command
<a name="db2-sp-db2pd-command"></a>

Collects information about an RDS for Db2 database.

### Syntax
<a name="db2-sp-db2pd-command-syntax"></a>

```
db2 "call rdsadmin.db2pd_command(
                '{{db2pd_cmd}}',
                '{{s3_bucket_name}}',
                '{{s3_prefix}}')"
```

### Parameters
<a name="db2-sp-db2pd-command-parameters"></a>

The following input parameter is required:

{{db2pd\_cmd}}  
The name of the `db2pd` command that you want to run. The data type is `varchar`.  
The parameter must start with a hyphen. For a list of parameters, see [db2pd - Monitor and troubleshoot Db2 database command](https://www.ibm.com/docs/en/db2/11.5?topic=commands-db2pd-monitor-troubleshoot-db2-engine-activities) in the IBM Db2 documentation.  
The following options aren't supported:  
+ `-addnode`
+ `-alldatabases`
+ `-alldbp`
+ `-alldbs`
+ `-allmembers`
+ `-alm_in_memory`
+ `-cfinfo`
+ `-cfpool`
+ `-command`
+ `-dbpartitionnum`
+ `-debug`
+ `-dump`
+ `-file | -o`
+ `-ha`
+ `-interactive`
+ `-member`
+ `-pages`
**Note**  
`-pages summary` is supported.
+ `-pdcollection`
+ `-stack`
+ `-totalmem`
The `file` suboption isn't supported, for example, `db2pd -db testdb -tcbstats file=tcbstat.out`.  
The use of the `stacks` option isn't supported, for example, `db2pd -edus interval=5 top=10 stacks`.

The following parameters are optional:

{{s3\_bucket\_name}}  
The name of the Amazon S3 bucket where you want to upload the output file. The data type is `varchar`. If neither {{s3\_bucket\_name}} nor {{s3\_prefix}} is provided, the collected information can be retrieved by calling [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

{{s3\_prefix}}  
The prefix of the path to Amazon S3 where RDS for Db2 uploads the output files. The data type is `varchar`. If prefix is specified, {{s3\_bucket\_name}} must also be provided. If omitted while {{s3\_bucket\_name}} is present, the output file is uploaded to the root directory of the specified bucket.

### Usage notes
<a name="db2-sp-db2pd-command-usage-notes"></a>

This stored procedure gathers information that can help with monitoring and troubleshooting RDS for Db2 databases.

The stored procedure uses the IBM `db2pd` utility to run various commands. The `db2pd` utility requires `SYSADM` authorization, which the RDS for Db2 master user doesn't have. However, with the Amazon RDS stored procedure, the master user is able to use the utility to run various commands. For more information about the utility, see [db2pd - Monitor and troubleshoot Db2 database command](https://www.ibm.com/docs/en/db2/11.5?topic=commands-db2pd-monitor-troubleshoot-db2-engine-activities) in the IBM Db2 documentation.

The output is restricted to a maximum of 2 GB.

Before calling the stored procedure, review the following requirements:
+ To upload the output to Amazon S3, you must have already configured the integration. For more information, see [Integrating an Amazon RDS for Db2 DB instance with Amazon S3](db2-s3-integration.md).
+ For an RDS for Db2 DB instance to be able to interact with Amazon S3, you must have a VPC and an Amazon S3 gateway endpoint for private subnets to use. For more information, see [Step 1: Create a VPC gateway endpoint for Amazon S3](db2-troubleshooting.md#db2-creating-endpoint) and [Step 2: Confirm that your VPC gateway endpoint for Amazon S3 exists](db2-troubleshooting.md#db2-confirming-endpoint).
+ A valid Amazon S3 bucket destination is required for {{-everything}} and {{-repeat}} options.
+ For {{-repeat}} option: Default syntax is `'[command] -repeat [interval_seconds] [count]'`. The interval must be at least 1 second, and the count of execution must not exceed 100. The total execution time (`interval_seconds` × `count`) must not exceed 600 seconds. If no values are provided, the defaults are an interval of `5` seconds and a count of `10`.

For information about checking the status of collecting information about the database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

### Examples
<a name="db2-sp-db2pd-command-examples"></a>

**Example 1: Returning uptime of DB instance**

The following example returns the uptime of an RDS for Db2 DB instance:

```
db2 "call rdsadmin.db2pd_command('-')"
```

**Example 2: Returning uptime of database**

The following example returns the uptime of a database called `TESTDB`:

```
db2 "call rdsadmin.db2pd_command('-db TESTDB -')"
```

**Example 3: Returning memory usage of DB instance**

The following example returns the memory usage of an RDS for Db2 DB instance:

```
db2 "call rdsadmin.db2pd_command('-dbptnmem')"
```

**Example 4: Returning memory sets of DB instance and database**

The following example returns the memory sets of an RDS for Db2 DB instance and a database called `TESTDB`:

```
db2 "call rdsadmin.db2pd_command('-inst -db TESTDB -memsets')"
```

**Example 5: Returning repeated memory usage of DB instance**

The following example returns the memory usage of an RDS for Db2 DB instance every 10 seconds for 6 times:

```
db2 "call rdsadmin.db2pd_command(
                '-dbptnmem -repeat 10 6',
                'amzn-s3-demo-bucket',
                'db2pdResults')"
```

## rdsadmin.force\_application
<a name="db2-sp-force-application"></a>

Forces applications off of an RDS for Db2 database.

### Syntax
<a name="db2-sp-force-application-syntax"></a>

```
db2 "call rdsadmin.force_application(
    ?,
    '{{applications}}')"
```

### Parameters
<a name="db2-sp-force-application-parameters"></a>

The following output parameter is required: 

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{applications}}  
The applications that you want to force off of an RDS for Db2 database. The data type is `varchar`. Valid values: `ALL` or {{application\_handle}}.  
Separate the names of multiple applications with commas. Example: '{{application\_handle\_1}}, {{application\_handle\_2}}'.

### Usage notes
<a name="db2-sp-force-application-usage-notes"></a>

This stored procedure forces all applications off of a database so you can perform maintenance.

The stored procedure uses the IBM `FORCE APPLICATION` command. The `FORCE APPLICATION` command requires `SYSADM`, `SYSMAINT`, or `SYSCTRL` authorization, which the RDS for Db2 master user doesn't have. However, with the Amazon RDS stored procedure, the master user is able to use the command. For more information, see [FORCE APPLICATION command](https://www.ibm.com/docs/en/db2/11.1?topic=commands-force-application) in the IBM Db2 documentation.

For information about checking the status of forcing applications off of a database, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

### Examples
<a name="db2-sp-force-application-examples"></a>

**Example 1: Specifying all applications**

The following example forces all applications off of an RDS for Db2 database:

```
db2 "call rdsadmin.force_application(
    ?,
    'ALL')"
```

**Example 2: Specifying multiple applications**

The following example forces application handles `9991`, `8891`, and `1192` off of an RDS for Db2 database:

```
db2 "call rdsadmin.force_application(
    ?,
    '9991, 8891, 1192')"
```

## rdsadmin.set\_archive\_log\_retention
<a name="db2-sp-set-archive-log-retention"></a>

Configures the amount of time (in hours) to retain archive log files for the specified RDS for Db2 database.

### Syntax
<a name="db2-sp-set-archive-log-retention-syntax"></a>

```
db2 "call rdsadmin.set_archive_log_retention(
    ?,            
    '{{database_name}}',  
    '{{archive_log_retention_hours}}')"
```

### Parameters
<a name="db2-sp-set-archive-log-retention-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameters are required:

{{database\_name}}  
The name of the database to configure archive log retention for. The data type is `varchar`.

{{archive\_log\_retention\_hours}}  
The number of hours to retain the archive log files. The data type is `smallint`. The default is `0`, and the maximum is `840` (35 days).  
If the value is `0`, Amazon RDS doesn't retain the archive log files.

### Usage notes
<a name="db2-sp-set-archive-log-retention-usage-notes"></a>

By default, RDS for Db2 retains logs for 5 minutes. We recommend that if you use replication tools such as AWS DMS for change data capture (CDC) or IBM Q Replication, you set log retention in those tools for longer than 5 minutes.

You can view the current archive log retention setting by calling [rdsadmin.show\_archive\_log\_retention](#db2-sp-show-archive-log-retention).

You can't configure the archive log retention setting on the `rdsadmin` database.

### Examples
<a name="db2-sp-set-archive-log-retention-examples"></a>

**Example 1: Setting retention time**

The following example sets the archive log retention time for a database called `TESTDB` to 24 hours.

```
db2 "call rdsadmin.set_archive_log_retention(
    ?,
    'TESTDB', 
    '24')"
```

**Example 2: Disabling retention time**

The following example disables archive log retention for a database called `TESTDB`.

```
db2 "call rdsadmin.set_archive_log_retention(
    ?,
    'TESTDB', 
    '0')"
```

## rdsadmin.show\_archive\_log\_retention
<a name="db2-sp-show-archive-log-retention"></a>

Returns the current archive log retention setting for the specified database.

### Syntax
<a name="db2-sp-show-archive-log-retention-syntax"></a>

```
db2 "call rdsadmin.show_archive_log_retention(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-show-archive-log-retention-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to show the archive log retention setting for. The data type is `varchar`.

### Examples
<a name="db2-sp-show-archive-log-retention-examples"></a>

The following example shows the archive log retention setting for a database called `TESTDB`.

```
db2 "call rdsadmin.show_archive_log_retention(?,'TESTDB')"
```

## rdsadmin.list\_archive\_log\_information
<a name="db2-sp-list-archive-log-information"></a>

Returns details about the archive log files, such as the size, the creation date and time, and the name of individual log files for the specified database. It also returns the total storage amount used by the log files in the database.

### Syntax
<a name="db2-sp-list-archive-log-information-syntax"></a>

```
db2 "call rdsadmin.list_archive_log_information(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-list-archive-log-information-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to list archive log information for. The data type is `varchar`.

### Examples
<a name="db2-sp-list-archive-log-information-examples"></a>

The following example returns archive log information for a database called `TESTDB`.

```
db2 "call rdsadmin.list_archive_log_information(
    ?,
    'TESTDB')"
```

## rdsadmin.enable\_archive\_log\_copy
<a name="db2-sp-enable_archive_log_copy"></a>

Enables RDS Db2 database archive log copy to Amazon S3.

### Syntax
<a name="db2-sp-enable_archive_log_copy-syntax"></a>

```
db2 "call rdsadmin.enable_archive_log_copy(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-enable_archive_log_copy-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database for which to enable archive log copy to Amazon S3. The data type is `varchar`.

### Examples
<a name="db2-sp-enable_archive_log_copy-examples"></a>

The following example enables archive log copy for a database called `TESTDB`.

```
db2 "call rdsadmin.enable_archive_log_copy(
    ?,
    'TESTDB')"
```

## rdsadmin.disable\_archive\_log\_copy
<a name="db2-sp-disable_archive_log_copy"></a>

Disables RDS Db2 database archive log copy to Amazon S3.

### Syntax
<a name="db2-sp-disable_archive_log_copy-syntax"></a>

```
db2 "call rdsadmin.disable_archive_log_copy(
    ?,
    '{{database_name}}')"
```

### Parameters
<a name="db2-sp-disable_archive_log_copy-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database for which to disable archive log copy to Amazon S3. The data type is `varchar`.

### Examples
<a name="db2-sp-disable_archive_log_copy-examples"></a>

The following example disables archive log copy for a database called `TESTDB`.

```
db2 "call rdsadmin.disable_archive_log_copy(
    ?,
    'TESTDB')"
```

## rdsadmin.fgac\_command
<a name="db2-sp-fgac-command"></a>

Runs fine-grained access control (FGAC) commands.

### Syntax
<a name="db2-sp-fgac-command-syntax"></a>

```
db2 "call rdsadmin.fgac_command(
    ?,
    '{{database_name}}',
    '{{fgac_cmd}}')"
```

### Parameters
<a name="db2-sp-fgac-command-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameters are required:

{{database\_name}}  
The name of the database that you want to run FGAC commands on. The data type is `varchar`.

{{fgac\_cmd}}  
The fine-grained access control command that you want to run. The data type is `varchar`.  
The following commands are valid:  
+ `ALTER MASK` – Alters an existing column mask in row and column access control (RCAC).
+ `ALTER PERMISSION` – Alters properties of an existing row permission in RCAC.
+ `ALTER SECURITY POLICY` – Alters an existing security policy for RCAC.
+ `ALTER SECURITY LABEL` – Alters properties of an existing security label in label-based access control (LBAC). 
+ `ALTER TABLE` – Alters table structure, including adding RCAC or LBAC controls.
+ `CREATE MASK` – Creates a new column mask for RCAC.
+ `CREATE PERMISSION` – Creates a new row permission for RCAC.
+ `CREATE SECURITY LABEL` – Creates a new security label for LBAC.
+ `CREATE SECURITY POLICY` – Creates a new security policy for RCAC.
+ `DROP MASK` – Drops an existing column mask.
+ `DROP PERMISSION` – Drops an existing row permission.
+ `DROP SECURITY LABEL` – Drops a security label from LBAC.
+ `DROP SECURITY POLICY` – Drops an existing RCAC security policy.
+ `GRANT EXEMPTION ON RULE` – Allows a user to bypass specific LBAC rules.
+ `GRANT SECURITY LABEL` – Assigns an LBAC security label to a user.
+ `REVOKE EXEMPTION ON RULE` – Removes a user's exemption from LBAC rules.
+ `REVOKE SECURITY LABEL` – Removes an LBAC security label from a user.

### Usage notes
<a name="db2-sp-fgac-command-usage-notes"></a>

This stored procedure controls access at the row or column level to table data in your database on an RDS for Db2 DB instance. RDS for Db2 supports two types of FGAC on the database: 
+ Label-based access control (LBAC)
+ Row and column access control (RCAC)

Before calling the stored procedure, review the following considerations: 
+ To escape a single quote ('), use an additional single quote. The following examples show how to escape `'apple'`, `'banana'`, and `'fruit'`.

  ```
  db2 "call rdsadmin.fgac_command(
      ?,
      'testdb',
      'CREATE SECURITY LABEL COMPONENT FRUITSET SET{''apple'',''banana''}')"
  ```

  ```
  db2 "call rdsadmin.fgac_command(
      ?, 
      'testdb', 
      'CREATE SECURITY LABEL COMPONENT FRUITTREE TREE(''fruit'' ROOT, ''apple'' UNDER ''fruit'', ''banana'' UNDER ''fruit'')')"
  ```
+ To escape brackets ([ ]), use a backslash (\\). The following example shows how to escape `[''apple'',''banana'']`. 

  ```
  db2 "call rdsadmin.fgac_command(
      ?, '
      testdb', 
      'CREATE SECURITY LABEL COMPONENT FRUITARRAY ARRAY\[''apple'',''banana''\]')"
  ```

### Examples
<a name="db2-sp-fgac-command-examples"></a>

The following examples all run FGAC commands on a database called `testdb`.

**Example 1: Creating a new security label called `FRUITSET`** 

```
db2 "call rdsadmin.fgac_command(
    ?,
    'testdb',
    'CREATE SECURITY LABEL COMPONENT FRUITSET SET{''apple'',''banana''}')"
```

**Example 2: Creating a new mask for the `EMP_ID` column that is enabled when `EMP_ID` is set to less than three**

```
db2 "call rdsadmin.fgac_command(
    ?,
    'testdb',
    'CREATE MASK id_MASK ON EMPLOYEE FOR COLUMN EMP_ID RETURN CASE WHEN (EMP_ID < 3) THEN EMP_ID ELSE NULL END ENABLE')"
```

**Example 3: Creating a new mask for the `DEPARTMENT` column that is enabled when `SESSION_USER` is set to `security_user`** 

```
db2 "call rdsadmin.fgac_command(
    ?,
    'testdb',
    'CREATE MASK DEPARTMENT_MASK ON EMPLOYEE FOR COLUMN DEPARTMENT RETURN CASE  WHEN SESSION_USER = ''security_user'' THEN DEPARTMENT ELSE NULL END ENABLE')"
```

**Example 4: Creating a new security label called `treelabel`** 

```
db2 "call rdsadmin.fgac_command(
    ?,
    'testdb',
    'CREATE SECURITY LABEL COMPONENT treelabel  TREE(''COMPANY'' ROOT, ''HR'' UNDER ''COMPANY'', ''FINANCE'' UNDER ''COMPANY'', ''IT'' UNDER ''COMPANY'')')"
```

## rdsadmin.db2support\_command
<a name="db2-sp-db2support-command"></a>

Collects diagnostic information about an RDS for Db2 database and uploads it to an Amazon S3 bucket.

### Syntax
<a name="db2-sp-db2support-command-syntax"></a>

```
db2 "call rdsadmin.db2support_command(
    ?,
    '{{database_name}}',
    '{{s3_bucket_name}}',
    '{{s3_prefix}}')"
```

### Parameters
<a name="db2-sp-db2support-command-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameters are required:

{{database\_name}}  
The name of the database to collect diagnostic information for. The data type is `varchar`.

{{s3\_bucket\_name}}  
The name of the Amazon S3 bucket where you want to upload the diagnostic information. The data type is `varchar`.

{{s3\_prefix}}  
The prefix of the path to Amazon S3 where RDS for Db2 uploads the diagnostic files. The data type is `varchar`.

### Usage notes
<a name="db2-sp-db2support-command-usage-notes"></a>

This stored procedure collects diagnostic information that can help with troubleshooting RDS for Db2 databases and uploads the information to an Amazon S3 bucket.

The stored procedure uses the IBM `db2support` utility to collect diagnostic data. For more information about the utility, see [db2support - Problem analysis and environment collection tool command](https://www.ibm.com/docs/en/db2/11.5?topic=commands-db2support-problem-analysis-environment-collection-tool) in the IBM Db2 documentation.

Before calling the stored procedure, review the following considerations:
+ To upload the diagnostic files to Amazon S3, you must have already configured the integration. For more information, see [Integrating an Amazon RDS for Db2 DB instance with Amazon S3](db2-s3-integration.md).
+ For an RDS for Db2 DB instance to be able to interact with Amazon S3, you must have a VPC and an Amazon S3 gateway endpoint for private subnets to use. For more information, see [Step 1: Create a VPC gateway endpoint for Amazon S3](db2-troubleshooting.md#db2-creating-endpoint) and [Step 2: Confirm that your VPC gateway endpoint for Amazon S3 exists](db2-troubleshooting.md#db2-confirming-endpoint).

Before calling `rdsadmin.db2support_command`, you must connect to the `rdsadmin` database. In the following example, replace {{master\_username}} and {{master\_password}} with your RDS for Db2 DB instance information:

```
db2 connect to rdsadmin user {{master_username}} using {{master_password}}
```

For information about checking the status of collecting diagnostic information, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

### Examples
<a name="db2-sp-db2support-command-examples"></a>

**Example 1: Collecting diagnostic information for a database**

The following example collects diagnostic information for a database called `TESTDB` and uploads it to the Amazon S3 bucket called `amzn-s3-demo-bucket` with the prefix `diagnostics/testdb`:

```
db2 "call rdsadmin.db2support_command(
    ?,
    'TESTDB',
    'amzn-s3-demo-bucket',
    'diagnostics/testdb')"
```

**Example 2: Collecting diagnostic information with a date-based prefix**

The following example collects diagnostic information for a database called `MYDB` and uploads it to the Amazon S3 bucket called `amzn-s3-demo-bucket` with a date-based prefix:

```
db2 "call rdsadmin.db2support_command(
    ?,
    'MYDB',
    'amzn-s3-demo-bucket',
    'support/2024/01/15')"
```

## rdsadmin.alter\_stogroup
<a name="db2-sp-alter-stogroup"></a>

This procedure alters the I/O cost settings that the Db2 optimizer uses for the storage groups of a database. These settings are the overhead (the time to read data from storage) and the device read rate (the throughput of the storage device). For more information, see [ALTER STOGROUP statement](https://www.ibm.com/docs/en/db2/11.5?topic=statements-alter-stogroup) in the IBM Db2 documentation.

### Syntax
<a name="db2-sp-alter-stogroup-syntax"></a>

In the following Db2 CLP command syntax, replace {{database\_name}}, {{overhead}}, {{device\_read\_rate}}, and {{storage\_group\_name}} with your own values.

```
db2 "call rdsadmin.alter_stogroup(
    ?,
    '{{database_name}}'
    [, {{overhead}}
    [, {{device_read_rate}}
    [, '{{storage_group_name}}']]])"
```

### Parameters
<a name="db2-sp-alter-stogroup-parameters"></a>

The following output parameter is required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

The following input parameter is required:

{{database\_name}}  
The name of the database to run the command on. The data type is `varchar`.

The following parameters are optional:

{{overhead}}  
The time, in milliseconds, to read data from storage. The data type is `decimal(9,4)`. Valid values: `0` to `6.75`. Pass `0` to leave the value unchanged (the other value must then be greater than `0`). If you pass `NULL`, the value is set to `2.0`. The default is `0`.

{{device\_read\_rate}}  
The throughput of the storage device, in megabytes per second. The data type is `integer`. Valid values: `0` to `1000000`. Pass `0` to leave the value unchanged (the other value must then be greater than `0`). If you pass `NULL`, the value is set to `125`. The default is `0`.

{{storage\_group\_name}}  
The storage group to alter. The data type is `varchar`.  
Valid values:  
+ `IBMSTOGROUP` - The main storage group used for database data.
+ `RDSTEMPGROUP` - The storage group used for temporary data.
+ `ALL` - Alters both storage groups. This is the default.

### Usage notes
<a name="db2-sp-alter-stogroup-usage-notes"></a>

The {{overhead}} and {{device\_read\_rate}} parameters behave as follows:
+ Pass the new value to change it.
+ Pass `0`, or omit the parameter, to leave only that value unchanged while setting the other value to a number greater than `0`. Pass `0` instead of `NULL` for this purpose.
+ Pass `NULL` for {{overhead}} to set the overhead to `2.0` milliseconds. Pass `NULL` for {{device\_read\_rate}} to set the device read rate to `125` megabytes per second.
+ Pass `0` for both values, or omit both, to set both to these defaults: an overhead of `2.0` milliseconds and a device read rate of `125` megabytes per second.

  The Db2 defaults differ from these RDS for Db2 defaults: Db2 defaults to an overhead of `6.725` milliseconds and a device read rate of `100` megabytes per second.

The new values affect how the optimizer estimates I/O cost for statements that compile after the change.

For information about checking the status of altering a storage group, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

To see the current values, run the following statement while connected to your database:

```
db2 "select sgname, overhead, devicereadrate from syscat.stogroups"
```

### Examples
<a name="db2-sp-alter-stogroup-examples"></a>

The following example sets the overhead to 1.5 milliseconds and the device read rate to 250 megabytes per second for both storage groups of a database called `TESTDB`.

```
db2 connect to rdsadmin user {{master_username}} using {{master_password}}

db2 "call rdsadmin.alter_stogroup(
    ?,
    'TESTDB',
    1.5,
    250)"
```

The following example changes only the device read rate, for only the `IBMSTOGROUP` storage group. Passing `0` for the overhead leaves it unchanged.

```
db2 connect to rdsadmin user {{master_username}} using {{master_password}}

db2 "call rdsadmin.alter_stogroup(
    ?,
    'TESTDB',
    0,
    300,
    'IBMSTOGROUP')"
```

The following example sets both values to the defaults for both storage groups by passing `NULL`.

```
db2 connect to rdsadmin user {{master_username}} using {{master_password}}

db2 "call rdsadmin.alter_stogroup(
    ?,
    'TESTDB',
    NULL,
    NULL)"
```

## rdsadmin.enable\_database\_insights
<a name="db2-sp-enable-database-insights"></a>

Enables Database Insights feature on one single database of an RDS for Db2 instance.

### Syntax
<a name="db2-sp-enable-database-insights-syntax"></a>

```
db2 "call rdsadmin.enable_database_insights(
                ?,
                '{{database_name}}',
                '{{slow_query_log}}',
                '{{long_query_time}}')"
```

### Parameters
<a name="db2-sp-enable-database-insights-parameters"></a>

The following output parameters are required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

{{database\_name}}  
The name of the database to turn on Database Insights for. The data type is `varchar`.

The following input parameters are optional:

{{slow\_query}}  
Whether to turn on slow query logging for the database. This is only supported for instance with Database Insights Advanced mode. Valid values: `SLOW_QUERY_ENABLE`, `SLOW_QUERY_DISABLE`. The data type is `varchar`. By default, slow query monitoring is disabled. If you don't specify a value, the current slow query setting for the database doesn't change. 

{{long\_query\_time}}  
The number of seconds a query must run before it's logged as a slow query. The data type is `integer`. Valid values are `1–86400`. The default is `10`. You can specify this parameter only when `slow_query` is `SLOW_QUERY_ENABLE`.

### Examples
<a name="db2-sp-enable-database-insights-examples"></a>

**Example 1: Enable Database Insights without slow query monitoring**

The following example enables database insights for a database called `TESTDB`.

```
db2 "call rdsadmin.enable_database_insights(
                ?,
                'TESTDB')"
```

**Example 2: Enable Database Insights with slow query monitoring**

The following example enables database insights for a database called `TESTDB`, with monitoring slow query that runs longer than `30` seconds. 

```
db2 "call rdsadmin.enable_database_insights(
                ?,
                'TESTDB',
                'SLOW_QUERY_ENABLE',
                30)"
```

## rdsadmin.disable\_database\_insights
<a name="db2-sp-disable-database-insights"></a>

Disables Database Insights feature on one single database of an RDS for Db2 instance.

### Syntax
<a name="db2-sp-disable-database-insights-syntax"></a>

```
db2 "call rdsadmin.disable_database_insights(
                ?,
                '{{database_name}}')"
```

### Parameters
<a name="db2-sp-disable-database-insights-parameters"></a>

The following output parameters are required:

?  
A parameter marker that outputs an error message. This parameter only accepts `?`.

{{database\_name}}  
The name of the database to turn off Database Insights for. The data type is `varchar`.

### Usage notes
<a name="db2-sp-disable-database-insights-usage-notes"></a>

Turning off Database Insights also turns off slow query monitoring for the database and clears its `long_query_time` threshold.

### Examples
<a name="db2-sp-disable-database-insights-examples"></a>

The following example disables database insights for a database called `TESTDB`.

```
db2 "call rdsadmin.disable_database_insights(
                ?,
                'TESTDB')"
```