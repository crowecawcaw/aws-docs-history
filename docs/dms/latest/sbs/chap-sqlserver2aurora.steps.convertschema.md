

# Step 4: Use DMS Schema Conversion to Convert the Schema

Before you migrate data to Amazon Aurora MySQL, convert the Microsoft SQL Server schema to an Aurora MySQL schema using DMS Schema Conversion.

To convert and apply the schema, follow [Step-by-step SQL Server databases to Amazon RDS for MySQL with DMS schema conversion](schema-conversion-sql-server-mysql-step-by-step-migration.md). These steps cover storing database credentials, creating an instance profile, and configuring data providers. They also cover creating a migration project, converting database objects, and applying the converted code to your target. That walkthrough uses an Amazon RDS for MySQL target. In this walkthrough, use your Aurora MySQL database as the target data provider, and use the DMS Schema Conversion user that you created in [Step 3: Configure Your Aurora MySQL Target Database](chap-sqlserver2aurora.steps.configureaurora.md).

**Note**  
Foreign key constraints, triggers, and secondary indexes can cause problems during the data migration. Before you apply the converted code, exclude these objects from it. After the migration is complete, create them on the Aurora MySQL database.

**Note**  
DMS Schema Conversion creates the converted tables, views, procedures, and other objects on the target. After you apply the converted code, review the target schema. Allow only trusted users to create or change objects in it.