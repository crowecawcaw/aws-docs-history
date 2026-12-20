

# Triggers in Aurora DSQL

Aurora DSQL supports PostgreSQL triggers. A trigger is a specification that the database automatically runs a particular function whenever a certain type of operation is performed on a table or view. You can define a trigger to run before or after an `INSERT`, `UPDATE`, or `DELETE` operation, either once for each modified row or once for each SQL statement. When the trigger event occurs, Aurora DSQL calls the trigger function at the appropriate time to handle the event. If you have existing PostgreSQL apps that use triggers, you can run them in Aurora DSQL with minimal changes.

Aurora DSQL supports the trigger features described in the [PostgreSQL trigger documentation](https://www.postgresql.org/docs/current/triggers.html): `BEFORE`, `AFTER`, and `INSTEAD OF` triggers; row-level and statement-level triggers; `INSERT`, `UPDATE`, and `DELETE` events; `WHEN` conditions; `UPDATE OF` column lists; transition tables (`REFERENCING OLD TABLE` and `NEW TABLE`); and constraint triggers. Trigger functions are written in PL/pgSQL. The following sections describe the supported SQL statements and the Aurora DSQL-specific considerations that apply.

## Supported statements
<a name="working-with-triggers-statements"></a>

Aurora DSQL supports the following statements for creating and managing triggers.

**`CREATE TRIGGER`**  
Creates a trigger on a table or view. `CREATE OR REPLACE TRIGGER` replaces an existing trigger of the same name.  

```sql
CREATE TABLE orders (
  order_id integer PRIMARY KEY,
  status text
);

CREATE TABLE orders_audit (
  audit_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id integer,
  old_status text,
  new_status text,
  changed_at timestamptz DEFAULT now()
);

CREATE FUNCTION log_status_change() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO orders_audit (order_id, old_status, new_status)
  VALUES (NEW.order_id, OLD.status, NEW.status);
  RETURN NEW;
END;
$$;

CREATE TRIGGER orders_status_audit
AFTER UPDATE OF status ON orders
FOR EACH ROW
WHEN (OLD.status IS DISTINCT FROM NEW.status)
EXECUTE FUNCTION log_status_change();
```

**`CREATE CONSTRAINT TRIGGER`**  
Creates an `AFTER` trigger whose firing can be deferred to the end of the transaction with `DEFERRABLE INITIALLY DEFERRED`. `SET CONSTRAINTS` changes the timing of a deferrable constraint trigger within a transaction. For more information, see [`SET CONSTRAINTS`](set-constraints-syntax-support.md).  

```sql
CREATE CONSTRAINT TRIGGER check_order_total
AFTER INSERT OR UPDATE ON order_items
DEFERRABLE INITIALLY DEFERRED
FOR EACH ROW
EXECUTE FUNCTION verify_order_total();
```

**`ALTER TRIGGER`**  
Renames a trigger.  

```sql
ALTER TRIGGER orders_status_audit ON orders RENAME TO orders_status_history;
```

**`ALTER TABLE ... ENABLE | DISABLE TRIGGER`**  
Disables or enables one trigger, all triggers, or all user-defined triggers on a table.  

```sql
ALTER TABLE orders DISABLE TRIGGER orders_status_history;
ALTER TABLE orders ENABLE TRIGGER ALL;
```

**`DROP TRIGGER`**  
Removes a trigger.  

```sql
DROP TRIGGER orders_status_history ON orders;
```

**`COMMENT ON TRIGGER`**  
Stores a comment on a trigger.  

```sql
COMMENT ON TRIGGER orders_status_history ON orders IS 'Keeps orders_audit current';
```

To list triggers, query `information_schema.triggers` or `pg_trigger`. To get a trigger's definition, call `pg_get_triggerdef`.

## Considerations
<a name="working-with-triggers-considerations"></a>

The following Aurora DSQL-specific considerations apply when using triggers. Where a feature isn't supported, attempts to use it return an error with SQLSTATE `0A000` (`FEATURE_NOT_SUPPORTED`).

**Trigger functions**  
Write trigger functions in PL/pgSQL. Trigger functions written in C aren't supported.

**Constraint checks and trigger order**  
Aurora DSQL checks primary key and unique constraints at the end of the statement. It checks foreign key constraints after the statement's `AFTER` triggers have run (at commit for deferred constraints). Row-level `AFTER` triggers therefore fire before these checks, and a trigger function can run for a row that the check later rejects. In every case, the statement fails and writes nothing. The order determines what is reported:  
+ If a trigger function raises an error, the statement fails with that error. The constraint check is never reached, so no constraint violation (SQLSTATE `23505` or `23503`) is raised for that statement.
+ `RAISE NOTICE` messages that trigger functions sent before the failure reach the client, and sequence values that `nextval()` consumed stay consumed.
+ A unique violation caused by a statement inside a trigger function is reported without PL/pgSQL `CONTEXT` lines. For a `SECURITY DEFINER` function, the `DETAIL` line is shown according to the privileges of the user that runs the outer statement.
Write trigger functions so that they don't depend on a constraint having rejected the row first. For example, an `AFTER INSERT` trigger on a referencing table can run for a row whose referenced key doesn't exist. Applications that handle `23505` or `23503` must also handle the errors that trigger functions raise.

**`TRUNCATE` triggers**  
Use `DELETE` triggers. `TRUNCATE` isn't supported in Aurora DSQL, so `ON TRUNCATE` triggers aren't either.

**Event triggers**  
Triggers fire on `INSERT`, `UPDATE`, and `DELETE`. Triggers on DDL events (`CREATE EVENT TRIGGER`) aren't supported.