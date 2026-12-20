

# `ROLLBACK TO SAVEPOINT`

`ROLLBACK TO SAVEPOINT` – roll back to a savepoint.

## Supported syntax
<a name="rollback-to-savepoint-supported-syntax"></a>

```sql
ROLLBACK [ WORK | TRANSACTION ] TO [ SAVEPOINT ] savepoint_name
```

## Description
<a name="rollback-to-savepoint-description"></a>

`ROLLBACK TO SAVEPOINT` rolls back all commands that ran after you established the savepoint. The savepoint remains valid, and you can roll back to it again later if needed.

`ROLLBACK TO SAVEPOINT` implicitly destroys all savepoints that you established after the named savepoint.

## Parameters
<a name="rollback-to-savepoint-parameters"></a>

**{{savepoint\_name}}**  
The savepoint to roll back to.

## Notes
<a name="rollback-to-savepoint-notes"></a>

Use [`RELEASE SAVEPOINT`](release-savepoint-syntax-support.md) to destroy a savepoint without discarding the effects of commands that ran after you established it.

Specifying a savepoint name that you didn't establish is an error.

Cursors, including portals that you open with the extended query protocol, have somewhat non-transactional behavior with respect to savepoints. Rolling back a savepoint closes any cursor that you opened inside it. If you fetch from a previously opened cursor inside a savepoint that you later roll back, the cursor stays at the position that the fetch left it pointing to. That is, rolling back doesn't undo the cursor motion caused by the fetch. Rolling back doesn't undo closing a cursor, either. However, Aurora DSQL does roll back other side effects of the cursor's query, such as side effects of volatile functions that the query calls, if they occur during a savepoint that you later roll back. If running a cursor causes the transaction to fail, you can restore the transaction with `ROLLBACK TO SAVEPOINT`, but you can no longer use the cursor.

The following considerations apply in Aurora DSQL:
+ Statements that you undo no longer count toward the Aurora DSQL transaction constraints. For example, after you roll back a data definition language (DDL) statement, you can run data manipulation language (DML) statements in the same transaction, and the reverse. For more information, see [Aurora DSQL considerations for PostgreSQL compatibility](working-with-postgresql-compatibility-migration-guide.md#working-with-postgresql-compatibility-unsupported-limitations).
+ Rows that you roll back don't count toward the transaction row limit. For more information, see [Cluster quotas and database limits in Amazon Aurora DSQL](CHAP_quotas.md).
+ As in PostgreSQL, `ROLLBACK TO SAVEPOINT` doesn't undo calls to `nextval`. Sequence values handed out after the savepoint stay consumed. For more information, see [Sequences and identity columns](sequences-identity-columns.md).
+ `ROLLBACK TO SAVEPOINT` doesn't recover from a serialization failure (SQLSTATE `40001`, `serialization_failure`). If a statement after a savepoint fails with this error, every later statement in the transaction fails with the same error, even after you roll back to the savepoint. Roll back the whole transaction and retry it.
+ Aurora DSQL detects write conflicts with other transactions when you run `COMMIT`.

  If `COMMIT` fails with a concurrency control error, retry the whole transaction. A savepoint can't recover from this error.

  For more information, see [Concurrency control in Aurora DSQL](working-with-concurrency-control.md).

## Examples
<a name="rollback-to-savepoint-examples"></a>

To undo the effects of the commands that ran after you established `my_savepoint`:

```sql
ROLLBACK TO SAVEPOINT my_savepoint;
```

To recover from an error without restarting the transaction:

```sql
BEGIN;
    INSERT INTO table1 VALUES (1);
    SAVEPOINT my_savepoint;
    INSERT INTO table1 VALUES (1);      -- fails with a unique violation
    ROLLBACK TO SAVEPOINT my_savepoint;
    INSERT INTO table1 VALUES (2);
COMMIT;
```

The preceding transaction inserts the values `1` and `2`.

To undo a DDL statement and then run DML in the same transaction:

```sql
BEGIN;
    SAVEPOINT before_ddl;
    CREATE TABLE table2 (id INT PRIMARY KEY);
    ROLLBACK TO SAVEPOINT before_ddl;
    INSERT INTO table1 VALUES (3);
COMMIT;
```

The preceding transaction inserts the value `3` and doesn't create `table2`.

## Compatibility
<a name="rollback-to-savepoint-compatibility"></a>

The SQL standard specifies that the key word `SAVEPOINT` is mandatory, but Aurora DSQL and PostgreSQL allow you to omit it. SQL allows only `WORK`, not `TRANSACTION`, as a noise word after `ROLLBACK`. Also, SQL has an optional clause `AND [ NO ] CHAIN`, which neither Aurora DSQL nor PostgreSQL supports. Otherwise, this command conforms to the SQL standard.