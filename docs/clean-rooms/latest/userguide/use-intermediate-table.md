

# Using an intermediate table in analyses

After you populate an intermediate table and attach an analysis rule, you can reference it in queries just like a configured table.

## Discovering intermediate tables
<a name="use-intermediate-table-discovering"></a>

All collaboration members can view intermediate tables on the **Tables** tab of a collaboration. AWS Clean Rooms shows the table type as **Intermediate table**.

## Referencing in SQL
<a name="use-intermediate-table-sql"></a>

Reference an intermediate table by name in your SQL query, just like you reference a configured table. For example:

```sql
SELECT * FROM {{my_intermediate_table}}
```

## Referencing in PySpark
<a name="use-intermediate-table-pyspark"></a>

In a PySpark analysis template, reference an intermediate table through the context object:

```python
context['referencedTables']['{{my_intermediate_table}}']
```

## Requirements at analysis time
<a name="use-intermediate-table-requirements"></a>

AWS Clean Rooms enforces the following requirements when you run an analysis that references an intermediate table:
+ The intermediate table schema status must be **Ready** (populated and analysis rule attached).
+ AWS Clean Rooms validates the analysis rule against inherited constraints from base tables.
+ Deferred controls are enforced, including `disallowedOutputColumns` and `allowedResultReceivers`.

## Using in machine learning (ML) workflows
<a name="use-intermediate-table-ml"></a>

You can reference intermediate tables in ML workflows through the `dataSource.protectedQueryInputParameters` configuration.

## Viewing the schema
<a name="use-intermediate-table-schema"></a>

To view the columns available in an intermediate table, choose the **Schema** tab on the intermediate table details page. You can view the column name and type. Choose **Edit schema** to update column types.

## Viewing dependencies
<a name="use-intermediate-table-dependencies"></a>

To view the base tables that an intermediate table depends on, choose the **Dependencies** tab. You can view the table name, owner, type, and parent type for each dependency.