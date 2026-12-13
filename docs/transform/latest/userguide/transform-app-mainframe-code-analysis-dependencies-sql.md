

# SQL files

The following sections list the SQL statements for which dependencies are reported in AWS Transform. SQL statements are analyzed in SQL files, in [COBOL](transform-app-mainframe-code-analysis-dependencies-cobol.md) and [PL/I](transform-app-mainframe-code-analysis-dependencies-pli.md) programs (`EXEC SQL`), and in [JCL](transform-app-mainframe-code-analysis-dependencies-jcl.md) in-stream data (see [Embedded SQL](#transform-app-mainframe-code-analysis-dependencies-statements-sql-embedded-sql)).

The link types of the SQL statements, the labels of the missing targets and the properties of the dependencies are described in [SQL link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-sql), [SQL](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-sql) and [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md).

## SQL object creation
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-object-creation"></a>

```
CREATE [OR REPLACE] [{{modifier}}] {{object kind}} {{id}}
DECLARE [{{modifier}}] {{object kind}} {{id}}
CREATE [OR REPLACE] [{{modifier}}] {{id}} {{object kind}}
DECLARE [{{modifier}}] {{id}} {{object kind}}
```

*modifier* is optional and can be:
+ `UNIQUE`
+ `FORCE`
+ `PUBLIC`
+ `GLOBAL [TEMPORARY]`

*object kind* is mandatory and is one of:
+ `TABLE`
+ `INDEX`
+ `VIEW`
+ `PROCEDURE`
+ `TRIGGER`
+ `ALIAS`
+ `TABLESPACE`
+ `DATABASE`
+ `CURSOR`
+ `SYNONYM`
+ `NICKNAME`
+ `PARTITION`
+ `FUNCTION`
+ `SEQUENCE`
+ `MODULE`

`{{id}}` is the identifier of the SQL object. A node identified with `{{id}}` and typed `[SQL]{{object kind}}` is created, and a link from the file to this node is created. The link is named "**Define [SQL]TABLE**", "**Define [SQL]VIEW**", and so on, according to the object kind.

`DECLARE {{id}} TABLE` and `DECLARE {{id}} VIEW` (the DCLGEN form, with the identifier before the object kind) are an exception. They do not define an object. They are treated as a reference to an existing table or view, and the link is named "**Declare query**" (see [Declare table or view](#transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-declare)). `DECLARE GLOBAL TEMPORARY TABLE {{id}}` remains a definition.

An identifier can be schema-qualified (see [Schema-qualified names](#transform-app-mainframe-code-analysis-dependencies-statements-sql-schema-qualified-names)), and each segment can be written as a double-quoted delimited identifier. Quoted and unquoted forms of the same name refer to the same SQL object, so a quoted definition and its unquoted references resolve together.

An unquoted (ordinary) identifier segment can contain letters, digits, and the characters `_`, `-` and `&`, as well as the national characters `@`, `#` and `$` allowed by DB2 for z/OS. Objects whose schema or name contains a national character, such as `@TESTSCHEMA.SAMPLETABLE`, are therefore created and resolved like any other identifier. This also applies to embedded SQL: the `EXEC SQL` statements of COBOL and PL/I programs, and the SQL in JCL in-stream data (see [Embedded SQL](#transform-app-mainframe-code-analysis-dependencies-statements-sql-embedded-sql)).

```
CREATE TABLE @TESTSCHEMA.SAMPLETABLE
     (F1 DECIMAL(10, 0) WITH DEFAULT NULL,
      F2 TIMESTAMP (6) WITHOUT TIME ZONE NOT NULL)
    IN tbspace
    CCSID EBCDIC ;
```

Creates:

```
{
    "dependencyType" : "Define [SQL]TABLE",
    "name" : "@TESTSCHEMA.SAMPLETABLE",
    "path" : "Global:TABLE:@TESTSCHEMA.SAMPLETABLE",
    "type" : "[SQL]TABLE"
}
```

### View
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-view"></a>

For the creation of a view, links are created from the view node, instead of from the file, to the SQL objects used in the defining query. For the sample statement below, a "**Select query**" link is created from the `VIEW1` node to the `TABLE1` node.

```
CREATE VIEW VIEW1 (COL1, COL2) AS SELECT COL1, COL2 FROM TABLE1;
```

### Trigger
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-trigger"></a>

For the creation of a trigger, a "**Trigger on**" link is created from the trigger node to the table or view that follows `ON`. The tables that the trigger reads in `FROM` and `JOIN` clauses are linked from the trigger node, with "**Select query**" and "**Join query**" links. For the sample statement below, a "**Trigger on**" link is created from the `TRIGGER1` node to the `TABLE1` node.

```
CREATE TRIGGER TRIGGER1 BEFORE INSERT ON TABLE1;
```

#### Execute
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-execute"></a>

```
EXECUTE FUNCTION {{object id}}
EXECUTE PROCEDURE {{object id}}
```

The `EXECUTE` clause is part of the trigger creation. An "**Execute**" link is created from the trigger node to the function or procedure named in the clause.

```
CREATE TRIGGER TRIGGER1 AFTER UPDATE ON T1
    FOR EACH ROW
    EXECUTE FUNCTION log_account_update();
```

## Schema-qualified names
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-schema-qualified-names"></a>

Table and view identifiers can be written unqualified (`DEPARTMENTS`), qualified by their schema (`HR.DEPARTMENTS`), or qualified by their database and schema (`TESTDB.SALES.ORDERS`). Qualifiers are separated by a dot.

When a table, view, alias or synonym is created with a qualifier, the full qualified name is kept as the object identifier, exactly as written in the defining statement (upper-cased), and its path is `Global:{{object kind}}:{{identifier}}`. Its unqualified part is indexed, so that a query that references the object without a schema still resolves to the qualified definition. A link from the file to the referenced node identified by the qualified name is created. Matching is case-insensitive.

A reference qualified with a different schema (`SALES.DEPARTMENTS` for a table created as `HR.DEPARTMENTS`) is not resolved to it. A reference qualified with a schema is resolved to a table or view of the same name that is created without a schema, when no definition exists under the schema of the reference.

For a qualified reference such as `SELECT ... FROM HR.DEPARTMENTS`, the dependency targets the qualified table:

```
{
    "dependencyType" : "Select query",
    "name" : "HR.DEPARTMENTS",
    "path" : "Global:TABLE:HR.DEPARTMENTS",
    "type" : "[SQL]TABLE"
}
```

When the same unqualified name is defined under several schemas (for example `DATA.CUSTOMERS` and `SALES.CUSTOMERS`), an unqualified reference such as `SELECT ... FROM CUSTOMERS` is ambiguous, and a link is created to each candidate definition:

```
[
    {
        "dependencyType" : "Select query",
        "name" : "DATA.CUSTOMERS",
        "path" : "Global:TABLE:DATA.CUSTOMERS",
        "type" : "[SQL]TABLE"
    },
    {
        "dependencyType" : "Select query",
        "name" : "SALES.CUSTOMERS",
        "path" : "Global:TABLE:SALES.CUSTOMERS",
        "type" : "[SQL]TABLE"
    }
]
```

DB2 variable substitution syntax is accepted in a qualified name: `&VAR..NAME` (the variable `&VAR.` followed by the qualifier separator). The variable is not substituted, and the identifier is kept verbatim.

Example, `TXXXX41.ddl`:

```
CREATE TABLE &USERID..TXXXX41 (COLUMN CHAR(8));
```

and a [COBOL](transform-app-mainframe-code-analysis-dependencies-cobol.md) program executing `EXEC SQL SELECT COLUMN INTO :MY-COLUMN FROM TXXXX41 END-EXEC`

Creates the node:

```
{
    "name" : "&USERID..TXXXX41",
    "path" : "Global:TABLE:&USERID..TXXXX41",
    "type" : "[SQL]TABLE"
}
```

with a "**Define [SQL]TABLE**" link from `TXXXX41.ddl` and a "**Select query**" link from the COBOL program.

## Call
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-call"></a>

```
CALL {{target id}}
```

A "**Call query**" link is created from the file to the referenced **procedure** or external **program** identified by `{{target id}}`. The target is looked up first as a SQL procedure created with `CREATE PROCEDURE`, then as a [COBOL](transform-app-mainframe-code-analysis-dependencies-cobol.md) or [PL/I](transform-app-mainframe-code-analysis-dependencies-pli.md) program file of the same name. A schema qualifier in front of the name is ignored for the lookup. When neither is found, the target is reported as "**Missing SQL Procedure**".

## Creation in/on
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-creation-in-on"></a>

```
CREATE [OR REPLACE] [UNIQUE | FORCE] {{object kind}} {{id}} IN | ON {{parent id}}
```

A "**Define [SQL]TABLE**" link (or the link of the other object kind) is created from the file to the object `{{id}}`, and a "**Create in query**" link is created from the object `{{id}}` to the referenced node identified by `{{parent id}}`.

## Delete / Drop
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-delete-drop"></a>

```
DELETE FROM {{table id}} [WHERE {{condition}}]
DROP {{object kind}} [IF EXISTS] {{id}}
```

A "**Delete/Drop query**" link is created from the file to the referenced node identified by `{{table id}}` or `{{id}}`.

## Alias targets
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-alias-targets"></a>

```
CREATE [OR REPLACE] [PUBLIC] ALIAS {{alias id}} FOR [TABLE | SEQUENCE | MODULE] {{alias target}}
DECLARE [PUBLIC] ALIAS {{alias id}} FOR [TABLE | SEQUENCE | MODULE] {{alias target}}
```

A "**Define [SQL]ALIAS**" link is created from the file to the object `{{alias id}}`, and an "**Alias for**" link is created from the object `{{alias id}}` to the referenced node identified by `{{alias target}}`.

SYNONYM targets are treated the same way, with `SYNONYM` in place of `ALIAS`.

## Nickname targets
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-nickname-targets"></a>

```
CREATE [OR REPLACE] NICKNAME {{nickname id}} FOR {{server}}.{{remote schema}}.{{remote object}}
```

A nickname is a Db2 federation object: a local name for a table or view of a remote data source. A "**Define [SQL]NICKNAME**" link is created from the file to the object `{{nickname id}}`, and a "**Nickname for**" link is created from the object `{{nickname id}}` to the remote object.

The remote object is named after the three parts of the `FOR` clause, `{{server}}.{{remote schema}}.{{remote object}}`. For `FOR "FEDSRV"."MYSCHEMA"."MYTABLE"`, the target is `FEDSRV.MYSCHEMA.MYTABLE`. The remote object is not part of the codebase, so the target is typed "**Remote Database Object**" and has no path. A query such as `SELECT ... FROM {{nickname id}}` is linked to the local nickname object.

## Queries
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries"></a>

The following statements create a link from the file to the referenced node identified by the object id. The object can be a table, a view, an alias or a synonym.

### From clause
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-from"></a>

```
FROM {{object id}} [[AS] {{alias}}] [, {{object id}} [[AS] {{alias}}] ...]
```

A "**Select query**" link is created for each object of the list.

### Update
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-update"></a>

```
UPDATE {{object id}}
```

An "**Update query**" link is created.

### Insert
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-insert"></a>

```
INSERT INTO {{object id}}
```

An "**Insert query**" link is created.

### Merge
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-merge"></a>

```
MERGE INTO {{object id}} ... WHEN [NOT] MATCHED THEN UPDATE | DELETE | INSERT ...
```

An "**Update query**", "**Delete/Drop query**" or "**Insert query**" link is created, according to the `WHEN` branches of the statement.

### Join
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-join"></a>

```
[INNER | CROSS | LEFT [OUTER] | RIGHT [OUTER] | FULL [OUTER]] JOIN {{object id}} [{{alias}}] ON
```

A "**Join query**" link is created.

### Alter
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-alter"></a>

```
ALTER TABLE | VIEW | PROCEDURE {{object id}}
```

An "**Alter query**" link is created.

### Declare table or view
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-declare"></a>

```
DECLARE {{object id}} TABLE | VIEW
```

A "**Declare query**" link is created from the file to the table or view named in the statement.

## Constraint
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-constraint"></a>

```
CONSTRAINT {{constraint id}} PRIMARY KEY | FOREIGN KEY | CHECK
ALTER TABLE {{object id}} ADD CONSTRAINT {{constraint id}} PRIMARY KEY | FOREIGN KEY | CHECK
ALTER TABLE {{object id}} ADD PRIMARY KEY | FOREIGN KEY | CHECK {{constraint id}}
FOREIGN KEY {{fk id}} (...) REFERENCES {{object id}}
```

## Comment
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-comment"></a>

```
COMMENT ON {{object description}} {{object id}} IS '...'
COMMENT ON {{object id}} ({{column}} IS '...', ...)
```

A link of type "**Comment query**" is created from the file to the node identified by `object id`.

For `COMMENT ON COLUMN`, `object id` names a column (`schema.table.column` or `table.column`): the last qualifier is removed and the link targets the parent table or view. Column nodes are never created.

`object description` can be one of the following:
+ `COLUMN`
+ `CONSTRAINT {{id2}} ON`
+ `CONSTRAINT {{id2}} ON DOMAIN`
+ `DATABASE`
+ `DOMAIN`
+ `INDEX`
+ `MATERIALIZED VIEW`
+ `ROLE`
+ `RULE {{id2}} ON`
+ `SCHEMA`
+ `SEQUENCE`
+ `TABLE`
+ `TABLESPACE`
+ `TRIGGER {{id2}} ON`
+ `TYPE`
+ `VIEW`

Example:

```
COMMENT ON COLUMN DB811.BET_UTL.BETALERS_ADR1 IS 'Payer address';
```

Creates:

```
{
    "dependencyType" : "Comment query",
    "name" : "DB811.BET_UTL",
    "path" : "Global:TABLE:DB811.BET_UTL",
    "type" : "[SQL]TABLE"
}
```

When the table is not defined in the codebase, the link is reported as "**Missing Database Object**". When the `CREATE TABLE` and the `COMMENT ON` are in the same file, the two links are combined in one dependency typed "**Comment query; Define [SQL]TABLE**".

## Common Table Expressions (CTE)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-common-table-expressions-cte"></a>

```
WITH [RECURSIVE] {{cte name}} [({{column list}})] AS ({{sub query}}) [, {{cte name}} [({{column list}})] AS ({{sub query}})] ... {{main query}}
```

Common Table Expressions define temporary named result sets that exist only for the duration of the SQL statement. CTE names are recognized and excluded from dependency analysis: they do not produce links to external objects.

Dependencies are extracted from:
+ The sub-queries inside each CTE definition (for example `FROM` within the `AS` clause)
+ The main query that follows the CTE definitions

CTE names referenced in the `FROM` or `JOIN` clauses, or in the `INSERT`, `UPDATE` or `DELETE` statement of the main query, are not treated as external dependencies.

Example:

```
WITH ACCT_CTE AS (SELECT ACCT_ID FROM ACCOUNT_MASTER WHERE STATUS = 'A') SELECT ACCT_ID FROM ACCT_CTE
```

In this example, a link from the file to `ACCOUNT_MASTER` is created. `ACCT_CTE` does not produce a dependency link, since it is defined locally in the same statement.

## Embedded SQL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-embedded-sql"></a>

The statements described in the previous sections are also analyzed when they are embedded in a COBOL program, in a PL/I program or in the in-stream data of a JCL file. The same rules apply in the three cases: the links start from the file that contains the statement, and they are named and resolved in the same way as for a SQL file.

The syntax that delimits the SQL text is described in [EXEC SQL](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-sql) for the `EXEC SQL` statements of COBOL programs, in [EXEC SQL](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-sql) for the `EXEC SQL` statements of PL/I programs, and in [SQL STATEMENT](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-sql) for the SQL statements of JCL in-stream data. In JCL, a statement is recognized only when it starts with one of the SQL commands listed in that section.

### COBOL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-embedded-sql-cobol"></a>

The text between `EXEC SQL` and `END-EXEC` (`END_EXEC` is also accepted) is analyzed as an SQL statement, on one line or on several lines.

```
EXEC SQL
    SELECT COLUMN
    INTO :MY_COLUMN
    FROM TABLE1
END-EXEC.
```

In this example, a "**Select query**" link is created from the COBOL file to `TABLE1`. A cursor declared with `DECLARE {{cursor name}} CURSOR FOR ...` is a `[SQL]CURSOR` node defined by the COBOL file, with a "**Define [SQL]CURSOR**" link.

When a COBOL program references a table with a schema in some statements (for example `CARDDEMO.TRANSACTION_TYPE`) and without a schema in others (`TRANSACTION_TYPE`), and the program uses only one schema for this name, the references without a schema are attributed to the qualified name. A single object is then linked from the program.

## Unresolved targets
<a name="transform-app-mainframe-code-analysis-dependencies-statements-sql-unresolved-targets"></a>

When a referenced SQL object is not defined in the codebase, the target of the link is reported with one of the following types:
+ "**Missing Database Object**": a table, view, or other SQL object referenced by a statement
+ "**Missing SQL Procedure**": the target of a `CALL` statement