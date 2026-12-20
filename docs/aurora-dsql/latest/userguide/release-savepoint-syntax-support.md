

# `RELEASE SAVEPOINT`

`RELEASE SAVEPOINT` – release a previously defined savepoint.

## Supported syntax
<a name="release-savepoint-supported-syntax"></a>

```sql
RELEASE [ SAVEPOINT ] savepoint_name
```

## Description
<a name="release-savepoint-description"></a>

`RELEASE SAVEPOINT` releases the named savepoint and all savepoints that you established after it.

Releasing a savepoint makes it unavailable as a rollback point, but it has no other user visible behavior. It doesn't undo the effects of commands that ran after you established the savepoint. To do that, use [`ROLLBACK TO SAVEPOINT`](rollback-to-savepoint-syntax-support.md). Destroying a savepoint when you no longer need it lets the system reclaim some resources before the transaction ends.

`RELEASE SAVEPOINT` also commits the effects of commands that ran after you established the savepoint into the enclosing transaction or savepoint.

## Parameters
<a name="release-savepoint-parameters"></a>

**{{savepoint\_name}}**  
The name of the savepoint to release.

## Notes
<a name="release-savepoint-notes"></a>

Specifying a savepoint name that you didn't establish is an error.

You can't release a savepoint when the transaction is in an aborted state. Use [`ROLLBACK TO SAVEPOINT`](rollback-to-savepoint-syntax-support.md) instead.

If multiple savepoints have the same name, `RELEASE SAVEPOINT` releases only the most recently defined unreleased one. Repeated commands release progressively older savepoints.

In Aurora DSQL, rows that the released commands modified count toward the transaction row limit. For more information, see [Cluster quotas and database limits in Amazon Aurora DSQL](CHAP_quotas.md).

## Examples
<a name="release-savepoint-examples"></a>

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

A more complex example with multiple nested savepoints:

```sql
BEGIN;
    INSERT INTO table1 VALUES (1);
    SAVEPOINT sp1;
    INSERT INTO table1 VALUES (2);
    SAVEPOINT sp2;
    INSERT INTO table1 VALUES (3);
    RELEASE SAVEPOINT sp2;
    INSERT INTO table1 VALUES (4);
    -- This statement generates an error.
```

In this example, releasing `sp2` merges the insert of `3` into `sp1`. When the insert of `4` fails, the transaction is in an aborted state, and you can run only one of the following two commands:

```sql
ROLLBACK;
ROLLBACK TO SAVEPOINT sp1;
```

Choosing `ROLLBACK` aborts everything, including value `1`. Choosing `ROLLBACK TO SAVEPOINT sp1` keeps value `1` and lets the transaction continue.

## Compatibility
<a name="release-savepoint-compatibility"></a>

This command conforms to the SQL standard. The standard specifies that the key word `SAVEPOINT` is mandatory, but Aurora DSQL and PostgreSQL allow you to omit it.