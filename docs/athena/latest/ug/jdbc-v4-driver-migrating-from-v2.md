

# Migrate from JDBC 2.x

This topic lists the breaking changes when you migrate from the Athena JDBC 2.x driver to the JDBC 4.x driver.

The following comparisons use the JDBC 2.3.0 release as the prior-version baseline and the JDBC 4.1.0 release as the current version.

## Migration steps
<a name="jdbc-v4-driver-migrating-from-v2-steps"></a>

Follow these steps for each SQL client or application that uses the 2.x driver:

1. Add the 4.x driver JAR and its dependencies to the SQL client or application classpath and remove the 2.x JAR. See [Driver JAR, driver class, and connection URL](#jdbc-v4-driver-migrating-from-v2-driver) and [Installation artifacts](jdbc-v4-driver.md#jdbc-v4-driver-installation-artifacts).

1. Grant the permissions that the 4.x driver needs to the AWS Identity and Access Management (IAM) principal that you use for your connection. See [Permissions](#jdbc-v4-driver-migrating-from-v2-permissions).

1. Change the driver class, the URL prefix, the credentials provider, and the parameters that differ. See [Credentials providers](#jdbc-v4-driver-migrating-from-v2-credentials) and [Connection parameters](#jdbc-v4-driver-migrating-from-v2-connection-parameters).

1. Run the queries that the SQL client or application depends on and compare the results with 2.x. Check the driver log for ignored parameters.

## Migrate with an AI assistant
<a name="jdbc-v4-driver-migrating-from-v2-assistant"></a>

An AI assistant that uses the AWS MCP Server reads this page and the pages it links to and calls AWS services with your credentials. For more information, see [AWS MCP Server](https://docs.aws.amazon.com/aws-mcp/latest/userguide/mcp-server.html) in the *Agent Toolkit for AWS User Guide*. Use the assistant for the following parts of the migration:
+ **Connection settings:** Provide the 2.x driver class, URL, and parameters, and ask for the 4.x connection string and the changes on this page that apply to it.
+ **Permissions:** Provide your workgroup and the IAM principal that you use for your connection, and ask for the permissions that the principal lacks.
+ **Application code:** Provide the code that uses the driver, and ask for the updated code.

Before you paste anything into a prompt, remove access keys, passwords, and other secrets. The following example prompt converts a connection string:

```
Using Migrate from JDBC 2.x in the Amazon Athena User Guide and the pages it links to, convert this JDBC 2.x connection string to the JDBC 4.x driver and list the changes that apply to it:
{{jdbc-2x-connection-string}}
```

## Driver JAR, driver class, and connection URL
<a name="jdbc-v4-driver-migrating-from-v2-driver"></a>

The following table describes the driver, class, and URL changes.



| Area | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| Driver JAR | AthenaJDBC42-{{version}}.jar, with or without the AWS SDK. | A 4.x distribution. See [Installation artifacts](jdbc-v4-driver.md#jdbc-v4-driver-installation-artifacts). | 
| Driver class | com.simba.athena.jdbc.Driver | com.amazon.athena.jdbc.AthenaDriver | 
| DataSource class | com.simba.athena.jdbc.DataSource | com.amazon.athena.jdbc.AthenaDataSource | 
| URL prefix | jdbc:awsathena:// | jdbc:athena:// | 
| Region | Derived from the endpoint host name in the URL. | Set Region. See [Region](jdbc-v4-driver-basic-connection-parameters.md#jdbc-v4-driver-region). | 

## Permissions
<a name="jdbc-v4-driver-migrating-from-v2-permissions"></a>

The 4.x driver needs more permissions to connect to Athena than the 2.x driver. The following table describes the permissions that differ.



| Requirement | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| athena:GetWorkGroup | Not required. | Required. See [Check requirements before connecting](jdbc-v4-driver-engine-comparison.md#jdbc-v4-driver-engine-requirements). | 
| athena:ListDataCatalogs | Not required. The driver calls AWS Glue directly. | Required to list catalogs. See [Check requirements before connecting](jdbc-v4-driver-engine-comparison.md#jdbc-v4-driver-engine-requirements). | 
| athena:ListDatabases, athena:ListTableMetadata, and athena:GetTableMetadata | Not required by default. The driver calls AWS Glue directly. | Required to list schemas, tables, and columns. See [Check requirements before connecting](jdbc-v4-driver-engine-comparison.md#jdbc-v4-driver-engine-requirements). | 
| Connection test query | By default, usually runs no query at connect. | ConnectionTest=true (the default) runs a test query at connect. For the permissions it needs, see [Check requirements before connecting](jdbc-v4-driver-engine-comparison.md#jdbc-v4-driver-engine-requirements). Set ConnectionTest=false to skip it. See [ConnectionTest](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-connection-test). | 
| athena:GetQueryResultsStream and port 444 | Required for result streaming. | Required on engine version 3 workgroups for managed query results, and as a fallback for a customer-owned Amazon S3 bucket. See [Choose result fetching for your workgroup](jdbc-v4-driver-engine-comparison.md#jdbc-v4-driver-engine-result-fetching). | 

## Credentials providers
<a name="jdbc-v4-driver-migrating-from-v2-credentials"></a>

The 4.x driver rejects the 2.x credentials provider class names. The following table maps the JDBC 2.x `AwsCredentialsProviderClass` values to the JDBC 4.x `CredentialsProvider` values.



| JDBC 2.x | JDBC 4.x | 
| --- | --- | 
| Not set (default credentials provider chain). | Set DefaultChain, or User and Password. See [Authentication connection parameters](jdbc-v4-driver-authentication-connection-parameters.md). | 
| com.simba.athena.amazonaws.auth.DefaultAWSCredentialsProviderChain | DefaultChain | 
| com.simba.athena.amazonaws.auth.InstanceProfileCredentialsProvider | InstanceProfile | 
| com.simba.athena.amazonaws.auth.profile.ProfileCredentialsProvider | ProfileCredentials with ProfileName | 
| com.simba.athena.amazonaws.auth.PropertiesFileCredentialsProvider | Not supported. Move the keys to an AWS configuration profile and use ProfileCredentials. | 
| com.simba.athena.iamsupport.plugin.AdfsCredentialsProvider | ADFS | 
| com.simba.athena.iamsupport.plugin.AzureCredentialsProvider | AzureAD | 
| com.simba.athena.iamsupport.plugin.BrowserAzureCredentialsProvider | BrowserAzureAD | 
| com.simba.athena.iamsupport.plugin.BrowserSamlCredentialsProvider | BrowserSaml | 
| com.simba.athena.iamsupport.plugin.JwtCredentialsProvider | JWT | 
| com.simba.athena.iamsupport.plugin.OktaCredentialsProvider | Okta | 
| com.simba.athena.iamsupport.plugin.PingCredentialsProvider | Ping | 
| A custom class that implements the AWSCredentialsProvider interface from AWS SDK for Java 1.x | The fully qualified name of a class that implements the AwsCredentialsProvider interface from AWS SDK for Java 2.x. See [Custom credentials](jdbc-v4-driver-custom-credentials.md). | 

The following table describes the credentials parameters that differ.



| Parameter | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| App\_Name for Okta | Uses amazon\_aws by default. | OktaAppName is required. See [Okta application name](jdbc-v4-driver-okta-credentials.md#jdbc-v4-driver-okta-application-name). | 
| idp\_port for Active Directory Federation Services (AD FS) and Ping | Uses 443 by default. | IdpPortNumber is required. See [ADFS port number](jdbc-v4-driver-adfs-credentials.md#jdbc-v4-driver-adfs-credentials-adfsportnumber) and [PingPortNumber](jdbc-v4-driver-ping-credentials.md#jdbc-v4-driver-ping-port-number). | 
| UID and PWD for AD FS | Uses Windows Integrated Authentication when either is absent. | Fails the connection with the error "Both username and password must be provided to use AD FS form based authentication" unless AdfsWiaEnabled is true. See [ADFS WIA enabled](jdbc-v4-driver-adfs-credentials.md#jdbc-v4-driver-adfs-credentials-adfswiaenabled). | 
| partner\_spid for Ping | Uses urn:amazon:webservices by default. | PingPartnerSpId is required. See [PingPartnerSpId](jdbc-v4-driver-ping-credentials.md#jdbc-v4-driver-ping-partner-spid). | 
| listen\_port for browser Azure AD | Listens on the port that you set, or on a random port when it is not set. | Ignored. The driver always listens on a random port. | 
| duration for JWT | Applies a value of 3,600 or more and ignores a smaller value. | RoleSessionDuration applies any value in the accepted range and fails the connection for a value outside it. For the range, see [Role session duration](jdbc-v4-driver-jwt-credentials.md#jdbc-v4-driver-jwt-role-session-duration). | 
| AD FS, Azure AD, Okta, and Ping logins | Reuses the identity provider session across connections. | Logs in on every connection. Set EnableTokenCaching=true to reuse the session for Okta, Ping, and AD FS. See Enable token caching for [Okta](jdbc-v4-driver-okta-credentials.md#jdbc-v4-driver-okta-enable-token-caching), [Ping](jdbc-v4-driver-ping-credentials.md#jdbc-v4-driver-ping-enable-token-caching), and [AD FS](jdbc-v4-driver-adfs-credentials.md#jdbc-v4-driver-adfs-credentials-enable-token-caching). Azure AD always logs in. | 
| profile | Selects an AWS configuration profile. | Ignored. Set CredentialsProvider=ProfileCredentials and rename it to ProfileName. See [Profile name](jdbc-v4-driver-aws-configuration-profile-credentials.md#jdbc-v4-driver-profile-name). | 
| SSL\_Insecure | Disables Transport Layer Security (TLS) certificate validation. | Removed. Import the certificate authority that signs your endpoint or proxy certificates into the JVM trust store. | 

## Connection parameters
<a name="jdbc-v4-driver-migrating-from-v2-connection-parameters"></a>

The 4.x driver accepts most 2.x parameter names as deprecated aliases, which still work but are no longer the documented names. For the list, see [Parameter names and aliases](jdbc-v4-driver-parameter-aliases.md). The following table describes the parameters that differ.



| Parameter | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| LogLevel | Accepts the numbers 0 through 6 and level names. An invalid value turns logging off. | Accepts level names only. A value that is not a level name fails the connection. Replace a number with its name, for example LogLevel=4 becomes LogLevel=INFO. See [LogLevel](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-logging-parameters-log-level). | 
| LogPath without LogLevel | Writes no log. The default level is OFF. | Writes a log at the default level, TRACE. Set LogLevel to the level that you want. See [LogLevel](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-logging-parameters-log-level). | 
| MaxFileSize, MaxFileCount | Rotates driver log files by default. A MaxFileSize without a unit falls back to 20 MB. | Rotation is off by default. Set MaxFileCount, or MaxFileSize with a unit, to turn it on. A MaxFileSize without a unit fails the connection. See [Log rotation](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-logging-parameters-log-rotation). | 
| RowsToFetchPerBlock | Accepts any positive value. Oversized values have no effect. | Deprecated alias of FetchSize. A value above 1,000,000 fails the connection. Set a value in range or remove the parameter. See [Fetch size](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-fetch-size). | 
| GlueEndpointOverride | Sets the AWS Glue endpoint. | Ignored. Rename it to GlueEndpoint. See [GlueEndpoint](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-glue-endpoint). | 
| UseResultsetStreaming=0 | Reads results with GetQueryResults instead of streaming. | Ignored. Set ResultFetcher=GetQueryResults instead. See [Choose result fetching for your workgroup](jdbc-v4-driver-engine-comparison.md#jdbc-v4-driver-engine-result-fetching). | 
| ConnectTimeout, SocketTimeout | Sets the HTTP timeouts in seconds. | Ignored. Set NetworkTimeoutMillis in milliseconds. See [Network timeout](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-networktimeoutmillis). | 
| UseArraySupport=0 | Reports array columns as VARCHAR and returns them as strings. | Ignored. The driver reports array columns as ARRAY and returns java.sql.Array from getObject. | 
| Other 2.x parameter names without a 4.x alias | Applies the parameter. | Ignored. The driver logs a warning. Set LogPath to write the log. See [Log path](jdbc-v4-driver-advanced-connection-parameters.md#jdbc-v4-driver-logging-parameters-log-path). | 

## SQL, prepared statements, and batches
<a name="jdbc-v4-driver-migrating-from-v2-sql"></a>

The following table describes the SQL, prepared statement, and batch differences.



| Area | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| String parameter length | Accepts about 262,000 characters. | Accepts 1,022 characters. Put longer values in the SQL text instead of binding them. | 
| Prepared statements | Calls CreatePreparedStatement and writes EXECUTE ... USING with the parameter values as literals into the query history. | Passes bound values as execution parameters of one StartQueryExecution call. See [Review SQL and result metadata](jdbc-v4-driver-engine-comparison.md#jdbc-v4-driver-engine-sql-and-types). Update tooling and audits that read parameter values from the query history. | 
| PreparedStatement.getMetaData before execution | Returns metadata without running a query. | For a SELECT, runs SELECT \* FROM ({{sql}}) LIMIT 0 as its own query, which appears in the query history. Other statements return empty metadata. | 
| Batches | addBatch with one parameter set executes. A second set fails. | addBatch and executeBatch throw SQLFeatureNotSupportedException on each call. Run each statement on its own. | 
| Three-argument {fn LOCATE(sub, str, start)} | Translates the expression, but returns positions relative to the substring instead of the whole string. | Rejects the expression with an error. Rewrite it with the engine's string functions. | 

## Unsupported JDBC methods
<a name="jdbc-v4-driver-migrating-from-v2-unsupported-methods"></a>

The 4.x driver rejects some JDBC methods that the 2.x driver accepts. The following table describes the methods that differ.



| Method | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| commit(), rollback(), setReadOnly(true), and setAutoCommit(false) | Accepts the calls. | Throws SQLFeatureNotSupportedException on each call. Configure the connection pool or framework to skip the calls. | 
| createArrayOf | Returns a client-side array that cannot be bound to a parameter. | Throws SQLFeatureNotSupportedException on each call. | 
| getCursorName | Returns an empty string. | Throws SQLFeatureNotSupportedException on each call. | 

## Query ID
<a name="jdbc-v4-driver-migrating-from-v2-query-id"></a>

The following table describes how to get the query ID of a statement.



| Area | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| Query ID | Unwrap a Statement to com.interfaces.core.IStatementQueryInfoProvider and call getQueryId or getPreparedQueryId. | Unwrap a Statement, PreparedStatement, or ResultSet to com.amazon.athena.jdbc.AthenaQueryExecution and call getQueryExecutionId. | 

## Error codes
<a name="jdbc-v4-driver-migrating-from-v2-errors"></a>

The 2.x driver reports most errors as SQLState `HY000` with a vendor code from `getErrorCode`. The 4.x driver reports errors by SQLState and exception class, and returns a vendor code only for a failed, cancelled, or timed-out query. The following table describes the error codes that differ.



| Condition | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| Query failed | Throws SQLException with SQLState HY000 and vendor code 100071. | Throws SQLException with SQLState HY000 and the Athena error type as the vendor code. | 
| Query cancelled | Throws SQLException with SQLState HY008 and vendor code 100081. | Throws SQLException with SQLState HY008 and the Athena error type as the vendor code. | 
| Query timeout from setQueryTimeout | Throws SQLException with SQLState HY008 and vendor code 100081, the same as a cancelled query. | Throws SQLTimeoutException with SQLState HYT00 and the Athena error type as the vendor code. Catch SQLTimeoutException. | 
| Athena rejects a request outside a query (throttling after retries, access denied, or an invalid request) | Throws SQLException with SQLState HY000 and vendor code 100071, or 100141 for an AWS Glue error. | Throws SQLException with SQLState HY000 and vendor code 0. Check the exception message. | 
| Credentials or network failure during a query | Throws SQLException with SQLState HY000 and vendor code 100131. | Throws SQLException with SQLState HY000 and vendor code 0. Check the exception message. | 
| Connection fails (missing credentials, an invalid credentials provider or parameter, or a GetWorkGroup or connection test failure) | Throws SQLException with SQLState HY000 and vendor code 100211 or 100191. | Throws SQLNonTransientConnectionException with SQLState 08001 and vendor code 0. Catch SQLNonTransientConnectionException at connect. | 
| Unsupported JDBC call | Throws SQLFeatureNotSupportedException with SQLState HYC00 and vendor code 10220. | Throws SQLFeatureNotSupportedException with SQLState 0A000 and vendor code 0. | 
| Call on a closed statement or result set | Throws SQLNonTransientException with SQLState HY000 and vendor code 12080 or 12060. | Throws SQLException with SQLState HY010 and vendor code 0. | 

## Database metadata
<a name="jdbc-v4-driver-migrating-from-v2-metadata"></a>

Several `DatabaseMetaData` and `ResultSetMetaData` methods return different values in the 4.x driver than in the 2.x driver. The following table describes the values that differ.



| Area | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| getDatabaseProductName | Returns AWS.Athena. | Returns Amazon Athena. Update dialect or product tables that match the 2.x string. | 
| getSchemaTerm | Returns schema. | Returns database. | 
| getSQLKeywords | Returns an empty string. | Returns the engine reserved words. See [Reserved keywords to escape in SQL SELECT statements](reserved-words.md#list-of-reserved-words-sql-select). Tools might start quoting identifiers that are reserved words. | 
| DatabaseMetaData.isReadOnly | Returns true. | Returns false, as Connection.isReadOnly() does. Tools that check isReadOnly before offering data manipulation language (DML) statements now offer them. | 
| getTypeInfo DATA\_TYPE codes | Reports boolean as BIT (-7) and float as REAL (7). | Reports boolean as BOOLEAN (16) and float as FLOAT (6). Update code that switches on these codes. | 
| getTypeInfo type names | Returns 17 type names, including string and struct. | Returns 24 type names. string and struct are not in the list, and row is. Update tools that look up string or struct. | 
| ResultSetMetaData.getPrecision and getColumnDisplaySize for char and varchar columns | Returns 0, unless StringColumnLength sets another value. | Returns the precision from Athena (2147483647 for unbounded varchar) as both values. StringColumnLength is ignored. For bounded metadata, cast the column to varchar({{n}}) in the query or a view. | 
| getTableTypes | Returns EXTERNAL, EXTERNAL\_TABLE, MANAGED\_TABLE, TABLE, VIEW, and VIRTUAL\_VIEW, and getTables accepts each of them as a table-type filter. | Returns TABLE and VIEW. getTables fails with an SQLException for any other table-type filter, such as EXTERNAL\_TABLE. Update tools that pass the other values. | 
| getTables TABLE\_TYPE column | Returns the AWS Glue table type, such as EXTERNAL\_TABLE, MANAGED\_TABLE, or VIRTUAL\_VIEW. | Returns VIEW for a view and TABLE for every other table. Update tools that match the 2.x values. | 

## Result values and types
<a name="jdbc-v4-driver-migrating-from-v2-values"></a>

The 4.x driver returns some values and type codes in a different form than the 2.x driver. The following table describes the values and types that differ.



| Area | JDBC 2.x | JDBC 4.x | 
| --- | --- | --- | 
| Binary through getString | Returns uppercase hexadecimal without separators, such as D34D34001083. | Returns lowercase hexadecimal with spaces, such as d3 4d 34 00 10 83. Use getBytes. | 
| Boolean through getString | Returns 1 for true. | Returns true. Use getBoolean. | 
| time, time with time zone, and timestamp with time zone columns | Reports getColumnType VARCHAR (12). getObject returns a String. | Reports TIME (92), TIME\_WITH\_TIMEZONE (2013), and TIMESTAMP\_WITH\_TIMEZONE (2014). getObject returns a java.sql.Time or java.sql.Timestamp. Update code that casts the result of getObject. | 
| row and map columns | Reports getColumnType VARCHAR (12) and getColumnClassName java.lang.String. | Reports row as STRUCT (2002) with java.sql.Struct and map as OTHER (1111) with java.lang.Object. getObject still returns the value as a String. | 
| getColumnTypeName for row columns | Returns struct. | Returns row. Update code that matches struct. | 
| setMaxFieldSize | Ignored. Values are returned whole. | Truncates longer values to the limit. Tools that set a default such as 1,024 receive truncated values. Set 0 to keep whole values. | 