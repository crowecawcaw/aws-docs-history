

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# ODBC driver options

You can use driver configuration options to control the behavior of the Amazon Redshift ODBC driver. Driver options are not case sensitive.

Trusted identity propagation for IAM doesn't require a driver change. Pass the service-generated `IAMTIP:` user name through unchanged. The prefix is used only to transport the identity and isn't part of the database user name. The `groupFederation` option doesn't select the identity federation mode. For more information, see [Workforce identity with Trusted Identity Propagation for IAM](redshift-iam-access-control-tip.md).

In Microsoft Windows, you typically set driver options when you configure a data source name (DSN). You can also set driver options in the connection string when you connect programmatically, or by adding or changing registry keys in `HKEY_LOCAL_MACHINE\SOFTWARE\ODBC\ODBC.INI\{{your_DSN}}`.

In Linux, you set driver configuration options in your `odbc.ini` and `amazon.redshiftodbc.ini` files. Configuration options set in an `amazon.redshiftodbc.ini` file apply to all connections. In contrast, configuration options set in an `odbc.ini` file are specific to a connection. Configuration options set in `odbc.ini` take precedence over configuration options set in `amazon.redshiftodbc.ini`.

Following are descriptions for the options that you can specify for the Amazon Redshift ODBC version 2.x driver:

**Topics**
+ [AccessKeyID](#odbc20-accesskeyid-option)
+ [AllowSelfSignedServerCert](#odbc20-allowselfsignedservercert-option)
+ [app\_id](#odbc20-app-id-option)
+ [ApplicationName](#odbc20-application_name-option)
+ [app\_name](#odbc20-app-name-option)
+ [AuthProfile](#odbc20-authprofile-option)
+ [AuthType](#odbc20-authtype-option)
+ [AutoCreate](#odbc20-autocreate-option)
+ [BoolsAsChar](#odbc20-boolsaschar-option)
+ [CaFile](#odbc20-cafile-option)
+ [CheckCertRevocation](#odbc20-checkcertrevocation-option)
+ [client\_id](#odbc20-client-id-option)
+ [client\_ secret](#odbc20-client-secret-option)
+ [ClusterId](#odbc20-clusterid-option)
+ [compression](#odbc20-compression-option)
+ [Database](#odbc20-database-option)
+ [DatabaseMetadataCurrentDbOnly](#odbc20-database-metadata-option)
+ [dbgroups\_filter](#odbc20-dbgroups-filter-option)
+ [Driver](#odbc20-driver-option)
+ [DSN](#odbc20-dsn-option)
+ [EnablePersistentCache](#odbc20-enablepersistentcache-option)
+ [EnableTableTypes](#odbc20-enabletabletypes-option)
+ [EndpointUrl](#odbc20-endpointurl-option)
+ [EnforceSingleStatement](#odbc20-enforcesinglestatement-option)
+ [Fetch](#odbc20-fetch-option)
+ [ForceLowercase](#odbc20-forcelowercase-option)
+ [group\_federation](#odbc20-group-federation-option)
+ [https\_proxy\_host](#odbc20-https-proxy-host-option)
+ [https\_proxy\_password](#odbc20-https-proxy-password-option)
+ [https\_proxy\_port](#odbc20-https-proxy-port-option)
+ [https\_proxy\_username](#odbc20-https-proxy-username-option)
+ [IAM](#odbc20-iam-option)
+ [idc\_client\_display\_name](#odbc20-idc_client_display_name-option)
+ [idc\_region](#odbc20-idc_region)
+ [idp\_host](#odbc20-idp-host-option)
+ [idp\_port](#odbc20-idp-port-option)
+ [idp\_response\_timeout](#odbc20-idp-response-timeout-option)
+ [idp\_tenant](#odbc20-idp-tenant-option)
+ [idp\_partition](#odbc20-idp-partition-option)
+ [idp\_use\_https\_proxy](#odbc20-idp-use-https-proxy-option)
+ [InstanceProfile](#odbc20-instanceprofile-option)
+ [issuer\_url](#odbc20-issuer_url)
+ [KeepAlive](#odbc20-keepalive-option)
+ [KeepAliveCount](#odbc20-keepalivecount-option)
+ [KeepAliveInterval](#odbc20-keepaliveinterval-option)
+ [KeepAliveIdle](#odbc20-keepaliveidle-option)
+ [listen\_port](#odbc20-listen-port-option)
+ [login\_url](#odbc20-login-url-option)
+ [loginToRp](#odbc20-logintorp-option)
+ [LogLevel](#odbc20-loglevel-option)
+ [LogPath](#odbc20-logpath-option)
+ [LoginTimeout](#odbc20-logintimeout-option)
+ [MaxLongVarcharSize](#odbc20-maxlongvarcharsize-option)
+ [MaxVarcharSize](#odbc20-maxvarcharsize-option)
+ [Min\_TLS](#odbc20-min-tls-option)
+ [partner\_spid](#odbc20-partner-spid-option)
+ [Password \| PWD](#odbc20-password-option)
+ [plugin\_name](#odbc20-plugin-name-option)
+ [Port \| PortNumber](#odbc20-port-option)
+ [Prefer\_PQ](#odbc20-prefer-pq-option)
+ [preferred\_role](#odbc20-preferred-role-option)
+ [Profile](#odbc20-profile-option)
+ [provider\_name](#odbc20-provider-name-option)
+ [ProxyHost](#odbc20-proxyhost-option)
+ [ProxyPort](#odbc20-proxyport-option)
+ [ProxyPwd](#odbc20-proxypwd-option)
+ [ProxyUid](#odbc20-proxyuid-option)
+ [ReadOnly](#odbc20-readonly-option)
+ [region](#odbc20-region-option)
+ [SecretAccessKey](#odbc20-secretaccesskey-option)
+ [SessionToken](#odbc20-sessiontoken-option)
+ [Server \| HostName \| Host](#odbc20-server-option)
+ [ssl\_insecure](#odbc20-ssl-insecure-option)
+ [SSLMode](#odbc20-sslmode-option)
+ [StreamingCursorRows](#odbc20-streamingcursorrows-option)
+ [StsConnectionTimeout](#odbc20-stsconnectiontimeout-option)
+ [StsEndpointUrl](#odbc20-stsendpointurl-option)
+ [token](#jdbc20-token-option)
+ [token\_type](#jdbc20-token-type-option)
+ [UID \| User \| LogonID](#odbc20-uid-option)
+ [UseDeclareFetch](#odbc20-usedeclarefetch-option)
+ [UseSystemTrustStore](#odbc20-usesystemtruststore-option)
+ [UseUnicode](#odbc20-useunicode-option)
+ [web\_identity\_token](#odbc20-web-identity-token-option)

## AccessKeyID
<a name="odbc20-accesskeyid-option"></a>
+ **Default Value** – None
+ **Data Type** – String

 The IAM access key for the user or role. If you set this parameter, you must also specify **SecretAccessKey**.

This parameter is optional.

## AllowSelfSignedServerCert
<a name="odbc20-allowselfsignedservercert-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

Specifies whether the driver accepts a server certificate that is self signed and that no trusted certificate authority (CA) issued. Use this option only for development, test, and staging servers. When it is on, the driver can't verify that it is connected to your Amazon Redshift cluster, so another party on the network can impersonate the server.
+ 1 \| TRUE: The driver accepts a self-signed server certificate that it doesn't trust, and writes a warning to the driver log each time it does.
+ 0 \| FALSE: The driver refuses a self-signed server certificate that it doesn't trust.

This option applies only when the driver verifies the server certificate, for example when `SSLMode` is `verify-ca` or `verify-full`. For more information about the `SSLMode` option, see [SSLMode](#odbc20-sslmode-option).

The server's own certificate must be the self-signed one. The driver still refuses a certificate chain that ends at an unknown root CA, and a certificate that has expired or has an invalid signature. If you set `SSLMode` to `verify-full`, the server name must still match the certificate.

If `UseSystemTrustStore` is on, the driver also refuses a certificate that is in the Windows Untrusted Certificates store for the local machine. For more information about the `UseSystemTrustStore` option, see [UseSystemTrustStore](#odbc20-usesystemtruststore-option).

This option is available only on Windows. On Linux and macOS, the driver ignores it and doesn't accept a self-signed certificate.

In the Windows DSN Setup dialog, the option is the **Allow Self-Signed Certificate** check box. The dialog shows a warning when you select it.

This parameter is optional. It is available in driver versions 2.3.2 and later.

## app\_id
<a name="odbc20-app-id-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The Okta-provided unique ID associated with your Amazon Redshift application.

This parameter is optional.

## ApplicationName
<a name="odbc20-application_name-option"></a>
+ **Default value** – None
+ **Data type** – String

The name of the client application to pass to Amazon Redshift for audit purposes. The application name that you provide appears in the 'application\_name' column of the [SYS\_CONNECTION\_LOG](https://docs.aws.amazon.com/redshift/latest/dg/SYS_CONNECTION_LOG.html) table. This helps track and troubleshoot connection sources when debugging issues.

This parameter is optional.

## app\_name
<a name="odbc20-app-name-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The name of the Okta application that you use to authenticate the connection to Amazon Redshift.

This parameter is optional.

## AuthProfile
<a name="odbc20-authprofile-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The authentication profile used to manage the connection settings. If you set this parameter, you must also set **AccessKeyID** and **SecretAccessKey**. 

This parameter is optional.

## AuthType
<a name="odbc20-authtype-option"></a>
+ **Default Value** – Standard
+ **Data Type** – String

This option specifies the authentication mode that the driver uses when you configure a DSN using the Amazon Redshift ODBC Driver DSN Setup dialog box: 
+  Standard: Standard authentication using your Amazon Redshift user name and password. 
+  AWS Profile: IAM authentication using a profile.
+  AWS IAM Credentials: IAM authentication using IAM credentials. 
+  Identity Provider: AD FS: IAM authentication using Active Directory Federation Services (AD FS). 
+  Identity Provider: Auth Plugin: An authorization plugin that accepts an AWS IAM Identity Center token or OpenID Connect (OIDC) JSON-based identity tokens (JWT) from any web identity provider linked to AWS IAM Identity Center.
+  Identity Provider: Azure AD: IAM authentication using an Azure AD portal. 
+  Identity Provider: JWT: IAM authentication using a JSON Web Token (JWT). 
+  Identity Provider: Okta: IAM authentication using Okta. 
+  Identity Provider: PingFederate: IAM authentication using PingFederate. 

This option is available only when you configure a DSN using the Amazon Redshift ODBC Driver DSN Setup dialog box in the Windows driver. When you configure a connection using a connection string or a non-Windows machine, the driver automatically determines whether to use Standard, AWS Profile, or AWS IAM Credentials authentication based on your specified credentials. To use an identity provider, you must set the **plugin\_name** property. 

This parameter is required.

## AutoCreate
<a name="odbc20-autocreate-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver creates a new user when the specified user does not exist. 
+  1 \| TRUE: If the user specified by the **UID** does not exist, the driver creates a new user. 
+  0 \| FALSE: The driver does not create a new user. If the specified user does not exist, the authentication fails. 

This parameter is optional.

## BoolsAsChar
<a name="odbc20-boolsaschar-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

Specifies whether the driver reports BOOLEAN columns as character type instead of bit type.
+  1 \| TRUE: The driver reports BOOLEAN columns as SQL\_VARCHAR with a column size of 1. The driver returns Boolean values as the character strings "0" and "1". 
+  0 \| FALSE: The driver reports BOOLEAN columns as SQL\_BIT. This is the default behavior. 

Use this option if your application relies on BOOLEAN columns being returned as character data.

This parameter is optional. This option is available in driver versions 2.2.1 and later.

## CaFile
<a name="odbc20-cafile-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The file path to the CA certificate file used for some forms of IAM authentication. 

 This parameter is only available on Linux.

This parameter is optional.

## CheckCertRevocation
<a name="odbc20-checkcertrevocation-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

Specifies whether the driver checks whether the certificates in the server's certificate chain have been revoked. A CA can revoke a certificate before it expires, for example after the certificate's private key is exposed.
+ 1 \| TRUE: After the TLS handshake, the driver asks Windows to check each certificate in the server's chain, except the trust anchor (normally the root certificate). Windows uses the certificate revocation list (CRL) or Online Certificate Status Protocol (OCSP) endpoint named in the certificate. The driver refuses the connection if a certificate is revoked, or if Windows can't determine its status, for example because it can't reach the endpoint.
+ 0 \| FALSE: The driver doesn't check for revocation.

The check needs outbound network access from the client to the CRL or OCSP endpoints named in the server's certificates. Windows uses the Windows system proxy settings. The driver's `ProxyHost` option isn't used. For more information about the `ProxyHost` option, see [ProxyHost](#odbc20-proxyhost-option).

The check can take up to 15 seconds. If you set a login timeout, the check uses the time left of it, but at least 1 second. If the time runs out before Windows determines the status, the driver refuses the connection. For more information about the login timeout, see [LoginTimeout](#odbc20-logintimeout-option).

The driver skips the check, and writes a warning to the driver log, when the connection doesn't use SSL or when the driver doesn't verify the server certificate. For more information about the `SSLMode` option, see [SSLMode](#odbc20-sslmode-option).

This option is available only on Windows. On Linux and macOS, the driver ignores it and writes a message to the driver log that revocation isn't checked.

In the Windows DSN Setup dialog, the option is the **Check Certificate Revocation** check box.

This parameter is optional. It is available in driver versions 2.3.2 and later.

## client\_id
<a name="odbc20-client-id-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The client ID associated with your Amazon Redshift application in Azure AD. 

This parameter is required if authenticating through the Azure AD service.

## client\_ secret
<a name="odbc20-client-secret-option"></a>
+ **Default Value** – None
+ **Data Type** – String

 The secret key associated with your Amazon Redshift application in Azure AD. 

This parameter is required if authenticating through the Azure AD service.

## ClusterId
<a name="odbc20-clusterid-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The name of the Amazon Redshift cluster you want to connect to. It is used in IAM authentication. The Cluster ID is not specified in the **Server** parameter.

This parameter is optional.

## compression
<a name="odbc20-compression-option"></a>
+ **Default Value** – off
+ **Data Type** – String

The compression method used for wire protocol communication between the Amazon Redshift server and the client or driver.

You can specify the following values:
+ lz4: Sets the compression method used for wire protocol communication with Amazon Redshift to `lz4`. 
+ zstd: Sets the compression method used for wire protocol communication with Amazon Redshift to `zstd`. 
+  off: Doesn't use compression for wire protocol communication with Amazon Redshift. 

This parameter is optional.

## Database
<a name="odbc20-database-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The name of the Amazon Redshift database that you want to access.

This parameter is required.

## DatabaseMetadataCurrentDbOnly
<a name="odbc20-database-metadata-option"></a>
+ **Default Value** – 1
+ **Data Type** – Boolean

A boolean specifying whether the driver returns metadata from multiple databases and clusters.
+ 1 \| TRUE: The driver only returns metadata from the current database. 
+  0 \| FALSE. The driver returns metadata across multiple Amazon Redshift databases and clusters. 

This parameter is optional.

## dbgroups\_filter
<a name="odbc20-dbgroups-filter-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The regular expression you can specify to filter out DbGroups that are received from the SAML response to Amazon Redshift when using Azure, Browser Azure, and Browser SAML authentication types. 

This parameter is optional.

## Driver
<a name="odbc20-driver-option"></a>
+ **Default Value** – Amazon Redshift ODBC Driver (x64)
+ **Data Type** – String

The name of the driver. The only supported value is **Amazon Redshift ODBC Driver (x64)**.

This parameter is required if you do not set **DSN**.

## DSN
<a name="odbc20-dsn-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The name of the driver data source name. The application specifies the DSN in the SQLDriverConnect API.

This parameter is required if you do not set **Driver.**.

## EnablePersistentCache
<a name="odbc20-enablepersistentcache-option"></a>
+ **Default Value** – 0 (off)
+ **Data Type** – Boolean

Specifies whether the driver keeps the credentials from a browser sign-in so that other processes of the same Windows user can reuse them. Turn on this option when your applications open connections from several processes. You then sign in through the browser once, instead of once in each process.

This option applies only on Windows, and only when you set `plugin_name` to one of the following browser sign-in plugins of the Amazon Redshift ODBC driver:
+ `BrowserIdcAuthPlugin` – an authorization plugin that uses AWS IAM Identity Center
+ `BrowserSAML` – a browser plugin for SAML identity providers

For more information, see [plugin\_name](#odbc20-plugin-name-option).
+ 1 \| TRUE: The driver stores the temporary credentials in Windows Credential Manager for the current Windows user. It encrypts them with the Windows Data Protection API (DPAPI). A later connection with the same settings can reuse the credentials. This works from any process of the same user. The driver reuses the credentials only while they remain valid for at least 5 more minutes. When several processes connect at the same time, one process signs in and the others wait for it, up to the time set by `idp_response_timeout`. A process that is still waiting then signs in through the browser itself. For more information, see [idp\_response\_timeout](#odbc20-idp-response-timeout-option).
+ 0 \| FALSE: The driver doesn't store the credentials, and each process signs in through the browser.

The driver neither stores nor reuses credentials when you set `AuthProfile`. For more information, see [AuthProfile](#odbc20-authprofile-option).

With `BrowserSAML`, the driver stores credentials only when you set `preferred_role`. It also doesn't store them if the SAML assertion supplies a database user, database groups, ForceLowercase, or AutoCreate value that you didn't set in the connection settings. For example, when you don't set the database user (DbUser), the driver takes it from the RoleSessionName attribute of the assertion, and then doesn't store the credentials. For more information, see [preferred\_role](#odbc20-preferred-role-option).

With `BrowserSAML`, the driver also doesn't store credentials for Amazon Redshift Serverless endpoints, or when you turn on `group_federation`. For more information, see [group\_federation](#odbc20-group-federation-option).

On Windows, you can set this option with the **Enable Persistent Cache** check box in the DSN setup dialog. On Linux and macOS, the driver ignores this option.

This parameter is optional. It is available in driver versions 2.3.2 and later.

## EnableTableTypes
<a name="odbc20-enabletabletypes-option"></a>
+ **Default Value** – 1
+ **Data Type** – Boolean

Specifies whether the driver recognizes detailed table type information from the data source when an application calls the SQLTables catalog function. By default, the driver recognizes detailed table types.
+ 1 \| TRUE: The driver recognizes the following table types: TABLE, VIEW, SYSTEM TABLE, SYSTEM VIEW, EXTERNAL TABLE, and LOCAL TEMPORARY.
+ 0 \| FALSE: The driver normalizes the detailed table type information into the generic TABLE and VIEW table types.

This parameter is optional. It is available in driver versions 2.2.1 and later.

## EndpointUrl
<a name="odbc20-endpointurl-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The overriding endpoint used to communicate with the Amazon Redshift Coral Service for IAM authentication.

This parameter is optional.

## EnforceSingleStatement
<a name="odbc20-enforcesinglestatement-option"></a>
+ **Default Value** – 0 (off)
+ **Data Type** – Boolean

Specifies whether the driver allows only one statement at a time to be in progress on a connection. Turn on this option when your application expects this behavior. The driver then rejects a second statement while the first is still in progress.
+ 1 \| TRUE: The driver fails a call that runs a statement while another statement on the same connection is still in progress. The failed call returns `SQL_ERROR` with SQLSTATE `HY014`, native error `140`, and the message `Error occurred while trying to run statement: a statement is already in progress`. The driver sends nothing to the server for the rejected call.
+ 0 \| FALSE: The driver doesn't check for a statement in progress, and runs each statement on the connection.

The driver treats a statement as in progress in the following cases:
+ Its asynchronous execution is still running.
+ It is waiting for data at execution.
+ The server still has results of the statement to send.
+ It has an open cursor.

A forward-only cursor ends when you fetch all of its rows. A scrollable cursor stays open until you close it. To close a cursor, call `SQLCloseCursor` or `SQLFreeStmt` with `SQL_CLOSE`.

On Windows, you can set this option with the **Enforce Single Statement** check box in the **Advanced** tab of the DSN setup dialog.

This parameter is optional. It is available in driver versions 2.3.2 and later.

## Fetch
<a name="odbc20-fetch-option"></a>
+ **Default Value** – 100
+ **Data Type** – Integer

When Declare/Fetch mode is enabled, this option controls how many rows the driver retrieves per round-trip, letting you tune the balance between memory use and network overhead for your workload. A larger value fetches more rows at once, reducing the number of round-trips to the server at the cost of higher memory per fetch. A smaller value lowers memory use but increases how often the driver goes back to the server. It sets the number of rows the driver returns at a time when `UseDeclareFetch` is enabled. For more information, see [UseDeclareFetch](#odbc20-usedeclarefetch-option).

This parameter is optional.

## ForceLowercase
<a name="odbc20-forcelowercase-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver lowercases all DbGroups sent from the identity provider to Amazon Redshift when using single sign-on authentication. 
+  1 \| TRUE: The driver lowercases all DbGroups that are sent from the identity provider. 
+  0 \| FALSE: The driver does not alter DbGroups. 

This parameter is optional.

## group\_federation
<a name="odbc20-group-federation-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the `getClusterCredentialsWithIAM` API is used for obtaining temporary cluster credentials in provisioned clusters. This option lets IAM users integrate with Redshift database roles in provisioned clusters. Note that this option does not apply to Redshift Serverless namespaces.
+  1 \| TRUE: The driver uses the `getClusterCredentialsWithIAM` API for obtaining temporary cluster credentials in provisioned clusters. 
+  0 \| FALSE: The driver uses the default `getClusterCredentials` API for obtaining temporary cluster credentials in provisioned clusters. 

This parameter is optional.

## https\_proxy\_host
<a name="odbc20-https-proxy-host-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The host name or IP address of the proxy server through which you want to pass IAM authentication processes.

This parameter is optional.

## https\_proxy\_password
<a name="odbc20-https-proxy-password-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The password that you use to access the proxy server. It’s used for IAM authentication.

This parameter is optional.

## https\_proxy\_port
<a name="odbc20-https-proxy-port-option"></a>
+ **Default Value** – None
+ **Data Type** – Integer

The number of the port that the proxy server uses to listen for client connections. It’s used for IAM authentication.

This parameter is optional.

## https\_proxy\_username
<a name="odbc20-https-proxy-username-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The user name that you use to access the proxy server. It's used for IAM authentication.

This parameter is optional.

## IAM
<a name="odbc20-iam-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver uses an IAM authentication method to authenticate the connection. 
+  1 \| TRUE: The driver uses one of the IAM authentication methods (using an access key and secret key pair, or a profile, or a credentials service). 
+  0 \| FALSE. The driver uses standard authentication (using your database user name and password). 

This parameter is optional.

## idc\_client\_display\_name
<a name="odbc20-idc_client_display_name-option"></a>
+ **Default Value** – Amazon Redshift ODBC driver
+ **Data Type** – String

The display name to be used for the client that's using BrowserIdcAuthPlugin.

This parameter is optional.

## idc\_region
<a name="odbc20-idc_region"></a>
+ **Default Value** – None
+ **Data Type** – String

The AWS region where the AWS IAM Identity Center instance is located.

This parameter is required only when authenticating using `BrowserIdcAuthPlugin` in the plugin\_name configuration option.

## idp\_host
<a name="odbc20-idp-host-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The IdP (identity provider) host you are using to authenticate into Amazon Redshift.

This parameter is optional.

## idp\_port
<a name="odbc20-idp-port-option"></a>
+ **Default Value** – None
+ **Data Type** – Integer

The port for an IdP (identity provider) you are using to authenticate into Amazon Redshift. Depending on the port you selected when creating, modifying or migrating the cluster, allow access to the selected port. 

This parameter is optional.

## idp\_response\_timeout
<a name="odbc20-idp-response-timeout-option"></a>
+ **Default Value** – 120
+ **Data Type** – Integer

The number of seconds that the driver waits for the SAML response from the identity provider when using SAML or Azure AD services through a browser plugin. 

This parameter is optional.

## idp\_tenant
<a name="odbc20-idp-tenant-option"></a>
+ **Default Value** – None
+ **Data Type** – String

 The Azure AD tenant ID associated with your Amazon Redshift application.

This parameter is required if authenticating through the Azure AD service.

## idp\_partition
<a name="odbc20-idp-partition-option"></a>
+ **Default Value** – None
+ **Data Type** – String

Specifies the cloud partition where your identity provider (IdP) is configured. This determines which IdP authentication endpoint the driver connects to.

If this parameter is left blank, the driver defaults to the commercial partition. Possible values are:
+ `us-gov`: Use this value if your IdP is configured in Azure Government. For example, Azure AD Government uses the endpoint `login.microsoftonline.us`.
+ `cn`: Use this value if your IdP is configured in the China cloud partition. For example, Azure AD China uses the endpoint `login.chinacloudapi.cn`.

This parameter is optional.

## idp\_use\_https\_proxy
<a name="odbc20-idp-use-https-proxy-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver passes the authentication processes for identity providers (IdP) through a proxy server. 
+  1 \| TRUE: The driver passes IdP authentication processes through a proxy server. 
+  0 \| FALSE. The driver does not pass IdP authentication processes through a proxy server. 

This parameter is optional.

## InstanceProfile
<a name="odbc20-instanceprofile-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver uses the Amazon EC2 instance profile, when configured to use a profile for authentication.
+  1 \| TRUE: The driver uses the Amazon EC2 instance profile. 
+  0 \| FALSE. The driver uses the chained roles profile specified by the Profile Name option (**Profile**) instead. 

This parameter is optional.

## issuer\_url
<a name="odbc20-issuer_url"></a>
+ **Default Value** – None
+ **Data Type** – String

 Points to the AWS IAM Identity Center server's instance endpoint. 

This parameter is required only when authenticating using `BrowserIdcAuthPlugin` in the plugin\_name configuration option.

## KeepAlive
<a name="odbc20-keepalive-option"></a>
+ **Default Value** – 1
+ **Data Type** – Boolean

A boolean specifying whether the driver uses TCP keepalives to prevent connections from timing out.
+  1 \| TRUE: The driver uses TCP keepalives to prevent connections from timing out. 
+  0 \| FALSE. The driver does not use TCP keepalives. 

This parameter is optional.

## KeepAliveCount
<a name="odbc20-keepalivecount-option"></a>
+ **Default Value** – 0
+ **Data Type** – Integer

The number of TCP keepalive packets that can be lost before the connection is considered broken. When this parameter is set to 0, the driver uses the system default for this setting. 

This parameter is optional.

## KeepAliveInterval
<a name="odbc20-keepaliveinterval-option"></a>
+ **Default Value** – 0
+ **Data Type** – Integer

The number of seconds between each TCP keepalive retransmission. When this parameter is set to 0, the driver uses the system default for this setting. 

This parameter is optional.

## KeepAliveIdle
<a name="odbc20-keepaliveidle-option"></a>
+ **Default Value** – 0
+ **Data Type** – Integer

The number of seconds of inactivity before the driver sends a TCP keepalive packet. When this parameter is set to 0, the driver uses the system default for this setting. 

This parameter is optional.

## listen\_port
<a name="odbc20-listen-port-option"></a>
+ **Default Value** – 7890
+ **Data Type** – Integer

The port that the driver uses to receive the SAML response from the identity provider or authorization code when using SAML, Azure AD, or AWS IAM Identity Center services through a browser plugin.

This parameter is optional.

## login\_url
<a name="odbc20-login-url-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The URL for the resource on the identity provider's website when using the generic Browser SAML plugin.

This parameter is required if authenticating with the SAML or Azure AD services through a browser plugin.

## loginToRp
<a name="odbc20-logintorp-option"></a>
+ **Default Value** – urn:amazon:webservices
+ **Data Type** – String

The relying party trust that you want to use for the AD FS authentication type.

This string is optional.

## LogLevel
<a name="odbc20-loglevel-option"></a>
+ **Default Value** – 0
+ **Data Type** – Integer

**Note**  
`LogLevel` and `LogPath` are global settings. The driver reads them in the following order of precedence:  
**Connection string** (`LogLevel=6;LogPath=/path;`) — highest priority, overrides all other settings at connect time.
**On Windows:** The DSN Setup dialog (Advanced tab).  
**On Linux and macOS:** `[ODBC]` section in your `odbc.ini` file.
**`[DRIVER]` section** in the `amazon.redshiftodbc.ini` file — used as a fallback if logging is not enabled from the above source.
Setting `LogLevel` or `LogPath` in an individual DSN section (for example, `[MyDSN]`) has no effect. These options are not read from per-DSN sections.

Use this property to enable or disable logging in the driver and to specify the amount of detail included in log. files. We recommend you only enable logging long enough to capture an issue, as logging decreases performance and can consume a large quantity of disk space.

 Set the property to one of the following values:
+  0: OFF. Disable all logging. 
+  1: FATAL. Reserved for fatal errors. 
+  2: ERROR. Logs error events such as connection failures and authentication errors. 
+  3: WARN. Logs warnings and unexpected conditions in addition to errors. 
+  4: INFO. Logs general progress information such as connection status and server parameters. 
+  5: DEBUG. Logs all driver activity including ODBC API function calls with arguments and return values. 
+  6: TRACE. Logs all driver activity including additional low-level protocol and internal state details. 

**Important**  
Log level 5 (DEBUG) or higher captures all driver activity, which may include sensitive information such as connection credentials and query data. Only enable these log levels temporarily to capture an issue, and ensure all sensitive information is redacted before sharing logs with support or any third party.

When you enable logging, the driver writes all driver activity to a `redshift_odbc.log` file in the location that you specify in the **LogPath** property.

Starting with driver version 2.3.0, the separate `redshift_odbc.log.1` connection handshake log is deprecated, and the driver no longer creates it.

This parameter is optional.

## LogPath
<a name="odbc20-logpath-option"></a>
+ **Default Value** – The OS-specific TEMP directory
+ **Data Type** – String

**Note**  
`LogLevel` and `LogPath` are global settings. The driver reads them in the following order of precedence:  
**Connection string** (`LogLevel=6;LogPath=/path;`) — highest priority, overrides all other settings at connect time.
**On Windows:** The DSN Setup dialog (Advanced tab).  
**On Linux and macOS:** `[ODBC]` section in your `odbc.ini` file.
**`[DRIVER]` section** in the `amazon.redshiftodbc.ini` file — used as a fallback if logging is not enabled from the above source.
Setting `LogLevel` or `LogPath` in an individual DSN section (for example, `[MyDSN]`) has no effect. These options are not read from per-DSN sections.

The full path to the folder where the driver saves log files when **LogLevel** is higher than 0.

This parameter is optional.

## LoginTimeout
<a name="odbc20-logintimeout-option"></a>
+ **Default Value** – 0
+ **Data Type** – Integer

The number of seconds the driver waits for a connection to the server to be established before timing out. A value of 0 means no timeout (the driver waits indefinitely).

You can set this option in the connection string (using `LoginTimeout` or the short alias `LT`), in the DSN configuration, or programmatically using `SQLSetConnectAttr` with `SQL_ATTR_LOGIN_TIMEOUT`. On Windows, this option is also available in the DSN Setup dialog (Advanced tab).

This parameter is optional.

## MaxLongVarcharSize
<a name="odbc20-maxlongvarcharsize-option"></a>
+ **Default Value** – 65535
+ **Data Type** – Integer

The column size that the driver reports for columns reclassified as large text (`SQL_LONGVARCHAR`) by **MaxVarcharSize**. This value replaces the column's actual declared size in metadata responses.

The default of 65,535 is recommended because some middleware layers, such as MSDASQL, reject large-text columns whose reported size falls between 8,001 and 32,768 bytes. By reporting 65,535, the driver ensures that reclassified columns are accepted without errors. Most users do not need to change this value.

This parameter has no effect when **MaxVarcharSize** is set to `0` (reclassification disabled).

This parameter is optional. It is available in driver versions 2.1.16 and later.

## MaxVarcharSize
<a name="odbc20-maxvarcharsize-option"></a>
+ **Default Value** – 255
+ **Data Type** – Integer

The maximum column size that the driver reports as a regular text column (`SQL_VARCHAR`). The driver reclassifies any `CHAR` and `VARCHAR` column larger than this value as large text (`SQL_LONGVARCHAR` or `SQL_WLONGVARCHAR` when **[UseUnicode](#odbc20-useunicode-option)** is enabled).

This reclassification prevents errors in applications or middleware layers that cannot process regular-text columns beyond a certain size. For example, SQL Server linked servers that access Amazon Redshift through MSDASQL (OLE DB) cannot process `SQL_VARCHAR` columns larger than approximately 8,000 bytes, so reclassifying oversized columns as large text avoids conversion failures.
+ `255` (default): Columns larger than 255 characters are reported as `SQL_LONGVARCHAR`.
+ `0`: Disables reclassification. All columns are reported as `SQL_VARCHAR` regardless of size.
+ Custom value: Any positive integer. Columns larger than the specified value are reported as `SQL_LONGVARCHAR`.

When a column is reclassified, the driver reports its size using the value specified in **MaxLongVarcharSize**.

This parameter is optional. It is available in driver versions 2.1.16 and later.

## Min\_TLS
<a name="odbc20-min-tls-option"></a>
+ **Default Value** – 1.2
+ **Data Type** – String

 The minimum version of TLS/SSL that the driver allows the data store to use for encrypting connections. For example, if TLS 1.2 is specified, TLS 1.1 cannot be used to encrypt connections.

Min\_TLS accepts the following values:
+  1.0: The connection must use at least TLS 1.0. 
+  1.1: The connection must use at least TLS 1.1. 
+  1.2: The connection must use at least TLS 1.2. 

This parameter is optional.

## partner\_spid
<a name="odbc20-partner-spid-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The partner SPID (service provider ID) value to use when authenticating the connection using the PingFederate service.

This parameter is optional.

## Password \| PWD
<a name="odbc20-password-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The password corresponding to the database user name that you provided in the User field (**UID** \| **User** \| **LogonID**). 

This parameter is optional.

## plugin\_name
<a name="odbc20-plugin-name-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The credentials provider plugin name that you want to use for authentication. 

 The following values are supported: 
+  `ADFS`: Use Active Directory Federation Services for authentication. 
+  `AzureAD`: Use Microsoft Azure Active Directory (AD) Service for authentication. 
+  `BrowserAzureAD`: Use a browser plugin for the Microsoft Azure Active Directory (AD) Service for authentication. 
+  `BrowserIdcAuthPlugin `: An authorization plugin using AWS IAM Identity Center. 
+  `BrowserSAML`: Use a browser plugin for SAML services such as Okta or Ping for authentication. 
+  `IdpTokenAuthPlugin`: An authorization plugin that accepts an AWS IAM Identity Center token or OpenID Connect (OIDC) JSON-based identity tokens (JWT) from any web identity provider linked to AWS IAM Identity Center. 
+  `JWT`: Use a JSON Web Token (JWT) for authentication. 
+  `Ping`: Use the PingFederate service for authentication. 
+  `Okta`: Use the Okta service for authentication. 

This parameter is optional.

## Port \| PortNumber
<a name="odbc20-port-option"></a>
+ **Default Value** – 5439
+ **Data Type** – Integer

The number of the TCP port that the Amazon Redshift server uses to listen for client connections. 

This parameter is optional.

## Prefer\_PQ
<a name="odbc20-prefer-pq-option"></a>
+ **Default Value** – 1
+ **Data Type** – Boolean

Specifies whether the driver advertises post-quantum hybrid key-exchange groups in the TLS 1.3 ClientHello. When post-quantum groups are offered and the server also supports them, the server selects one. Otherwise, the handshake falls back to classical key exchange transparently.
+ 1 \| TRUE: The driver advertises post-quantum hybrid TLS key-exchange groups.
+ 0 \| FALSE: The driver does not advertise post-quantum groups. Use this setting if a network middlebox blocks TLS handshakes because it does not recognize the post-quantum key-exchange groups the driver offers.

This parameter is optional. It is available in driver versions 2.2.1 and later.

## preferred\_role
<a name="odbc20-preferred-role-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The role you want to assume during the connection to Amazon Redshift. It’s used for IAM authentication.

This parameter is optional.

## Profile
<a name="odbc20-profile-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The name of the user AWS profile used to authenticate into Amazon Redshift.
+  If the Use Instance Profile parameter (the **InstanceProfile** property) is set to 1 \| TRUE, that setting takes precedence and the driver uses the Amazon EC2 instance profile instead. 
+  The default location for the credentials file that contains profiles is `~/.aws/Credentials`. The `AWS_SHARED_CREDENTIALS_FILE` environment variable can be used to point to a different credentials file. 

This parameter is optional.

## provider\_name
<a name="odbc20-provider-name-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The authentication provider created by the user using the CREATE IDENTITY PROVIDER query. It’s used in native Amazon Redshift authentication.

This parameter is optional.

## ProxyHost
<a name="odbc20-proxyhost-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The host name or IP address of the proxy server that you want to connect through.

This parameter is optional.

## ProxyPort
<a name="odbc20-proxyport-option"></a>
+ **Default Value** – None
+ **Data Type** – Integer

The number of the port that the proxy server uses to listen for client connections.

This parameter is optional.

## ProxyPwd
<a name="odbc20-proxypwd-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The password that you use to access the proxy server. 

This parameter is optional.

## ProxyUid
<a name="odbc20-proxyuid-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The user name that you use to access the proxy server.

This parameter is optional.

## ReadOnly
<a name="odbc20-readonly-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver is in read-only mode. 
+  1 \| TRUE: The connection is in read-only mode, and cannot write to the data store. 
+  0 \| FALSE: The connection is not in read-only mode, and can write to the data store. 

This parameter is optional.

## region
<a name="odbc20-region-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The AWS region that your cluster is in. 

This parameter is optional.

## SecretAccessKey
<a name="odbc20-secretaccesskey-option"></a>
+ **Default Value** – None
+ **Data Type** – String

 The IAM secret key for the user or role. If you set this parameter, you must also set **AccessKeyID**. 

This parameter is optional.

## SessionToken
<a name="odbc20-sessiontoken-option"></a>
+ **Default Value** – None
+ **Data Type** – String

 The temporary IAM session token associated with the IAM role that you are using to authenticate. 

This parameter is optional.

## Server \| HostName \| Host
<a name="odbc20-server-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The endpoint server to connect to.

This parameter is required.

## ssl\_insecure
<a name="odbc20-ssl-insecure-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver checks the authenticity of the IdP server certificate.
+  1 \| TRUE: The driver does not check the authenticity of the IdP server certificate. 
+  0 \| FALSE: The driver checks the authenticity of the IdP server certificate 

This parameter is optional.

## SSLMode
<a name="odbc20-sslmode-option"></a>
+ **Default Value** – `verify-full`
+ **Data Type** – String

The SSL certificate verification mode to use when connecting to Amazon Redshift. The following values are possible: 
+  `verify-full`: Connect only using SSL, a trusted certificate authority, and a server name that matches the certificate. 
+  `verify-ca`: Connect only using SSL and a trusted certificate authority. 
+  `require`: Connect only using SSL. 
+  `prefer`: Connect using SSL if available. Otherwise, connect without using SSL. 
+  `allow`: By default, connect without using SSL. If the server requires SSL connections, then use SSL. 
+  `disable`: Connect without using SSL. 

**Note**  
We recommend using `verify-full` for SSL connections whenever possible.

In driver versions 2.3.0 and later, the default is `verify-full`. In earlier versions, the default was `verify-ca`. If you don't set `SSLMode` and the server certificate doesn't match the host name, the driver logs a warning and connects. If you set `SSLMode`, the driver enforces the mode that you set.

This parameter is optional.

## StreamingCursorRows
<a name="odbc20-streamingcursorrows-option"></a>
+ **Default Value** – 0
+ **Data Type** – Integer

Limits how many rows the driver holds in memory at one time for a forward-only cursor, so that large result sets don't have to load into memory all at once.

Set the property to one of the following values:
+ 0: The driver loads the entire result set into memory before returning rows to the application (default). Very large result sets can consume a large amount of memory.
+ Positive integer: For a forward-only cursor, the driver keeps only that many rows in memory at a time. It returns those rows to the application, releases them, and then fetches the next batch once the application has consumed the current one.

This option has no effect on scrollable cursors, which always use the in-memory behavior. Note that on Windows, the Amazon Redshift ODBC Driver DSN Setup dialog pre-populates this field with a value of 100.

Streaming cursor mode requires a forward-only cursor. If the Client Side Cursor (CSC) option is enabled, it takes priority and streaming cursor mode is disabled.

**Note**  
`StreamingCursorRows` and `UseDeclareFetch` both batch results instead of loading the entire result set into memory. `UseDeclareFetch` uses a server-side cursor and generally delivers significantly higher throughput, so prefer it when fetch performance is your primary concern. `StreamingCursorRows` does not require transaction wrapping or a server-side cursor; choose it when those properties matter more than peak speed – a forward-only stream with a bounded memory footprint. If `UseDeclareFetch` is enabled, it takes priority and forces `StreamingCursorRows` to 0. For more information, see [UseDeclareFetch](#odbc20-usedeclarefetch-option).

This parameter is optional.

## StsConnectionTimeout
<a name="odbc20-stsconnectiontimeout-option"></a>
+ **Default Value** – 0
+ **Data Type** – Integer

The maximum wait time for IAM connections, in seconds. If set to 0 or not specified, the driver waits 60 seconds for each AWS STS call. 

This parameter is optional.

## StsEndpointUrl
<a name="odbc20-stsendpointurl-option"></a>
+ **Default Value** – None
+ **Data Type** – String

This option specifies the overriding endpoint used to communicate with the AWS Security Token Service (AWS STS). 

This parameter is optional.

## token
<a name="jdbc20-token-option"></a>
+ **Default Value** – None
+ **Data Type** – String

An AWS IAM Identity Center provided access token or an OpenID Connect (OIDC) JSON Web Token (JWT) provided by a web identity provider that's linked with AWS IAM Identity Center. Your application must generate this token by authenticating the user of your application with AWS IAM Identity Center or an identity provider linked with AWS IAM Identity Center. 

This parameter works with `IdpTokenAuthPlugin`.

## token\_type
<a name="jdbc20-token-type-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The type of token that is being used in `IdpTokenAuthPlugin`.

You can specify the following values:

**ACCESS\_TOKEN**  
Enter this if you use an AWS IAM Identity Center provided access token.

**EXT\_JWT**  
Enter this if you use an OpenID Connect (OIDC) JSON Web Token (JWT) provided by a web-based identity provider that's integrated with AWS IAM Identity Center.

This parameter works with `IdpTokenAuthPlugin`.

## UID \| User \| LogonID
<a name="odbc20-uid-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The user name that you use to access the Amazon Redshift server.

This parameter is required if you use database authentication.

## UseDeclareFetch
<a name="odbc20-usedeclarefetch-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

When a query returns a result set too large to hold in memory, enabling this option lets the driver process it in fixed-size batches instead of buffering the entire result at once, keeping the client's memory footprint bounded and predictable regardless of how many rows the query returns. It is a boolean specifying whether the driver uses Declare/Fetch mode, returning a set number of rows at a time. To set the number of rows returned per batch, use the `Fetch` option. For more information, see [Fetch](#odbc20-fetch-option).
+ 1 \| TRUE: The driver uses Declare/Fetch mode and returns the number of rows specified by the `Fetch` option at a time.
+ 0 \| FALSE: The driver returns the entire query result at once.

This parameter is optional.

**Note**  
If `UseDeclareFetch` is enabled, the driver disables streaming cursor mode and overrides `StreamingCursorRows` to 0, regardless of the value set in your DSN or connection string. For more information, see [StreamingCursorRows](#odbc20-streamingcursorrows-option).

## UseSystemTrustStore
<a name="odbc20-usesystemtruststore-option"></a>
+ **Default Value** – 1
+ **Data Type** – Boolean

Specifies whether the driver also trusts the certificate authorities (CAs) in the Windows local machine certificate stores. The driver first checks the server certificate against the CA certificates in its `root.crt` file and in any CA file that you specify. If the certificate chain doesn't end at one of those CAs and this option is on, the driver asks Windows whether it trusts the chain.
+ 1 \| TRUE: The driver asks Windows when its own CA certificates don't trust the chain. This is the default.
+ 0 \| FALSE: The driver trusts only the CAs in `root.crt` and in the CA file.

Windows checks the chain against the certificates in the local machine certificate stores, such as the Trusted Root Certification Authorities store. Windows also applies its own rules, such as certificate expiry. The driver refuses the connection if a certificate in the chain is in the Untrusted Certificates store of the local machine or of the current user. If an intermediate certificate is missing, Windows downloads it from the address in the certificate, which needs outbound network access.

A root certificate that you install only for the current user isn't trusted. Ask an administrator to install it in the local machine store.

With this option on, you can connect when, for example, your organization's own CA or a proxy that inspects TLS traffic signs the server certificate, and an administrator installed that CA on your computer. The driver still checks the server name when you set `SSLMode` to `verify-full`. For more information about the `SSLMode` option, see [SSLMode](#odbc20-sslmode-option).

This option applies only when the driver verifies the server certificate. It is available only on Windows. On Linux and macOS, the driver ignores it.

In the Windows DSN Setup dialog, the option is the **Use System Trust Store** check box, which is selected by default.

This parameter is optional. It is available in driver versions 2.3.2 and later.

## UseUnicode
<a name="odbc20-useunicode-option"></a>
+ **Default Value** – 0
+ **Data Type** – Boolean

A boolean specifying whether the driver returns Redshift data as Unicode or regular SQL types.
+  1 \| TRUE: The Driver returns wide SQL type for character data type. 
  + SQL\_WCHAR is returned instead of SQL\_CHAR.
  + SQL\_WVARCHAR is returned instead of SQL\_VARCHAR.
  + SQL\_WLONGVARCHAR is returned instead of SQL\_LONGVARCHAR.
+  0 \| FALSE: The driver returns normal SQL type for character data type. 
  + SQL\_CHAR is returned instead of SQL\_WCHAR.
  + SQL\_VARCHAR is returned instead of SQL\_WVARCHAR.
  + SQL\_LONGVARCHAR is returned instead of SQL\_WLONGVARCHAR.

This parameter is optional. It is available in driver versions 2.1.15 and later.

## web\_identity\_token
<a name="odbc20-web-identity-token-option"></a>
+ **Default Value** – None
+ **Data Type** – String

The OAUTH token that is provided by the identity provider. It’s used in the JWT plugin.

This parameter is required if you set the **plugin\_name** parameter to BasicJwtCredentialsProvider.