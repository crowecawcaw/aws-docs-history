

# Release notes

## 4.1.0
<a name="jdbc-v4-driver-release-4-1-0"></a>

Released 2026-12-16

### Improvements
<a name="jdbc-v4-driver-release-4-1-0-improvements"></a>
+ **Faster table listing** – The `getTables` method now requests only table names and types from Athena.
+ **AWS Glue sub-catalog metadata** – The driver now reads the metadata of an AWS Glue sub-catalog, such as an Amazon S3 Tables catalog, through AWS Glue when Athena denies access.
+ **Log file rotation** – Added the `MaxFileSize` and `MaxFileCount` connection parameters. For more information, see [Log rotation](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-logging-parameters-log-rotation).
+ **Credential caching for AD FS, Okta, and Ping** – Added `EnableTokenCaching` support to the AD FS, Okta, and Ping authentication plugins. For more information, see [Enable token caching (AD FS)](jdbc-v4-driver-adfs-credentials.md#jdbc-v4-driver-adfs-credentials-enable-token-caching), [Enable token caching (Okta)](jdbc-v4-driver-okta-credentials.md#jdbc-v4-driver-okta-enable-token-caching), and [Enable token caching (Ping)](jdbc-v4-driver-ping-credentials.md#jdbc-v4-driver-ping-enable-token-caching).
+ **SageMaker sign-in endpoint** – The `DataZoneIdc` credentials provider now exchanges the sign-in token at the SageMaker sign-in endpoint. For more information, see [DataZone Identity Center authentication](jdbc-v4-driver-datazone-idc.md).

### Fixes
<a name="jdbc-v4-driver-release-4-1-0-fixes"></a>
+ **Connections when Apache Arrow cannot load** – Fixed an issue where the driver failed to connect when Apache Arrow could not load.
+ **SAML assertion logging** – The driver no longer writes the SAML assertion to the driver log.
+ **File logging** – A failure to write to the driver log file no longer interrupts driver operations.
+ **Numeric type precision** – Fixed an issue where `getTypeInfo` and `getColumns` reported the wrong precision for the `float` and `real` types.
+ **Metadata across catalogs** – Fixed an issue where `getSchemas`, `getTables`, and `getColumns` across all catalogs failed when Athena denied access to one catalog.
+ **Query timeout** – Fixed an issue where a query timeout that expired before the driver received the first query status caused a `NullPointerException`.
+ **WorkGroup with SageMaker connections** – Fixed an issue where the SageMaker credentials providers matched `WorkGroup` against the name of the project's Athena connection instead of the connection's workgroup. For more information, see [DataZone Identity Center authentication](jdbc-v4-driver-datazone-idc.md) and [DataZone IAM authentication](jdbc-v4-driver-datazone-iamcp.md).
+ **DataZoneIdc credentials** – Fixed an issue where the first query after a browser sign-in with the `DataZoneIdc` credentials provider could fail.
+ **Browser sign-in after a timeout** – Fixed an issue where a new browser sign-in on the same callback port failed after an earlier sign-in timed out.

## 4.0.0
<a name="jdbc-v4-driver-release-4-0-0"></a>

Version `4.0.0` adds DuckDB support while retaining the engine version 3 dialect. The driver reads the workgroup effective engine and result storage during connection validation.

New functionality includes `EngineVersion`, Arrow `GetQueryResultStream` retrieval for managed DuckDB results, DuckDB-aware SQL escapes and literal rendering, and the extended type mappings described in the data types guide.

The Arrow path supports binary and geometry values, large integers, nested values, dictionary-encoded results, and no-result write counts. Closing the connection closes its tracked result sets and attempts to release their result resources.

For configuration incompatibilities and migration checks, see [Migrate from JDBC 3.x](jdbc-v4-driver-migrating.md).