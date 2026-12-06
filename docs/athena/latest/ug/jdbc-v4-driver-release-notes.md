

# Release notes

## 4.0.0
<a name="jdbc-v4-driver-release-4-0-0"></a>

Version `4.0.0` adds DuckDB support while retaining the engine version 3 dialect. The driver reads the workgroup effective engine and result storage during connection validation.

New functionality includes `EngineVersion`, Arrow `GetQueryResultStream` retrieval for managed DuckDB results, DuckDB-aware SQL escapes and literal rendering, and the extended type mappings described in the data types guide.

The Arrow path supports binary and geometry values, large integers, nested values, dictionary-encoded results, and no-result write counts. Closing the connection closes its tracked result sets and attempts to release their result resources.

For configuration incompatibilities and migration checks, see [Migrate from JDBC 3.x](jdbc-v4-driver-migrating.md).