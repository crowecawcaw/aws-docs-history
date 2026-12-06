

# Diagnose failed or partial builds

When a build does not complete, the status points you to the cause:
+  *A failed connection* – A failed connection cannot be mapped or kept current. Open the connection to read the failure reason. On a managed third-party connection, a failure that names the AWS Glue Data Catalog connection means the connection behind it could not be created, failed validation, or no longer exists; check it in the AWS Glue Data Catalog console and recreate the connection. See [Common connection errors](common-connection-errors.md).
+  *A failed sync* – If AWS Context cannot read a source during a sync, check that the connection’s access role can still read the scoped source. See [Permissions for AWS Glue tables and Amazon S3 Tables](glue-data-catalog-source.md#glue-tables-permissions).
+  *A change that did not apply* – A change with status **Failed** was approved but could not be written. Filter the **Changes** list by that status; if AWS Context recorded a reason, the change shows it.