

# Metadata reference

The following sections list every field that the AWS Glue Data Catalog (Data Catalog) makes available for Amazon RDS. Each field belongs to a form, which is a named group of related fields. A field name in these tables is the name of the form, followed by the name of the field, as in `amazon.rds::RdsEngine.version`.

A field is available only when it has a value. If the source value is absent, or is not one of the values that the field allows, the Data Catalog omits that field and still makes the rest of the metadata available.

## Resource metadata fields for a DB instance
<a name="RDS.GlueDataCatalog.FieldReference.Instance"></a>

The following fields are available for each DB instance. These values come from the configuration of your DB instance, so they are available for every Amazon RDS engine.


| Field | What it contains | 
| --- | --- | 
| catalog::Resource.name | The DB instance identifier | 
| catalog::Resource.description | The value of the Description tag, if the DB instance has one | 
| amazon.rds::RdsResource.resourceId | The resource ID, which never changes even if you rename the DB instance | 
| amazon.rds::RdsEngine.engine | The engine, such as oracle-ee or postgres | 
| amazon.rds::RdsEngine.version | The engine version | 
| amazon.rds::RdsEngine.family | The engine family, such as Oracle or PostgreSql | 
| amazon.rds::RdsEngine.edition | The Oracle edition: Enterprise, StandardTwo, or NotApplicable | 
| amazon.rds::RdsEngine.lifecycleSupport | CommercialEngine for RDS for Oracle | 
| amazon.rds::RdsEngine.caseFoldingMode | Whether the engine stores unquoted names in lowercase or uppercase. RDS for Oracle uses uppercase (FoldUpper). | 
| catalog::BelongsTo.belongsTo | The Multi-AZ DB cluster this DB instance belongs to, if it is in one | 
| catalog::Connectivity.vpcId | The VPC the DB instance runs in | 
| catalog::Connectivity.subnetIds | The subnets it can use | 
| catalog::Connectivity.securityGroupIds | The VPC security groups that control who can connect | 
| catalog::Encryption.kmsKeyId | The AWS KMS key that encrypts the data | 
| amazon::DbConnectivity.endpoint | The endpoint that applications connect to | 
| amazon::DbConnectivity.port | The port for connections | 
| amazon::DbBackup.deletionProtection | Whether deletion protection is turned on | 
| amazon::DbBackup.automatedBackups | Whether automated backups are turned on | 
| amazon::DbStorage.storageEncrypted | Whether the data is encrypted at rest | 
| amazon.rds::RdsConnectivity.hostedZoneId | The Route 53 hosted zone that holds the endpoint DNS records | 
| amazon.rds::RdsConnectivity.dbSubnetGroup | The DB subnet group, which sets the VPC and subnets the DB instance runs in | 
| amazon.rds::RdsConnectivity.publiclyAccessible | Whether the endpoint is reachable from the internet | 
| amazon.rds::RdsConnectivity.defaultDatabaseName | The database created with the DB instance, if you named one | 
| amazon.rds::RdsStorage.storageEncryptionType | What encrypts the data: nothing (none), an AWS owned key (sse-rds), or a key you chose (sse-kms) | 
| amazon.rds::RdsStorage.storageType | The kind of storage volume the DB instance uses | 
| amazon.rds::RdsStorage.allocatedGibibytes | How much storage is allocated, in gibibytes | 
| amazon.rds::RdsBackup.backupRetentionPeriodDays | How many days Amazon RDS keeps automated backups | 
| amazon.rds::RdsBackup.latestRestorableTime | The most recent point you can restore to | 
| amazon.rds::RdsSecurity.iamDatabaseAuthenticationEnabled | Whether you can sign in to the database with IAM credentials | 
| amazon.rds::RdsSecurity.masterUserSecretArn | The Secrets Manager secret holding the master user password, if Amazon RDS manages it | 
| amazon.rds::RdsDbInstance.dbInstanceClass | The DB instance class, which sets its CPU and memory | 
| amazon.rds::RdsDbInstance.licenseModel | How the engine is licensed: license-included or bring-your-own-license | 
| amazon.rds::RdsDbInstance.multiAZ | Whether the DB instance is a Multi-AZ deployment | 
| amazon.rds::RdsDbInstance.availabilityZone | The Availability Zone it runs in | 
| amazon.rds::RdsDbInstance.timezone | The time zone, if one was set | 
| amazon.rds::RdsDbInstance.caCertificateIdentifier | The certificate authority used for SSL/TLS connections | 
| amazon.rds::RdsDbInstance.readReplicaSourceDBInstanceIdentifier | The DB instance this one replicates from, if it is a read replica | 
| amazon.rds::RdsDbInstance.readReplicaDBInstanceIdentifiers | The read replicas that replicate from this DB instance | 
| amazon.rds::RdsEncoding.characterSet | The character set the DB instance stores text in | 
| tags | The tags on the DB instance | 

## Resource metadata fields for a Multi-AZ DB cluster
<a name="RDS.GlueDataCatalog.FieldReference.Cluster"></a>

The following fields are available for each Multi-AZ DB cluster, which Amazon RDS for MySQL and Amazon RDS for PostgreSQL support. A Multi-AZ DB cluster also has the `catalog::Resource`, `amazon.rds::RdsResource`, `amazon.rds::RdsEngine`, `catalog::Encryption`, `amazon::DbConnectivity`, `amazon::DbBackup`, `amazon::DbStorage`, `amazon.rds::RdsConnectivity`, `amazon.rds::RdsStorage`, `amazon.rds::RdsSecurity`, `amazon.rds::RdsBackup.backupRetentionPeriodDays`, and `tags` fields from the preceding table, with the values of the DB cluster rather than those of a DB instance.


| Field | What it contains | 
| --- | --- | 
| catalog::Resource.name | The DB cluster identifier | 
| amazon.rds::RdsResource.resourceId | The resource ID, which never changes even if you rename the DB cluster | 
| amazon.rds::RdsDbCluster.clusterKind | MultiAzDbCluster | 
| amazon.rds::RdsDbCluster.engineMode | The engine mode of the DB cluster | 
| amazon.rds::RdsDbCluster.readerEndpoint | The reader endpoint, which spreads read traffic across the reader DB instances | 
| amazon.rds::RdsDbCluster.customEndpoints | Any custom endpoints you created | 
| amazon.rds::RdsDbCluster.dataApiEnabled | Whether the RDS Data API is turned on | 
| amazon.rds::RdsDbCluster.writerInstanceArn | Which DB instance is the writer | 
| amazon.rds::RdsDbCluster.multiAZ | Whether the DB instances span more than one Availability Zone | 
| amazon.rds::RdsDbCluster.readReplicaIdentifiers | Any cross-Region read replica DB clusters | 

The earliest and latest restorable times are not available for a DB cluster, because they change continuously. A DB cluster has no character set field, and the Aurora Serverless capacity and global database fields apply to Aurora only. For the Aurora fields, see *Preparing Aurora metadata for the AWS Glue Data Catalog* in the *Amazon Aurora User Guide*.

## Schema metadata fields on every object (Preview)
<a name="RDS.GlueDataCatalog.FieldReference.SchemaCommon"></a>

**Important**  
This is preview documentation for the capability. Prior to using this capability, review the Betas and Previews guidance in [AWS Service Terms](https://aws.amazon.com/service-terms/).

Schema metadata is available for RDS for Oracle. The following fields are available for every schema object, whatever its type.


| Field | What it contains | 
| --- | --- | 
| catalog::Resource.name | The object name. Oracle stores unquoted names in uppercase. | 
| catalog::Resource.description | The comment on the object. Oracle does not store comments for databases or schemas. | 
| amazon.rds::RdsResource.resourceId | A unique identifier for the object, built from the DB instance that the object lives in, the object type, and a hash of the object's path in the DB instance | 
| amazon.rds::RdsEngine.engine, .version, .family, .edition, .lifecycleSupport, .caseFoldingMode | The engine of the DB instance the object lives in | 
| amazon.rds::RdsDbObject.databaseName | The database the object is in: the database itself on a non-CDB, or the PDB on a CDB | 
| amazon.rds::RdsDbObject.schemaName | The user that owns the object. A schema repeats its own name, and a database leaves this empty. | 
| amazon.rds::RdsDbObject.owner | The user that owns the object | 
| catalog::BelongsTo.belongsTo | Related objects, such as the parent database or schema, a partition's parent table, and the tables a view reads | 

## Schema metadata fields for each object type
<a name="RDS.GlueDataCatalog.FieldReference.ByType"></a>

Each type of schema object has the following fields, in addition to the fields in the preceding table.

**Database** – one entry for each collected container: the database on a non-CDB, or the PDB on a CDB that uses the single-tenant configuration.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsEncoding.characterSet | The character set the database stores text in | 
| amazon.rds::RdsEncoding.collation | The sort order the database uses for text | 

**Schema** – one entry for each user that you created. A schema has only the fields that every schema object has.

**Table** – one entry for each table and top-level partition.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsTable.tableRole | Whether this is a plain table (Regular), a partitioned table (PartitionedParent), or one partition of one (Partition) | 
| amazon.rds::RdsTable.rowCountBand | Roughly how many rows the table holds: Unknown, UnderOneMillion, OneToHundredMillion, or OverHundredMillion | 
| amazon.rds::RdsTable.partitionStrategy | How the table is partitioned: Range, List, Hash, Reference, or None if it isn't. Interval partitioning shows as Range, and composite partitioning shows its top-level method. | 
| amazon.rds::RdsTable.partitioning.columns | The columns the partitioning is based on | 
| amazon.rds::RdsTable.partitioning.partitionCount | How many partitions it has | 
| amazon.rds::RdsTable.rowSecurity | Whether a Virtual Private Database policy restricts which rows are visible | 
| amazon.rds::RdsTable.rowSecurityMechanism | OracleVpd, the Oracle Virtual Private Database feature | 
| amazon.rds::RdsTable.rowSecurityPolicyNames | The names of the policies | 
| amazon.rds::RdsTable.rowSecurityForcedForOwner | Disabled. Oracle has no equivalent setting. | 
| amazon.rds::RdsConstraints.primaryKeyColumns | The columns that make up the primary key | 
| amazon.rds::RdsConstraints.hasPrimaryKey | Whether the table has a primary key | 
| amazon.rds::RdsConstraints.unique[].name, .columns | Each unique constraint and the columns it covers | 
| amazon.rds::RdsConstraints.checks[].name | The name of each check constraint. A NOT NULL check that Oracle added shows up as the column's nullability instead. | 
| amazon.rds::RdsConstraints.checks[].expressionHash | A fingerprint of the constraint's text, so you can tell two constraints apart without seeing the expression | 
| amazon.rds::RdsConstraints.checks[].enforced | Whether the constraint is enabled and validated | 
| amazon.rds::RdsConstraints.foreignKeys[].name, .columns | Each foreign key and the columns it uses | 
| amazon.rds::RdsConstraints.foreignKeys[].referencedTableArn, .referencedColumns | The table and columns it points to | 
| amazon.rds::RdsConstraints.foreignKeys[].enforced | Whether the foreign key is enabled | 
| amazon.rds::RdsConstraints.hasForeignKeys | Whether the table has any foreign keys | 
| amazon.rds::RdsConstraints.hasUnenforced | Whether any foreign key is disabled | 
| amazon.rds::RdsIndexing.indexes[].name | The name of each index | 
| amazon.rds::RdsIndexing.indexes[].accessMethod | The kind of index: btree, bitmap, function\_based, iot\_top, or another Oracle type such as domain | 
| amazon.rds::RdsIndexing.indexes[].columns[].name | The columns the index covers. A function-based index has none. | 
| amazon.rds::RdsIndexing.indexes[].unique | Whether the index enforces uniqueness | 
| amazon.rds::RdsIndexing.indexes[].usable | Whether the index is usable | 
| amazon.rds::RdsIndexing.indexes[].hidden | Always No | 
| amazon.rds::RdsIndexing.hasHiddenIndex | Always No | 
| amazon.rds::RdsIndexing.hasVectorIndex | No. No Oracle index type counts as a vector index. | 
| columns | One entry for each column. See [Schema metadata fields for a column](#RDS.GlueDataCatalog.FieldReference.Column). | 

A partition has the `tableRole` value `Partition` and a row count band of its own. Its columns, indexes, and constraints are on the parent table.

**View** – one entry for each view.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsDerivedRelation.securityContext | Whose permissions apply when someone queries the view: the caller's (Invoker, from BEQUEATH CURRENT\_USER) or the view owner's (Definer) | 
| columns | One entry for each column of the view | 

**Materialized view** – one entry for each materialized view.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsDerivedRelation.securityContext | Definer | 
| amazon.rds::RdsMaterializedView.populated | Whether it holds data yet | 
| amazon.rds::RdsMaterializedView.staleness | Whether the data is current: Fresh, Stale, Unusable, or Unknown | 
| amazon.rds::RdsIndexing | Its indexes, in the same fields as a table | 
| columns | One entry for each column of the materialized view | 

**External table** – one entry for each external table.


| Field | What it contains | 
| --- | --- | 
| amazon.rds::RdsForeignTable.mechanism | Which access driver it uses: OracleLoader or OracleDatapump | 
| columns | One entry for each column of the external table | 

## Schema metadata fields for a column
<a name="RDS.GlueDataCatalog.FieldReference.Column"></a>

Tables, views, materialized views, and external tables carry one `columns` entry for each column, in ordinal order. Each entry has the column name as its ID, the comment on the column as its description, and the following fields.


| Field | What it contains | 
| --- | --- | 
| type | The column's data type, such as VARCHAR2(50 CHAR), NUMBER(12,2), TIMESTAMP(6), or RAW(16) | 
| baseType | The type without its size or precision, such as varchar2. Use it to group columns by type. | 
| ordinal | The column's position in the table. An invisible column has none. | 
| nullable | Whether the column accepts nulls | 
| keyRoles | The column's part in any key: PrimaryKey, PartOfPrimaryKey, ForeignKey, Unique, PartOfUnique, or None | 
| autoGenerated | Where values come from when you don't supply one: Identity, Serial, Computed, Default, or None | 
| collation | The sort order, if this column overrides the database default | 
| foreignKeyTargetArn | The table this column points to, if it is a foreign key | 
| foreignKeyEnforced | Whether the foreign key is enabled | 
| derivedExpressionHash | A fingerprint of the expression that generates a virtual column's values | 

The precision and scale fields are available for other engines. RDS for Oracle reports the precision and scale of a `NUMBER` column in `type` instead.

For the source of each value, and for the metadata that Amazon RDS collects but that is not available in the Data Catalog, see "Aurora and Amazon RDS asset types" in the [AWS Glue Data Catalog User Guide](https://docs.aws.amazon.com/glue/latest/dg/start-data-catalog.html).