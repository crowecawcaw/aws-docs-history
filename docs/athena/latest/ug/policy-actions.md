

# Control access through JDBC and ODBC connections

To gain access to AWS services and resources, such as Athena and the Amazon S3 buckets, provide the JDBC or ODBC driver credentials to your application. If you are using the JDBC or ODBC driver, ensure that the IAM permissions policy includes all of the actions listed in [AWS managed policy: AWSQuicksightAthenaAccess](security-iam-awsmanpol.md#awsquicksightathenaaccess-managed-policy), plus `athena:GetQueryResultStream` for DuckDB workgroups. That managed policy grants no AWS KMS permissions. If a workgroup encrypts its managed query results with a customer managed key, also allow `kms:Decrypt`, `kms:GenerateDataKey`, and `kms:DescribeKey` on that key, in both the principal's IAM policies and the key policy. Principals that only read results need at least `kms:Decrypt`. For more information, see [How Athena uses customer managed key to encrypt results](encrypting-managed-results.md#encrypting-managed-results-how-ate-uses-cmk).

Whenever you use IAM policies, make sure that you follow IAM best practices. For more information, see [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) in the *IAM User Guide*.

## Result streaming actions
<a name="security-jdbc-odbc-access-result-streaming-actions"></a>

Athena has two result streaming actions with similar names. They are separate IAM actions, and both are separate from `athena:GetQueryResults`. Allowing any one of these three actions doesn't allow either of the others. The following table compares the two streaming actions.


| Attribute | `athena:GetQueryResultStream` | `athena:GetQueryResultsStream` | 
| --- | --- | --- | 
| Workgroups | DuckDB workgroups | Workgroups other than DuckDB workgroups. Not supported on DuckDB workgroups. | 
| Results that it reads | Managed query results only | Query results of a completed query | 
| What it returns | The whole result as one zstd-compressed Apache Arrow IPC stream, encrypted in transit with TLS | Result rows streamed to the JDBC or ODBC driver, encrypted in transit with TLS | 
| Who calls it | Applications that use the AWS CLI or SDKs, and the JDBC and ODBC drivers version 4.0.0 and later, which use it by default on DuckDB workgroups, and the DuckDB extension | The JDBC and ODBC drivers only. It is not exposed directly in the Athena API. | 
| Resource | Workgroup | Workgroup | 

If your IAM policies list Athena actions individually, allow each action that your clients use on the workgroups that they query. For an example policy, see [Example workgroup policies](example-policies-workgroup.md). For the other actions that DuckDB clients need, see [IAM permissions for DuckDB](duckdb-permissions.md#athena-duckdb-permissions-iam-permissions).

The same separation applies wherever a policy names these actions, including Deny statements, `NotAction` elements, service control policies, and permissions boundaries. A Deny statement or deny-list SCP that names `athena:GetQueryResults` and `athena:GetQueryResultsStream` doesn't deny `athena:GetQueryResultStream`. A permissions boundary or allow-list SCP that names only those two actions doesn't allow it. Wherever you name the result-read actions individually, add `athena:GetQueryResultStream` too. In a Deny statement, the wildcard `athena:GetQueryResult*` matches all three actions. In Allow statements, name the actions explicitly.

## Authentication methods
<a name="security-jdbc-odbc-access-authentication"></a>

The Athena JDBC and ODBC drivers support SAML 2.0-based authentication, including the following identity providers:
+ Active Directory Federation Services (AD FS)
+ Azure Active Directory (AD)
+ Okta 
+ PingFederate

For more information, see the installation and configuration guides for the respective drivers, downloadable in PDF format from the [JDBC](connect-with-jdbc.md) and [ODBC](connect-with-odbc.md) driver pages. For additional related information, see the following:
+ [Enable federated access to the Athena API](access-federation-saml.md)
+ [Use Lake Formation and JDBC or ODBC drivers for federated access to Athena](security-athena-lake-formation-jdbc.md)
+  [Configure single sign-on using ODBC, SAML 2.0, and the Okta Identity Provider](okta-saml-sso.md)

For information about the latest versions of the JDBC and ODBC drivers and their documentation, see [Connect to Amazon Athena with JDBC](connect-with-jdbc.md) and [Connect to Amazon Athena with ODBC](connect-with-odbc.md).