

# Using post-quantum TLS with Aurora MySQL

With Aurora MySQL version 3.14.0 and higher, and version 8.4.8 and higher, you can use hybrid post-quantum key exchange for TLS 1.3 connections. A connection uses post-quantum key exchange when it's encrypted with TLS 1.3 and the client offers a hybrid post-quantum group. For more information about post-quantum cryptography, see [Post-quantum cryptography at AWS](https://aws.amazon.com/security/post-quantum-cryptography/) and [AWS post-quantum readiness: confidentiality](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/).

This topic covers client connections to Aurora MySQL DB instances. For general information about TLS connections, including certificates, requiring TLS, TLS versions, and cipher suites, see [TLS connections to Aurora MySQL DB clusters](AuroraMySQL.Security.md#AuroraMySQL.Security.SSL). For post-quantum TLS connections through RDS Proxy, see [Hybrid Post-quantum Cryptography (ML-KEM) Support in RDS Proxy](rds-proxy.howitworks.md#rds-proxy-security.pqc).

To find out whether a connection uses post-quantum key exchange, see [Checking whether your connection uses post-quantum key exchange](#AuroraMySQL.Security.Post-Quantum-TLS.Checking).

**Topics**
+ [Requirements](#AuroraMySQL.Security.Post-Quantum-TLS.Requirements)
+ [Supported key exchange groups](#AuroraMySQL.Security.Post-Quantum-TLS.Groups)
+ [Client requirements](#AuroraMySQL.Security.Post-Quantum-TLS.ClientRequirements)
+ [Aurora MySQL compared with MySQL Community Edition](#AuroraMySQL.Security.Post-Quantum-TLS.Community)
+ [Checking whether your connection uses post-quantum key exchange](#AuroraMySQL.Security.Post-Quantum-TLS.Checking)
+ [Troubleshooting post-quantum TLS connections](#AuroraMySQL.Security.Post-Quantum-TLS.Troubleshooting)
+ [Requiring TLS 1.3](#AuroraMySQL.Security.Post-Quantum-TLS.RequireTLS13)

## Requirements
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Requirements"></a>

To use post-quantum key exchange, you need the following:
+ **A supported engine version.** Aurora MySQL version 3.14.0 or higher, or Aurora MySQL version 8.4.8 or higher. See the [Aurora MySQL 3.14.0 release notes](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraMySQLReleaseNotes/AuroraMySQL.Updates.3140.html) and the [Aurora MySQL 8.4.8 release notes](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraMySQLReleaseNotes/AuroraMySQL.Updates.848.html).
+ **Encrypted TLS 1.3 connections.** Unencrypted connections and TLS 1.2 connections don't use post-quantum key exchange. To check whether your DB cluster requires encrypted connections, see [Requiring a TLS connection to an Aurora MySQL DB cluster](AuroraMySQL.Security.md#AuroraMySQL.Security.SSL.RequireSSL).
+ **A client that offers a hybrid post-quantum group.** See [Client requirements](#AuroraMySQL.Security.Post-Quantum-TLS.ClientRequirements).

Clients that don't offer a post-quantum group keep working with classical key exchange. Before you require TLS 1.3, see [Requiring TLS 1.3](#AuroraMySQL.Security.Post-Quantum-TLS.RequireTLS13).

## Supported key exchange groups
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Groups"></a>

Aurora MySQL accepts the following key exchange groups. It uses the first group in the client's list that it accepts, so the order of the client's list decides which group a connection uses.


| Group | `Aurora_ssl_named_group` value | Type | 
| --- | --- | --- | 
| X25519MLKEM768 | X25519MLKEM768 | Hybrid post-quantum | 
| secp256r1MLKEM768 | secp256r1MLKEM768 | Hybrid post-quantum | 
| secp256r1 (P-256) | P-256 | Classical | 
| secp384r1 (P-384) | P-384 | Classical | 
| secp521r1 (P-521) | P-521 | Classical | 

## Client requirements
<a name="AuroraMySQL.Security.Post-Quantum-TLS.ClientRequirements"></a>

The client decides whether a connection can use post-quantum key exchange. Aurora MySQL uses a hybrid post-quantum group only when the client offers one ahead of the classical groups in its list. The key exchange groups that a client offers depend on the following factors:
+ **The TLS library and its version.** Check the documentation for the TLS library, language runtime, or driver that your client uses for the version that offers post-quantum groups by default.
+ **Operating system crypto policies.** A system-wide crypto policy can restrict the groups that the TLS library offers, even when the library supports post-quantum groups. Check the crypto-policy documentation for your operating system.
+ **Application and driver settings.** An explicit group or curve list that your application or driver sets replaces the library defaults and sets the client's order of preference. List a hybrid post-quantum group first. For the MySQL client `--tls-kex` option, see [Using post-quantum cryptography with TLS](https://dev.mysql.com/doc/refman/26.7/en/post-quantum-crytpography-ssl.html) on the MySQL website. This doesn't require post-quantum key exchange. For more information, see [Requiring TLS 1.3](#AuroraMySQL.Security.Post-Quantum-TLS.RequireTLS13).

**MySQL client programs:** some MySQL client programs and `libmysqlclient` releases offer only classical groups, even when built with OpenSSL 3.5. Drivers that wrap `libmysqlclient` follow that library. For the OpenSSL version bundled with each release, see the MySQL Server release notes, linked from the [MySQL documentation](https://dev.mysql.com/doc/) home page on the MySQL website. For the post-quantum cryptography release plans for MySQL clients, connectors, and long-term support (LTS) releases, see [MySQL and post-quantum cryptography: what DBAs should do now](https://blogs.oracle.com/mysql/mysql-and-post-quantum-cryptography-what-dbas-should-do-now) on the Oracle website.

For Java applications, including ones that use MySQL Connector/J, post-quantum key exchange depends on the JDK. For more information, see your JDK vendor's release notes.

**Note**  
MySQL client programs and `libmysqlclient` 9.0 and higher don't load the `mysql_native_password` client plugin by default. If your database users authenticate with `mysql_native_password`, before you upgrade the client, see [Connecting with newer MySQL client programs](AuroraMySQL.Compare-80-v3.md#AuroraMySQL.mysql80-authentication.newer-clients).

To check which group a connection negotiated, see [Checking whether your connection uses post-quantum key exchange](#AuroraMySQL.Security.Post-Quantum-TLS.Checking).

## Aurora MySQL compared with MySQL Community Edition
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Community"></a>

MySQL Community Edition 26.7 and higher provides its own post-quantum TLS settings. Aurora MySQL doesn't support the MySQL 26.7 server variables `tls_kex`, `force_pqc`, or `use_pqc_sign`. To see the key exchange group that a connection uses, check the `Aurora_ssl_named_group` status variable instead of `Tls_key_exchange_algorithm`. For more information, see [Checking whether your connection uses post-quantum key exchange](#AuroraMySQL.Security.Post-Quantum-TLS.Checking). The MySQL 26.7 and higher client options `--tls-kex` and `--force-pqc` work with Aurora MySQL. For the community feature, see [MySQL 26.7: Using post-quantum cryptography with TLS](https://dev.mysql.com/doc/refman/26.7/en/post-quantum-crytpography-ssl.html) on the MySQL website.

## Checking whether your connection uses post-quantum key exchange
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Checking"></a>

You can check the negotiated key exchange group from a SQL session or from the command line.

### From a SQL session
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Checking.SQL"></a>

Connect over TLS and run the following SQL statement. It shows the TLS protocol version and the key exchange group of the current connection.

```sql
SHOW SESSION STATUS WHERE Variable_name IN ('Aurora_ssl_named_group', 'Ssl_version');
```

In the output, `Ssl_version` shows the TLS protocol version of the connection. Post-quantum key exchange requires `TLSv1.3`. `Ssl_cipher` and `Ssl_version` don't show the key exchange, because TLS 1.3 uses the same cipher suite, such as `TLS_AES_256_GCM_SHA384`, for classical and post-quantum connections.

`Aurora_ssl_named_group` shows the key exchange group, and has the following values:

`X25519MLKEM768` or `secp256r1MLKEM768`  
Post-quantum hybrid key exchange.

`P-256`, `P-384`, or `P-521`  
Classical key exchange.

An empty value  
The connection isn't encrypted.

To see the key exchange for every current session on a DB instance, such as to find clients that still use classical groups, run the following query:

```sql
SELECT t.PROCESSLIST_USER, t.PROCESSLIST_HOST, s.VARIABLE_VALUE AS named_group
FROM performance_schema.status_by_thread s
JOIN performance_schema.threads t USING (THREAD_ID)
WHERE s.VARIABLE_NAME = 'Aurora_ssl_named_group'
  AND t.PROCESSLIST_USER <> 'rdsadmin';
```

The query excludes sessions that RDS opens as `rdsadmin`.

This query requires the Performance Schema. If the Performance Schema isn't enabled, the query returns no rows. For information about how to turn it on, see [Overview of the Performance Schema for Database Insights in Aurora MySQL](USER_PerfInsights.EnableMySQL.md). Turning it on requires a reboot.

The query covers the current sessions on one DB instance. To check a whole cluster, run it on the writer DB instance and on each reader DB instance.

### From the command line (OpenSSL 3.5 or higher)
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Checking.CLI"></a>

To check whether your cluster endpoint accepts the `X25519MLKEM768` group, replace `{{cluster-endpoint}}` with your cluster endpoint and run the following OpenSSL `s_client` command:

```bash
openssl s_client -connect {{cluster-endpoint}}:3306 -starttls mysql -tls1_3 \
  -groups X25519MLKEM768 </dev/null 2>&1 | grep "Negotiated TLS1.3 group"
```

Expected output: `Negotiated TLS1.3 group: X25519MLKEM768`. This confirms that the endpoint accepts the group. It doesn't show what your application negotiates. To check that, use the SQL check.

Some TLS scanning tools probe only classical groups. Their reports don't list post-quantum support even when the server offers it.

## Troubleshooting post-quantum TLS connections
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Troubleshooting"></a>

The following issues can occur with post-quantum TLS connections.

### Connection uses P-256 instead of a post-quantum group
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Troubleshooting.Classical"></a>

The client didn't offer a post-quantum group, or offered one after a classical group. Check the following in order:

1. Make sure that the connection uses TLS 1.3. In the session, run `SHOW SESSION STATUS LIKE 'Ssl_version';` and confirm that the value is `TLSv1.3`. For more information, see [From a SQL session](#AuroraMySQL.Security.Post-Quantum-TLS.Checking.SQL).

1. Make sure that the client's TLS library offers post-quantum groups by default, as described in the Client requirements section earlier in this topic.

1. On operating systems with system-wide crypto policies, make sure that the policy allows post-quantum groups.

1. If the application or driver sets an explicit group or curve list, make sure that it lists a hybrid post-quantum group first. For example, on MySQL 26.7 and higher clients, use `--tls-kex=X25519MLKEM768:secp256r1MLKEM768`.

### Connection fails during the TLS handshake
<a name="AuroraMySQL.Security.Post-Quantum-TLS.Troubleshooting.Handshake"></a>

Check the following:

1. Make sure that the client offers at least one group that Aurora MySQL accepts. If the client offers only groups that Aurora MySQL doesn't accept, the handshake fails. For the accepted groups, see [Supported key exchange groups](#AuroraMySQL.Security.Post-Quantum-TLS.Groups).

1. If the client requires post-quantum key exchange, such as with the `--force-pqc=1` option on MySQL 26.7 and higher clients, make sure that the connection can use TLS 1.3. The connection fails when it can't use TLS 1.3, for example when `tls_version` allows only `TLSv1.2`.

## Requiring TLS 1.3
<a name="AuroraMySQL.Security.Post-Quantum-TLS.RequireTLS13"></a>

Post-quantum key exchange is available only with TLS 1.3. Requiring TLS 1.3 doesn't require post-quantum key exchange. To require post-quantum key exchange for a connection, configure the client to require it, as the `--force-pqc=1` option does on MySQL 26.7 and higher clients. Limiting the groups that the client offers, such as with the `--tls-kex` option, doesn't require post-quantum key exchange. You can't require post-quantum key exchange on the server.

To prevent TLS 1.2 connections, set `tls_version` to `TLSv1.3` in your DB cluster parameter group. For more information, see [Modifying parameters in a DB cluster parameter groupin Amazon Aurora](USER_WorkingWithParamGroups.ModifyingCluster.md). The change applies to new connections without a reboot. Before you change it:
+ Sample TLS versions on every DB instance over a full business cycle, using the query for each session with `Ssl_version` in place of `Aurora_ssl_named_group`. Include batch, reporting, and replication connections, and connections from AWS services such as AWS Database Migration Service.
+ Test the change on a clone or a blue/green deployment first.

Clients that support only TLS 1.2 can't connect after the change.

Separately, to require encrypted connections, set `require_secure_transport` to `ON` in your DB cluster parameter group.