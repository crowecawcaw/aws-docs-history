

# Scaleout table statements

Use the following statements at the routing endpoint of a database cluster group for Aurora to create, change, drop, and read scaleout tables. For the routing functions that scaleout tables use, see [Routing function statements](databaseclustergroups-sql-routing-functions.md).

**Aurora PostgreSQL:** The `SHOW` statements for scaleout tables aren't supported on Aurora PostgreSQL. Read scaleout tables with the functions in the following table.


| Statement | What it does | 
| --- | --- | 
| [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md) | Creates one table name at the routing endpoint for rows spread across member tables. | 
| [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md) | Switches the routing function, or adds and removes member tables. | 
| [DROP SCALEOUT TABLE](databaseclustergroups-sql-drop-scaleout-table.md) | Removes a scaleout table. Member tables and rows stay. | 
| [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora MySQL), aurora\_get\_scaleout\_tabledef (Aurora PostgreSQL) | Returns the definition of one scaleout table. | 
| [SHOW SCALEOUT TABLES](databaseclustergroups-sql-show-scaleout.md) (Aurora MySQL), aurora\_scaleout\_tables (Aurora PostgreSQL) | Lists the names of the scaleout tables in the group. | 

**Topics**
+ [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md)
+ [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md)
+ [DROP SCALEOUT TABLE](databaseclustergroups-sql-drop-scaleout-table.md)
+ [SHOW CREATE SCALEOUT TABLE and aurora\_get\_scaleout\_tabledef](databaseclustergroups-sql-show-create-scaleout-table.md)
+ [SHOW SCALEOUT TABLES and aurora\_scaleout\_tables](databaseclustergroups-sql-show-scaleout.md)