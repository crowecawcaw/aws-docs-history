

# Security considerations and limitations

The extension signs requests with the selected DuckDB secret. Run only SQL and extensions that you trust with the identity used by the session. Grant that identity the permissions required for its workgroups, catalogs, data, and results.

## Protect session credentials
<a name="connect-with-duckdb-extension-security-credentials"></a>

Keep access keys out of `ATTACH` statements. Use credential-chain secrets and select the intended secret with `Secret`. For profile and refreshable credentials, see [Credentials and required permissions](connect-with-duckdb-extension-authentication.md).

By default, `CREATE SECRET` uses temporary storage. `CREATE PERSISTENT SECRET` selects persistent storage. Review how your host stores and protects persistent secrets before using them.

## Use verified HTTPS connections
<a name="connect-with-duckdb-extension-security-transport"></a>

Signed requests use HTTPS with server certificate verification. The extension refuses to sign requests when verification is disabled.

If your environment requires a custom certificate authority, keep certificate verification enabled and configure its trust bundle through the active HTTP configuration. Configure the trust settings before submitting signed requests. See [Resolve attachment and TLS configuration errors](connect-with-duckdb-extension-troubleshooting.md#connect-with-duckdb-extension-troubleshooting-configuration) for rejected verification or proxy settings.

## Review data access limitations
<a name="connect-with-duckdb-extension-security-data"></a>

The extension reads table data through Athena statements under the signing identity. With S3 result fetching, it reads query-result objects directly from S3. For data permissions, S3 Tables access control, and current limitations on tables registered with Lake Formation, see [Security and permissions](duckdb-permissions.md).

The `CREATE SECRET` and `ATTACH` commands in this guide run in the local DuckDB session. They are not sent to the Athena workgroup. The restrictions in the engine permissions topic apply to SQL that runs on Athena.

A `READ_ONLY` attachment refuses writes, including writes submitted through `athena_query` or `athena_execute`. Writes to attached catalogs must meet the requirements in [Write requirements and limitations](connect-with-duckdb-extension-write.md#connect-with-duckdb-extension-write-restrictions). The extension requires DuckDB results and checks the effective engine after execution; an engine mismatch does not guarantee that a submitted statement had no effect. See [Considerations and limitations](connect-with-duckdb-extension.md#connect-with-duckdb-extension-considerations).

## Protect diagnostic logs
<a name="connect-with-duckdb-extension-security-logs"></a>

Diagnostic logs can contain SQL and service messages. Restrict access to log storage and review log contents before sharing them. The host controls log storage and retention.