

# `SAVEPOINT`

`SAVEPOINT` – define a new savepoint within the current transaction.

## Supported syntax
<a name="savepoint-supported-syntax"></a>

```sql
SAVEPOINT savepoint_name
```

## Description
<a name="savepoint-description"></a>

`SAVEPOINT` establishes a new savepoint within the current transaction.

A savepoint is a special mark inside a transaction. After you establish a savepoint, you can roll back all commands that ran after it, which restores the transaction state to what it was at the time of the savepoint.

## Parameters
<a name="savepoint-parameters"></a>

**{{savepoint\_name}}**  
The name to give to the new savepoint. If a savepoint with the same name already exists, you can't access the older savepoint until you release the newer one.

## Notes
<a name="savepoint-notes"></a>

Use [`ROLLBACK TO SAVEPOINT`](rollback-to-savepoint-syntax-support.md) to roll back to a savepoint. Use [`RELEASE SAVEPOINT`](release-savepoint-syntax-support.md) to destroy a savepoint and keep the effects of the commands that ran after it.

You can establish savepoints only inside a transaction block that you start with `BEGIN` or `START TRANSACTION`. You can define multiple savepoints within a transaction.

The following considerations apply in Aurora DSQL:
+ Aurora DSQL transaction constraints still apply to the remaining statements. For the full list of constraints, see [Aurora DSQL considerations for PostgreSQL compatibility](working-with-postgresql-compatibility-migration-guide.md#working-with-postgresql-compatibility-unsupported-limitations).
+ Serialization failure (SQLSTATE `40001`, `serialization_failure`) requires a full transaction rollback in DSQL, irrespective of where it occurs in relation to intra-transaction `SAVEPOINT` markers. `ROLLBACK TO SAVEPOINT` will not clear the error.

## Examples
<a name="savepoint-examples"></a>

To establish a savepoint and later undo the effects of all commands that ran after it:

```sql
BEGIN;
    INSERT INTO table1 VALUES (1);
    SAVEPOINT my_savepoint;
    INSERT INTO table1 VALUES (2);
    ROLLBACK TO SAVEPOINT my_savepoint;
    INSERT INTO table1 VALUES (3);
COMMIT;
```

The preceding transaction inserts the values `1` and `3`, but not `2`.

To establish and later release a savepoint:

```sql
BEGIN;
    INSERT INTO table1 VALUES (3);
    SAVEPOINT my_savepoint;
    INSERT INTO table1 VALUES (4);
    RELEASE SAVEPOINT my_savepoint;
COMMIT;
```

The preceding transaction inserts both `3` and `4`.

To reuse a savepoint name:

```sql
BEGIN;
    INSERT INTO table1 VALUES (1);
    SAVEPOINT my_savepoint;
    INSERT INTO table1 VALUES (2);
    SAVEPOINT my_savepoint;
    INSERT INTO table1 VALUES (3);

    -- roll back to the second savepoint
    ROLLBACK TO SAVEPOINT my_savepoint;
    SELECT * FROM table1;               -- shows rows 1 and 2

    -- release the second savepoint
    RELEASE SAVEPOINT my_savepoint;

    -- roll back to the first savepoint
    ROLLBACK TO SAVEPOINT my_savepoint;
    SELECT * FROM table1;               -- shows only row 1
COMMIT;
```

The preceding transaction rolls back row `3` first, and then row `2`.

## Compatibility
<a name="savepoint-compatibility"></a>

The SQL standard requires a savepoint to be destroyed automatically when you establish another savepoint with the same name. In Aurora DSQL and PostgreSQL, the older savepoint is kept, but only the more recent one is used when you roll back or release. Releasing the newer savepoint with `RELEASE SAVEPOINT` makes the older one accessible again to `ROLLBACK TO SAVEPOINT` and `RELEASE SAVEPOINT`. Otherwise, `SAVEPOINT` conforms to the SQL standard.