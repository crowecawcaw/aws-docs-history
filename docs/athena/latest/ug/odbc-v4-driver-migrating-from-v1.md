

# Migrate from ODBC 1.x

This topic lists the breaking changes when you migrate from the Athena ODBC 1.x driver to the ODBC 4.x driver.

The following comparisons use the ODBC 1.3.7.10001 release as the prior-version baseline and the ODBC 4.1.0.0 release as the current version. A row that names an operating system applies to that operating system only. The other rows apply to Windows, Linux, and macOS.

## Migration steps
<a name="odbc-v4-driver-migrating-from-v1-steps"></a>

Follow these steps for each SQL client or application that uses the 1.x driver:

1. Install the 4.x driver for your operating system, then bind each data source name (DSN) and each DSN-less connection string to the 4.x driver name. See [Driver package, driver name, and data sources](#odbc-v4-driver-migrating-from-v1-driver) and [Get started with ODBC 4.x](odbc-v4-driver-getting-started.md).

1. Grant the permissions that the 4.x driver needs to the AWS Identity and Access Management (IAM) principal that you use for your connection. See [Permissions](#odbc-v4-driver-migrating-from-v1-permissions).

1. Change the authentication settings and the connection parameters that differ. See [Authentication](#odbc-v4-driver-migrating-from-v1-authentication) and [Connection parameters](#odbc-v4-driver-migrating-from-v1-connection-parameters).

1. Run the queries that the SQL client or application depends on and compare the results with 1.x.

## Migrate with an AI assistant
<a name="odbc-v4-driver-migrating-from-v1-assistant"></a>

An AI assistant that uses the AWS MCP Server reads this page and the pages it links to and calls AWS services with your credentials. For more information, see [AWS MCP Server](https://docs.aws.amazon.com/aws-mcp/latest/userguide/mcp-server.html) in the *Agent Toolkit for AWS User Guide*. Use the assistant for the following parts of the migration:
+ **Connection settings:** Provide the 1.x DSN or connection string, and ask for the 4.x connection string and the changes on this page that apply to it.
+ **Permissions:** Provide your workgroup and the IAM principal that you use for your connection, and ask for the permissions that the principal lacks.
+ **Application code:** Provide the code that uses the driver, and ask for the updated code.

Before you paste anything into a prompt, remove access keys, passwords, and other secrets. The following example prompt converts a connection string:

```
Using Migrate from ODBC 1.x in the Amazon Athena User Guide and the pages it links to, convert this ODBC 1.x connection string to the ODBC 4.x driver and list the changes that apply to it:
{{odbc-1x-connection-string}}
```

## Driver package, driver name, and data sources
<a name="odbc-v4-driver-migrating-from-v1-driver"></a>

The following table describes the driver package, driver name, and data source changes.



| Area | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| Driver package (Windows) | SimbaAthena\_{{version}}\_64-bit.msi | The 4.x Windows installer for your application's architecture. See [Windows](odbc-v4-driver-getting-started-windows.md). | 
| Driver package (Linux) | simbaathena-{{version}}.el8.x86\_64.rpm | The 4.x Linux installer. See [Linux](odbc-v4-driver-getting-started-linux.md). | 
| Driver package (macOS) | SimbaAthena\_{{version}}.dmg | The 4.x macOS installer. See [macOS](odbc-v4-driver-getting-started-macos.md). | 
| Driver name (Windows and macOS) | Simba Athena ODBC Driver | Amazon Athena ODBC (x64). Set this name in each DSN and in the DRIVER= value of each DSN-less connection string. See [DSN and connection-string syntax](odbc-v4-driver-main-connection-parameters.md#odbc-v4-driver-dsn-selection). | 
| Driver name (Linux) | Simba Athena ODBC Driver 64-bit | Amazon Athena ODBC (x64). Set this name in each DSN and in the DRIVER= value of each DSN-less connection string. See [DSN and connection-string syntax](odbc-v4-driver-main-connection-parameters.md#odbc-v4-driver-dsn-selection). | 
| DSN (Windows) | Bound to the 1.x driver in ODBC Data Sources. | Create the DSN again with Amazon Athena ODBC (x64) in ODBC Data Sources (64-bit). Enter saved passwords again. The 4.x driver does not read a password that the 1.x driver saved. See [Windows](odbc-v4-driver-getting-started-windows.md). | 
| 32-bit driver (Windows) | SimbaAthena\_{{version}}\_32-bit.msi with DSNs in ODBC Data Sources (32-bit). | The 32-bit installer and the driver name Amazon Athena ODBC (x86). Set the name in each 32-bit DSN and in the DRIVER= value of each 32-bit connection string. See [Windows](odbc-v4-driver-getting-started-windows.md). | 
| 32-bit driver (Linux) | simbaathena-{{version}}.el8.i686.rpm | Not available. The 4.x Linux package is x86\_64 only. See [Linux](odbc-v4-driver-getting-started-linux.md). | 

## Permissions
<a name="odbc-v4-driver-migrating-from-v1-permissions"></a>

The 4.x driver needs more permissions to connect to Athena than the 1.x driver. The following table describes the permissions that differ.



| Requirement | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| athena:GetWorkGroup | Not required. The driver calls glue:GetCatalogImportStatus when it opens a connection. | Required. The driver calls GetWorkGroup when it opens a connection. See [Engine selection and permissions](odbc-v4-driver.md#odbc-v4-driver-engine-detection). | 
| Catalog functions such as SQLTables and SQLColumns | Requires glue:GetDatabases, glue:GetTables, and glue:GetTable with the default MetadataRetrievalMethod. | Requires athena:ListDataCatalogs, athena:ListDatabases, athena:ListTableMetadata, athena:GetTableMetadata, and glue:GetCatalogs. Federated catalogs fall back to glue:GetDatabases, glue:GetTables, and glue:GetTable. Lambda catalogs list tables with athena:StartQueryExecution unless UseQueryToListTables=0. See [UseQueryToListTables](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-use-query-to-list-tables). | 

## Authentication
<a name="odbc-v4-driver-migrating-from-v1-authentication"></a>

The 4.x driver requires several identity provider parameters that are optional in the 1.x driver. The following table describes the authentication settings that differ.



| Area | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| Configured authentication fails | Falls back to the default credentials chain, so a misconfigured DSN connects with a different identity than it names. | Fails the connection with the configured provider's error. Fix the configuration rather than changing AuthenticationType. | 
| idp\_port for Active Directory Federation Services (AD FS), Okta, and Ping | Uses 443 by default. | Required. Add the identity provider port to the DSN or connection string. | 
| role\_session\_name and preferred\_role for JWT | Optional. role\_session\_name uses jwt\_redshift\_session by default. | Required. Add both values. See [JWT](odbc-v4-driver-jwt.md). | 
| app\_name for Okta | Optional. | Required. See [Okta app name](odbc-v4-driver-okta.md#odbc-v4-driver-okta-app-name). | 
| partner\_spid for Ping | Optional. | Required. See [Partner SPID](odbc-v4-driver-ping.md#odbc-v4-driver-ping-partner-spid). | 
| idp\_tenant and client\_id for Browser Azure AD | Optional. | Required. See [Browser Azure AD](odbc-v4-driver-browser-azure-ad.md). | 
| login\_url for Browser SAML | Optional. | Required. See [Login URL](odbc-v4-driver-browser-saml.md#odbc-v4-driver-browser-saml-login-url). | 
| access\_token for Browser SAML | Accepts a supplied token. | Ignored. | 
| UseProxyForIdP=0 | Keeps identity provider traffic off the configured proxy. | Ignored. The proxy applies to every client that the driver creates. List the identity provider host in NonProxyHost. See [Non proxy host](odbc-v4-driver-proxy-options.md#odbc-v4-driver-proxy-options-non-proxy-host). | 

## Connection parameters
<a name="odbc-v4-driver-migrating-from-v1-connection-parameters"></a>

The 4.x driver ignores several 1.x parameters and changes the unit or meaning of others. The following table describes the parameters that differ.



| Parameter | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| LogLevel | Applies the DSN or connection string value to the connection. An unrecognized value turns logging off. | Validates the DSN or connection string value and fails the connection with SQLSTATE HY000 when the value is not recognized. The level in effect is the driver-wide value in the Windows registry or odbc.ini. See [Log level](odbc-v4-driver-logging-options.md#odbc-v4-driver-logging-options-log-level). | 
| LogPath | Optional. Without a value, the driver writes logs to the working directory. | Required when the driver-wide LogLevel is not OFF. The connection fails with SQLSTATE HY000 when it is missing. See [Log path](odbc-v4-driver-logging-options.md#odbc-v4-driver-logging-options-log-path). | 
| RequestTimeout | Applies the value in seconds. The default is 15. | Applies the value in milliseconds. The default is 10,000. Multiply the 1.x value by 1,000. See [Request timeout](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-request-timeout). | 
| ConnectTimeout | Applies the value in seconds. The default is 1. | Ignored. Set ConnectionTimeout in milliseconds. Its default, 0, keeps the SDK default. See [Connection timeout](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-connection-timeout). | 
| ConnectionTest=0 | Skips connect-time validation. An invalid Region or workgroup fails at the first query. | Ignored. The driver calls GetWorkGroup at connect and fails there. See [Engine selection and permissions](odbc-v4-driver.md#odbc-v4-driver-engine-detection) and [Enable connection caching](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-enable-connection-caching). | 
| MetadataRetrievalMethod | Selects AWS Glue, the Athena proxy API, or queries as the metadata source. | Ignored. Metadata comes from the Athena API with AWS Glue as the fallback, and catalog functions list every catalog. | 
| GlueEndpointOverride | Redirects the AWS Glue requests that supply table metadata. | Reads table metadata through the Athena API, which follows EndpointOverride. GlueEndpointOverride applies to the AWS Glue client that lists catalogs. See [AWS Glue endpoint override](odbc-v4-driver-endpoint-overrides.md#odbc-v4-driver-endpoint-overrides-glue). | 
| UseSingleCatalogAndSchema | Restricts SQLTables to the connected catalog and schema. | Restricts catalog and schema names to the configured Catalog and Schema, and accepts only 0 or 1. See [Use single catalog and schema](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-use-single-catalog-and-schema). | 
| MaxCatalogNameLength, MaxSchemaNameLength, MaxTableNameLength, MaxColumnNameLength, and their Len aliases | Sets the values that SQLGetInfo reports. | Ignored. SQLGetInfo reports 0, 256, 0, and 0. The service enforces the name limits. | 
| ParseBadResultRowsAsTabDelimited | ParseBadResultRowsAsTabDelimited=1 reads a malformed result row as tab-delimited text. | Ignored. | 
| SuppressWarningDuringFetch | SuppressWarningDuringFetch=1 drops the warnings raised during a fetch. | Ignored. The driver returns fetch warnings. | 
| TableTypesList | Sets the list that SQLTables returns for SQL\_ALL\_TABLE\_TYPES. | Ignored. | 
| UserAgent | Sets the User-Agent header on service requests. | Ignored. | 
| ProxyIgnoreList | Lists the hosts that bypass the proxy. | Ignored. List the hosts in NonProxyHost. See [Non proxy host](odbc-v4-driver-proxy-options.md#odbc-v4-driver-proxy-options-non-proxy-host). | 
| AllowHostNameCommonNameMismatch | AllowHostNameCommonNameMismatch=1 accepts a server certificate whose name does not match the host. | Ignored. The host name check always applies. | 
| TrustedCerts (Linux) | Uses cacerts.pem in the driver directory by default. | No default file. When it is not set, the driver uses the CURL\_CA\_BUNDLE or SSL\_CERT\_FILE file or the system bundle. Set TrustedCerts to keep a bundle that you changed. See [Trusted CA certificate](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-trusted-ca-certificate). | 
| TrustedCerts (macOS) | Rejects a server certificate that the bundle does not trust. | Trusts the bundle and the macOS system trust store. To limit trust to the bundle, set the environment variable OPENSSL\_X509\_TEA\_DISABLE=1 for the application. See [Trusted CA certificate](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-trusted-ca-certificate). | 
| TrustedCerts (Windows) | Reads the file as the trusted certificate bundle. | Not supported. The connection fails. Remove TrustedCerts. See [Trusted CA certificate](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-trusted-ca-certificate). | 

## Connection and statement behavior
<a name="odbc-v4-driver-migrating-from-v1-attributes"></a>

Some connection and statement calls return different results or SQLSTATEs in the 4.x driver than in the 1.x driver. The following table describes the behaviors that differ.



| Area | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| Connect failure | Does not call GetWorkGroup. The driver checks AWS Glue and runs a connection test unless ConnectionTest=0, and a missing workgroup connects and fails at the first query with SQLSTATE HY000. | Rejects a TrustedCerts setting that it cannot honor (see TrustedCerts (Windows) in [Connection parameters](#odbc-v4-driver-migrating-from-v1-connection-parameters)), then fetches credentials from the configured provider before any Athena call, and a provider failure returns HY000 with the provider's message. The driver then calls GetWorkGroup: a permission failure returns 28000 and a missing workgroup returns 08001, both with a message that starts with Failed to retrieve the configuration of workgroup. An empty Workgroup returns HY000 without a service call. | 
| SQLPrepare with invalid SQL | Returns SQL\_ERROR with SQLSTATE HY000 at SQLPrepare. | Returns SQL\_SUCCESS without contacting the service. The error surfaces at SQLExecute or at the first metadata call on the statement. | 
| Asynchronous execution | With SQL\_ATTR\_ASYNC\_ENABLE on, SQLExecDirect returns SQL\_STILL\_EXECUTING until the query finishes. SQLGetInfo reports SQL\_ASYNC\_DBC\_FUNCTIONS 1 and SQL\_ASYNC\_MODE SQL\_AM\_STATEMENT. | Not supported. SQLGetInfo reports SQL\_ASYNC\_DBC\_FUNCTIONS 0 and SQL\_ASYNC\_MODE SQL\_AM\_NONE, and SQLSetStmtAttr(SQL\_ATTR\_ASYNC\_ENABLE) returns SQL\_SUCCESS\_WITH\_INFO with SQLSTATE 01S02 and leaves the attribute off. Every call blocks for the whole execution. | 
| Scrollable cursors | Forward-only. SQLFetchScroll with SQL\_FETCH\_FIRST fails, and the driver emulates relative and absolute positions that move forward. | Forward-only. Any SQLFetchScroll orientation other than SQL\_FETCH\_NEXT fails with SQLSTATE HY106, and a request for another cursor type returns 01S02. Enable client-side result caching in a tool that scrolls. | 
| SQL\_ATTR\_LOGIN\_TIMEOUT set after connect | Accepts the call. | Rejects the call with SQL\_ERROR and SQLSTATE HY011. Tools that set it unconditionally after connect need to tolerate the error. | 
| SQL\_ATTR\_PACKET\_SIZE default | Returns 4096. | Returns 0. Neither driver honors a packet size. | 
| SQL\_ATTR\_ENABLE\_AUTO\_IPD default | Returns 1. | Returns 0. Automatic parameter description is inactive on both drivers. | 
| SQL\_ATTR\_ASYNC\_DBC\_FUNCTIONS\_ENABLE, SQL\_ATTR\_TRANSLATE\_LIB, SQL\_ATTR\_TRANSLATE\_OPTION, SQL\_ATTR\_ANSI\_APP | Answers the first three and rejects SQL\_ATTR\_ANSI\_APP with HY092. | Rejects reads of the first three with HY092 and writes with HYC00, and answers SQL\_ATTR\_ANSI\_APP with 0. | 
| Changing the current catalog with results pending | Rejects the change with 24000. | Allows the change. | 
| SQLBrowseConnect prompts | Prompts 32 keywords in alphabetical order, with AwsRegion, PWD, and UID marked required. | Prompts AwsRegion as required, then PWD and UID for the default authentication type, then the optional connection parameters. When AuthenticationType is supplied, that type's required keys are prompted instead of UID and PWD. Update a connection wizard built against the 1.x prompts. | 
| SQLDescribeParam | Describes a parameter whose type the SQL text implies, such as a parameter inside CAST. Returns 07009 for a missing or out-of-range parameter. Executes a parameter that the application describes only in the application parameter descriptor (APD). | Not supported, as both drivers advertise with SQL\_DESCRIBE\_PARAMETER. Returns HYC00 for a valid position on a prepared statement, 07009 for a position out of range, and HY010 before SQLPrepare. A parameter described only in the APD, with no type in the implementation parameter descriptor (IPD), fails at SQLExecute with 07002. Describe parameters with SQLBindParameter or with SQLSetDescField on the IPD. | 
| Data-at-execution conversion errors | Raises 22018 at SQLPutData, then HY010 at SQLParamData. | Raises 22018 at the completing SQLParamData. Check the completion call. | 
| Multi-chunk data-at-execution parameters | Delivers only the last SQLPutData chunk. | Delivers the full concatenation. Workloads that feed a parameter in pieces produce wrong values on 1.x. | 

## Catalog functions
<a name="odbc-v4-driver-migrating-from-v1-catalogs"></a>

Some catalog functions return different rows and errors in the 4.x driver than in the 1.x driver. The following table describes the behaviors that differ.



| Area | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| Catalogs in SQLTables and SQLColumns results | Reports AwsDataCatalog as the only catalog unless MetadataRetrievalMethod=ProxyAPI. | Lists every catalog in the account, including federated catalogs, and returns rows from every catalog that contains a matching object. Set UseSingleCatalogAndSchema=1 with Catalog and Schema to keep the scoped view. See [Use single catalog and schema](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-use-single-catalog-and-schema). | 
| TABLE\_TYPE in SQLTables results | Returns TABLE for every row. The SQL\_ALL\_TABLE\_TYPES list is EXTERNAL\_TABLE, MANAGED\_TABLE, SYSTEM TABLE, TABLE, VIEW, and VIRTUAL\_VIEW. | Returns VIEW for views and TABLE for other objects. The TableType argument filters the rows. | 
| TABLE\_NAME with SQL\_ATTR\_METADATA\_ID=SQL\_TRUE | Can echo the upper-case TableName argument, quoted or unquoted. | Returns the stored table name in its stored case. | 
| SQLGetTypeInfo with an unknown DataType | Returns an empty result set. | Returns SQL\_ERROR with SQLSTATE HY004. | 
| SQLNativeSql | Returns the input unchanged. | Returns the SQL with ODBC escape sequences translated to engine SQL. | 

## Metadata values
<a name="odbc-v4-driver-migrating-from-v1-metadata"></a>

Several catalog result sets, descriptor fields, and `SQLGetInfo` values differ in the 4.x driver from the 1.x driver. Review code that reads catalog result sets by column position or sizes buffers from the reported values. The following table describes the values that differ.



| Area | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| Catalog result-set columns | Returns 19 columns from SQLColumns, 20 from SQLGetTypeInfo, and 21 from SQLProcedureColumns, including the Simba extension columns USER\_DATA\_TYPE and IS RESULT SET COLUMN. | Returns the standard 18, 19, and 19 columns, or 12, 15, and 19 for an ODBC 2.x application. Read columns by name. Code that reads by ordinal past the standard columns shifts or fails. | 
| Character column types in catalog result sets | Reports SQL\_WVARCHAR. | Reports SQL\_VARCHAR, and SQL\_CHAR for ASC\_OR\_DESC. Set UseWCharForStringTypes=1 to report wide types. See [Unicode type reporting](odbc-v4-driver-advanced-options.md#odbc-v4-driver-unicode-types). | 
| SQLColumns DATA\_TYPE for date and timestamp columns in an ODBC 2.x application | Reports SQL\_DATE (9) and SQL\_TIMESTAMP (11) when the application sets SQL\_ATTR\_ODBC\_VERSION to SQL\_OV\_ODBC2. | Reports SQL\_TYPE\_DATE (91) and SQL\_TYPE\_TIMESTAMP (93) for every ODBC version. Accept both code pairs. | 
| OCTET\_LENGTH of CHAR(N) and VARCHAR(N) result columns (Windows and macOS) | Reports N. | Reports 4N, the UTF-8 byte capacity and the value that 1.x reports on Linux. | 
| OCTET\_LENGTH of string result columns (Linux) | Reports four times StringColumnLength, which is 1,020 by default. | Reports StringColumnLength, 255 by default and the value that 1.x reports on Windows and macOS, or four times that with UseWCharForStringTypes=1. See [String column length](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-string-column-length). | 
| OCTET\_LENGTH of array, map, row, and struct result columns (Linux) | Reports four times ComplexTypeColumnLength, which is 262,140 by default. | Reports ComplexTypeColumnLength, 65,535 by default and the value that 1.x reports on Windows and macOS, or four times that with UseWCharForStringTypes=1. | 
| SQLColumns byte fields for CHAR(N) and VARCHAR(N) | Reports BUFFER\_LENGTH and CHAR\_OCTET\_LENGTH of N. | Reports 4N, the UTF-8 byte capacity. COLUMN\_SIZE stays N. | 
| Declared sizes and nullability in catalog result sets | Reports TABLE\_NAME as nullable, PRIVILEGE as 32, and IS\_GRANTABLE as 3. | Reports TABLE\_NAME as not null, and PRIVILEGE and IS\_GRANTABLE as 1,024. TABLE\_SCHEM stays 256. | 
| Time column type | Reports SQL\_VARCHAR with a column size of 3. | Reports SQL\_TYPE\_TIME (92) with a column size of 21. | 
| Interval column types | Reports SQL\_VARCHAR. | Reports SQL\_INTERVAL\_YEAR\_TO\_MONTH (107) with a column size of 13, and SQL\_INTERVAL\_DAY\_TO\_SECOND (110) with a column size of 23. | 
| Result column type of a bound parameter | Reports SQL\_TINYINT for a SELECT ? column whose parameter is bound as SQL\_INTEGER, and SQL\_CHAR for one bound as SQL\_VARCHAR. | Reports SQL\_INTEGER and SQL\_VARCHAR, the engine types of the literals that the driver sends in place of the parameters. | 
| Timestamp column size | Reports 23. | Reports 32, which holds the engine's full fractional precision. | 
| Decimal display size | Reports the constant 136. | Reports the precision plus 2. | 
| Varbinary literal prefix and suffix | Reports a SQL\_DESC\_LITERAL\_PREFIX of 0x in result descriptors and 0x' in SQLGetTypeInfo, with no suffix. | Reports the prefix X' and the suffix ' in both. | 
| SQLGetTypeInfo CREATE\_PARAMS for variable-length types | Returns max length. | Returns length. | 
| REMARKS in catalog rows | Returns an empty string. | Returns NULL. | 
| SQL\_DBMS\_VER | Returns 01.00.0000. | Returns 03.00.0000. Both drivers report a constant, not the engine version. See [Requirements and behavior by workgroup engine](odbc-v4-driver-engine-comparison.md). | 
| SQL\_GETDATA\_EXTENSIONS | Returns 0xB. | Returns 0xF, adding SQL\_GD\_BLOCK. | 
| SQL\_OUTER\_JOINS | Returns F. | Returns Y. | 
| SQLColumns sizes of uuid, json, and other types delivered as text | Returns -1 for COLUMN\_SIZE, BUFFER\_LENGTH, and CHAR\_OCTET\_LENGTH. | Returns the configured StringColumnLength. | 
| Time zone types | Reports TIME WITH TIME ZONE as -1 in the SQLColumns byte fields and as a descriptor octet length of 3 (12 wide), and TIMESTAMP WITH TIME ZONE as 27. | Reports TIME WITH TIME ZONE as 27 (108 wide) and TIMESTAMP WITH TIME ZONE as 67 (268 wide) in the descriptor, the SQLColumns byte fields, and COLUMN\_SIZE, which holds years outside 0000 to 9999. | 

## Query text and result values
<a name="odbc-v4-driver-migrating-from-v1-values"></a>

The ODBC 4.x driver sends query text and returns some values in a different form than the ODBC 1.x driver. The following table describes the query text and result values that differ.



| Area | ODBC 1.x | ODBC 4.x | 
| --- | --- | --- | 
| Queries with SQL comments | Strips comments, which can join tokens and make the engine reject the query. | Runs the query as written. | 
| SQL\_C\_NUMERIC read of a double column at a negative application row descriptor (ARD) scale | Returns the value without the dropped digits and SQLSTATE 01S07, for example 12 for 123 at scale -1. | Returns SQL\_ERROR with SQLSTATE 22003 when a dropped digit is not zero. | 
| Text with a negative fraction, such as -0.5, read into an unsigned integer C type | Returns 0 with SQLSTATE 01S07. | Returns SQL\_ERROR with SQLSTATE 22003. | 
| Text of a timestamp or time parameter | Returns nine fraction digits for a timestamp parameter and no fraction for a time parameter, for example 2026-01-02 10:11:12.345000000 and 10:11:12 from SELECT CAST(? AS VARCHAR). | Returns three fraction digits for both, for example 2026-01-02 10:11:12.345 and 10:11:12.000. | 
| Length indicator of a partial SQLGetData read of a character column | Returns SQL\_NO\_TOTAL. | Returns the number of bytes remaining. Loop while SQLGetData returns SQL\_SUCCESS\_WITH\_INFO with SQLSTATE 01004. | 