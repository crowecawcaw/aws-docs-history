

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Generating database credentials for an IAM identity using the Amazon Redshift CLI or API

To programmatically generate temporary database user credentials, Amazon Redshift provides the [get-cluster-credentials](https://docs.aws.amazon.com/cli/latest/reference/redshift/get-cluster-credentials.html) command for the AWS Command Line Interface (AWS CLI) and the [GetClusterCredentials](https://docs.aws.amazon.com/redshift/latest/APIReference/API_GetClusterCredentials.html) API operation. Or you can configure your SQL client with Amazon Redshift JDBC or ODBC drivers that manage the process of calling the `GetClusterCredentials` operation, retrieving the database user credentials, and establishing a connection between your SQL client and your Amazon Redshift database. For more information, see [JDBC and ODBC options for creating database user credentials](options-for-providing-iam-credentials.md#jdbc-and-odbc-options-for-database-credentials).

**Note**  
We recommend using the Amazon Redshift JDBC or ODBC drivers to generate database user credentials.

In this section, you can find steps to programmatically call the `GetClusterCredentials` operation or get-cluster-credentials command, retrieve database user credentials, and connect to the database.

**To generate and use temporary database credentials**

1. Create or modify a user or role with the required permissions. For more information about IAM permissions, see [Step 3: Create an IAM role with permissions to call GetClusterCredentialsWithIAM or GetClusterCredentials](generating-iam-credentials-steps.md#generating-iam-credentials-role-permissions).

1. As a user or role you authorized in the previous step, run the get-cluster-credentials CLI command or call the `GetClusterCredentials` API operation and provide the following values:
   + **Cluster identifier** – The name of the cluster that contains the database.
   + **Database user name** – The name of an existing or new database user.
     + If the user doesn't exist in the database and AutoCreate is true, a new user is created with PASSWORD disabled.
     +  If the user doesn't exist, and AutoCreate is false, the request fails. 
     + For this example, the database user name is `temp_creds_user`. 
   +  **Autocreate ** – (Optional) Create a new user if the database user name doesn't exist.
   +  **Database name ** – (Optional) The name of the database that the user is authorized to log on to. If database name isn't specified, the user can log on to any cluster database.
   +  **Database groups ** – (Optional) A list of existing database user groups. Upon successful login, the database user is added to the specified user groups. If no group is specified, the user has only PUBLIC permissions. The user group names must match the dbgroup resources ARNs specified in the IAM policy attached to the user or role. 
   +  **Expiration time** – (Optional) The time, in seconds, until the temporary credentials expire. You can specify a value between 900 seconds (15 minutes) and 3600 seconds (60 minutes). The default is 900 seconds.

1. Amazon Redshift verifies that the user has permission to call the `GetClusterCredentials` operation with the specified resources. 

1. Amazon Redshift returns a temporary password and the database user name. The user name prefix tells you which identity the session will run as.


<table>
<thead>
  <tr><th>Prefix</th><th>Operation</th><th>Session runs as</th></tr>
</thead>
<tbody>
  <tr><td><code>IAM:</code> or <code>IAMA:</code></td><td><code>GetClusterCredentials</code></td><td>The database user you named in <code>DbUser</code>. <code>IAMA:</code> is used when groups are added.</td></tr>
  <tr><td><code>IAMR:</code></td><td><code>GetClusterCredentialsWithIAM</code></td><td>The database user for your IAM role, <code>IAMR:role-name</code>.</td></tr>
  <tr><td><code>IAMTIP:</code></td><td><code>GetClusterCredentialsWithIAM</code></td><td>The IdP user signed in through trusted identity propagation for IAM.</td></tr>
</tbody>
</table>


   The following example uses `get-cluster-credentials-with-iam` from an IAM role session that carries a federated IdP user's identity.

   ```
   aws redshift get-cluster-credentials-with-iam --cluster-identifier examplecluster --db-name exampledb --duration-seconds 3600
   ```

   The result is as follows.

   ```
   {
     "DbUser": "IAMTIP:alice@example.com",
     "DbPassword": "EXAMPLEjArE3hcnQj8zt4XQj9Xtma8oxYEM8OyxpDHwXVPyJYBDm/gqX2Eeaq6P3DgTzgPg==",
     "Expiration": "2026-12-08T21:12:53Z",
     "NextRefreshTime": "2026-12-08T22:12:53Z"
   }
   ```

   The same call from a role session without a federated identity, or on a cluster version that doesn't support trusted identity propagation for IAM, returns `IAMR:example-role`. If the role session carries the `RedshiftDbUser` session tag, that tag's value is used as the database user and the IdP user's identity is recorded in the connection log but doesn't change the session user. For how the session identity is chosen, see [How trusted identity propagation for IAM works](redshift-iam-access-control-tip-how-it-works.md).

1. Establish a Secure Socket Layer (SSL) authentication connection with the Amazon Redshift cluster and send a login request with the user name and password from the credential response. Pass the service-generated user name through exactly as returned. Don't construct or modify its prefix. Redshift removes the transport prefix before authentication; the prefix doesn't appear in the database catalog or connection log.
**Important**  
Configure your SQL client to require SSL. Otherwise, if your SQL client automatically tries to connect with SSL, it can fall back to non-SSL if there is any kind of failure. In that case, the first connection attempt might fail because the credentials are expired or invalid, then a second connection attempt fails because the connection is not SSL. If that occurs, the first error message might be missed. For more information about connecting to your cluster using SSL, see [Configuring security options for connections](connecting-ssl-support.md).

1. If the connection doesn't use SSL, the connection attempt fails. 

1. The cluster sends an `authentication` request to the SQL client. 

1. The SQL client then sends the temporary password to the cluster. 

1. If the password is valid and has not expired, the cluster completes the connection. 