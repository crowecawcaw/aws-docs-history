

# Lineage system table schema reference

The `aws-catalog.lineage.events` table is an Apache Iceberg table with one row for each OpenLineage event, partitioned by `day(event_time)`. Columns that don't apply to an event are null. `event_time`, `event_format_enum`, `event_subject_id`, `ingestion_time`, `schema_version`, `producer`, and `event_payload_json` are always set.

## Event
<a name="catalog-lineage-system-table-schema-event"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| event\_time | timestamptz | When the producer created the event. Partition column | 
| event\_type\_enum | string | The run event type: START, RUNNING, COMPLETE, ABORT, FAIL, or OTHER. Null for dataset events | 
| event\_format\_enum | string | OPENLINEAGE\_RUN\_EVENT or OPENLINEAGE\_DATASET\_EVENT | 
| event\_subject\_id | string | The subject of the event: the run ID for run events, or the dataset ID for dataset events | 
| ingestion\_time | timestamptz | When the event was written to the table | 
| schema\_version | string | The version of this table schema, currently v1 | 
| producer | string | The producer URI from the event | 

## Run and job
<a name="catalog-lineage-system-table-schema-run-job"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| run\_id | string | The OpenLineage run ID | 
| job\_id | string | The job identifier | 
| parent\_run\_id | string | The immediate parent run | 
| parent\_job\_id | string | The immediate parent job | 
| root\_run\_id | string | The top-level run, for example an Airflow DAG run | 
| root\_job\_id | string | The top-level job | 

## Datasets
<a name="catalog-lineage-system-table-schema-datasets"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| input\_dataset\_ids | list<string> | Datasets read. The Glue table ARN when the event identifies the Data Catalog table; otherwise the dataset's namespace and name | 
| input\_columns\_accessed | map<string, list<string>> | Columns read, keyed by dataset ID | 
| output\_dataset\_ids | list<string> | Datasets written | 
| output\_columns\_accessed | map<string, list<string>> | Output columns with column-level lineage, keyed by dataset ID | 

## Identity
<a name="catalog-lineage-system-table-schema-identity"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| execution\_role | string | The IAM role or principal that ran the workload | 
| submitted\_by | string | The principal that started the workload | 
| on\_behalf\_of | string | The identity the work ran for | 
| on\_behalf\_of\_type | string | As reported by the engine, for example IDENTITY\_CENTER\_USER, IAM\_FEDERATION, WORKLOAD\_IDENTITY, or NONE | 

## Query
<a name="catalog-lineage-system-table-schema-query"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| query\_text | string | The SQL statement, for SQL workloads | 
| statement\_type | string | As reported by the engine, for example SELECT, INSERT, MERGE, UPDATE, DELETE, CREATE\_TABLE\_AS\_SELECT, REPLACE\_TABLE, CREATE\_TABLE, CREATE\_VIEW, CREATE\_DATABASE, DROP, CACHE, or OTHER (ALTER, TRUNCATE, and SHOW are reported as OTHER) | 

## Metrics
<a name="catalog-lineage-system-table-schema-metrics"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| metrics | map<string, double> | Run metrics. rowsRead, bytesRead, rowsWritten, and bytesWritten are totals over the run's datasets; other keys are copied as the engine sends them, for example totalExecutorRunTimeMs | 
| error\_message | string | Failure details for FAIL and ABORT events | 

## AWS run context
<a name="catalog-lineage-system-table-schema-aws-context"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| account\_id | string | The account of the workload when the event reports it; otherwise the account that posted the event | 
| region\_name | string | The Region of the workload when the event reports it; otherwise the Region the event was posted to | 
| platform | string | As reported by the engine, for example GLUE\_ETL, EMR\_SERVERLESS, EMR\_ON\_EC2, EMR\_ON\_EKS, EMR\_MANAGED\_COMPUTE, or OTHER | 
| platform\_resource\_id | string | The cluster ID, application ID, virtual cluster ID, job name, or workgroup | 
| platform\_run\_id | string | The step ID, job run ID, query execution ID, or session ID | 

## Other
<a name="catalog-lineage-system-table-schema-other"></a>


| Column | Type | Description | 
| --- | --- | --- | 
| tags | map<string, string> | Engine session context, such as sessionUUID, and the OpenLineage tags you set. Run events hold run and job tags as run.<key> and job.<key>. Dataset events hold dataset tags as dataset.<key> and column tags as column.<column>.<key> | 
| event\_payload\_json | string | The full OpenLineage event. Use JSON functions to read facets that don't have their own column | 