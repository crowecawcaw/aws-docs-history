

# Ways to work with DuckDB

You can work with DuckDB through the console, API clients, drivers, or the extension for a local DuckDB session.

AWS CLI and SDK versions released before December 1, 2026 don't include the `EngineVersion` parameter of `StartQueryExecution` or the `GetQueryResultStream` operation. For AWS Region availability, see [Regions and availability](duckdb-availability.md). The following list includes the command-line walkthrough and application examples.
+ The Athena console. Create DuckDB workgroups and run queries in the query editor. From an Athena engine version 3 workgroup, you can also run a single query on DuckDB and use the migration agent. To get started, see [Run your first query using the console](duckdb-getting-started-console.md).
+ The AWS Command Line Interface (AWS CLI). Run queries from the command line. To get started, see [Run your first query with the AWS CLI](duckdb-getting-started-cli.md).
+ The AWS SDK. Query your workgroup from an application. For examples, see [Code samples](code-samples.md).
+ The Athena extension for DuckDB connects a local session to an Athena workgroup and can combine Athena query results with local data. For setup, see [Connect to Athena with the DuckDB extension](connect-with-duckdb-extension.md).
+ The JDBC and ODBC drivers. For version 4.x setup, see [JDBC 4.x](jdbc-v4-driver.md) and [ODBC 4.x](odbc-v4-driver.md). For other driver versions, see [Use Athena drivers and extensions](athena-bi-tools-jdbc-odbc.md).