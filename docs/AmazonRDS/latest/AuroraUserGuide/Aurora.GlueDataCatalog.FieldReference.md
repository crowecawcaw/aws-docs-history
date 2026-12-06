

# Metadata reference

The following sections list every field that the Data Catalog makes available for Aurora. Each field belongs to a form, which is a named group of related fields. A field name in these tables is the name of the form, followed by the name of the field, as in `amazon.rds::RdsEngine.version`.

A field is available only when it has a value. If the source value is absent, or is not one of the values that the field allows, the Data Catalog omits that field and still makes the rest of the metadata available.

## Resource metadata fields for a DB cluster
<a name="Aurora.GlueDataCatalog.FieldReference.Cluster"></a>

The following fields are available for each Aurora DB cluster. These values come from the configuration of your DB cluster, so they are available for both Aurora PostgreSQL and Aurora MySQL.


| Field | What it contains | 
| --- | --- | 
| catalog::Resource.name | The DB cluster identifier | 
| catalog::Resource.description | The value of the Description tag, if the DB cluster has one | 
| amazon.rds::RdsResource.resourceId | The resource ID, which never changes even if you rename the DB cluster | 
| amazon.rds::RdsEngine.engine | The engine: aurora-postgresql or aurora-mysql | 
| amazon.rds::RdsEngine.version | The engine version | 
| amazon.rds::RdsEngine.family | The engine family: PostgreSql or MySql | 
| amazon.rds::RdsEngine.lifecycleSupport | Whether the version is in standard support or Amazon RDS Extended Support | 
| amazon.rds::RdsEngine.caseFoldingMode | Whether the engine stores unquoted names in lowercase or uppercase. Aurora PostgreSQL uses lowercase (FoldLower). | 
| catalog::Connectivity.securityGroupIds | The VPC security groups that control who can connect | 
| catalog::Encryption.kmsKeyId | The AWS KMS key that encrypts the data | 
| amazon::DbConnectivity.endpoint | The cluster endpoint, which always points to the writer DB instance | 
| amazon::DbConnectivity.port | The port for connections | 
| amazon::DbBackup.deletionProtection | Whether deletion protection is turned on | 
| amazon::DbBackup.automatedBackups | Whether automated backups are turned on | 
| amazon::DbStorage.storageEncrypted | Whether the data is encrypted at rest | 
| amazon.rds::RdsConnectivity.hostedZoneId | The Route 53 hosted zone that holds the endpoint DNS records | 
| amazon.rds::RdsConnectivity.dbSubnetGroup | The DB subnet group, which sets the VPC and subnets the DB cluster runs in | 
| amazon.rds::RdsConnectivity.publiclyAccessible | Whether the endpoints are reachable from the internet | 
| amazon.rds::RdsConnectivity.defaultDatabaseName | The database created with the DB cluster, if you named one | 
| amazon.rds::RdsStorage.storageEncryptionType | What encrypts the data: nothing (none), an AWS owned key (sse-rds), or a key you chose (sse-kms) | 
| amazon.rds::RdsStorage.storageType | The storage type of the DB cluster | 
| amazon.rds::RdsBackup.backupRetentionPeriodDays | How many days Aurora keeps automated backups | 
| amazon.rds::RdsSecurity.iamDatabaseAuthenticationEnabled | Whether you can sign in to the database with IAM credentials | 
| amazon.rds::RdsSecurity.masterUserSecretArn | The Secrets Manager secret holding the master user password, if Aurora manages it | 
| amazon.rds::RdsDbCluster.engineMode | The engine mode of the DB cluster | 
| amazon.rds::RdsDbCluster.serverlessMinAuroraCapacityUnits | The smallest size an Aurora Serverless DB cluster can scale down to, in Aurora capacity units (ACUs) | 
| amazon.rds::RdsDbCluster.serverlessMaxAuroraCapacityUnits | The largest size it can scale up to, in ACUs | 
| amazon.rds::RdsDbCluster.readerEndpoint | The reader endpoint, which spreads read traffic across the Aurora Replicas | 
| amazon.rds::RdsDbCluster.customEndpoints | Any custom endpoints you created | 
| amazon.rds::RdsDbCluster.dataApiEnabled | Whether the RDS Data API is turned on | 
| amazon.rds::RdsDbCluster.globalClusterIdentifier | The Aurora global database this DB cluster belongs to, if any | 
| amazon.rds::RdsDbCluster.writerInstanceArn | Which DB instance is the writer | 
| amazon.rds::RdsDbCluster.multiAZ | Whether the DB instances span more than one Availability Zone | 
| amazon.rds::RdsDbCluster.readReplicaIdentifiers | Any cross-Region read replica DB clusters | 
| tags | The tags on the DB cluster | 

Two fields appear on an Aurora DB cluster but always carry the same value: `amazon.rds::RdsEngine.edition` is always `NotApplicable`, and `amazon.rds::RdsDbCluster.clusterKind` is always `Aurora`. Amazon RDS omits `amazon.rds::RdsStorage.allocatedGibibytes`, because Aurora grows storage automatically and reports a fixed value, and omits the earliest and latest restorable times, because they change continuously.

## Resource metadata fields for a DB instance
<a name="Aurora.GlueDataCatalog.FieldReference.Instance"></a>

The following fields are available for each DB instance in your DB clusters. A DB instance also has the `catalog::Resource`, `amazon.rds::RdsResource`, `amazon.rds::RdsEngine`, `catalog::Encryption`, `amazon::DbConnectivity`, `amazon::DbBackup`, `amazon::DbStorage`, `amazon.rds::RdsConnectivity`, `amazon.rds::RdsStorage`, `amazon.rds::RdsSecurity`, and `tags` fields from the preceding table, with the values of the DB instance rather than those of the DB cluster.


| Field | What it contains | 
| --- | --- | 
| catalog::BelongsTo.belongsTo | The DB cluster this DB instance belongs to | 
| catalog::Connectivity.vpcId | The VPC the DB instance runs in | 
| catalog::Connectivity.subnetIds | The subnets it can use | 
| amazon.rds::RdsBackup.latestRestorableTime | The most recent point you can restore to | 
| amazon.rds::RdsDbInstance.dbInstanceClass | The DB instance class, which sets its CPU and memory | 
| amazon.rds::RdsDbInstance.licenseModel | The license model, such as postgresql-license | 
| amazon.rds::RdsDbInstance.multiAZ | Whether the DB instance is a Multi-AZ deployment | 
| amazon.rds::RdsDbInstance.availabilityZone | The Availability Zone it runs in | 
| amazon.rds::RdsDbInstance.timezone | The time zone, if one was set | 
| amazon.rds::RdsDbInstance.caCertificateIdentifier | The certificate authority used for SSL/TLS connections | 
| amazon.rds::RdsDbInstance.readReplicaSourceDBInstanceIdentifier | The DB instance this one replicates from, if it is a read replica | 
| amazon.rds::RdsDbInstance.readReplicaDBInstanceIdentifiers | The read replicas that replicate from this DB instance | 
| amazon.rds::RdsEncoding.characterSet | The character set. Empty for Aurora PostgreSQL, which sets this for each database instead. | 

## Schema metadata fields on every object (Preview)
<a name="Aurora.GlueDataCatalog.FieldReference.SchemaCommon"></a>

**Important**  
This is preview documentation for the capability. Prior to using this capability, review the Betas and Previews guidance in [AWS Service Terms](https://aws.amazon.com/service-terms/).

Schema metadata is available for Aurora PostgreSQL. The following fields are available for every schema object, whatever its type.


| Field | What it contains | 
| --- | --- | 
| catalog::Resource.name | The object name. PostgreSQL stores unquoted names in lowercase. | 
| catalog::Resource.description | The comment on the object | 
| amazon.rds::RdsResource.resourceId | A unique identifier for the object, built from the DB cluster that the object lives in, the object type, and a hash of the object's path in the DB cluster | 
| amazon.rds::RdsEngine.engine, .version, .family, .edition, .lifecycleSupport, .caseFoldingMode | The engine of the DB cluster the object lives in | 
| amazon.rds::RdsDbObject.databaseName | The database the object is in | 
| amazon.rds::RdsDbObject.schemaName | The schema the object is in. A schema repeats its own name, and a database leaves this empty. | 
| amazon.rds::RdsDbObject.owner | The role that owns the object | 
| catalog::BelongsTo.belongsTo | Related objects, such as the parent database or schema, a partition's parent table, and the tables a view reads | 

## Schema metadata fields for each object type
<a name="Aurora.GlueDataCatalog.FieldReference.ByType"></a>

Each type of schema object has the following fields, in addition to the fields in the preceding table.

**Database** – one entry for each PostgreSQL database.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsDatabase.extensions | The extensions installed in the database, such as plpgsql | 
| amazon.rds::RdsEncoding.characterSet | The character set the database stores text in | 
| amazon.rds::RdsEncoding.collation | The sort order the database uses for text | 

**Schema** – one entry for each PostgreSQL schema. A schema has only the fields that every schema object has.

**Table** – one entry for each table, partitioned table, and partition.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsTable.tableRole | Whether this is a plain table (Regular), a partitioned table (PartitionedParent), or one partition of one (Partition) | 
| amazon.rds::RdsTable.rowCountBand | Roughly how many rows the table holds: Unknown, UnderOneMillion, OneToHundredMillion, or OverHundredMillion | 
| amazon.rds::RdsTable.partitionStrategy | How the table is partitioned: Range, List, Hash, or None if it isn't | 
| amazon.rds::RdsTable.partitioning.columns | The columns the partitioning is based on | 
| amazon.rds::RdsTable.partitioning.partitionCount | How many partitions it has | 
| amazon.rds::RdsTable.partitioning.hasDefaultPartition | Whether a DEFAULT partition catches rows that fit no other partition | 
| amazon.rds::RdsTable.rowSecurity | Whether row-level security is turned on | 
| amazon.rds::RdsTable.rowSecurityMechanism | PgPolicy, the PostgreSQL row-level security feature | 
| amazon.rds::RdsTable.rowSecurityPolicyNames | The names of the row security policies | 
| amazon.rds::RdsTable.rowSecurityForcedForOwner | Whether row security applies to the table owner too | 
| amazon.rds::RdsConstraints.primaryKeyColumns | The columns that make up the primary key | 
| amazon.rds::RdsConstraints.hasPrimaryKey | Whether the table has a primary key | 
| amazon.rds::RdsConstraints.unique[].name, .columns | Each unique constraint and the columns it covers | 
| amazon.rds::RdsConstraints.checks[].name | The name of each check constraint | 
| amazon.rds::RdsConstraints.checks[].expressionHash | A fingerprint of the constraint's text, so you can tell two constraints apart without seeing the expression | 
| amazon.rds::RdsConstraints.foreignKeys[].name, .columns | Each foreign key and the columns it uses | 
| amazon.rds::RdsConstraints.foreignKeys[].referencedTableArn, .referencedColumns | The table and columns it points to | 
| amazon.rds::RdsConstraints.foreignKeys[].enforced | Whether the database enforces it | 
| amazon.rds::RdsConstraints.hasForeignKeys | Whether the table has any foreign keys | 
| amazon.rds::RdsConstraints.hasUnenforced | Whether any constraint is not being enforced | 
| amazon.rds::RdsIndexing.indexes[].name | The name of each index | 
| amazon.rds::RdsIndexing.indexes[].accessMethod | The kind of index, such as btree, hash, gist, gin, brin, or spgist | 
| amazon.rds::RdsIndexing.indexes[].columns[].name | The columns the index covers | 
| amazon.rds::RdsIndexing.indexes[].unique | Whether the index enforces uniqueness | 
| amazon.rds::RdsIndexing.indexes[].usable | Whether the index is valid and can be used | 
| amazon.rds::RdsIndexing.indexes[].hidden | Always No | 
| amazon.rds::RdsIndexing.hasHiddenIndex | Always No | 
| amazon.rds::RdsIndexing.hasVectorIndex | Whether the table has a pgvector index for similarity search | 
| columns | One entry for each column. See [Schema metadata fields for a column](#Aurora.GlueDataCatalog.FieldReference.Column). | 

**View** – one entry for each view.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsDerivedRelation.securityContext | Whose permissions apply when someone queries the view: the caller's (Invoker) or the view owner's (Definer) | 
| columns | One entry for each column of the view | 

**Materialized view** – one entry for each materialized view.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsDerivedRelation.securityContext | Definer, because refreshes run with the owner's permissions | 
| amazon.rds::RdsMaterializedView.populated | Whether it holds data yet | 
| amazon.rds::RdsMaterializedView.staleness | Unknown. PostgreSQL does not track whether a materialized view is out of date. | 
| amazon.rds::RdsIndexing | Its indexes, in the same fields as a table | 
| columns | One entry for each column of the materialized view | 

**Foreign table** – one entry for each foreign table that uses a foreign data wrapper.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsForeignTable.mechanism | Which foreign data wrapper it uses: PostgresFdw, MySqlFdw, or OracleFdw | 
| amazon.rds::RdsForeignTable.foreignServerName | The foreign server it reads through | 
| amazon.rds::RdsForeignTable.remoteSchemaName, .remoteTableName | The schema and table it maps to on the remote server | 
| columns | One entry for each column of the foreign table | 

## Schema metadata fields for a column
<a name="Aurora.GlueDataCatalog.FieldReference.Column"></a>

Tables, views, materialized views, and foreign tables carry one `columns` entry for each column, in ordinal order. Each entry has the column name as its ID, the comment on the column as its description, and the following fields.


| Field | What it contains | 
| --- | --- | 
| type | The column's data type, such as integer, numeric(12,2), or vector(1536) | 
| baseType | The type without its size or precision, such as numeric. Use it to group columns by type. | 
| maxLength | The maximum length, for text and bit types | 
| precision, scale | The total digits and the decimal places, for numeric and decimal columns | 
| ordinal | The column's position in the table. Numbers can skip if a column was dropped. | 
| nullable | Whether the column accepts nulls | 
| keyRoles | The column's part in any key: PrimaryKey, PartOfPrimaryKey, ForeignKey, Unique, PartOfUnique, or None | 
| autoGenerated | Where values come from when you don't supply one: Identity, Serial, Computed, Default, or None | 
| collation | The sort order, if this column overrides the default | 
| foreignKeyTargetArn | The table this column points to, if it is a foreign key | 
| foreignKeyEnforced | Whether the database enforces that foreign key | 
| derivedExpressionHash | A fingerprint of the expression that generates the column's values | 

For the source of each value, and for the metadata that Amazon RDS collects but that is not available in the Data Catalog, see "Amazon Aurora and RDS asset types" in the [AWS Glue Data Catalog User Guide](https://docs.aws.amazon.com/glue/latest/dg/start-data-catalog.html).