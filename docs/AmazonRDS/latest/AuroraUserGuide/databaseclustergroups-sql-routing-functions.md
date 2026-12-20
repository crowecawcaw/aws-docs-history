

# Routing function statements

Use the following statements at the routing endpoint of a database cluster group for Aurora to create, drop, and read the routing functions that place the rows of scaleout tables. A routing function has no `ALTER` statement; to change one, see [Changing a routing function](databaseclustergroups-changing-routing-function.md).

A routing function uses one of the functions that Aurora provides: `MOD`, `HASH`, `PREFIX`, or `COLUMN`. For how each one places a key, see [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability).

**Aurora PostgreSQL:** The `SHOW` statements for routing functions aren't supported on Aurora PostgreSQL. Read routing functions with the functions in the following table.


| Statement | What it does | 
| --- | --- | 
| [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md) | Creates a routing function that maps a routing key to collocations. | 
| [DROP SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-drop-scaleout-routing-function.md) | Removes a routing function that no scaleout table uses. | 
| [SHOW CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-show-create-scaleout-routing-function.md) (Aurora MySQL), aurora\_get\_scaleout\_routing\_functiondef (Aurora PostgreSQL) | Returns the definition of one routing function. | 
| [SHOW SCALEOUT ROUTING FUNCTIONS](databaseclustergroups-sql-show-scaleout-routing-functions.md) (Aurora MySQL), aurora\_scaleout\_routing\_functions (Aurora PostgreSQL) | Lists the names of the routing functions in the group. | 

**Topics**
+ [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md)
+ [DROP SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-drop-scaleout-routing-function.md)
+ [SHOW CREATE SCALEOUT ROUTING FUNCTION and aurora\_get\_scaleout\_routing\_functiondef](databaseclustergroups-sql-show-create-scaleout-routing-function.md)
+ [SHOW SCALEOUT ROUTING FUNCTIONS and aurora\_scaleout\_routing\_functions](databaseclustergroups-sql-show-scaleout-routing-functions.md)