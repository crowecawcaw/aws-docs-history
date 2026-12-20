

# Advanced options

## Fetch size
<a name="odbc-v2-driver-advanced-options-fetch-size"></a>

The maximum number of results (rows) to return in this request. For parameter information, see [GetQuery MaxResults](https://docs.aws.amazon.com/athena/latest/APIReference/API_GetQueryResults.html#athena-GetQueryResults-request-MaxResults). For the streaming API, the maximum value is 10000000.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| RowsToFetchPerBlock | Optional | `1000` for non-streaming<br />`20000` for streaming | RowsToFetchPerBlock=20000; | 

## Result fetcher
<a name="odbc-v2-driver-advanced-options-result-fetcher"></a>

The default result fetcher downloads query results directly from Amazon S3 without going through the Athena API operations. When it detects situations where direct S3 download is not possible, it automatically falls back to using the `GetQueryResultsStream` API operation. For example, this happens when query results are encrypted with the `CSE_KMS` option. 

Using the `auto` fetcher is recommended in most situations. However, if your IAM policies, or S3 bucket policies use the `s3:CalledVia` condition to limit access to S3 objects to requests from Athena, the auto fetcher first attempts to download the results from S3 and then falls back to using the `GetQueryResultsStream`. In this situation, you might want to set the `ResultFetcher` to `GetQueryResultsStream` to avoid an extra API call.

**Note**  
The driver still recognizes the Enable streaming API (`UseResultsetStreaming=1;`) and Enable S3 fetcher (`EnableS3Fetcher=1;`) parameters. However, we encourage you to use `ResultFetcher` parameter for better experience.



| **Connection string name** | **Parameter type** | **Default value** | **Possible values** | **Connection string example** | 
| --- | --- | --- | --- | --- | 
| ResultFetcher | Optional | auto | auto, S3, GetQueryResults, GetQueryResultsStream | ResultFetcher=auto | 

## Enable result reuse
<a name="odbc-v2-driver-advanced-options-enable-result-reuse"></a>

Specifies if previous query results can be reused when the query is run. For parameter information, see ResultReuseByAgeConfiguration.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| EnableResultReuse | Optional | 0 | EnableResultReuse=1; | 

## Result reuse maximum age
<a name="odbc-v2-driver-advanced-options-result-reuse-max-age"></a>

Specifies, in minutes, the maximum age of a previous query result that Athena should consider for reuse. For parameter information, see [ResultReuseByAgeConfiguration](https://docs.aws.amazon.com/athena/latest/APIReference/API_ResultReuseByAgeConfiguration.html).



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| ReusedResultMaxAgeInMinutes | Optional | 60 | ReusedResultMaxAgeInMinutes=90; | 

## Use multiple S3 threads
<a name="odbc-v2-driver-advanced-options-use-multiple-s3-threads"></a>

Fetches data from Amazon S3 using multiple threads. When this option is enabled, the result file stored in the Amazon S3 bucket is fetched in parallel using multiple threads.

Enable this option only if you have good network bandwidth. For example, in our measurements on an EC2 [c5.2xlarge](https://aws.amazon.com/ec2/instance-types/c5/) instance, a single-threaded S3 client reached 1 Gbps, while multiple-threaded S3 clients reached 4 Gbps of network throughput.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| UseMultipleS3Threads | Optional | 0 | UseMultipleS3Threads=1; | 

## Use single catalog and schema
<a name="odbc-v2-driver-advanced-options-use-single-catalog-and-schema"></a>

By default, the ODBC driver queries Athena to get the list of available catalogs and schemas. This option forces the driver to use the catalog and schema specified by the ODBC Data Source Administrator configuration dialog box or connection parameters. When this option is set to `1`, catalog functions such as `SQLTables` and `SQLColumns` return only the configured `Catalog` and `Schema`, and the driver does not call Athena or AWS Glue to list them.

Set this parameter to `0` or `1`. Any other value causes the connection to fail. An empty value in a DSN is treated as `0`.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| UseSingleCatalogAndSchema | Optional | 0 | UseSingleCatalogAndSchema=1; | 

## Use query to list tables
<a name="odbc-v2-driver-advanced-options-use-query-to-list-tables"></a>

For `LAMBDA` catalog types, enables the ODBC driver to submit a [SHOW TABLES](show-tables.md) query to get a list of available tables. This setting is the default. If this parameter is set to 0, the ODBC driver uses the Athena [ListTableMetadata](https://docs.aws.amazon.com/athena/latest/APIReference/API_ListTableMetadata.html) API to get a list of available tables. Note that, for `LAMBDA` catalog types, using `ListTableMetadata` leads to performance regression. 



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| UseQueryToListTables | Optional | 1 | UseQueryToListTables=1; | 

## Use WCHAR for string types
<a name="odbc-v2-driver-advanced-options-use-wchar-for-string-types"></a>

By default, the ODBC driver uses `SQL_CHAR` and `SQL_VARCHAR` for Athena the string data types `char`, `varchar`, `string`, `array`, `map<>`, `struct<>`, and `row`. Setting this parameter to `1` forces the driver to use `SQL_WCHAR` and `SQL_WVARCHAR` for string data types. Wide character and wide variable character types are used to ensure that characters from different languages can be stored and retrieved correctly. When this parameter is set to `1`, catalog result sets also describe their text columns as `SQL_WVARCHAR`, and `SQLColumns` reports wide types and four bytes per character in `BUFFER_LENGTH` and `CHAR_OCTET_LENGTH` for string columns. When this parameter is `1`, the octet length of `time with time zone` and `timestamp with time zone` result columns is 108 and 260. When it is `0`, the octet length is 27 and 65, the same as the column size.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| UseWCharForStringTypes | Optional | 0 | UseWCharForStringTypes=1; | 

## Query external catalogs
<a name="odbc-v2-driver-query-advanced-options-external-catalogs"></a>

Specifies if the driver needs to query external catalogs from Athena. For more information, see [Migrate to the ODBC 2.x driver](odbc-v2-driver-migrating.md).



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| QueryExternalCatalogs | Optional | 0 | QueryExternalCatalogs=1; | 

## Verify SSL
<a name="odbc-v2-driver-advanced-options-verify-ssl"></a>

Controls whether to verify SSL certificates when you use the AWS SDK. This value is passed to `ClientConfiguration.verifySSL` parameter. For more information, see [AWS Client configuration](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/client-config.html) in the *AWS SDK for C\+\+ Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| VerifySSL | Optional | 1 | VerifySSL=0; | 

## S3 result block size
<a name="odbc-v2-driver-advanced-options-s3-result-block-size"></a>

Specifies, in bytes, the size of the block to download for a single Amazon S3 [GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html) API request. The default value is 67108864 (64 MB). The minimum and maximum values allowed are 10485760 (10 MB) and 2146435072 (about 2 GB). 



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| S3ResultBlockSize | Optional | 67108864 | S3ResultBlockSize=268435456; | 

## String column length
<a name="odbc-v2-driver-advanced-options-string-column-length"></a>

Specifies the column length for columns with the `string` data type. Because Athena uses the [Apache Hive string data type](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Types#LanguageManualTypes-StringsstringStrings), which does not have defined precision, the default length reported by Athena is 2147483647 (`INT_MAX`). Because BI tools usually pre-allocate memory for columns, this can lead to high memory consumption. To avoid this, the Athena ODBC driver limits the reported precision for columns of the `string` data type and exposes the `StringColumnLength` connection parameter so that the default value can be changed.



| Connection string name | Parameter type | Default value | Connection string example | 
| --- | --- | --- | --- | 
| StringColumnLength | Optional | 255 | StringColumnLength=65535; | 

## Complex type column length
<a name="odbc-v2-driver-advanced-options-complex-type-column-length"></a>

Specifies the column length for columns with complex data types like `map`, `struct`, and `array`. Like [StringColumnLength](#odbc-v2-driver-advanced-options-string-column-length), Athena reports 0 precision for columns with complex data types. The Athena ODBC driver sets the default precision for columns with complex data types and exposes the `ComplexTypeColumnLength` connection parameter so that the default value can be changed.



| Connection string name | Parameter type | Default value | Connection string example | 
| --- | --- | --- | --- | 
| ComplexTypeColumnLength | Optional | 65535 | ComplexTypeColumnLength=123456; | 

## Binary column length
<a name="odbc-v2-driver-advanced-options-binary-column-length"></a>

Specifies the column length for columns with the `varbinary` data type. The driver reports this value as the column size, buffer length, and precision of `varbinary` columns and as the `COLUMN_SIZE` of the `SQL_VARBINARY` type in `SQLGetTypeInfo`. The display size is twice this value. In Windows, you can also set this value in the **Binary Column Length** field of the **Advanced options** dialog box.



| Connection string name | Parameter type | Default value | Connection string example | 
| --- | --- | --- | --- | 
| BinaryColumnLength | Optional | 32767 | BinaryColumnLength=65535; | 

## Trusted CA certificate
<a name="odbc-v2-driver-advanced-options-trusted-ca-certificate"></a>

Use the following operating-system guidance to configure certificate verification with the `TrustedCerts` parameter. For more information, see [Encryption in transit](encryption-in-transit.md).


**TrustedCerts behavior by operating system**  

| Operating system | Default behavior | Private CA configuration | 
| --- | --- | --- | 
| Windows | The driver uses the operating system trust store for certificate verification. The Windows WinHTTP client does not use the path in the TrustedCerts parameter. Starting with driver version 2.7.0.0, a connection that sets TrustedCerts fails with HY000 when the driver would verify a certificate with it: when VerifySSL is on, when identity-provider certificate verification is on (SSL\_Insecure is not 1), and always for ADFS Windows Integrated Authentication. | Import the private CA certificate into the Windows certificate store so that WinHTTP trusts it, and remove TrustedCerts from the connection settings. | 
| Linux | If you do not set this parameter, the driver checks the CURL\_CA\_BUNDLE and SSL\_CERT\_FILE environment variables. It then checks a set of well-known system paths. The driver caches the resolved CA path for the lifetime of the process. Restart the application after changing either environment variable. | Set TrustedCerts or one of the environment variables to the path of your CA bundle. The parameter takes precedence over the environment variables and system paths. | 
| macOS | If you do not set this parameter, certificate verification uses the system curl library's default trust store. | Set TrustedCerts to the path of your trust store file. | 



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| TrustedCerts | Optional | Not set. Certificate verification follows the platform behavior in [TrustedCerts behavior by operating system](#odbc-v2-driver-advanced-options-trusted-ca-platform-behavior). | TrustedCerts=/etc/ssl/certs/cacert.pem; | 

## User-Agent privacy mode
<a name="odbc-v2-driver-advanced-options-user-agent-privacy-mode"></a>

Use this parameter to control whether the driver includes runtime environment metadata in the `User-Agent` header that it sends to identity provider requests. By default, the driver includes this metadata. Set this parameter to `1` to omit operating system, architecture, and execution environment metadata from identity provider requests. The header continues to include the driver identifier in the form `lib/AmazonAthenaODBC#<version>`. Only the literal value `1` enables privacy mode.

This parameter applies to identity provider requests only. Requests to AWS services, including Athena, AWS Glue, and Amazon S3, always include the full `User-Agent` header, regardless of this setting. Windows Integrated Authentication continues to use a browser `User-Agent`.

Use this parameter if a legacy identity provider policy cannot accept runtime environment metadata in the `User-Agent` header.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| UserAgentPrivacyMode | Optional | 0 | UserAgentPrivacyMode=1; | 

## Min poll period
<a name="odbc-v2-driver-advanced-options-min-poll-period"></a>

Specifies the minimum value in milliseconds to wait before polling Athena for query execution status.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| MinQueryExecutionPollingInterval | Optional | 100 | MinQueryExecutionPollingInterval=200; | 

## Max poll period
<a name="odbc-v2-driver-advanced-options-max-poll-period"></a>

Specifies the maximum value in milliseconds to wait before polling Athena for the query execution status. Starting with driver version 2.7.0.0, the default is 5000. Earlier versions use 60000.

Earlier drivers saved 60000 into every DSN. When the driver reads the value 60000 from a DSN, it treats the value as not set and uses the default. To keep 60000, set `MaxQueryExecutionPollingInterval=60000` in the connection string.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| MaxQueryExecutionPollingInterval | Optional | 5000 | MaxQueryExecutionPollingInterval=1000; | 

## Poll multiplier
<a name="odbc-v2-driver-advanced-options-poll-multiplier"></a>

Specifies the factor for increasing the poll period. Polling begins with the value of min poll period and grows by this factor with each poll until it reaches the value of max poll period. Starting with driver version 2.7.0.0, the default is 1.25 and the value can be any number of 1 or more, including decimals such as 1.5. Earlier versions use a default of 2.

If the value is not a number or is below 1, the driver uses 1.25 and writes a warning to the log. The connection then returns `SQL_SUCCESS_WITH_INFO` with SQLSTATE `01000`.

Earlier drivers saved 2 into every DSN. When the driver reads the value 2 from a DSN, it treats the value as not set and uses the default. To keep 2, set `QueryExecutionPollingIntervalMultiplier=2` in the connection string.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| QueryExecutionPollingIntervalMultiplier | Optional | 1.25 | QueryExecutionPollingIntervalMultiplier=1.5; | 

## Max poll duration
<a name="odbc-v2-driver-advanced-options-max-poll-duration"></a>

Specifies the maximum value in milliseconds that a driver can poll Athena for query execution status.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| MaxPollDuration | Optional | 1800000 | MaxPollDuration=1800000; | 

## Connection timeout
<a name="odbc-v2-driver-advanced-options-connection-timeout"></a>

The amount of time (in milliseconds) that the HTTP connection waits to establish a connection. This value is set for `ClientConfiguration.connectTimeoutMs` Athena client. If not specified, the curl default value is used. For information about connection parameters, see [Client Configuration](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/section-client-configuration.html) in the *AWS SDK for Java Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| ConnectionTimeout | Optional | 0 | ConnectionTimeout=2000; | 

## Request timeout
<a name="odbc-v2-driver-advanced-options-request-timeout"></a>

Specifies the socket read timeout for HTTP clients. This value is set for the `ClientConfiguration.requestTimeoutMs` parameter of the Athena client. For parameter information, see [Client Configuration](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/section-client-configuration.html) in the *AWS SDK for Java Developer Guide*.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| RequestTimeout | Optional | 10000 | RequestTimeout=30000; | 

## Enable connection caching
<a name="odbc-v2-driver-advanced-options-enable-connection-caching"></a>

Use this parameter to cache the result of the `GetWorkGroup` call that the driver makes when you connect. When you set `EnableConnectionCaching=1`, the driver reuses the result for five minutes per driver process instead of calling Athena on every connection. The driver keeps one cache entry for each combination of AWS Region, workgroup, Athena endpoint override, and your credential identity. For the `SageMakerIam` and `SageMakerBrowserIdc` plugins, the cache entry is keyed by the Region, workgroup, endpoint overrides, SageMaker domain, project, and domain Region instead of your credential identity. The driver also caches the SageMaker connection lookup for five minutes.

If you connect within five minutes of a successful connection with the same key, the driver skips the `GetWorkGroup` call. A revoked permission or a changed workgroup engine version is reported at your first query, or at the next connection after the cache expires. Only the literal value `1` enables caching. A missing or empty value, `0`, or any other value leaves caching disabled, and the driver performs a live check on every connection.

The Windows ODBC Data Source Administrator dialog box has no field for this parameter. Its **Test** button always performs a live check, and saving a DSN from that dialog box removes the parameter. Set this parameter in your connection string or directly in your DSN.



| **Connection string name** | **Parameter type** | **Default value** | **Connection string example** | 
| --- | --- | --- | --- | 
| EnableConnectionCaching | Optional | 0 | EnableConnectionCaching=1; | 