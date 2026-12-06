

# Encryption in transit

In addition to encrypting data at rest in Amazon S3, Amazon Athena uses Transport Layer Security (TLS) encryption for data in-transit between Athena and Amazon S3, and between Athena and customer applications accessing it.

For information about configuring certificate verification for the Athena ODBC 2.x driver, see [Trusted CA certificate](odbc-v2-driver-advanced-options.md#odbc-v2-driver-advanced-options-trusted-ca-certificate).

You should allow only encrypted connections over HTTPS (TLS) using the [`aws:SecureTransport condition`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html#Conditions_Boolean) on Amazon S3 bucket IAM policies.

Query results that stream to JDBC or ODBC clients are encrypted using TLS. For information about the latest versions of the JDBC and ODBC drivers and their documentation, see [Connect to Amazon Athena with JDBC](connect-with-jdbc.md) and [Connect to Amazon Athena with ODBC](connect-with-odbc.md).

When you read managed query results with `GetQueryResultStream`, Athena returns them as a zstd-compressed Apache Arrow IPC stream encrypted in transit with TLS. For information about the permissions that this operation requires, see [IAM permissions for DuckDB](duckdb-permissions.md#athena-duckdb-permissions-iam-permissions). For the TLS versions and cipher suites that clients must support, see [Infrastructure security in Athena](security-infrastructure.md).

For Athena federated data source connectors, support for encryption in transit using TLS depends on the individual connector. For information, see the documentation for the individual [data source connectors](connectors-available.md).