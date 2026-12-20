

# Migrating data from an RDS for MySQL DB instance to an Amazon Aurora MySQL DB cluster

You can migrate (copy) data to an Amazon Aurora MySQL DB cluster from an RDS for MySQL DB instance without a backup tool. Amazon RDS does the migration in one of two ways:
+ Migrate a DB snapshot of the DB instance. Amazon RDS restores the snapshot as a new Aurora MySQL DB cluster. Writes to the DB instance after the snapshot aren't included.
+ Create an Aurora read replica of the DB instance. The read replica is a DB cluster that replicates from the DB instance, so you can keep writing to the DB instance until you cut over to the read replica.

**Topics**
+ [Migrating an RDS for MySQL snapshot to Aurora](AuroraMySQL.Migrating.RDSMySQL.Snapshot.md)
+ [Migrating data from an RDS for MySQL DB instance to an Amazon Aurora MySQL DB cluster by using an Aurora read replica](AuroraMySQL.Migrating.RDSMySQL.Replica.md)

**Note**  
To migrate from a MySQL database that isn't an RDS for MySQL DB instance, see [Choosing a migration path](AuroraMySQL.Migrating.md#AuroraMySQL.Migrating.ChoosePath).