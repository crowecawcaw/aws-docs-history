

# Amazon Athena ODBC 2.x release notes

These release notes provide details of enhancements, features, known issues, and workflow changes in the Amazon Athena ODBC 2.x driver.

## 2.7.0.0
<a name="odbc-v2-driver-release-notes-2026-12-14"></a>

Released 2026-12-14

This release of the Amazon Athena ODBC 2.x driver includes changes made since version 2.6.0.0. It fixes SageMaker Unified Studio connections to projects that have more than one Athena connection. It also checks query status more often at first, so short queries return sooner, and it makes numeric conversions follow the ODBC specification. Some numeric conversions, some Windows proxy and certificate settings, and malformed connection option values now give different results. For details, see the action required notes.

### Improvements
<a name="odbc-v2-driver-release-notes-2026-12-14-improvements"></a>
+ ****Faster query status checks**** – While a query runs, the driver now checks its status more often at first, so short queries return sooner. By default, the wait between status checks starts at 100 ms and grows by 1.25 times up to 5000 ms. Previously, it doubled up to 60000 ms. A value that you set for `MaxQueryExecutionPollingInterval` or `QueryExecutionPollingIntervalMultiplier` still overrides its default. `QueryExecutionPollingIntervalMultiplier` now accepts decimals such as 1.5. If the value is not a number or is below 1, the driver uses 1.25 and writes a warning to the log. The connection then returns `SQL_SUCCESS_WITH_INFO` with SQLSTATE `01000`, and the `SQLDriverConnect` output string leaves the value out. The **Test** button in the Windows DSN dialog reports success without this warning. On macOS, the iODBC driver manager clears this warning before the application reads diagnostics, so the warning is only in the driver log. For more information, see [Max poll period](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-max-poll-period) and [Poll multiplier](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-poll-multiplier).
**Action required: query status polling**  
Review the following cases.  
A query now makes more `GetQueryExecution` calls: about 27 instead of 11 for a 1-minute query, and about 374 instead of 40 for a 30-minute query. To restore the previous behavior, set both `MaxQueryExecutionPollingInterval=60000` and `QueryExecutionPollingIntervalMultiplier=2` in the connection string.
The Windows DSN dialog, `SQLConfigDataSource`, and the `SQLDriverConnect` output string now include these two keys only when you set them. Earlier drivers saved 60000 and 2 into every DSN, so the driver now treats these two values as not set when it reads them from a DSN. If you chose them on purpose, set them in the connection string instead.
A connection string saved from the `SQLDriverConnect` output of an earlier driver, or a file DSN (.dsn file) written from that output, contains 60000 and 2 and keeps the previous behavior. To get the new default, remove these two keys.
Earlier drivers read a decimal multiplier as 0 and do not wait between status checks. In a DSN that earlier drivers also read, use a whole number.
If you set `MinQueryExecutionPollingInterval` above 5000, also set `MaxQueryExecutionPollingInterval`.
+ ****SageMaker sign-in host**** – With `SageMakerBrowserIdc` authentication, the driver now redeems the IAM Identity Center access token at `signin.datazone.{{region}}.on.aws`, the sign-in host that Amazon DataZone asks drivers to use. Previously, it used `datazone.{{region}}.api.aws`. If the sign-in host cannot be reached, or rejects the call as the wrong endpoint, the driver retries once at `datazone.{{region}}.api.aws` and logs a warning. The driver does not retry after an authentication error. If the retry also fails, the error names the sign-in host. When the sign-in host could not be reached, the error also asks you to allow outbound HTTPS to it. For more information, see [Sign-in host and outbound access](odbc-v2-driver-sagemaker-idc.md#odbc-v2-driver-sagemaker-idc-sign-in-host).
**Action required: outbound access for SageMaker sign-in**  
If your network allows outbound HTTPS only to listed hosts, add `signin.datazone.{{region}}.on.aws`.
+ ****SageMaker sign-in endpoint override**** – Added the `SageMakerSignInEndpointOverride` parameter for `SageMakerBrowserIdc` authentication. It sets the host for the sign-in token call. The value must be `https://{{host}}` or `https://{{host}}:{{port}}`, and the driver removes one trailing `/`. The driver checks the value when you connect, for every authentication type, and before the browser opens. Any other value fails the connection with an error that names `SageMakerSignInEndpointOverride`. When this parameter is set, the driver does not retry at `datazone.{{region}}.api.aws`. When it is not set and `SageMakerEndpointOverride` is set, the sign-in token call uses `SageMakerEndpointOverride`, as before, and the driver does not retry. The Windows DSN configuration dialog shows the parameter as **SageMaker Sign-in** under **Endpoint Overrides**. For more information, see [SageMaker sign-in endpoint override](odbc-v2-driver-endpoint-overrides.md#odbc-v2-driver-endpoint-overrides-sagemaker-signin).
+ ****Connection option validation**** – The driver now checks connection option values when you connect. A malformed value fails the connection with an error that names the option. The error does not include the value.
**Action required: malformed connection option values**  
Review your connection strings and DSNs. The connection now fails in the following cases.  
A boolean option has a value other than 0, 1, true, or false, for example `VerifySSL=yes`. Use 1 to turn an option on. The values true and false are accepted, but both turn the option off, as before. For example, `VerifySSL=true` turns certificate verification off. Use `VerifySSL=1`. `UseSingleCatalogAndSchema` accepts only 0 or 1, as before.
An integer option is not a whole number or is out of range, for example `RowsToFetchPerBlock=abc`, `ProxyPort=70000`, or `MaxQueryExecutionPollingInterval=0`. The value 0 also fails for `MinQueryExecutionPollingInterval` and `MaxPollDuration`.
A host, port, endpoint override, URL, or Region value is malformed, for example `AwsRegion=us-east-1/x` or `EndpointOverride=https://h?x=1`.
`S3OutputEncOption` is not `NOT_SET`, `SSE_S3`, `SSE_KMS`, or `CSE_KMS`.
`ResultFetcher` is not `auto`, `S3`, `GetQueryResults`, or `GetQueryResultsStream`. These values are case-sensitive.
`UseProxy=1` is set without `ProxyHost`.
A value contains a null character.
The connection string has a checked option with an empty value, for example `VerifySSL=;`. To use the default, remove the option. `AuthenticationType=;` now also fails the connection, with `HY000` and the message "Required connection parameter is missing: AuthenticationType". In 2.6.0.0, the driver used IAM Credentials; to keep that, remove the option or set `AuthenticationType=IAM Credentials`. The driver still reads empty values in a DSN as not set.
`SSOEndpointOverride` includes a scheme, for example `https://sso.us-east-1.amazonaws.com`. Give only the host and an optional port.
An IAM Profile with `plugin_name` has a malformed value for a plugin option, for example `duration=abc` or `duration=3600x`. The connection now fails with `HY000` and a clear error when the driver reads the profile, before it contacts the identity provider or AWS STS. In 2.6.0.0, `duration=abc` also failed, but with an unclear number-conversion error, and the driver read `duration=3600x` as 0 and used the default session duration.

### Fixes
<a name="odbc-v2-driver-release-notes-2026-12-14-fixes"></a>
+ Fixed an issue that caused `SageMakerBrowserIdc` and `SageMakerIam` connections to fail with "No Athena connection matching workgroup" on SageMaker Unified Studio projects that have more than one Athena connection. Projects created since about November 2026 have two Athena connections. The driver now reads the workgroup that Amazon DataZone returns for each connection. With more than one connection, `Workgroup` must match one of them. If you do not set `Workgroup`, the driver uses `primary`. When no connection matches, the error now ends with "Set Workgroup to one of: {{workgroups}}". Projects with one Athena connection are unchanged.
+ Fixed an issue on macOS that caused the application to crash, instead of returning an ODBC error, when a connection failed while the driver was getting credentials. Examples are a missing AWS profile and an identity-provider error. The connection now fails with the same SQLSTATE and message as on Linux. For example, a missing profile returns `HY000` with a message that names the profile.
+ Fixed an issue on Windows where some `NonProxyHost` values did not work as expected. An entry that contains `;` or a space was split, so `internal;*` sent every host directly instead of through the proxy. An entry that Windows does not accept as a bypass entry, such as `10.0.0.0/8`, `host/path`, or `fe80::1`, made the connection stop responding. The connection now fails at connect with an error that names the entry. Linux and macOS are unchanged. For more information, see [Non proxy host](odbc-v2-driver-proxy-options.md#odbc-v2-driver-proxy-options-non-proxy-host).
**Action required: NonProxyHost on Windows**  
If you set `NonProxyHost` on Windows, review it before you upgrade. Separate entries with `,`, write IPv6 addresses in brackets, and list host names.
+ Fixed an issue that caused the driver on Windows to ignore `TrustedCerts`. On Windows, the driver verifies server certificates against the Windows certificate store and cannot use a `TrustedCerts` file. A connection that sets `TrustedCerts` now fails with `HY000` and a message that names `TrustedCerts` whenever the driver would verify a certificate with it. Connections without `TrustedCerts`, or with verification off (`VerifySSL=0`, and also `SSL_Insecure=1` for identity-provider sign-in), are unchanged. ADFS Windows Integrated Authentication always verifies certificates, so it fails whenever `TrustedCerts` is set. Linux and macOS are unchanged. For more information, see [Trusted CA certificate](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-trusted-ca-certificate).
**Action required: TrustedCerts on Windows**  
A Windows connection that sets `TrustedCerts` and connected with 2.6.0.0 now fails. On Windows, remove `TrustedCerts` from connection strings and DSNs that verify certificates. The driver then uses the Windows certificate store. With `BrowserAzureAD` and `VerifySSL=0`, cached credentials can delay the failure: a DSN that gains `TrustedCerts` first fails at the next token refresh, about an hour later.
+ Fixed an issue that caused text with an exponent and no decimal point, such as `'1e3'`, or with a leading decimal point, such as `'.5'`, to return `22018` when read into an integer or bit C type. The driver now follows the ODBC numeric-literal grammar and returns the value. It returns `22003` when the value is out of range, and 0 with `01S07` when the value has a fraction or underflows, for example `'.5'` or `'1e-400'`.
+ Fixed an issue that caused integer reads of text with a decimal point and an exponent to go through a floating-point value. These reads are now exact. For example, `'9.223372036854775807e18'` read as `SQL_C_SBIGINT` returns 9223372036854775807, and `'1.8446744073709551616e19'` read as `SQL_C_UBIGINT` returns `22003`. Previously, the driver converted these values through a floating-point value, and the result could be wrong.
+ Fixed an issue that caused `SQL_C_NUMERIC` reads to treat an exponent without a sign as negative. `'1e3'` read as `SQL_C_NUMERIC` now returns 1000 instead of 0 with `01S07`. An exponent above 1000 now gives `22003` or 0 with `01S07`, the same as a smaller exponent. Previously, it returned `22018`. Text that is not a numeric literal, such as `'e5'`, `'.'`, `'1e'`, or `'1e5+'`, now returns `22018`. Previously, it returned a number with `SQL_SUCCESS` or `01S07`.
+ Fixed an issue that caused `REAL` and `DOUBLE` values read into `SQL_C_NUMERIC` to lose digits. The driver printed the value with 8 digits (`REAL`) or 15 digits (`DOUBLE`) before the conversion, so `DOUBLE` 9007199254740992 became 9007199254740990. The driver now keeps every significant digit. An infinity or NaN read into `SQL_C_NUMERIC` now returns `22003` instead of `22018`.
+ Fixed an issue that caused a `REAL` or `DOUBLE` NaN read into `SQL_C_BIT` to return 0 with `01S07`. It now returns 1 with `01S07`.
+ Fixed an issue on Linux and macOS that caused subnormal text, such as `'2.2250738585072014e-309'`, to return `22003`. Read into a floating-point C type, it now returns its value. Read into an integer or bit C type, it returns 0 with `01S07`. Text whose value rounds to 0 in the target still returns `22003`. A `DECIMAL` value below the `REAL` minimum, such as `DECIMAL(38,38)` 1e-38, read into `SQL_C_FLOAT` also returns its value instead of `22003`. Windows already returned these results.
+ Fixed an issue on Linux and macOS that caused `SQLFetch` to fail with `22003` on a row with a `DOUBLE` or `REAL` column that holds a subnormal value, such as `CAST(1e-310 AS DOUBLE)`. The row could not be read in any C type. The row now fetches. Float, double, and character targets return the stored value, except that a `DOUBLE` subnormal read as `SQL_C_FLOAT` returns 0. Integer, numeric, and bit targets return 0 with `01S07` for a nonnegative subnormal. Windows already read these rows.
+ Fixed an issue that caused some text that is not a number to return `22003` instead of `22018`. This applies to text that starts with `-` and is not a number, such as `'-INFINITY'`, `'-'`, or `'-e1'`, read into an unsigned integer C type. It also applies to `'1e400x'` read into `SQL_C_DOUBLE` or `SQL_C_FLOAT`.
+ Fixed an issue that caused a value between -1 and 0, such as -0.5 or `'-0.5'`, read into `SQL_C_BIT` to return 0 with `01S07`. It now returns `22003`, as the ODBC specification defines. -0.0 and `'-0'` still return 0.
+ Fixed an issue that caused text that starts with `-` to return `22003` before the driver parsed it, when read into an unsigned integer C type. `'-0'` and `'-0.0'` now return 0, and `'-0.5'` returns 0 with `01S07`. `'-1'` still returns `22003`. The driver now also sees a tab before the minus sign, so `'\t-1'` read as `SQL_C_UBIGINT` returns `22003` instead of 18446744073709551615.
**Action required: numeric conversion changes**  
If your application binds `SQL_C_CHAR`, `SQL_C_DOUBLE`, or `SQL_C_FLOAT` parameters to numeric or bit SQL types, review the following cases. Each case now sends a different value to Athena than before, or fails at `SQLExecute`.  
`'1e3'` bound as `SQL_DECIMAL` was sent as 0 and is now sent as 1000. Bound as `SQL_INTEGER` or `SQL_BIGINT`, it failed with `22018` and is now sent as 1000.
`'.5'` bound as `SQL_INTEGER` failed with `22018` and is now sent as 0.
`DOUBLE` 123456789012345678 bound as `SQL_DECIMAL` was sent as 123456789012346000 and is now sent as 123456789012345680.
A NaN `DOUBLE` bound as `SQL_BIT` was sent as FALSE and is now sent as TRUE. A NaN or infinity bound as `SQL_DECIMAL` returns `22003` instead of `22018`.
`SQL_C_CHAR` `'-0.5'`, and `SQL_C_DOUBLE` or `SQL_C_FLOAT` -0.5, bound as `SQL_BIT` were sent as FALSE. They now fail at `SQLExecute` with `22003`.
Text that is not a numeric literal, such as `'e5'` or `'1e'`, bound as `SQL_DECIMAL` now returns `22018`.

To download the new ODBC 2.x driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.6.0.0
<a name="odbc-v2-driver-release-notes-2026-11-20"></a>

Released 2026-11-20

This release of the Amazon Athena ODBC 2.x driver includes changes made since version 2.5.0.0. It adds support for all ODBC interval C types and makes interval reads follow the ODBC specification, so applications get standard values and SQLSTATEs. Some interval reads now return different values or SQLSTATEs. For details, see the action required note under Fixes.

### Improvements
<a name="odbc-v2-driver-release-notes-2026-11-20-improvements"></a>
+ ****All interval C types**** – `SQLBindCol` and `SQLGetData` now support all 13 ODBC interval C types. Previously, reads into `SQL_C_INTERVAL_DAY_TO_HOUR`, `SQL_C_INTERVAL_DAY_TO_MINUTE`, `SQL_C_INTERVAL_HOUR_TO_MINUTE`, `SQL_C_INTERVAL_HOUR_TO_SECOND`, and `SQL_C_INTERVAL_MINUTE_TO_SECOND` returned `HY000` or `07006` for every value.
+ ****SageMaker credentials cache**** – Added the `SageMakerCredentialsCache` parameter for `SageMakerBrowserIdc` and `SageMakerIam` authentication. When set to `1`, the driver saves the Athena connection credentials that Amazon DataZone returns in the driver's cache directory. The driver reuses them across connections and driver processes until two minutes before they expire. Only the value `1` enables the cache, and it is off by default. For more information, see [Credentials cache](odbc-v2-driver-sagemaker-idc.md#odbc-v2-driver-sagemaker-idc-credentials-cache) for SageMaker Browser IDC and [Credentials cache](odbc-v2-driver-sagemaker-iam.md#odbc-v2-driver-sagemaker-iam-credentials-cache) for SageMaker IAM.
+ ****Catalog listing cache**** – With `EnableConnectionCaching=1`, the driver now also caches the catalog list for five minutes per driver process. Repeated catalog listings then do not call Athena and AWS Glue again. For more information, see [Enable connection caching](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-enable-connection-caching).
+ ****Faster SQLColumns for one table**** – When `SQLColumns` names an exact catalog, schema, and table, the driver now reads that table directly. It no longer lists every catalog, schema, and table first. If the direct read fails or finds nothing, the driver uses the full listing as before. This does not apply when `UseSingleCatalogAndSchema=1`.
+ ****Windows DSN options**** – The Windows DSN configuration dialog has two new checkboxes. **Enable Credentials Cache** is under **Authentication Options** for the SageMaker authentication types. **Enable Connection Caching** is under **Advanced Options**. Saving a DSN from the dialog now keeps both options.
+ ****Smaller schema listing responses**** – When the driver lists schemas, it now asks for database names only. This applies to Athena `ListDatabases` and to the AWS Glue `GetDatabases` fallback. Responses for large catalogs are smaller and faster. The schema names returned are unchanged.

### Fixes
<a name="odbc-v2-driver-release-notes-2026-11-20-fixes"></a>
+ Fixed an issue that caused the driver to report too small a byte length for declared character columns with multibyte data. For columns declared `CHAR(N)` or `VARCHAR(N)`, the driver now reports 4 bytes per character. This applies to `SQL_DESC_OCTET_LENGTH` and to the `SQLColumns` `BUFFER_LENGTH` and `CHAR_OCTET_LENGTH` fields. It applies with or without `UseWCharForStringTypes`. For example, a `VARCHAR(128)` column reports 512 instead of 128. `SQLColumns` also reports 4 bytes for a `char` column without a length.
+ Fixed an issue that caused the column size of `timestamp with time zone` columns to be reported as 65 instead of 67. This applies to result-column metadata and to `SQLColumns`. The octet length is 67, or 268 when `UseWCharForStringTypes=1`.
+ Fixed an issue that caused every later query on a connection to fail after an application set `SQL_ATTR_CURRENT_CATALOG` to an empty value. The driver now keeps the current catalog and returns `SQL_SUCCESS_WITH_INFO` with `01S02`. This issue caused intermittent Power BI on-premises data gateway refresh failures.
+ Fixed an issue that caused AWS Glue sub-catalogs, such as Amazon S3 Tables catalogs (`s3tablescatalog/<bucket>`), to appear empty. This happened when Athena metadata calls were denied. For example, this occurred under a SageMaker Unified Studio project role. The driver now reads the schemas, tables, and columns through AWS Glue. If AWS Glue also denies access, the driver skips the catalog and logs an error that names the permissions to grant.
+ Fixed an issue that caused `SQLBindCol` into an interval C type to return `22003` for every value, even for `INTERVAL '0' DAY`.
+ Fixed an issue that caused interval reads to return `22003` or `HY000` instead of the SQLSTATE that the ODBC specification defines. A value that does not fit the interval leading field now returns `22015` instead of `22003`. Reads that cannot succeed now return `07006` or `22015` instead of `HY000`. For example, this applies to a year-month interval read as `SQL_C_INTERVAL_DAY`. It also applies to a number read as `SQL_C_INTERVAL_DAY_TO_SECOND` and to a Boolean value read as a compound interval type.

  A bound read of a number whose whole part does not fit now returns `SQL_ERROR` with `22015`. Previously, it returned `SQL_SUCCESS_WITH_INFO` with no value. An example is `DOUBLE` 100.5 read as `SQL_C_INTERVAL_DAY`.
+ Fixed an issue that caused interval text with a fraction, such as `'3.5'`, to lose the fraction. The driver now reads such text as a seconds value. `'3.5'` read as `SQL_C_INTERVAL_SECOND` now returns 3.5 seconds instead of 3.
+ Fixed an issue that caused interval reads to use the wrong leading and seconds precision. `SQLBindCol` on an interval type now sets `SQL_DESC_DATETIME_INTERVAL_PRECISION` to 2. For a type with a seconds field, it also sets `SQL_DESC_PRECISION` to 6. `SQL_DESC_PRECISION` no longer raises the leading-field limit. Bound reads now check the leading field after the driver converts larger units into the target unit, for example days into hours.

  For a `SQL_C_DEFAULT` interval read, an explicit seconds precision of 0 is now kept instead of read as 6.
**Action required: interval read changes**  
If your application reads interval values, review the following cases. Each case now follows the ODBC specification and returns a different result than before.  
A leading field with more than two digits, such as `INTERVAL '100' DAY`, now returns `22015` from `SQLGetData(SQL_ARD_TYPE)`. This happens if you have not set the descriptor record. Previously, it returned 100 days. To read the value, set `SQL_DESC_DATETIME_INTERVAL_PRECISION` to 3 or more after the bind.
`INTERVAL '5' DAY` read as `SQL_C_INTERVAL_HOUR` through `SQLBindCol` now returns `22015` at the default leading precision. Previously, it returned 120 hours. To read the value, set `SQL_DESC_DATETIME_INTERVAL_PRECISION` to 3 or more after the bind.
Interval text with a fraction is read as seconds. As a result, `'3.5'` read as `SQL_C_INTERVAL_DAY` returns 0 days with `01S07` instead of 3 days. Read as a year-month type, it returns `22018`. There is no workaround.
Text that is not a valid interval value returns `22018`. Previously, `'12abc'` read as `SQL_C_INTERVAL_DAY` returned 12 days, and `'1 25:00:00'` returned 1 day.
For a `SQL_C_DEFAULT` interval read, an explicit seconds precision of 0 now returns fraction 0 with `01S07`. Previously, the driver returned six fraction digits.
`SQLBindCol` resets both precision fields, so set them after the bind.
+ Fixed an issue that caused interval reads to drop the seconds fraction. Interval types with a seconds field now default to six fraction digits, and bound and `SQL_ARD_TYPE` reads apply the application's seconds precision. For example, at precision 3, 1.123456 seconds read as `SQL_C_INTERVAL_DAY_TO_SECOND` returns fraction 123 with `01S07` instead of 123456.
+ Fixed an issue that caused interval text to be read only in part. For example, `'1 02:03:04'` read as `SQL_C_INTERVAL_HOUR` now returns 26 hours with `01S07` instead of 1 hour. Text with extra spaces or tabs keeps the value that `SQLGetData` returned before, and `SQLBindCol` now returns it too.
+ Fixed an issue that caused interval values too large for the interval structure, above 4294967295, to return a wrapped value or `22003`. They now return `22015` on every read path. A `REAL` value of 4294967296 or -4294967296 and a `DOUBLE` or `REAL` NaN read as an interval type also return `22015`. Previously, these returned 0 or `HY000`. A row with an Athena interval value above 4294967295 days now fetches, and only that value returns `22015`.
+ Fixed an issue that caused the driver to send `SQL_C_CHAR` and `SQL_C_WCHAR` interval parameters as empty text or to return `22015`. This applied to parameters bound as `SQL_INTERVAL_DAY_TO_SECOND` or `SQL_INTERVAL_YEAR_TO_MONTH`. The driver now sends the interval text and takes the leading and seconds precision from `ColumnSize` and `DecimalDigits`. Year values above 2147483647 are no longer sent as negative numbers.
+ Fixed an issue that caused `SQLFetch` to return `SQL_SUCCESS_WITH_INFO` instead of `SQL_ERROR` when a bound column conversion failed after a truncation warning.
+ Fixed an issue that caused a truncated `SQLGetData` read into `SQL_C_WCHAR` to report `SQL_NO_TOTAL` in the length indicator. The driver now reports the number of bytes still available. For example, an 8-character value reports 16 bytes on the first call. The next call reports 10 bytes for the remaining 5 characters.
+ Fixed an issue that caused `SQLColumns` to return a null `CHAR_OCTET_LENGTH` for `time with time zone`, `uuid`, `json`, and binary columns. An AWS Glue column declared `binary` is now described as `varbinary` in `SQLColumns`, the same as in query results.
+ Fixed an issue that caused the driver to crash on Linux or stop responding on Windows. This happened when an application exited without closing its connections. For example, a Python application whose `pyodbc` connection belongs to a daemon thread now exits normally.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.5.0.0
<a name="odbc-v2-driver-release-notes-2026-10-28"></a>

Released 2026-10-28

This release of the Amazon Athena ODBC 2.x driver includes changes made since version 2.4.0.0. Review the breaking changes before you upgrade. Connection parameter values that earlier versions ignored now fail the connection.

### Breaking changes
<a name="odbc-v2-driver-release-notes-2026-10-28-breaking-changes"></a>
+ ****AuthenticationType validated**** – The driver now rejects any `AuthenticationType` value that is not one of the documented values and fails the connection with `HY000` instead of falling back to IAM credentials. `Default` is now accepted as a shorter form of `Default Credentials`. For more information, see [Authentication options](odbc-v2-driver-authentication-options.md).
+ ****UseSingleCatalogAndSchema validated**** – The driver now accepts only `0` or `1` for `UseSingleCatalogAndSchema`. Any other value fails the connection with `HY000`. For more information, see [Use single catalog and schema](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-use-single-catalog-and-schema).
+ ****LogLevel validated**** – The driver now fails the connection with `HY000` for a `LogLevel` value that it does not recognize, and a driver-wide `LogLevel` other than `OFF` now requires `LogPath`. For more information, see [Logging options](odbc-v2-driver-logging-options.md).
+ ****AWS Glue catalog listing errors reported**** – When multi-catalog browsing cannot list AWS Glue catalogs for a reason other than access denied or entity not found, such as throttling, the catalog function now fails with `HY000` and a message that begins with `[AmazonAthena][GlueClientError]` instead of returning a shorter list. For more information, see [AWS Glue endpoint override](odbc-v2-driver-endpoint-overrides.md#odbc-v2-driver-endpoint-overrides-glue).
+ ****Single catalog and schema mode enforced**** – With `UseSingleCatalogAndSchema=1`, catalog functions now return only the configured `Catalog` and `Schema` without calling Athena or AWS Glue. This also prevents the Power BI error "cannot convert the value null to type Record". To list every catalog and schema, set `UseSingleCatalogAndSchema=0`. For more information, see [Use single catalog and schema](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-use-single-catalog-and-schema).
+ ****Catalog search patterns disabled under SQL\_ATTR\_METADATA\_ID**** – If you set `SQL_ATTR_METADATA_ID` to `SQL_TRUE` on the connection, catalog function arguments on its statements are now treated as identifiers rather than search patterns, so wildcard arguments no longer match.

### Improvements
<a name="odbc-v2-driver-release-notes-2026-10-28-improvements"></a>
+ ****AWS Glue endpoint override**** – Added the `GlueEndpointOverride` parameter to set the endpoint for the AWS Glue calls used in multi-catalog browsing. For more information, see [AWS Glue endpoint override](odbc-v2-driver-endpoint-overrides.md#odbc-v2-driver-endpoint-overrides-glue).
+ ****Binary column length**** – Added the `BinaryColumnLength` parameter to set the column size the driver reports for `varbinary` columns. For more information, see [Binary column length](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-binary-column-length).
+ ****Connection caching**** – Added the `EnableConnectionCaching` parameter. When set to `1`, the driver caches the result of the `GetWorkGroup` call that it makes when you connect for five minutes per driver process. For more information, see [Enable connection caching](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-enable-connection-caching).
+ ****IAM profile credentials**** – Connections that use the `IAM Profile` authentication plugin now reload credentials when the AWS credentials or config file changes for the selected profile. For more information, see [IAM profile](odbc-v2-driver-iam-profile.md).
+ ****SQLGetInfo additions**** – Added `SQL_ODBC_VER`, `SQL_XOPEN_CLI_YEAR`, `SQL_ODBC_SAG_CLI_CONFORMANCE`, and the `SQL_CONVERT_WCHAR`, `SQL_CONVERT_WVARCHAR`, and `SQL_CONVERT_WLONGVARCHAR` conversion masks.
+ ****Query error messages**** – When an Athena query fails with an empty error message, the driver now reports the state change reason that Athena returns for the query.
+ ****SQLBrowseConnect keywords**** – `SQLBrowseConnect` now lists `AuthenticationType`, `AwsProfile`, `Catalog`, `Schema`, `SessionToken`, and `Workgroup` as optional keywords.
+ ****Specific SQLSTATEs**** – Unsupported or unknown attributes and `SQLGetInfo` types, `SQLDescribeParam`, and conversion errors now return specific SQLSTATEs instead of a bare `SQL_ERROR` or a generic code.
+ ****Connection failure SQLSTATEs**** – A connection failure from the `GetWorkGroup` call made when you connect now returns `28000` for credential errors, `08004` for request errors such as a missing workgroup, `08S01` for network and request timeout errors, and `08001` otherwise.
+ ****Wide character catalog metadata**** – With `UseWCharForStringTypes=1`, `SQLColumns` and the catalog result sets now report wide character types and byte lengths. For more information, see [Use WCHAR for string types](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-use-wchar-for-string-types).
+ ****Licensing update**** – The driver license now permits redistribution of the compiled driver when it is embedded in your product.

### Fixes
<a name="odbc-v2-driver-release-notes-2026-10-28-fixes"></a>
+ Fixed an issue that could cause a result block downloaded from Amazon S3 to contain stale bytes from an aborted attempt. The driver now checks each block against the requested byte range and fails a short block with `HY000` and the message "Result set is incomplete".
+ Fixed an issue that caused `SQLColumns` to fail on tables with a `varbinary` column. The column size now comes from `BinaryColumnLength`.
+ Fixed an issue that caused `SQLColumns` to fail on tables and views with an `interval year to month` or `interval day to second` column.
+ Fixed an issue that caused `SQLSetConnectAttrW` to store an empty catalog name when `SQL_ATTR_CURRENT_CATALOG` was set with `SQL_NTS`.
+ Fixed an issue that caused `SQLRowCount` to crash when `RowCountPtr` was null.
+ Improved `SQL_C_WCHAR` output to write characters outside the Basic Multilingual Plane as surrogate pairs. Chunked `SQLGetData` is now supported on `SQL_WVARCHAR` columns, including a change of target type between calls.
+ Fixed an issue that caused `SQL_C_DEFAULT` in `SQLBindCol`, `SQLFetch`, and `SQLGetData` to be passed through unresolved.
+ Fixed an issue that caused a binary value read as hexadecimal text to end in the middle of a byte.
+ Fixed an issue that caused the sign of a negative interval to overwrite its first digit. Interval fraction digits now follow the column precision.
+ Fixed an issue that caused the `SQLParamData` token to be truncated to 32 bits on 64-bit platforms.
+ Fixed an issue that caused `SQLTables` with `SQL_ATTR_METADATA_ID` set to `SQL_TRUE` to reject a null `TableType` argument.
+ Fixed an issue that caused the octet length of `time with time zone` and `timestamp with time zone` result columns to be reported as if the columns were `VARCHAR` instead of equal to the column size when `UseWCharForStringTypes` is `0`.
+ Fixed an issue that caused date and timestamp values with an impossible day, such as February 30, to be accepted instead of returning `22018`.
+ Fixed an issue that caused `SQL_DESC_AUTO_UNIQUE_VALUE` and `SQL_DESC_CASE_SENSITIVE` to be written as 2-byte values instead of 4-byte integers.
+ Fixed an issue that caused `SQL_COLUMN_PRECISION` for floating point types to return the bit length instead of decimal digits.
+ Fixed an issue that caused a prepared `REAL` column to be named `real` while the executed result set named it `float`.
+ Fixed an issue that caused `VARBINARY` literals to use the `0x'...'` form instead of `X'...'`.
+ Fixed an issue that caused `SQLNumParams` to report a stale count after a catalog function.
+ Fixed an issue that caused a malformed `varbinary` value to fail the whole row instead of only that value.
+ Fixed an issue that caused a `SQL_C_BINARY` buffer that is too small for a string or binary value to fail instead of returning the data across `SQLGetData` calls.
+ Fixed an issue that caused chunked `SQLGetData` to report `SQL_NO_TOTAL` instead of the remaining byte count.
+ Fixed an issue that caused the driver to report asynchronous execution support that it does not provide.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.4.0.0
<a name="odbc-v2-driver-release-notes-2026-09-28"></a>

Released 2026-09-28

This release includes changes made since version 2.2.0.1.

### Fixes
<a name="odbc-v2-driver-release-notes-2026-09-28-fixes"></a>
+ Fixed an issue that caused `SQLTables` and `SQLColumns` to omit tables at approximately position 200 and later within a schema. This happened when the driver received two consecutive empty pages while paginating metadata results.
+ Fixed an issue that caused empty string filter patterns from ADO.NET applications such as Power BI to return zero rows instead of all rows. The driver now treats an empty string pattern as no restriction, which matches all values.
+ Fixed an issue that caused `SQLColumns` to fail on column types that the driver does not recognize, such as `uuid` or `json`. These columns are now reported with the SQL type `VARCHAR`. The `TYPE_NAME` column continues to report the Athena type name.
+ Fixed an issue that caused connections that use the `SageMakerBrowserIdc` authentication plugin to stop responding until the identity provider response timeout elapsed when the `SSOOIDCEndpointOverride` parameter was set.
+ Fixed an issue that caused the driver to ignore the `SSOEndpointOverride` parameter for connections that use the `BrowserSSOOIDC` authentication plugin.
+ Fixed an issue that caused connections through a proxy server to fail with Domain Name System (DNS) resolution errors when the proxy performs DNS resolution. HTTP clients that the AWS SDK creates internally now use the driver's configured proxy settings.
+ Fixed an issue that caused Transport Layer Security (TLS) certificate verification to fail on Linux when the `TrustedCerts` parameter was not set. The driver now locates the CA bundle at runtime and honors the `CURL_CA_BUNDLE` and `SSL_CERT_FILE` environment variables. The resolved CA bundle is also applied to HTTP clients that the AWS SDK creates internally.
+ Fixed an issue that prevented the Linux driver from installing on distributions with glibc 2.28, including Red Hat Enterprise Linux 8 and Rocky Linux 8. The Linux driver now builds against a glibc 2.28 baseline and requires glibc 2.28 or later. On SUSE Linux Enterprise Server 15, use SP3 or later, which provides a compatible glibc version.
+ Fixed an issue that could cause the Linux driver to crash when a host application that had already loaded a different OpenSSL library, such as an R environment, loaded the driver. The driver now restricts its exported symbols to the ODBC API so that its bundled cryptography library is not affected by the host application's OpenSSL.
+ Fixed an issue that caused the driver to send requests to identity providers without a `User-Agent` header.
**Action required: User-Agent header change**  
This release changes the driver `User-Agent` header for Athena, AWS Glue, Amazon S3, and supported identity provider requests. Windows Integrated Authentication continues to use a browser `User-Agent`.  
If you match the driver's `User-Agent` in IAM `aws:UserAgent` policy conditions, log filters, or identity provider sign-on rules, update the pattern to `*lib/AmazonAthenaODBC#*`. This pattern does not match Windows Integrated Authentication requests.
+ Fixed an issue that could cause `SageMakerBrowserIdc` and `BrowserSSOOIDC` authentication to fail on hosts that have ambient AWS credentials. The driver no longer SigV4-signs the SSO OIDC `RegisterClient` and `CreateToken` requests used by these plugins. `BrowserSSOOIDC` also no longer SigV4-signs SSO `GetRoleCredentials` requests. `CreateTokenWithIAM` requests remain SigV4-signed.
+ Fixed issues that could cause transient Amazon S3 result-fetch failures to return partial results. The issues could also cause the driver to stop responding when the stream ended with an unterminated quoted multiline CSV record. The driver now makes up to three attempts per block. Each attempt fetches the byte range from the current stream offset. Between attempts, the driver recreates the Amazon S3 client so that the retry can use refreshed credentials. Errors that are not transient, such as access denied, are returned without a retry. If the result file ends prematurely, applications now receive `SQL_ERROR` instead of partial rows followed by `SQL_NO_DATA`.
+ Fixed an issue in how the driver formats parameter values that you bind with `SQLBindParameter`. The driver now sends each value as a typed SQL literal and escapes single quotation marks within it, so a value that contains a quotation mark is no longer interpreted as part of the query. String parameters are no longer wrapped in `CAST({{value}} AS CHAR({{n}}))`. A value that contains an embedded null character is now rejected with `SQL_ERROR`. This behavior matches the Amazon Athena JDBC 3.x driver.
**Action required: trailing spaces in bound string parameters**  
Because the driver no longer sends string parameters as `CHAR` values, comparisons against them no longer ignore trailing spaces. A predicate such as `WHERE {{column}} = ?` that previously matched rows whose column values differ from the bound value only in trailing spaces now returns fewer rows. If your application depends on the earlier behavior, trim both sides of the comparison, for example `WHERE rtrim({{column}}) = rtrim(?)`.
+ Fixed an issue that caused parameters bound as null with `SQL_NULL_DATA` to be sent as values instead of as `NULL`. A null `SQL_REAL`, `SQL_FLOAT`, or `SQL_DOUBLE` parameter was sent as `0.0`. A null parameter of any other type was sent as the string `NULL`. For string parameters, this value matched rows that contain the text `NULL`. Queries that bind null date and time parameters failed. The driver now sends `NULL` for a null parameter of any type.
+ Added the optional `UserAgentPrivacyMode` connection parameter. Set this parameter to `1` to omit runtime environment metadata from the `User-Agent` header on identity provider requests, while retaining `lib/AmazonAthenaODBC#<version>`. Requests to AWS services, including Athena, AWS Glue, and Amazon S3, always include the full `User-Agent` header.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.2.0.1
<a name="odbc-v2-driver-release-notes-2026-07-06"></a>

Released 2026-07-06

### Fixes
<a name="odbc-v2-driver-release-notes-2026-07-06-fixes"></a>
+ Fixed an issue that caused some browser-based authentication requests to fail because of a missing `Content-Length` header.
+ Fixed an issue that caused query parameters to be truncated when you use `SQL_C_WCHAR` bindings.
+ The license file now includes a reference to the AWS Service Terms.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.2.0.0
<a name="odbc-v2-driver-release-notes-2026-05-29"></a>

Released 2026-05-29

### Improvements
<a name="odbc-v2-driver-release-notes-2026-05-29-improvements"></a>
+ **SageMaker authentication** – Added support for the SageMaker authentication plugins `SageMakerBrowserIdc` and `SageMakerIam`. You can now connect to your SageMaker projects and work with the data from your preferred third-party tool. For more information, see [SageMaker Browser IDC](odbc-v2-driver-sagemaker-idc.md) and [SageMaker IAM](odbc-v2-driver-sagemaker-iam.md).
+ **Multi-catalog browsing** – Added multi-catalog browsing support for lakehouse features. The driver can now discover and connect to all catalogs in federated catalog environments, enabling use of S3 Tables and catalog federation through Amazon Athena.
+ **macOS universal installer** – The macOS driver is now distributed as a single universal binary that supports both ARM and Intel architectures, simplifying installation across all Mac hardware.
+ **HTTP client migration** – Removed the libcurl dependency from ODBC binaries by migrating to the AWS SDK CRT HTTP client. The CRT client uses the platform's native TLS stack and system trust store, improving connection reliability and eliminating transitive dependencies on OpenSSL and zlib.

### Fixes
<a name="odbc-v2-driver-release-notes-2026-05-29-fixes"></a>
+ Added `ExternalId` support for STS `AssumeRole` for cross-account role assumption. The `ExternalId` is read from the AWS profile configuration.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md). On Windows, uninstall the previous version before upgrading to 2.2.0.0.

## 2.1.0.0
<a name="odbc-v2-driver-release-notes-2026-03-20"></a>

Released 2026-03-20

The Amazon Athena The Amazon Athena ODBC v2.1.0.0 driver includes security improvements. This release enhances authentication flows, query processing, and transport security. We recommend upgrading to this version as soon as possible.

### Breaking changes
<a name="odbc-v2-driver-release-notes-2026-03-20-breaking-changes"></a>
+ **SSL certificate validation enabled by default** – The driver now enforces SSL certificate verification when connecting to identity providers. If you use a local identity provider without a valid SSL certificate, you must explicitly set `SSL_Insecure=1` in your connection string. For more information, see [SSL insecure (IdP)](odbc-v2-driver-common-authentication-parameters.md#odbc-v2-driver-common-authentication-parameters-ssl-insecure-idp).
+ **TLS 1.2 minimum enforced** – The driver no longer accepts TLS 1.0 or TLS 1.1 connections to identity providers. All IdP connections now require TLS 1.2 or later.
+ **BrowserSSOOIDC authentication flow updated** – The BrowserSSOOIDC plugin now uses Authorization Code with PKCE instead of Device Code Authorization. A new optional parameter `listen_port` (default 7890) is available for the OAuth 2.0 callback server. You may need to allowlist this port on your network. The default scope has changed to `sso:account:access`. For more information, see [Browser SSO OIDC](odbc-v2-driver-browser-sso-oidc.md).

### Improvements
<a name="odbc-v2-driver-release-notes-2026-03-20-improvements"></a>
+ **BrowserSSOOIDC** – Migrated from Device Code flow to Authorization Code with PKCE for improved security.
+ **BrowserAzureAD** – Added PKCE (Proof Key for Code Exchange) to the OAuth 2.0 authorization flow to prevent authorization code interception attacks.
+ **BrowserSAML** – Added RelayState CSRF protection to prevent SAML token injection attacks.
+ **Credentials cache** – Starting in v2.1.0.0, cached credentials are stored as plaintext JSON in the `user-profile/.athena-odbc/` directory with file permissions restricted to the owning user, consistent with how the AWS CLI protects locally stored credentials.
+ **IAM Profile** – Added support for `EcsContainer` and `Environment` credential sources in addition to the existing `Ec2InstanceMetadata`.
+ **Connection string parser** – Implemented proper ODBC `}}` escape handling.
+ **Catalog queries** – Added SQL identifier escaping for schema names and table patterns.
+ **ODBC pattern matching** – Replaced regex-based matching with direct ODBC LIKE wildcard matcher.
+ **XML parsing** – Added recursion depth limit (100 levels) and size limit (1MB) for SAML tokens.
+ **ADFS authentication** – Added response size limit (200KB) for ADFS server responses.

### Fixes
<a name="odbc-v2-driver-release-notes-2026-03-20-fixes"></a>
+ Fixed improper neutralization of special elements in authentication components that could allow code execution or authentication flow redirection via crafted connection parameters. Affects BrowserSSOOIDC, BrowserAzureAD, and BrowserSAML plugins.
+ Fixed improper neutralization of special elements in query processing components that could allow denial of service or SQL injection via crafted table metadata.
+ Fixed improper certificate validation when connecting to identity providers.
+ Fixed missing authentication security controls in browser-based authentication flows, including PKCE for OAuth, CSRF protection for SAML, secure credential caching, and exclusive callback port binding.
+ Fixed uncontrolled resource consumption in parsing components that could allow denial of service via crafted input patterns, unbounded server responses, or deeply nested XML payloads.
+ Fixed an issue where `SQLColumns` and `SQLTables` returned no results when using `UseSingleCatalogAndSchema=1` with cross-account federated catalogs in Power BI Import mode.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.6.0
<a name="odbc-v2-driver-release-notes-2025-11-21"></a>

Released 2025-11-21

### Improvements
<a name="odbc-v2-driver-release-notes-2025-11-21-improvements"></a>
+ **Browser Trusted Identity Propagation authentication plugin** – Added a new authentication plugin to support browser-based OpenID Connect (OIDC) authentication with trusted identity propagation. This plugin provides a seamless authentication experience by handling the complete OAuth 2.0 flow through your default browser, automatically fetching the JSON Web Token (JWT), and integrating with trusted identity propagation. The plugin is specifically designed for single-user desktop environments. For information on enabling and using trusted identity propagation, see [What is trusted identity propagation?](https://docs.aws.amazon.com/singlesignon/latest/userguide/trustedidentitypropagation-overview.html).
+ **Enhanced logging framework** – Significantly improved the driver's logging mechanism by: 
  + Introducing more granular log levels beyond basic 0/1 options
  + Removing redundant log statements
  + Optimizing the logging framework to include diagnostically relevant information
  + Addressing performance issues that were causing operational delays
  + Reducing excessive log file generation when logging is enabled

### Fixes
<a name="odbc-v2-driver-release-notes-2025-11-21-fixes"></a>
+ **Result fetcher optimization** – Fixed an issue where fetch size parameter limitations were incorrectly applied to both streaming and non-streaming result fetchers. The limitation is now correctly applied only to non-streaming result fetchers.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.5.1
<a name="odbc-v2-driver-release-notes-2025-10-13"></a>

Released 2025-10-13

### Fixes
<a name="odbc-v2-driver-release-notes-2025-10-13-fixes"></a>

The Amazon Athena ODBC v2.0.5.1 driver contains the following fixes to browser-based authentication plugins.
+ Implemented validation for login URL and schema checking.
+ Improved browser launch mechanism on Linux to utilize system APIs, resulting in improved stability and security.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.5.0
<a name="odbc-v2-driver-release-notes-2025-09-10"></a>

Released 2025-09-10

### Improvements
<a name="odbc-v2-driver-release-notes-2025-09-10-improvements"></a>
+ **JWT Trusted Identity Provider (TIP) authentication plugin** – Added a new authentication plugin to support JWT Trusted Identity Provider (TIP) integration with ODBC drivers. This authentication type allows you to use a JSON web token (JWT) obtained from an external identity provider as a connection parameter to authenticate with Athena. With TIP, identity context is added to an IAM role to identify the user requesting access to AWS resources. For information on enabling and using TIP, see [What is Trusted Identity Propagation?](https://docs.aws.amazon.com/singlesignon/latest/userguide/trustedidentitypropagation-overview.html).
+ **Custom SSO admin endpoints support** – Added support for custom SSO Admin endpoints in the ODBC driver. This enhancement allows you to specify your own endpoints for SSO services when running ODBC behind VPCs.
+ **AWS SDK version update** – We have updated the AWS SDK version used in the driver to 2.32.16 and have updated the project dependencies for release 2.0.5.0.

## 2.0.4.0
<a name="odbc-v2-driver-release-notes-2025-06-17"></a>

Released 2025-06-17

The Amazon Athena ODBC v2.0.4.0 driver contains the following improvements and fixes.

### Improvements
<a name="odbc-v2-driver-release-notes-2025-06-17-improvements"></a>
+ **Result Fetcher** – The driver now automatically selects the method to download query results. This removes the need to manually configure the fetcher in most situations. For more information, see [Result fetcher](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-result-fetcher).
+ Curl Library has been updated to 8.12.1.

### Fixes
<a name="odbc-v2-driver-release-notes-2025-06-17-fixes"></a>
+ Fixed proxy configuration for IAM profile when connecting to STS. The fix allows IAM Profile to be used for successful authentication.
+ Read all additional configuration options for IAM profile with authentication plugins. This includes `UseProxyForIdP`, `SSL_Insecure`, `LakeformationEnabled`, and `LoginToRP` to resolve misconfigurations for the affected plugins.
+ Fixed round function by allowing it to take in an optional 2nd parameter. It successfully processes queries containing the escape syntax.
+ Fixed column size for `TIME WITH TIME ZONE` and `TIMESTAMP WITH TIME ZONE` data types. Values with timestamp and timezone data type will not get truncated.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.3.0
<a name="odbc-v2-driver-release-notes-2024-04-08"></a>

Released 2024-04-08

The Amazon Athena ODBC v2.0.3.0 driver contains the following improvements and fixes.

### Improvements
<a name="odbc-v2-driver-release-notes-2024-04-08-improvements"></a>
+ Added MFA support for the Okta authentication plugin on Linux and Mac platforms.
+ Both the `athena-odbc.dll` library and the `AmazonAthenaODBC-2.x.x.x.msi` installer for Windows are now signed.
+ Updated the CA certificate `cacert.pem` file that is installed with the driver.
+ Improved the time required to list tables under Lambda catalogs. For `LAMBDA` catalog types, the ODBC driver can now submit a [SHOW TABLES](show-tables.md) query to get a list of available tables. For more information, see [Use query to list tables](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-use-query-to-list-tables).
+ Introduced the `UseWCharForStringTypes` connection parameter to report string data types using `SQL_WCHAR` and `SQL_WVARCHAR`. For more information, see [Use WCHAR for string types](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-use-wchar-for-string-types).

### Fixes
<a name="odbc-v2-driver-release-notes-2024-04-08-fixes"></a>
+ Fixed a registry corruption warning that occurred when the Get-OdbcDsn PowerShell tool was used.
+ Updated the parsing logic to handle comments at the start of query strings.
+ Date and timestamp data types now allow zero in the year field. 

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.2.2
<a name="odbc-v2-driver-release-notes-2024-02-13"></a>

Released 2024-02-13

The Amazon Athena ODBC v2.0.2.2 driver contains the following improvements and fixes.

### Improvements
<a name="odbc-v2-driver-release-notes-2024-02-13-improvements"></a>
+ Added two connection parameters, `StringColumnLength` and `ComplexTypeColumnLength`, that you can use to change the default column length for string and complex data types. For more information, see [String column length](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-string-column-length) and [Complex type column length](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-complex-type-column-length).
+ Support has been added for the Linux and macOS (Intel and ARM) operating systems. For more information, see [Linux](odbc-v2-driver-getting-started-linux.md) and [macOS](odbc-v2-driver-getting-started-macos.md).
+ AWS-SDK-CPP has been updated to the 1.11.245 tag version.
+ The curl library has been updated to the 8.6.0 version.

### Fixes
<a name="odbc-v2-driver-release-notes-2024-02-09-fixes"></a>
+ Resolved an issue that cause incorrect values to be reported in result-set metadata for string-like data types in the precision column.

To download the ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.2.1
<a name="odbc-v2-driver-release-notes-2023-12-07"></a>

Released 2023-12-07

The Amazon Athena ODBC v2.0.2.1 driver contains the following improvements and fixes.

### Improvements
<a name="odbc-v2-driver-release-notes-2023-12-07-improvements"></a>
+ Improved ODBC driver thread safety for all interfaces.
+ When logging is enabled, datetime values are now recorded with millisecond precision.
+ During authentication with the [Browser SSO OIDC](odbc-v2-driver-browser-sso-oidc.md) plugin, the terminal now opens to display the device code to the user.

### Fixes
<a name="odbc-v2-driver-release-notes-2023-12-07-fixes"></a>
+ Resolved a memory release issue that occurred when parsing results from the streaming API.
+ Requests for the interfaces `SQLTablePrivileges()`, `SQLSpecialColumns()`, `SQLProcedureColumns()`, and `SQLProcedures()` now return empty result sets.

To download the ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.2.0
<a name="odbc-v2-driver-release-notes-2023-10-17"></a>

Released 2023-10-17

The Amazon Athena ODBC v2.0.2.0 driver contains the following improvements and fixes.

### Improvements
<a name="odbc-v2-driver-release-notes-2023-10-17-improvements"></a>
+ File cache feature added for the Browser Azure AD, Browser SSO OIDC, and Okta browser-based authentication plugins.

  BI Tools like Power BI and browser-based plugins use multiple browser windows. The new file cache connection parameter enables temporary credentials to be cached and reused between the multiple processes opened by BI applications.
+ Applications can now query information about the result set after a statement is prepared.
+ Default connection and request timeouts have been increased for use with slower client networks. For more information, see [Connection timeout](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-connection-timeout) and [Request timeout](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-request-timeout).
+ Endpoint overrides have been added for SSO and SSO OIDC. For more information, see [Endpoint overrides](odbc-v2-driver-endpoint-overrides.md).
+ Added a connection parameter to pass a URI argument for an authentication request to Ping. You can use this parameter to bypass the Lake Formation single role limitation. For more information, see [Ping URI param](odbc-v2-driver-ping.md#odbc-v2-driver-ping-uri-param). 

### Fixes
<a name="odbc-v2-driver-release-notes-2023-10-17-fixes"></a>
+ Fixed an integer overflow issue that occurred when using the row-based binding mechanism.
+ Removed timeout from the list of required connection parameters for the Browser SSO OIDC authentication plugin.
+ Added missing interfaces for `SQLStatistics()`, `SQLPrimaryKeys()`, `SQLForeignKeys()`, and `SQLColumnPrivileges()`, and added the ability to return empty result sets upon request.

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download). For connection information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).

## 2.0.1.1
<a name="odbc-v2-driver-release-notes-2023-08-10"></a>

Released 2023-08-10

The Amazon Athena ODBC v2.0.1.1 driver contains the following improvements and fixes.

### Improvements
<a name="odbc-v2-driver-release-notes-2023-08-10-improvements"></a>
+ Added URI logging to the Okta authentication plugin.
+ Added the preferred role parameter to the external credentials provider plugin.
+ Adding handling for the profile prefix in the profile name of AWS configuration file. 

### Fixes
<a name="odbc-v2-driver-release-notes-2023-08-10-fixes"></a>
+ Corrected a AWS Region use issue that occurred when working with Lake Formation and AWS STS clients.
+ Restored missing partition keys to the list of table columns.
+ Added the missing `BrowserSSOOIDC` authentication type to the AWS profile. 

To download the new ODBC v2 driver, see [ODBC 2.x driver download](odbc-v2-driver.md#odbc-v2-driver-download).

## 2.0.1.0
<a name="odbc-v2-driver-release-notes-2023-06-29"></a>

Released 2023-06-29

Amazon Athena releases the ODBC v2.0.1.0 driver.

Athena has released a new ODBC driver that improves the experience of connecting to, querying, and visualizing data from compatible SQL development and business intelligence applications. The latest version of the Athena ODBC driver supports the features of the existing driver and is straightforward to upgrade. The new version includes support for authenticating users through [AWS IAM Identity Center](https://aws.amazon.com/iam/identity-center/). It also offers the option to read query results from Amazon S3, which can make query results available to you sooner.

For more information, see [Amazon Athena ODBC 2.x](odbc-v2-driver.md).