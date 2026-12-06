

# Step 3: Configure Your Aurora MySQL Target Database

DMS Schema Conversion applies the converted schema to the Aurora MySQL target. AWS DMS migrates the data from the SQL Server source into the same target. In this step, you configure the Aurora MySQL target database and create a separate database user for each of these two tasks.

**Don’t use administrator accounts**  
Don’t use the Amazon RDS **Master username** account or a superuser for DMS Schema Conversion or for AWS DMS. This is the administrator account that you specified when you created the DB cluster.

Create the two users with only the privileges that they need:

1. Create the DMS Schema Conversion user, and grant it the privileges listed in [Using a MySQL database as a target in DMS Schema Conversion](https://docs.aws.amazon.com/dms/latest/userguide/data-providers-mysql.html) in the *[.shared]`DMS` User Guide*. Use this user only for schema conversion, and don’t use it for the AWS DMS target endpoint.

1. Create the AWS DMS user that connects to your target database, and grant it only the privileges listed in [Using any MySQL-compatible database as a target for AWS Database Migration Service](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.MySQL.html#CHAP_Target.MySQL.Prerequisites) in the *[.shared]`DMS` User Guide*. Don’t grant the `EXECUTE` privilege, `ALL` on target schemas, or privileges on all schemas (` . `). Grant these only if your migration needs them. Don’t configure AWS DMS to write into a schema in which untrusted users can create or change database objects.

   The following SQL commands create the AWS DMS user and grant it these privileges.

   ```
   CREATE USER 'aurora_dms_user' IDENTIFIED BY 'password';
   
   GRANT ALTER, CREATE, CREATE TEMPORARY TABLES, DROP, INDEX, INSERT, UPDATE, DELETE,
   SELECT ON target_database.* TO 'aurora_dms_user';
   ```

1.  AWS DMS uses control tables on the target in the database `awsdms_control`. Use the following command to ensure that the AWS DMS user has the necessary access to the `awsdms_control` database:

   ```
   GRANT ALL PRIVILEGES ON awsdms_control.* TO 'aurora_dms_user';
   FLUSH PRIVILEGES;
   ```