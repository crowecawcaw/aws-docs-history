

# Error codes for database cluster groups for Aurora

The routing endpoint of a database cluster group for Aurora returns engine error codes. One code covers several causes. For Aurora MySQL, the routing endpoint returns MySQL error numbers. For example, Aurora MySQL error `1235` means that the routing layer refused the statement, for one of many reasons. For Aurora PostgreSQL, the routing layer maps each refusal to an Aurora PostgreSQL SQLSTATE. For example, `0A000` means that the routing layer refused the statement, for one of many reasons. For how to use an error code to find its fix, see [Using error codes to troubleshoot](databaseclustergroups-troubleshooting.md#databaseclustergroups-ts-using-error-codes).

The routing layer returns the message texts that the pages in this section show. Handle the error code, not the message text, because message texts can change between versions. For Aurora MySQL, an error that a member cluster returns for a statement that the routing layer sent to it also reaches your client through the routing endpoint, with the member cluster's code and text. For Aurora PostgreSQL, an error inside a transaction block aborts the transaction. Later statements fail with `25P02` until you run `ROLLBACK`. A `COMMIT` in this state also rolls back the transaction.

**Aurora PostgreSQL:** An error that a member cluster returns for a statement that the routing layer sent to it reaches your client with the member cluster's SQLSTATE and text. When the member cluster refuses to open the session with an authentication, privilege, or missing database error, the text names an internal number in place of the member cluster. The text also names the role. To find out which component raised an error, use the SQLSTATE and the message text. In a pinned session or on a direct connection to a member cluster, you get the errors of the member cluster directly, for example `42P01`.

## Finding an error
<a name="databaseclustergroups-error-reference-families"></a>

------
#### [ Aurora MySQL ]

To find an error, look up its code in the following table and open the page for its family. Each page has one row per error, with the Aurora MySQL error number and SQLSTATE.

------
#### [ Aurora PostgreSQL ]

To find an error, look up its SQLSTATE in the following table and open the page for its family. Each page has one row per error, with the Aurora PostgreSQL SQLSTATE and the message.

------

------
#### [ Aurora MySQL ]


| Error family | Aurora MySQL codes | Page | 
| --- | --- | --- | 
| Connection and sign-in | 1040, 1045, 1524, 1862, 3118, 2061 (client), 2013 (client), 3159, 1227, 1396 | [Connection and sign-in errors](databaseclustergroups-errors-connection.md) | 
| Routing and data mappings | 1235, 1526, 64004, 64021, 64043, 64060, 64062, 64080, 1105, 1429, 1053, 9501, 1205, 1146, 1049, 1412, 63928, 1243, 4163, 1064, 1227, 3168 | [Routing and data mapping errors](databaseclustergroups-errors-routing.md) | 
| Scaleout tables and routing functions | 1064, 1066, 1113, 1179, 1235, 1305, 1480, 1481, 1488, 1491, 1493, 1495, 1517, 1582, 1654, 1697, 64000, 64001, 64003, 64005, 64020, 64022, 64024, 64025, 64040, 64042, 64061, 64065, 64066, 3168 | [Scaleout table and routing function errors](databaseclustergroups-errors-scaleout.md) | 
| Data movement and group limits | 1227, 1064, 1179, 1221, 1525, 1297, 1305, 63927, 3168, 3170, and no code for a job failure, which the job records as text in move\_info | [Data movement errors](databaseclustergroups-errors-movement.md) | 
| Sessions, pins, and transactions | 1179, 1231, 1049, 64004, 1192, 1228, 1429, 3170, 1162, 1146, 63927, 1927, 1094, 1399, 1235 | [Session and transaction errors](databaseclustergroups-errors-sessions.md) | 

------
#### [ Aurora PostgreSQL ]


| Error family | Aurora PostgreSQL SQLSTATE codes | Page | 
| --- | --- | --- | 
| Connection and sign-in | 08006, 0A000, 22023, 28000, 28P01, 3D000, 42501, 42704, 42939, 53300 | [Connection and sign-in errors](databaseclustergroups-errors-connection.md) | 
| Routing and data mappings | 08000, 08006, 0A000, 22023, 23514, 25006, 26000, 2BP01, 3F000, 40001, 42501, 42601, 42602, 42704, 42P01, 42P17, 54000, 55P03, 57P03, HV00N, XX000 | [Routing and data mapping errors](databaseclustergroups-errors-routing.md) | 
| Scaleout tables and routing functions | 0A000, 22023, 25001, 2BP01, 42501, 42601, 42602, 42703, 42704, 42710, 42883, 42P07, 42P13, 42P16, 42P17, 42P21 | [Scaleout table and routing function errors](databaseclustergroups-errors-scaleout.md) | 
| Data movement and group limits | 0A000, 22023, 22P02, 25001, 40001, 42501, 42601, 42704, 53400, 55006, 55P03, 57014, 57P03, and no code for a job failure | [Data movement errors](databaseclustergroups-errors-movement.md) | 
| Sessions, pins, and transactions | 0A000, 22003, 22023, 22P02, 25001, 25P01, 25P02, 42501, 42601, 42704, 55P03, 57014, 57P01, HV00N, HV014 | [Session and transaction errors](databaseclustergroups-errors-sessions.md) | 

------

For causes and fixes by symptom, see [Troubleshooting database cluster groups for Aurora](databaseclustergroups-troubleshooting.md). For which statements the routing layer runs, see [Statement compatibility](databaseclustergroups-compatibility.md). For the filters that the `dbclustergroup_sys` tables accept, see [System tables for database cluster groups for Aurora](databaseclustergroups-system-views.md).

**Note**  
**Aurora MySQL:**  
Aurora MySQL error numbers 64000–64099 (SQLSTATE 42000) are metadata errors of database cluster groups for Aurora. The routing layer returns one of these numbers for a condition of a database cluster group that has no engine equivalent, such as an object that doesn't exist or already exists. For other refusals it returns an engine error number, such as 1235, 1305, or 1582. The error number field is unsigned, and the audit and slow-query logs record the number as sent, for example `64022`. Some drivers, PyMySQL for example, report a number above 32767 as a negative number, for example 64062 as -1474.  
**Aurora PostgreSQL:**  
Aurora PostgreSQL has no separate metadata error numbers. The routing layer maps each metadata refusal to an Aurora PostgreSQL SQLSTATE. Most metadata messages start with a lowercase letter.

------
#### [ Aurora MySQL ]

The following table lists metadata error numbers that the routing layer returns, and the statements that return them. It doesn't list every number in the 64000–64099 range.

------
#### [ Aurora PostgreSQL ]

The following table lists the SQLSTATE codes that the routing layer returns for metadata conditions, and the statements that return them.

------

------
#### [ Aurora MySQL ]


| Aurora MySQL code | Condition | Statements | 
| --- | --- | --- | 
| 64000 | A member table has no data mapping. | CREATE SCALEOUT TABLE, ALTER SCALEOUT TABLE ... ADD MEMBER, ALTER SCALEOUT TABLE ... DROP MEMBER | 
| 64001 | The scaleout table doesn't exist. | DROP SCALEOUT TABLE, CREATE SCALEOUT TABLE ... USING ROUTING FUNCTION OF, ALTER SCALEOUT TABLE (any action on a table that doesn't exist, or ... USING ROUTING FUNCTION OF a missing parent table) | 
| 64003 | The routing function doesn't exist. | DROP SCALEOUT ROUTING FUNCTION, CREATE SCALEOUT TABLE ... USING ROUTING FUNCTION, ALTER SCALEOUT TABLE ... USING ROUTING FUNCTION, ALTER SCALEOUT TABLE ... ADD ROUTING FUNCTION | 
| 64004 | The member cluster alias doesn't exist. | INSERT or UPDATE on dbclustergroup\_sys.data\_mappings (including a WHERE member\_cluster\_alias = ... filter), SET SESSION router\_cluster\_pin | 
| 64005 | No data mapping declares a target collocation. | CREATE SCALEOUT ROUTING FUNCTION | 
| 64020 | The scaleout table already exists. | CREATE SCALEOUT TABLE, ALTER SCALEOUT TABLE ... RENAME TO | 
| 64021 | The router name already has a data mapping. | INSERT or UPDATE (a rename onto a router name that is already mapped) on dbclustergroup\_sys.data\_mappings | 
| 64022 | The routing function already exists. | CREATE SCALEOUT ROUTING FUNCTION | 
| 64024 | The collocation already holds a member table of the scaleout table. | ALTER SCALEOUT TABLE ... ADD MEMBER, UPDATE on dbclustergroup\_sys.data\_mappings | 
| 64025 | The name is already used by a data mapping or a scaleout table. | CREATE SCALEOUT TABLE, ALTER SCALEOUT TABLE ... RENAME TO, INSERT or UPDATE on dbclustergroup\_sys.data\_mappings (a router\_table\_name equal to a scaleout table name) | 
| 64040 | The member table already belongs to a scaleout table. | CREATE SCALEOUT TABLE, ALTER SCALEOUT TABLE ... ADD MEMBER | 
| 64042 | A scaleout table uses the routing function. | DROP SCALEOUT ROUTING FUNCTION | 
| 64043 | The member cluster of one data mapping can't change, because the member cluster belongs to the mapping's collocation. | UPDATE on dbclustergroup\_sys.data\_mappings | 
| 64060 | The router database already has a data mapping at another level. | INSERT, UPDATE on dbclustergroup\_sys.data\_mappings | 
| 64061 | The parent table doesn't define its own routing function, or is the table itself. | CREATE SCALEOUT TABLE ... USING ROUTING FUNCTION OF, ALTER SCALEOUT TABLE ... USING ROUTING FUNCTION OF | 
| 64062 | The collocation isn't on the member cluster that the data mapping names. | INSERT, UPDATE on dbclustergroup\_sys.data\_mappings | 
| 64063 | The statement leaves out a column that the change needs, such as member\_cluster\_alias with router\_collocation\_group. | UPDATE on dbclustergroup\_sys.data\_mappings | 
| 64065 | Two member tables of one scaleout table are in the same collocation. | CREATE SCALEOUT TABLE, UPDATE on dbclustergroup\_sys.data\_mappings | 
| 64066 | The scaleout table would have no member table in a collocation that its routing function targets. | CREATE SCALEOUT TABLE, ALTER SCALEOUT TABLE ... DROP MEMBER, ALTER SCALEOUT TABLE ... USING ROUTING FUNCTION, UPDATE on dbclustergroup\_sys.data\_mappings | 
| 64080 | The name is reserved. | Statements that use a reserved name, such as a common table expression (CTE) named \_data\_mappings | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Condition | Statements | 
| --- | --- | --- | 
| 42704 | The object doesn't exist: a scaleout table, a routing function, a member cluster alias, or a data mapping. No data mapping declares a target collocation. | Data mapping writes, scaleout table and routing function statements, and moves that name the object | 
| 42710 | The name is already used by a data mapping or a scaleout table. The collocation already holds a member table of the scaleout table. | CREATE SCALEOUT TABLE, CREATE SCALEOUT ROUTING FUNCTION, and data mapping inserts | 
| 2BP01 | The object is still in use, for example a collocation group that data mappings reference. | Drops of a collocation or routing function that another object uses, and an UPDATE that sets member\_cluster\_alias alone on one mapping of a collocation. A delete of a data mapping that a scaleout table uses gets 0A000 instead | 
| 42P17 | The change conflicts with other metadata. For example, the object is already mapped at a different level, or two member tables of one scaleout table are in one collocation. Other causes are a targeted collocation with no member table, and a parent table without its own routing function. | Data mapping writes and scaleout table statements | 
| 42939 | The name is reserved. | Role and scaleout statements that use a reserved name. A data mapping write that uses a reserved name gets 0A000 instead | 
| 55P03 | Another operation is changing the metadata of the object, for example a data movement job. | Data mapping writes, scaleout table statements, and data movement statements | 
| 53400 | Some metadata changes exceed a capacity limit of the group. Other limits, such as the total number of data mappings, return 0A000. | Statements that add metadata | 
| 57P03 | The group metadata is temporarily unavailable, with the database cluster group metadata is temporarily unavailable. The same text with 25006 means that the metadata store can't accept writes at that moment. | Any statement that reads or writes group metadata. Retry the statement | 
| XX000 | The routing layer has an internal error while it processes the statement. | Any statement that reads or writes group metadata | 
| 0A000 | Every other refused form, such as an option that the engine doesn't support. | Any statement of the group | 

------

**Topics**
+ [Finding an error](#databaseclustergroups-error-reference-families)
+ [Connection and sign-in errors](databaseclustergroups-errors-connection.md)
+ [Routing and data mapping errors](databaseclustergroups-errors-routing.md)
+ [Scaleout table and routing function errors](databaseclustergroups-errors-scaleout.md)
+ [Data movement errors](databaseclustergroups-errors-movement.md)
+ [Session and transaction errors](databaseclustergroups-errors-sessions.md)