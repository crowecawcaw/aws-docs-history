

# Troubleshooting

The following table lists symptoms, their causes, and steps to resolve or investigate them.



| Symptom | Cause | Steps | 
| --- | --- | --- | 
| Repository name is not known | The repository was not registered, or registration failed. | Run CREATE EXTENSION REPOSITORY aws.amazon.com; and resolve any error before continuing to INSTALL. Check HTTPS access to the repository and download hosts in [Install the extension](connect-with-duckdb-extension-download-and-install.md). | 
| The Athena extension is not installed for this client version | The active client uses a different extension installation from an earlier DuckDB version. | Run INSTALL athena FROM aws.amazon.com; using the active client version, then load it from that repository. | 
| Installation fails for the requested version or platform | The download failed or a compatible build is unavailable. | Check the version, platform, and network prerequisites in [Install the extension](connect-with-duckdb-extension-download-and-install.md). Resolve repository and network errors before retrying installation. | 
| Loading fails with a missing GLIBC version | The Linux runtime is older than the binary requires. | Use a supported Linux platform with glibc 2.34 or later. Amazon Linux 2 does not meet this requirement. | 
| Repository already exists | The repository is already registered in this installation. | Skip CREATE EXTENSION REPOSITORY, then continue with INSTALL and LOAD from the installation procedure. | 
| A version 3 workgroup enforces its configuration | The extension cannot select DuckDB for that workgroup. | Attach a workgroup configured for DuckDB. See [Step 1: Create a DuckDB workgroup](duckdb-getting-started-console.md#athena-duckdb-getting-started-console-create-workgroup). | 
| INVALID\_ENGINE\_VERSION | The submitted engine selection was rejected. For an engine version 3 workgroup without enforced configuration, leaving EngineVersion and athena\_engine\_version unset makes the extension name DuckDB on its submissions. | Use a workgroup running DuckDB. Omit EngineVersion from ATTACH and leave athena\_engine\_version unset. Follow [Install the extension](connect-with-duckdb-extension-download-and-install.md) to connect without pinning. | 
| Slow catalog-wide table listing | A listing reads every database. The default cache scope repeats these reads each transaction. | Choose the database you need, then filter the listing to it. Use the query in [Run queries with the extension](connect-with-duckdb-extension-query.md). | 
| A query runs locally | Joins across attached catalogs or with local data run locally. Whole-statement pushdown can also be disabled. | Inspect EXPLAIN, then check the extension log. Review [Understand where a query runs](connect-with-duckdb-extension-query.md#connect-with-duckdb-extension-pushdown) and the pushdown settings. | 

## Attach and authenticate
<a name="connect-with-duckdb-extension-troubleshooting-attach"></a>



| What you see | What to do | 
| --- | --- | 
| Workgroup has no query result location | Configure an S3 result location or managed query results on the workgroup, or attach another workgroup. The extension takes the result location from the workgroup. | 
| Region or WorkGroup option disagrees with the path | Remove the duplicate option or make it match the path. Workgroup names are case sensitive. | 
| A profile or access-key option is refused | Create a secret and name it with Secret. See [Credentials and required permissions](connect-with-duckdb-extension-authentication.md). | 
| No signing secret is available | Create an aws credential-chain secret in the current session, then attach with its name. | 
| The named secret is not visible, or more than one secret could sign | Inspect duckdb\_secrets() and name the intended secret with Secret. A secret created IN connection in another connection is not visible here. | 
| An invalid security token is reported | Recreate the secret with credentials accepted by the service. The error identifies the secret that signed the request. See [Expired or invalid credentials](#connect-with-duckdb-extension-troubleshooting-expired-credentials). | 
| EncryptionOption is refused for managed query results | Configure encryption on the workgroup and remove EncryptionOption and KmsKey from ATTACH. | 
| EncryptionOption is refused because the workgroup enforces its configuration | Configure encryption on the workgroup and remove EncryptionOption and KmsKey from ATTACH, including for S3 result files. | 
| KmsKey and EncryptionOption do not match | SSE\_KMS requires KmsKey; SSE\_S3 takes no key. CSE\_KMS is refused. | 
| An endpoint override is refused | Use HTTPS and an Athena endpoint for the attached Region, such as its public, FIPS, or VPC endpoint. Reset athena\_endpoint to use the default public endpoint. | 

## Run statements
<a name="connect-with-duckdb-extension-troubleshooting-statements"></a>



| What you see | What to do | 
| --- | --- | 
| A direct catalog write inside an explicit transaction is refused | Finish the local transaction first, then run the direct write under autocommit. Passthrough writes through athena\_execute or athena\_query can run inside local transactions. A local ROLLBACK cannot undo a remote Athena write. | 
| INSERT or CTAS reads local data or another attached catalog | Keep every source table in the catalog being written, or stage the data at the source. A write is submitted to Athena as one statement. | 
| INSERT with a RETURNING clause is refused | Run the write without RETURNING and read the rows back with SELECT. | 
| CREATE TABLE cannot resolve a remote database and targets main | Name the database explicitly, for example sales.retail.orders, or select it with Database on ATTACH or USE. Omitting the database is valid when the default or search path resolves it. | 
| A statement is refused on a READ\_ONLY catalog | Use a read statement or attach without READ\_ONLY when you intend to write. | 
| A direct table reference with a nested schema path fails | Use alias.database.table. Select a different remote catalog with the Catalog ATTACH option instead of adding another namespace level. For S3 Tables, quote the compound schema name as shown in [Connect to Athena with ATTACH](connect-with-duckdb-extension-attach.md). | 
| athena\_query is given an empty statement or a non-Athena catalog | Pass one recognized statement and the alias of an attached Athena catalog. | 
| An engine mismatch is reported after a statement runs | Inspect the query status and remote changes before retrying a write or DDL. The error does not mean that the statement had no effect. Attach a workgroup configured for DuckDB for subsequent work. | 
| A query remains local | Read the pushdown-declined log message. Check whether the query combines attached catalogs or local data, and review [Query pushdown](connect-with-duckdb-extension-settings.md#connect-with-duckdb-extension-settings-pushdown). | 

## Investigate with logs
<a name="connect-with-duckdb-extension-troubleshooting-logging"></a>

Enable extension logging, reproduce the query, and inspect warning rows for the execution ID and the reason a query failed or was cancelled. The following commands use `athena_query` to reproduce a missing-table error; replace the database and missing-table name.

```sql
CALL enable_logging('athena', storage := 'memory');
FROM athena_query('ath', 'SELECT * FROM {{my_database}}.{{missing_table}}');
SELECT message FROM duckdb_logs WHERE log_level = 'WARNING';
```

To investigate where a query ran, inspect the engine, pushed SQL, and pushdown-declined messages. Run your query after enabling logging.

```sql
SELECT message FROM duckdb_logs WHERE message LIKE '%ran on%';
SELECT message FROM duckdb_logs WHERE message LIKE '%streamed%' OR message LIKE '%as csv%';
SELECT message FROM duckdb_logs WHERE message LIKE '%declined%';
```

The `athena.transport` log records transport statistics. To inspect it, enable the log, run a query, and read rows of that type.

```sql
CALL enable_logging('athena.transport', storage := 'memory');
SELECT count(*) FROM ath.{{my_database}}.{{my_table}};
SELECT message FROM duckdb_logs WHERE type = 'athena.transport';
```

To inspect Athena and Glue requests in the HTTP log, set `athena_log_http` and enable the `HTTP` log. Result stream reads are excluded from this setting.

```sql
SET athena_log_http = true;
CALL enable_logging('HTTP', storage := 'memory');
SELECT count(*) FROM ath.{{my_database}}.{{my_table}};
SELECT message FROM duckdb_logs WHERE type = 'HTTP';
RESET athena_log_http;
CALL truncate_duckdb_logs();
CALL disable_logging();
```

## Resolve attachment and TLS configuration errors
<a name="connect-with-duckdb-extension-troubleshooting-configuration"></a>

Use the following checks for rejected attachment options and signed-request configuration.



| Symptom | Cause | Action | 
| --- | --- | --- | 
| A data catalog ARN is refused | The supported ARN resource form names a workgroup. | Use the service ARN with the Catalog option, or an athena:// path. | 
| ProfileName or access-key ATTACH options are refused | The extension signs with DuckDB secrets. | Create a credential-chain secret with PROFILE and select it with Secret. | 
| The requested Region disagrees with the path | The path and Region option name different Regions. | Remove the redundant option or make the Region values agree. | 
| Signed requests are refused because TLS verification is off | The active HTTP configuration disables verification. | Restore certificate verification in the active HTTP configuration. | 
| A signed request refuses a client-selected proxy | A SQL HTTP setting or secret selected a proxy that differs from the operator-configured route. | Reset the SQL http\_proxy setting or recreate the HTTP secret without that proxy override. If a proxy is required, have the host operator configure the route before starting DuckDB. Keep certificate verification enabled. | 
| An athena\_ setting is unrecognized before ATTACH | The setting is registered when the extension loads. | Run LOAD athena FROM aws.amazon.com before SET. | 

## Expired or invalid credentials
<a name="connect-with-duckdb-extension-troubleshooting-expired-credentials"></a>

A request can fail with `ExpiredToken`, `InvalidToken`, or `UnrecognizedClientException` when its signing credentials are expired or invalid. Check the error's signing-secret name and confirm that the underlying credential source is usable.

Use a credential-chain secret with `REFRESH 'auto'` for temporary credentials. The `aws` provider can renew expired default credentials during lookup. If the underlying credential source requires a new sign-in, renew it first, then replace the attachment with a named refreshable secret. For credential-chain refresh configuration, see [Auto-refresh](https://duckdb.org/docs/2.0/core_extensions/aws#auto-refresh) on the DuckDB website.

If an IAM Identity Center sign-in session has expired, renew it for the configured profile before recreating the secret. For example, run the following command with your profile name. For other credential sources, renew credentials through that source first.

```bash
aws sso login --profile {{my-profile}}
```

After renewing the profile, recreate its secret and replace the attachment. This example uses an IAM Identity Center profile with `CHAIN 'sso'`. For a different profile type, use the corresponding example in [Use a named profile](connect-with-duckdb-extension-authentication.md#connect-with-duckdb-extension-authentication-profile).

```sql
CREATE OR REPLACE SECRET profile_creds
    (TYPE aws, PROVIDER credential_chain, PROFILE '{{my-profile}}',
     CHAIN 'sso', REFRESH 'auto');
ATTACH OR REPLACE 'athena://{{us-west-2}}/{{my-duckdb-workgroup}}' AS ath
    (TYPE athena, Secret 'profile_creds');
```