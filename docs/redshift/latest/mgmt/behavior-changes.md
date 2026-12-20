

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Behavior changes in Amazon Redshift

As Amazon Redshift continues to evolve and improve, certain changes in behavior are introduced to enhance performance, security, and user experience. This page serves as a comprehensive resource for you to stay informed about these critical updates, take actions, and avoid potential disruptions to your workloads.

## Upcoming behavior changes
<a name="upcoming-behavior-changes"></a>

The following describes upcoming behavior changes.

**Topics**
+ [Amazon Redshift reports Iceberg tables with a dedicated ICEBERG TABLE subtype in SHOW TABLES starting with Patch 208](#iceberg-show-tables-subtype-patch208)
+ [Changes to Text and CSV external table scan behavior starting with Patch 208](#text-csv-scan-changes-patch208)
+ [Enhancements to Amazon Redshift materialized views (MVs) starting with patch release P206](#mv-enhancements-patch206)
+ [Amazon Redshift copies the most recent existing snapshot when cross-region snapshot copy is enabled after October 30, 2026](#crc-autocopy-existing-backup)
+ [SUPER data type supports larger individual strings starting with Patch 206](#super-large-strings-patch206)
+ [AWS KMS key permission enforcement for Amazon Redshift Serverless APIs after August 17, 2026](#kms-permission-serverless-aug2026)
+ [Amazon Redshift enforces user lockout after multiple failed login attempts starting with Patch 208](#user-lockout-patch208)
+ [Iceberg DELETE on Lake Formation tables requires DELETE permission starting with Patch 202](#iceberg-delete-lf-permission-patch202)
+ [Amazon Redshift Serverless preserves zero-ETL and S3 event integrations on snapshot restore starting with Patch 202](#serverless-restore-integrations-patch202)
+ [End of support for the Amazon Redshift ODBC 1.x driver on December 31, 2026](#odbc1x-deprecation-dec2026)
+ [Scalar Python UDFs will reach end of support after June 30, 2026](#python-udf-jun2026)
+ [Materialized View (MV) Auto-REFRESH Behavior Change after February 27, 2026](#autorefresh-feb272026)
+ [Amazon Redshift won’t support functions that access consumer information through datasharing after February 16, 2026](#datasharing-feb2026)
+ [Minimum Transport Layer Security (TLS) version changes effective starting October 31, 2026](#tls-changes-oct2026)
+ [Amazon Redshift won’t support the creation of new scalar Python UDFs after October 30, 2025](#python-udf-oct2025)

### Amazon Redshift reports Iceberg tables with a dedicated ICEBERG TABLE subtype in SHOW TABLES starting with Patch 208
<a name="iceberg-show-tables-subtype-patch208"></a>

Starting with Patch 208, the `SHOW TABLES` command in Amazon Redshift returns the `table_subtype` as `ICEBERG TABLE` instead of `DATA CATALOG TABLE` for AWS Glue Data Catalog Iceberg tables. This change does not cover Iceberg tables that you access through a resource link; they continue to report `DATA CATALOG TABLE` as the `table_subtype`. For all other tables, the `table_subtype` remains unchanged.

If you have applications, scripts, or tools that rely on a specific value of `table_subtype`, update them accordingly.

For more information about the `SHOW TABLES` command, see [SHOW TABLES](https://docs.aws.amazon.com/redshift/latest/dg/r_SHOW_TABLES.html) in the *Amazon Redshift Database Developer Guide*.

### Changes to Text and CSV external table scan behavior starting with Patch 208
<a name="text-csv-scan-changes-patch208"></a>

Starting with [Amazon Redshift patch 208](https://docs.aws.amazon.com/redshift/latest/mgmt/cluster-versions.html), Amazon Redshift begins rolling out changes to eligible Text and OpenCSV external-table scans on Serverless workgroups and RG provisioned clusters. When these changes apply, field-conversion and parsing results follow the behaviors described below. Unless otherwise noted, the changes apply to both Text and OpenCSV external tables. The changes to OpenCSV field and record handling align with OpenCSV format standards. If you experience unexpected results, contact [AWS Support](https://console.aws.amazon.com/support/home#/case/create).

#### 1. Additional field values and formats are supported
<a name="text-csv-additional-values-patch208"></a>

**Additional Boolean values are accepted.**

Text and OpenCSV fields mapped to a `BOOLEAN` column now also recognize `1/y/yes` as `true` and `0/n/no` as `false`. Previously, only `t/true` and `f/false` were recognized. For example, `yes` and `0` now return `TRUE` and `FALSE`, respectively, instead of `NULL`.

**Additional DATE and TIMESTAMP formats and ranges are accepted.**

Text and OpenCSV fields mapped to `DATE` or `TIMESTAMP` columns now accept additional [automatically recognized date and time formats](https://docs.aws.amazon.com/redshift/latest/dg/automatic-recognition.html). Values with years greater than 32767 are also accepted when they are within the [supported range](https://docs.aws.amazon.com/redshift/latest/dg/r_Datetime_types.html) of the data type. Previously, the scan returned `NULL` for fields using these additional formats and for valid values with years greater than 32767. For example, `Dec 25 2017` in a `DATE` column now returns `2017-12-25` instead of `NULL`.

#### 2. Data conversion and error handling changes
<a name="text-csv-conversion-error-patch208"></a>

**TIMESTAMP values without a date now return NULL.**

A time without a date in a Text or OpenCSV field mapped to `TIMESTAMP` previously returned an incorrect timestamp. For example, `12:30:45` now returns `NULL` instead of a full `TIMESTAMP` value with year `36040`.

**Out-of-range integer and floating-point values return an error.**

Previously, the scan returned the minimum or maximum supported value, `NULL`, or infinity, depending on the file format and column type. Decimal columns are unchanged. For example, `40000` in a `SMALLINT` column and `1e400` in a `DOUBLE PRECISION` column now results in the query failing with an `Overflow` or `Numeric value ... out of range` error, depending on the column type.

#### 3. Returned field and row values changes
<a name="text-csv-field-row-values-patch208"></a>

**Missing trailing string fields return NULL.**

When a Text or OpenCSV row has fewer fields than the target table, all missing trailing string fields now return `NULL`. Previously, only the first missing field returned `NULL`, while subsequent missing fields returned empty strings (`''`). For example, scanning the row `'abc'` into a four-column `VARCHAR` table now returns `('abc', NULL, NULL, NULL)` instead of `('abc', NULL, '', '')`.

**OpenCSV character fields preserve leading whitespace in field values.**

Previously, leading spaces were removed. For example, a `VARCHAR` field containing `' hello'` now returns `' hello'` instead of `'hello'`. The existing behavior for external tables that use the Text file format is unchanged.

**Empty unquoted OpenCSV string fields return an empty string.**

This change applies only to unquoted interior or trailing fields mapped to character columns. Unquoted empty fields mapped to non-character columns continue to return `NULL`. For example, with four `VARCHAR` columns, the row `a,,c,` now returns empty strings for the second and fourth fields instead of `NULL`. To return `NULL` for empty character fields, set the `serialization.null.format` table property to an empty string. The existing behavior for external tables that use the Text file format is unchanged.

#### 4. Quote, escape, and line-ending behavior changes
<a name="text-csv-quote-escape-patch208"></a>

**A dangling Text escape at the end of a file is preserved.**

For Text tables that use `escape.delim`, an escape character that is the file's final byte is treated as literal data. Previously, the final escape character was removed. For example, a file ending in `a\` now returns `a\` instead of `a`.

**Doubled quotes return one literal quote.**

In an OpenCSV field, each doubled quote (`""`) now returns one literal quote (`"`), including at field boundaries. Previously, some interior doubled quotes were returned as two quotes, while doubled quotes at field boundaries were removed. For example, `"a""b"` now returns `a"b` instead of `a""b`, and `"""hello"""` now returns `"hello"` instead of `hello`.

**Unmatched quotes return NULL for the remaining fields.**

For OpenCSV tables, if the `wholeFile` SerDe property isn't set to `true`, an unescaped quote that remains unmatched at the end of a physical record causes that field and every subsequent field to return `NULL`. Earlier fields are preserved, and parsing resumes after the record terminator. When `wholeFile` is set to `true`, an open quote can span physical lines. For example, `a,b"c,d` now returns `('a', NULL, NULL)`. Previously, the unmatched field consumed the following delimiter and returned `('a', 'b"c,d', NULL)`.

**A dangling escape in an unquoted OpenCSV field is removed.**

For OpenCSV tables configured with an escape character, a trailing escape character in an unquoted field is removed, and the preceding data is returned. Inside an unclosed quoted field, that field and all subsequent fields return `NULL`. For example, an unquoted field containing `a\` now returns `a` instead of `NULL`.

**OpenCSV line terminators end the record after an escape character.**

CR, LF, or CRLF immediately following an escape character now ends the physical record. For example, if one line contains `a\` and the next contains `b,c`, a two-column table returns `(a, NULL)` and `(b, c)`.

#### 5. External table property precedence and validation changes
<a name="text-csv-property-precedence-patch208"></a>

**`line.delim="0"` uses CR, LF, and CRLF as record terminators.**

Previously, the scan failed when this property resolved to the NUL byte. NUL is now ignored and the standard record terminators are used. This change applies to Text and OpenCSV tables.

**Conflicting delimiter, quote, and escape properties cause an error.**

Text and OpenCSV Table scans now fail with an error if the same character is configured for conflicting delimiter, quote, or escape roles. For example, an OpenCSV table can no longer use `,` for both `separatorChar` and `quoteChar`.

**OpenCSV tables use one escape property.**

Previously, both properties were processed when both were configured. Now, a nonempty `escapeChar` takes precedence over `escape.delim`. If `escapeChar` is not configured or is empty, `escape.delim` is used. If neither property is configured, backslash (`\`) is used as the default escape character. Setting `escapeChar` to `0` disables escaping and still takes precedence over `escape.delim`. For example, if `escapeChar` is backslash and `escape.delim` is `~`, only backslash is used.

**Text tables use serialization.format when field.delim is empty or not set.**

A nonempty `field.delim` takes precedence. Previously, the default Ctrl-A (`0x01`) delimiter was used instead of `serialization.format`. These properties don't apply to OpenCSV tables. For example, with `serialization.format="|"` and no `field.delim`, the Text row `a|b` now returns `a` and `b` as separate fields instead of returning `a|b` as one field.

**Recommended action**

The Text and OpenCSV changes are rolling out with Amazon Redshift patch 208. Before querying Text or OpenCSV external tables on patch 208 or later, review the behavior changes, verify your external-table properties, and test affected queries and downstream applications. If you experience unexpected results, contact [AWS Support](https://console.aws.amazon.com/support/home#/case/create).

### Enhancements to Amazon Redshift materialized views (MVs) starting with patch release P206
<a name="mv-enhancements-patch206"></a>

#### I. Enhancements to auto refresh of Amazon Redshift Materialized Views
<a name="mv-auto-refresh-enhancements-patch206"></a>

**Enhancement to MV auto refresh interval**

We are introducing a new feature that allows you to configure the auto refresh interval of an Amazon Redshift MV. This gives you fine-grained control over how frequently each MV is refreshed. The refresh interval defaults to 5minutes. As a result, your existing auto refresh MVs may refresh more or less frequently depending on your workload. Please refer to the Recommended Actions section below for details.

**Inspecting Refresh Intervals**

You can view the refresh interval configured for your MVs using the following system views:

The columns `autorefresh_interval` and `has_default_autorefresh_interval` in the system views `STV_MV_INFO`, `SVV_MV_INFO` are self-descriptive. Note: Both system views contain the same information. The default auto refresh interval after this enhancement is 5 minutes.

**Recommended Actions**
+ Review the updated documentation for refreshing a materialized views here: [Refreshing a materialized view](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-refresh.html)
+ If you want all auto refresh MVs to refresh more or less frequently - `ALTER SYSTEM SET default_mv_auto_refresh_interval = <seconds>`
+ If you want some MVs to refresh more or less frequently - `ALTER MATERIALIZED VIEW <mv> AUTO REFRESH YES INTERVAL <seconds>`
+ If your auto refresh interval setting impacts other workload on your cluster, you can:

  1. Resize up. See the documentation on resizing Amazon Redshift provisioned clusters for more details: [Resizing clusters](https://docs.aws.amazon.com/redshift/latest/mgmt/resizing-cluster.html)

  1. Increase MaxRPU for serverless. See the documentation on resizing Amazon Redshift serverless workgroups for more details: [Serverless capacity](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html#serverless-auto-optimization)

  1. Enable concurrency scaling or increase number of clusters using `max_concurrency_scaling_clusters`. See the documentation on Amazon Redshift Concurrency Scaling for more details.
+ Review the Amazon Redshift Big Data blogs on the best practices for resizing your Amazon Redshift provisioned cluster or your Amazon Redshift serverless workgroup. See these blogs to get started:
  + [Architecture patterns to optimize Amazon Redshift performance at scale](https://aws.amazon.com/blogs/big-data/architecture-patterns-to-optimize-amazon-redshift-performance-at-scale/)
  + [Accelerate resizing of Amazon Redshift clusters with enhancements to classic resize](https://aws.amazon.com/blogs/big-data/accelerate-resizing-of-amazon-redshift-clusters-with-enhancements-to-classic-resize/)

#### II. Changes to Vacuum of Amazon Redshift tables with dependent Materialized Views
<a name="mv-vacuum-changes-patch206"></a>

This is the list of changes impacting Vacuum operations on Amazon Redshift Managed Storage (RMS) base tables of MVs:
+ **Increased Performance:** We have optimized vacuum and MV refresh interaction such that MV refresh stays incremental even after vacuum delete is run. This improves MV refresh performance significantly. Vacuum will not delete rows which are required by incremental refreshing MVs until system threshold is reached. Once this threshold is reached, vacuum runs at higher priority to free up your storage. As a result, some MVs may full recompute on next refresh.
+ **New VACUUM ... FORCE option:** If you need vacuum to reclaim all deleted rows, we also introduce a new user-facing SQL command, `VACUUM ... FORCE`. This allows you to explicitly trigger a vacuum that reclaims all deleted rows in the table, giving you more control in maintenance scenarios. It marks dependent MVs for a full recompute on next refresh; second, it vacuums base tables.

**Recommended Actions**
+ Review the updated documentation for the Amazon Redshift VACUUM command: [VACUUM](https://docs.aws.amazon.com/redshift/latest/dg/r_VACUUM_command.html)
+ In case your workload has MVs and your workload depends on vacuum delete to reclaim all rows, please review if for this workload `VACUUM ... FORCE` is a better option. Otherwise, no action is required on your part.

### Amazon Redshift copies the most recent existing snapshot when cross-region snapshot copy is enabled after October 30, 2026
<a name="crc-autocopy-existing-backup"></a>

When you enable cross-region snapshot copy on a cluster or serverless namespace, Amazon Redshift now automatically copies the most recent existing snapshot, whether they are System created automated snapshots or User created Manual snapshots, to the destination AWS Region within a few minutes. Previously, only snapshots created after enablement were copied to the destination region, meaning customers had to wait for the next scheduled snapshot before having disaster recovery protection in the destination region.

You may be impacted by this if you enable cross-region snapshot copy on clusters that already have existing snapshots. The most recent snapshot is copied immediately, and cross-region data transfer charges begin within minutes of enablement rather than after the next scheduled backup.

This behavior applies to both Amazon Redshift provisioned clusters and Amazon Redshift Serverless.

No action is required. This is an improvement to the existing cross-region snapshot copy feature that provides faster disaster recovery protection.

### SUPER data type supports larger individual strings starting with Patch 206
<a name="super-large-strings-patch206"></a>

Starting with Patch 206, Amazon Redshift supports individual strings up to 16,000,000 bytes within the SUPER data type (used to store semistructured data). This limit also applies to in-memory string operations. To use this capability, create a database parameter group and set the `enable_large_strings_opt_in` parameter to `Yes`. Then, attach the parameter group to your data warehouse. For provisioned clusters, you must reboot the cluster to apply the parameter change.

This change might affect you if you use SUPER data types to store large JSON documents. It might also affect you if your workloads rely on `VARCHAR(MAX)` in views, user-defined functions (UDFs), or stored procedures that process strings longer than 65,535 bytes.

When you set `enable_large_strings_opt_in` to `Yes`, in-memory operations resolve `VARCHAR(MAX)` to `VARCHAR(16000000)`. These operations include `CAST`, views, UDFs, and stored procedures. They can then process strings longer than 65,535 bytes. This change doesn't affect persistent storage for VARCHAR columns. `CREATE TABLE` with `VARCHAR(MAX)` continues to create `VARCHAR(65535)` columns. When you set the parameter to `No`, Amazon Redshift preserves the existing behavior of your data warehouse. To check the current state of your data warehouse, run `SELECT is_large_string_enabled();`.

When you set `enable_large_strings_opt_in` to `Yes`:
+ `COPY` and `INSERT` into SUPER columns support sizes larger than the previous 65,535-byte limit. String functions such as `JSON_PARSE`, `JSON_SERIALIZE`, and `LISTAGG` also support these larger sizes.
+ Existing views, UDFs, and stored procedures remain capped at 65,535 bytes until you recreate them.
+ If an existing view uses `VARCHAR(MAX)` and other objects (such as other views) depend on it, `CREATE OR REPLACE VIEW` fails. The error is "cannot change data type of view column." To update the view, drop the dependent objects, drop and recreate the view, then recreate the dependent objects. You can replace views that use `VARCHAR(MAX)` and have no dependent objects without these extra steps.
+ Keep this setting aligned between the data sharing producer and consumer data warehouses.

When you set `enable_large_strings_opt_in` to `No`:
+ You can't `COPY` or `INSERT` strings longer than 65,535 bytes into SUPER columns. You can still read existing strings through SUPER. However, casting to `VARCHAR(MAX)` truncates the value to 65,535 bytes.
+ String functions such as `JSON_PARSE`, `JSON_SERIALIZE`, and `LISTAGG` can't process VARCHAR values longer than 65,535 bytes.
+ You can't query views, stored procedures, and UDFs that process string literals longer than 65,535 bytes.
+ If you created a view with `VARCHAR(MAX)` while the parameter was set to `Yes`, and other objects (such as other views) depend on it, `CREATE OR REPLACE VIEW` fails with the same "cannot change data type of view column" error. Follow the same remediation steps described in the preceding list.
+ A cross-instance snapshot restore can fail to ingest long strings. This failure occurs when the snapshot contains strings longer than 65,535 bytes in a SUPER column. It happens when you restore that snapshot to a cluster where this parameter is set to `No`.

For more information about patch versions, see [Cluster versions for Amazon Redshift](cluster-versions.md).

### AWS KMS key permission enforcement for Amazon Redshift Serverless APIs after August 17, 2026
<a name="kms-permission-serverless-aug2026"></a>

Amazon Redshift Serverless now performs a new authorization check that requires the IAM principal calling certain Amazon Redshift Serverless APIs to have explicit AWS KMS permissions on the customer managed key that encrypts the target namespace. Previously, Amazon Redshift performed AWS KMS operations on your behalf using the Amazon Redshift service role without verifying whether the calling IAM principal was itself authorized to use that key.

After the new authorization check is enabled, API calls from principals that lack the required AWS KMS permissions will fail with a `ValidationException`: `"Insufficient KMS permissions."` You may be impacted by this if you have Amazon Redshift Serverless namespaces encrypted with a customer managed key and use IAM principals to call the affected APIs listed below.

To avoid disruption, review which IAM principals in your accounts call the APIs listed below against namespaces encrypted with a customer managed key, and ensure those principals have the required AWS KMS permissions on the key. You can grant these permissions through an AWS KMS key policy, an IAM identity-based policy, or an AWS KMS grant.

This change does not affect namespaces encrypted with the default AWS-owned key. If your IAM principals already have the required AWS KMS permissions listed below, no action is needed.

The affected APIs and required permissions on the namespace's customer managed key are listed below:
+ `CreateWorkgroup`, `RestoreFromSnapshot`, `RestoreFromRecoveryPoint` – require `kms:Encrypt`, `kms:GenerateDataKey`, `kms:CreateGrant`, and `kms:Decrypt`.
+ `RestoreTableFromSnapshot`, `RestoreTableFromRecoveryPoint` – require `kms:Decrypt`.

For more information, see [Controlling access to AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/control-access.html) in the *AWS Key Management Service Developer Guide*. For more information about Amazon Redshift database encryption, see [Amazon Redshift database encryption](working-with-db-encryption.md).

### Amazon Redshift enforces user lockout after multiple failed login attempts starting with Patch 208
<a name="user-lockout-patch208"></a>

Starting with Amazon Redshift Patch 208, to enhance the security posture of your data warehouse, Amazon Redshift automatically locks a database user after it exceeds the configured number of consecutive failed login attempts. The feature is enabled by default with a threshold of 5 failed attempts (configurable from 2 to 50) and applies to both provisioned clusters and serverless workgroups.

You may be impacted by this if you connect using database (password-based) connections. Once locked, login attempts are rejected even with the correct password until an administrator or superuser unlocks it. Federated identities that authenticate through IAM or AWS IAM Identity Center are not affected, because they use short-lived tokens rather than static passwords.

To manage this behavior:
+ Set the threshold with `ALTER SYSTEM SET max_failed_login_attempts TO value;` (2–50, default 5).
+ Check lockout status for all users with `SHOW USER LOCKOUT;`.
+ Unlock user with `ALTER USER username LOGIN PASSWORD 'password';`, which also resets the failed-attempt counter.

For more information, see [SHOW USER LOCKOUT](https://docs.aws.amazon.com/redshift/latest/dg/r_SHOW_USER_LOCKOUT.html), [ALTER USER](https://docs.aws.amazon.com/redshift/latest/dg/r_ALTER_USER.html), and [max\_failed\_login\_attempts](https://docs.aws.amazon.com/redshift/latest/dg/max_failed_login_attempts.html).

### Iceberg DELETE on Lake Formation tables requires DELETE permission starting with Patch 202
<a name="iceberg-delete-lf-permission-patch202"></a>

Starting with Amazon Redshift Patch 202, Iceberg DELETE operations on Lake Formation (LF) managed tables require the DELETE Lake Formation permission. UPDATE and MERGE operations require both INSERT and DELETE permissions. All Iceberg DML operations require ALTER permission.

You may be impacted by this if you perform DELETE, UPDATE, or MERGE operations against Iceberg tables managed by AWS Lake Formation.

Previously, principals with only INSERT permission (and no DELETE permission) could perform delete operations on LF-managed Iceberg tables. Starting with Patch 202, DELETE operations require the DELETE Lake Formation permission. Principals relying solely on INSERT permission to perform deletes will receive a permission error until DELETE permission is explicitly granted. S3 Tables are not affected by this change.

To continue performing DELETE operations after this change, review your Lake Formation permission grants for Iceberg tables and ensure that principals performing delete operations have the DELETE Lake Formation permission granted. You can verify existing grants using the AWS Lake Formation console or the `aws lakeformation list-permissions` AWS CLI command.

If you need to temporarily revert to the previous behavior, contact AWS Support to disable this change on your cluster without requiring a code deployment.

For more information about patch versions, see [Cluster versions for Amazon Redshift](cluster-versions.md).

### Amazon Redshift Serverless preserves zero-ETL and S3 event integrations on snapshot restore starting with Patch 202
<a name="serverless-restore-integrations-patch202"></a>

Starting with Amazon Redshift Patch 202, when you restore an Amazon Redshift Serverless namespace from a snapshot or recovery point to the same serverless namespace, zero-ETL and S3 event integrations associated with the namespace and snapshot/recovery point are maintained automatically. No additional action is required.

You may be impacted by this if you restore a snapshot or recovery point to Amazon Redshift Serverless namespaces that have zero-ETL or S3 event integrations configured.

Previously, restoring a snapshot or recovery point to a serverless namespace marked associated zero-ETL and S3 event integrations as failed, requiring you to manually recreate them after the restore completed. Starting with Patch 202, these integrations are maintained by default and resume operating after the restore completes.

This feature applies to Amazon Redshift Serverless only when restored to the same serverless namespace. Restoring a snapshot to a different namespace does not maintain integrations. Snapshot restores on provisioned clusters do not maintain zero-ETL or S3 event integrations.

To opt out of maintaining integrations during a restore, uncheck the **Maintain Integrations** box on the restore page in the AWS Management Console. If you are using the AWS CLI, set the `--no-maintain-integration` parameter when calling the [restore-from-snapshot](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_RestoreFromSnapshot.html) or [restore-from-recovery-point](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_RestoreFromRecoveryPoint.html) API operation. When you opt out, integrations enter the `FAILED` state after the restore. You can then delete the failed integrations and recreate them.

For more information about patch versions, see [Cluster versions for Amazon Redshift](cluster-versions.md).

### End of support for the Amazon Redshift ODBC 1.x driver on December 31, 2026
<a name="odbc1x-deprecation-dec2026"></a>

Beginning December 31, 2026, Amazon Redshift will discontinue support for the [ODBC 1.x driver](https://docs.aws.amazon.com/redshift/latest/mgmt/configure-odbc-connection.html). Based on customer feedback, we have extended the original end-of-support date from September 30, 2026 to December 31, 2026, to provide additional time for migration. This applies to both Amazon Redshift provisioned clusters and serverless workgroups.

You may be impacted by this if you use any version of the [ODBC 1.x driver](https://docs.aws.amazon.com/redshift/latest/mgmt/configure-odbc-connection.html) to connect to Amazon Redshift. To verify whether you are using an ODBC 1.x driver, run the following query:

```sql
SELECT *
FROM SYS_CONNECTION_LOG
WHERE 
(driver_version ilike 'Amazon Redshift ODBC Driver 1%'
OR driver_version ilike 'Redshift ODBC Driver 01%'
OR driver_version ilike 'Redshift ODBC Driver 1,%'
)
OR
(application_name ilike 'Amazon Redshift ODBC Driver 1%');
```

To continue receiving technical support for your Amazon Redshift ODBC driver connections, please migrate to the latest [Amazon Redshift ODBC 2.x driver](https://docs.aws.amazon.com/redshift/latest/mgmt/odbc20-install.html) before December 30, 2026.

Before migrating to the ODBC 2.x driver in a production environment, we recommend conducting a thorough proof of concept to verify that the new driver meets all your functional requirements.

We recommend using the latest version of the [Amazon Redshift ODBC 2.x driver](https://docs.aws.amazon.com/redshift/latest/mgmt/odbc20-install.html) and setting the [ApplicationName](https://docs.aws.amazon.com/redshift/latest/mgmt/odbc20-configuration-options.html#odbc20-application_name-option) property to identify your application when connecting to Amazon Redshift.

### Scalar Python UDFs will reach end of support after June 30, 2026
<a name="python-udf-jun2026"></a>

Amazon Redshift will end support for Python UDFs after June 30, 2026. As an alternative, we recommend that you use Lambda UDFs.

Lambda UDFs have the following advantages over Python UDFs:
+  Lambda UDFs can connect to external services and APIs from within the UDF logic. 
+  Lambda UDFs use Lambda compute resources. Heavy compute- or memory-intensive Lambda UDFs don’t impact Amazon Redshift’s query performance or resource concurrency. 
+  Lambda UDFs support running Python code. Lambda UDFs support multiple Python runtimes depending on specific use cases. For more information, see [ Building with Python](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) in the *AWS Lambda Developer Guide*. 
+  You can isolate custom code execution in a separate service boundary. This simplifies maintenance, monitoring, budgeting, and permission management. 

For information on creating and using Lambda UDFs, see [Scalar Lambda UDFs](https://docs.aws.amazon.com/redshift/latest/dg/udf-creating-a-lambda-sql-udf) in the *Amazon Redshift Database Developer Guide*. For information on converting existing Python UDFs to Lambda UDFs, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/).

### Materialized View (MV) Auto-REFRESH Behavior Change after February 27, 2026
<a name="autorefresh-feb272026"></a>

 Starting February 27, 2026, Auto REFRESH queries for Amazon Redshift materialized views are executed as user queries rather than background autonomic processes. As a result, Auto REFRESH queries now run with the same priority as other user queries. 

 This change improves the freshness of materialized views with Auto REFRESH enabled, helping them stay more up to date with the latest changes to their base tables compared to the previous behavior. 

 Note: The MV Auto REFRESH behavior change feature is only enabled for Amazon Redshift Provisioned clusters on the CURRENT Track of patch release P198 and newer. It is currently disabled on Serverless. 

### Amazon Redshift won’t support functions that access consumer information through datasharing after February 16, 2026
<a name="datasharing-feb2026"></a>

Starting February 16, 2026, Amazon Redshift will no longer support the usage of `user_is_member_of` and related functions that access consumer user, role, or group information through datasharing.

### Minimum Transport Layer Security (TLS) version changes effective starting October 31, 2026
<a name="tls-changes-oct2026"></a>

Beginning October 31, 2026, Amazon Redshift will enforce a minimum Transport Layer Security (TLS) version of 1.2. Incoming connections that use TLS versions 1.0 or 1.1 will be rejected. This applies to both Amazon Redshift provisioned clusters and serverless workgroups. Amazon Redshift data warehouses not using TLS will not be affected by this change.

This update might impact you if you use TLS versions 1.0 or 1.1 to connect to Amazon Redshift. 

To verify which TLS version you are currently using, you can:

For Amazon Redshift Provisioned: Check the sslversion column in the STL\_CONNECTION\_LOG system table [1].

For Amazon Redshift Serverless Workgroup: Check the ssl\_version column in the SYS\_CONNECTION\_LOG system table [2].

To maintain uninterrupted access to your Amazon Redshift data warehouse after this change, please follow the steps listed below:

1. Update your client to support TLS 1.2 or higher

1. Install the latest driver version with TLS 1.2\+ support

We recommend using the latest version of the Amazon Redshift driver [3] if possible.

[1] [https://docs.aws.amazon.com/redshift/latest/dg/r\_STL\_CONNECTION\_LOG.html](https://docs.aws.amazon.com/redshift/latest/dg/r_STL_CONNECTION_LOG.html)

[2] [https://docs.aws.amazon.com/redshift/latest/dg/SYS\_CONNECTION\_LOG.html](https://docs.aws.amazon.com/redshift/latest/dg/SYS_CONNECTION_LOG.html)

[3] [https://docs.aws.amazon.com/redshift/latest/mgmt/configuring-connections.html](https://docs.aws.amazon.com/redshift/latest/mgmt/configuring-connections.html)

### Amazon Redshift won’t support the creation of new scalar Python UDFs after October 30, 2025
<a name="python-udf-oct2025"></a>

Amazon Redshift will no longer support the creation of new Python UDFs after October 30, 2025. Existing Python UDFs will continue to function normally. We strongly recommend that you migrate your existing Python UDFs to Lambda UDFs before this date.

Lambda UDFs have the following advantages over Python UDFs:
+  Lambda UDFs can connect to external services and APIs from within the UDF logic. 
+  Lambda UDFs use Lambda compute resources. Heavy compute- or memory-intensive Lambda UDFs don’t impact Amazon Redshift’s query performance or resource concurrency. 
+  Lambda UDFs support running Python code. Lambda UDFs support multiple Python runtimes depending on specific use cases. For more information, see [ Building with Python](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) in the *AWS Lambda Developer Guide*. 
+  You can isolate custom code execution in a separate service boundary. This simplifies maintenance, monitoring, budgeting, and permission management. 

For information on creating and using Lambda UDFs, see [Scalar Lambda UDFs](https://docs.aws.amazon.com/redshift/latest/dg/udf-creating-a-lambda-sql-udf) in the *Amazon Redshift Database Developer Guide*. For information on converting existing Python UDFs to Lambda UDFs, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/).

## Recent behavior changes
<a name="recent-behavior-changes"></a>

**Topics**
+ [Iceberg DDL statements can't run inside a transaction block starting with Patch 206](#iceberg-ddl-transaction-patch206)
+ [Amazon Redshift takes automated snapshots of paused data sharing producer clusters starting September 30, 2026](#paused-producer-snapshots-sep2026)
+ [Enhanced billing model for manual snapshots on Amazon Redshift Serverless and Amazon Redshift RG instances effective June 08, 2026](#snapshot-billing-model-jun2026)
+ [Amazon Redshift uses up-to-date IANA Time Zone Database after Aug 26, 2025](#timezone-changes-aug2025)
+ [Amazon Redshift Serverless RPU changes effective after August 15, 2025](#serverless-rpu-aug2025)
+ [Database audit logging changes effective after August 10, 2025](#audit-logging-aug2025)
+ [Virtual Private Cloud Endpoint changes for serverless workgroups effective after June 27, 2025](#VPCE-jun2025)
+ [Query monitoring changes effective after May 2, 2025](#query-monitoring-changes-may2025)
+ [Security changes effective after January 10, 2025](#security-changes-jan2025)

### Iceberg DDL statements can't run inside a transaction block starting with Patch 206
<a name="iceberg-ddl-transaction-patch206"></a>

Starting with Patch 206, Amazon Redshift supports multi-statement transactions on Apache Iceberg tables. As part of this change, Iceberg data definition language (DDL) statements can no longer run inside a transaction block. These statements include `CREATE TABLE ... USING ICEBERG`, `CREATE TABLE ... USING ICEBERG AS SELECT`, `ALTER TABLE` on an Iceberg table, and `CREATE MATERIALIZED VIEW ... USING ICEBERG`. Previously, a transaction block that contained only one of these statements succeeded. Now the statement fails with an error such as `Iceberg DDL is not allowed in multi-statement transaction: create an "iceberg" table`, and Amazon Redshift rolls back the transaction.

This change might affect you if you run an Iceberg DDL statement in any of the following ways:
+ As the only statement inside `BEGIN ... COMMIT`.
+ From a client with autocommit turned off, such as a JDBC connection with `autoCommit` set to `false`.

To avoid errors, run Iceberg DDL statements as standalone auto-commit statements. For more information, see [Transaction semantics](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-writes-transaction-semantics.html) in the *Amazon Redshift Database Developer Guide*.

### Amazon Redshift takes automated snapshots of paused data sharing producer clusters starting September 30, 2026
<a name="paused-producer-snapshots-sep2026"></a>

Starting September 30, 2026, Amazon Redshift takes automated snapshots of a paused data sharing producer cluster. Because consumers can write to a paused producer, these snapshots capture those data sharing writes and provide a recovery point.

You may be impacted by this if you pause data sharing producer clusters.

Previously, Amazon Redshift didn't take automated snapshots of these clusters while they were paused, so the most recent automated snapshot available for restore was the one taken when the cluster was paused. Automated snapshots now continue to be created throughout the paused period.

These snapshots follow the cluster's existing automated snapshot schedule and retention period, and no action is required. For a paused cluster that isn't a data sharing producer, Amazon Redshift doesn't take automated snapshots while the cluster is paused.

For more information, see [Automated snapshots](working-with-snapshots.md#about-automated-snapshots).

### Enhanced billing model for manual snapshots on Amazon Redshift Serverless and Amazon Redshift RG instances effective June 08, 2026
<a name="snapshot-billing-model-jun2026"></a>

Starting June 08, 2026, Amazon Redshift announces an enhanced billing model for manual snapshots on Amazon Redshift Serverless and Amazon Redshift RG instances. With this enhancement, manual snapshots are now metered based on unique data blocks stored across all active manual snapshots in your account. Shared data blocks that appear in multiple snapshots are counted only once, billed at existing manual snapshot rates for your region.

You may be impacted by this if you use manual snapshots on Amazon Redshift Serverless workgroups or Amazon Redshift RG clusters. This results in lower manual snapshot costs for customers who maintain multiple snapshots.

No action is required. The enhanced billing model automatically applies to both existing and new manual snapshots.

For more information about snapshot pricing, see [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/).

### Amazon Redshift uses up-to-date IANA Time Zone Database after Aug 26, 2025
<a name="timezone-changes-aug2025"></a>

Beginning Aug 26, 2025, Amazon Redshift calculates time zones by adopting the latest IANA Time Zone Database patches. This change alters how date and time conversions function for certain time zones and time periods. This update affects explicit time zone conversions, such as those performed with the [CONVERT\_TIMEZONE](https://docs.aws.amazon.com/redshift/latest/dg/CONVERT_TIMEZONE.html) function or the [TIMEZONE](https://docs.aws.amazon.com/redshift/latest/dg/r_TIMEZONE.html) and [AT TIME ZONE](https://docs.aws.amazon.com/redshift/latest/dg/r_AT_TIME_ZONE.html) commands, as well as implicit conversions that occur during type casting operations, particularly between [TIMESTAMP](https://docs.aws.amazon.com/redshift/latest/dg/r_Datetime_types.html#r_Datetime_types-timestamp) and [TIMESTAMPTZ](https://docs.aws.amazon.com/redshift/latest/dg/r_Datetime_types.html#r_Datetime_types-timestamptz) formats.

 The following is a list of updates for time zone and time period combinations: 
+ Time zones now correctly observe daylight saving time (DST) after year 2038. Previously, no time zone observed DST after 2038. 
+ The `America/Toronto` time zone, and the time zones that link to it, have DST switch in 1947-1950 at 2 AM local time instead of at midnight. 
+ Amazon Redshift now correctly reflects local mean time (LMT) for periods before standardization for all time zones. This period is specific to a time zone, with most time zones switching to standardization before mid-19th century. 
+ `EET`, `CET`, `WET` and `MET` are now treated as normal time zones instead of abbreviations. 
+ The following time zone names no longer exist in Amazon Redshift:
  + `Asia/Riyadh87`
  + `Asia/Riyadh88`
  + `Asia/Riyadh89`
  + `Mideast/Riyadh87`
  + `Mideast/Riyadh88`
  + `Mideast/Riyadh89`
  + `US/Pacific-New`

 For more information on the IANA Time Zone Database, see [Time Zone Database](https://www.iana.org/time-zones) on the IANA Time Zone Database website. 

### Amazon Redshift Serverless RPU changes effective after August 15, 2025
<a name="serverless-rpu-aug2025"></a>

Beginning August 15, 2025, the AWS account quota for Amazon Redshift Serverless base Redshift Processing Units (RPUs) is the greater of either 3,200 RPUs or 1.5 times your maximum aggregate base RPUs from the previous six months.

### Database audit logging changes effective after August 10, 2025
<a name="audit-logging-aug2025"></a>

Beginning August 10, 2025, Amazon Redshift is making a change to Database Audit Logging, which requires your action. Amazon Redshift logs information about connections and user activities in your database to Amazon S3 buckets and CloudWatch. After August 10, 2025, Amazon Redshift will discontinue database audit logging to your Amazon S3 buckets which have a bucket policy specifying a Redshift IAM USER. We recommend updating your policies to use the Redshift SERVICE-PRINCIPAL instead, within S3 bucket policies for audit logging. For information about audit logging, see [Bucket permissions for Amazon Redshift audit logging](db-auditing.md#db-auditing-bucket-permissions). 

To avoid any logging interruption, review and update your S3 bucket policies to grant access to the Redshift service-principal in the associated region prior to August 10, 2025. For information about database audit logging, see [Log files in Amazon S3](db-auditing.md#db-auditing-manage-log-files)

For questions or concerns, contact AWS support at the following link: [AWS Support](https://aws.amazon.com/support).

### Virtual Private Cloud Endpoint changes for serverless workgroups effective after June 27, 2025
<a name="VPCE-jun2025"></a>

Beginning June 27, 2025, Amazon Redshift is making a change to Virtual Private Cloud Endpoint (VPCE) support for serverless workgroups. Prior to this date, Amazon Redshift deploys with endpoints into a single Availability Zone (AZ) during workgroup creation, and expands VPCE support up to three AZs over time. After this date, Amazon Redshift deploys VPCEs in up to three of the Availability Zones specified during workgroup creation. 

For more information, see [Considerations when using Amazon Redshift Serverless](serverless-usage-considerations.md).

For questions or concerns, contact AWS support at the following link: [AWS Support](https://aws.amazon.com/support).

**Topics**
+ [Iceberg DDL statements can't run inside a transaction block starting with Patch 206](#iceberg-ddl-transaction-patch206)
+ [Amazon Redshift takes automated snapshots of paused data sharing producer clusters starting September 30, 2026](#paused-producer-snapshots-sep2026)
+ [Enhanced billing model for manual snapshots on Amazon Redshift Serverless and Amazon Redshift RG instances effective June 08, 2026](#snapshot-billing-model-jun2026)
+ [Amazon Redshift uses up-to-date IANA Time Zone Database after Aug 26, 2025](#timezone-changes-aug2025)
+ [Amazon Redshift Serverless RPU changes effective after August 15, 2025](#serverless-rpu-aug2025)
+ [Database audit logging changes effective after August 10, 2025](#audit-logging-aug2025)
+ [Virtual Private Cloud Endpoint changes for serverless workgroups effective after June 27, 2025](#VPCE-jun2025)
+ [Query monitoring changes effective after May 2, 2025](#query-monitoring-changes-may2025)
+ [Security changes effective after January 10, 2025](#security-changes-jan2025)

### Query monitoring changes effective after May 2, 2025
<a name="query-monitoring-changes-may2025"></a>

Effective May 2, 2025, we will no longer offer the Query CPU time (`max_query_cpu_time`) and Query CPU usage (`max_query_cpu_percentage`) metrics from the **Query Limits** tab for both existing and newly created Redshift Serverless workgroups. After this date, we will automatically remove all query limits based on these metrics across all Redshift Serverless workgroups.

Query limits are designed to catch runaway queries. However, Query CPU time (`max_query_cpu_time`) and Query CPU usage (`max_query_cpu_percentage`) can vary during the lifetime of the query, and are thus not a consistently effective method to catch runaway queries. To catch runaway queries, we recommend that you leverage query monitoring metrics that provide consistent and actionable information. Some examples include:
+ **Query execution time** (`max_query_execution_time`): To ensure queries complete within expected timeframes.
+ **Return row count** (`max_scan_row_count`): To monitor the scale of data being processed.
+ **Query queue time** (`max_query_queue_time`): To identify queries that spend time queueing.

For a full list of supported metrics, see [ Query monitoring metrics for Amazon Redshift Serverless. ](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-wlm-query-monitoring-rules.html#cm-c-wlm-query-monitoring-metrics-serverless) 

### Security changes effective after January 10, 2025
<a name="security-changes-jan2025"></a>

Security is our top priority at Amazon Web Services (AWS). To that end, we are further strengthening the security posture of Amazon Redshift environments by introducing enhanced security defaults which help you adhere to best practices in data security without requiring additional setup and reduce the risk of potential misconfiguration. To avoid any potential disruption, review your provisioned cluster and serverless workgroup creation configurations, scripts, and tools to make necessary changes to align with the new default settings before the effective date.

#### Public access disabled by default
<a name="public-access-disabled-by-default"></a>

After January 10, 2025, [public accessibility](rs-security-group-public-private.md) will be disabled by default for all newly created provisioned clusters, and for clusters restored from snapshots. With this release, by default, connections to clusters will only be permitted from client applications within the same Virtual Private Cloud (VPC). To access your data warehouse from applications in another VPC, configure [cross-VPC](managing-cluster-cross-vpc.md) access. This change will be reflected in the `CreateCluster` and `RestoreFromClusterSnapshot` API operations, and corresponding SDK and AWS CLI commands. If you create a provisioned cluster from the Amazon Redshift console, then the cluster has public access disabled by default.

In case you still need public access, you will need to override the default and set the `PubliclyAccessible` parameter to true when you run `CreateCluster` or `RestoreFromClusterSnapshot` API operations. With a publicly accessible cluster, we recommend that you must use security groups or network access control lists (ACLs) to restrict access. For more information, see [VPC security groups](managing-vpc-security-groups.md) and [Configuring security group communication settings for an Amazon Redshift cluster or an Amazon Redshift Serverless workgroup](rs-security-group-public-private.md).

#### Encryption by default
<a name="encryption-by-default"></a>

After January 10, 2025, Amazon Redshift will further enhance data and cluster security by enabling encryption as the default setting for all newly created Amazon Redshift provisioned clusters. This does not apply to clusters restored from snapshots.

With this change, the ability to decrypt clusters will no longer be available when using the AWS Management Console, AWS CLI, or API to create a provisioned cluster without specifying a KMS key. The cluster will automatically be encrypted with an AWS owned key.

This update might impact you if you are creating unencrypted clusters using automated scripts or leveraging data sharing with unencrypted clusters. To ensure a seamless transition, update your scripts that create unencrypted clusters. Additionally, if you regularly create new unencrypted consumer clusters and use them for data sharing, review your configurations to ensure the producer and consumer clusters are both encrypted, preventing disruptions to your data sharing activities. For more information, see [Amazon Redshift database encryption](working-with-db-encryption.md).

#### Enforcing SSL connections
<a name="enforcing-ssl-connections"></a>

After January 10, 2025, Amazon Redshift will enforce SSL connections by default for clients connecting to newly created provisioned and restored clusters. This default change will also apply to serverless workgroups.

With this change, a new default parameter group named `default.redshift-2.0` will be introduced for all newly created or restored clusters, with the `require_ssl` parameter set to `true` by default. Any new clusters created without a specified parameter group will automatically utilize the `default.redshift-2.0` parameter group. When creating a cluster through the Amazon Redshift console, the new `default.redshift-2.0` parameter group will be automatically selected. This change will also be reflected in the `CreateCluster` and `RestoreFromClusterSnapshot` API operations, and the corresponding SDK and AWS CLI commands. If you use existing or custom parameter groups, Amazon Redshift will continue to honor the `require_ssl` value specified in your parameter group. You continue to have the option to change the `require_ssl` value in your custom parameter groups as needed.

For Amazon Redshift Serverless users, the default value of `require_ssl` in the `config-parameters` will be changed to `true`. Any requests to create new workgroups with `require_ssl` set to `false` will be rejected. You can change the `require_ssl` value to `false` after the workgroup is created. For more information, see [Configuring security options for connections](connecting-ssl-support.md).

Note that you will still have the ability to modify cluster or workgroup settings to change the default behavior, if needed for your specific use cases.