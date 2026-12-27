

# Release notes

## 4.1.0.0
<a name="odbc-v4-driver-release-4-1-0-0"></a>

Released 2026-12-19

### Improvements
<a name="odbc-v4-driver-release-4-1-0-0-improvements"></a>
+ ****Windows 32-bit installer**** – Added a Windows 32-bit installer, `AmazonAthenaODBC-4.1.0.0-windows-x86.msi`, with the driver name `Amazon Athena ODBC (x86)`. For more information, see [Windows](odbc-v4-driver-getting-started-windows.md) and [ResultFetcher](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-result-fetcher).
+ ****SageMaker sign-in endpoint override**** – Added the `SageMakerSignInEndpointOverride` connection parameter for `SageMakerBrowserIdc` authentication. For more information, see [SageMaker sign-in endpoint override](odbc-v4-driver-endpoint-overrides.md#odbc-v4-driver-endpoint-overrides-sagemaker-signin).
+ ****Parameters bound through descriptors**** – Applications can now bind parameters through the application parameter descriptor (APD) and implementation parameter descriptor (IPD) fields without calling `SQLBindParameter`.
+ ****Installer license**** – The installers now include the AWS IP License, which also permits redistributing the driver solely in compiled form and as embedded in your product. For the full terms, see the [license agreement](https://aws-analytics-downloads-us-east-1.s3.us-east-1.amazonaws.com/athena/ODBC/v4.1.0.0/LICENSE.txt).

### Fixes
<a name="odbc-v4-driver-release-4-1-0-0-fixes"></a>
+ ****Workgroup with SageMaker connections**** – Fixed an issue where `SageMakerBrowserIdc` authentication failed for projects that have more than one Athena connection. For more information, see [Workgroup for projects with several Athena connections](odbc-v4-driver-sagemaker-idc.md#odbc-v4-driver-sagemaker-idc-workgroup).
+ ****SageMaker sign-in host**** – Fixed an issue where `SageMakerBrowserIdc` authentication failed because the sign-in call went to the Amazon DataZone API host, which rejected it. For more information, see [Sign-in host and outbound access](odbc-v4-driver-sagemaker-idc.md#odbc-v4-driver-sagemaker-idc-sign-in-host).
+ ****Credential errors on macOS**** – Fixed an issue on macOS (arm64) where the application could abort instead of receiving an ODBC error when credential retrieval failed during connection.
+ ****TrustedCerts on Windows**** – Fixed an issue where the Windows driver ignored `TrustedCerts`. The Windows driver verifies certificates with the Windows certificate store and now rejects a `TrustedCerts` value when it verifies a certificate. For more information, see [Trusted CA certificate](odbc-v4-driver-advanced-options.md#odbc-v4-driver-advanced-options-trusted-ca-certificate).
+ ****SQLFetch length and indicator**** – Fixed an issue where `SQLFetch` did not write a bound column's length when the application row descriptor (ARD) record set only `SQL_DESC_OCTET_LENGTH_PTR`, and wrote it to the indicator when it set only `SQL_DESC_INDICATOR_PTR`.
+ ****Interval structure parameters**** – Fixed an issue where the driver sent an interval structure bound as a parameter without checking its fields. `SQLExecute` now rejects an out-of-range value.
+ ****Negative scale**** – Fixed an issue where `SQLBindParameter` accepted a negative `DecimalDigits` for `SQL_DECIMAL` and `SQL_NUMERIC` parameters and sent the value with digits removed. It now returns an error.
+ ****SQL\_C\_NUMERIC reads with a negative scale**** – Fixed an issue where a `SQL_C_NUMERIC` read with a negative ARD scale returned a truncated value with a warning when a nonzero whole digit was dropped. It now returns an error.
+ ****SQL\_C\_NUMERIC descriptor checks**** – Fixed an issue where an out-of-range precision or scale on a `SQL_C_NUMERIC` ARD record was silently truncated, so reads could return a wrong value.
+ ****Descriptors on macOS**** – Fixed an issue on macOS (iODBC) where `SQLSetStmtAttr` could assign a descriptor that another statement implicitly allocated.
+ ****Rebinding after a parameter reset**** – Fixed an issue where a prepared statement failed after its parameters were reset with `SQLFreeStmt(SQL_RESET_PARAMS)`, bound again, and run with `SQLExecute`.
+ ****Separate length and indicator variables**** – Fixed an issue where `SQLExecute` read only the indicator for a parameter whose length and indicator pointers point to different variables, so an indicator of 0 sent an empty string.
+ ****Interval parameters set through descriptors**** – Fixed an issue where the driver sent character data as an empty string for a parameter whose IPD record was set to an interval type through descriptor calls.
+ ****Binary parameters**** – Fixed an issue where the driver sent the C buffer's raw bytes for a binary parameter bound with a C type other than a character or binary type. `SQLExecute` now returns an error.
+ ****Interval reads on engine version 3**** – Fixed an issue where interval values read into `SQL_C_INTERVAL_*` targets on engine version 3 could fail when a lower-order field was dropped. The driver now returns the value with a truncation warning.
+ ****Zero values with the Arrow result fetcher**** – Fixed an issue where a zero `DECIMAL` or `UBIGINT` value read as `SQL_C_NUMERIC` at a scale far below its source scale returned an error.
+ ****IPD record checks**** – Fixed an issue where an IPD record accepted a C-only type or an out-of-range precision.

## 4.0.0.0
<a name="odbc-v4-driver-release-4-0-0-0"></a>

Version `4.0.0.0` adds DuckDB support and continues to support engine version 3.

New functionality includes automatic routing for the workgroup engine and result storage, the `EngineVersion` parameter, managed-result Arrow streaming, DuckDB type conversion, and engine-specific SQL escape processing.

This version adds DSN query timeouts and execution cancellation, supports wide type reporting through the Unicode-types option, and changes the polling defaults described in the migration guide.

Result metadata distinguishes views from tables, and Arrow write results can supply the affected-row count through `SQLRowCount`.

For compatibility changes and required configuration checks, see [Migrate from ODBC 2.x](odbc-v4-driver-migrating.md).