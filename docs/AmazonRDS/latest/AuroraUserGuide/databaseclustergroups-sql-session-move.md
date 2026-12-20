

# Session and EXPLAIN statements

The following statements change one session at the routing endpoint of a database cluster group for Aurora, or show the plan for a routed statement.


| Statement | What it does | 
| --- | --- | 
| [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md) | Pins the session to one member cluster, or clears the pin. For Aurora PostgreSQL, the pin names a member cluster and a database. | 
| [SET scaleout\_tables\_preferred\_member](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md) | Aurora MySQL only. Names the member table that describes a scaleout table in this session. | 
| [EXPLAIN](databaseclustergroups-sql-explain.md) | Shows the plan that a member cluster uses for a routed statement. For Aurora PostgreSQL, the plan also shows the routing details. | 