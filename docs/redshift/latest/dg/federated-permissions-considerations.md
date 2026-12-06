

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Considerations when using Amazon Redshift federated permissions

The following are considerations and limitations for sharing Amazon Redshift data using federated permissions. For general information on data sharing considerations and limitations, see [ Considerations when using data sharing in Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/dg/datashare-considerations.html).

This feature is supported only with [ cluster versions 206 and onwards](https://docs.aws.amazon.com/redshift/latest/mgmt/cluster-versions.html#cluster-version-206).

**Environment Requirements**

Both registered and consumer Redshift instances must meet these requirements:
+ **Instance type**: RG or RA3 provisioned clusters or Serverless workgroups
+ **Region**: Same AWS Region
+ **Account**: Same AWS account
+ **Encryption**: Enabled
+ **Isolation level**: Snapshot isolation

**Unsupported Objects**

Consumer instances cannot access the following objects from the federated permissions catalog:
+ SQL UDFs, Python UDFs, and Lambda UDFs
+ ML Models
+ External schema created on the registered instance

**Coarse-grained Access Control Restrictions**

Grant is supported only on table, database, schema, functions used with 3dot notation

**Fine-grained access control restrictions**

In addition to standard Row-level Security (RLS) and Dynamic Data Masking (DDM) policy restrictions in Amazon Redshift, consumer instances cannot access RLS or DDM protected objects from the federated permissions catalog if the policies contain these system functions:
+ `user_is_member_of`
+ `role_is_member_of`
+ `user_is_member_of_role`

Note: In current release of Redshift, metadata of FGAC related tables accessed on consuming Redshift Warehouses are temporarily visible in catalog.

**Metadata Discovery**
+ SHOW commands are supported for Columns, Tables, Stored Procedures, Functions, and Parameters.

**Lake Formation**
+ Lake Formation permissions are not supported on objects in Amazon Redshift federated permissions catalog.

**Identity**
+ IAM and IAM Identity Center global identities, and people carried through trusted identity propagation for IAM, can query objects in an Amazon Redshift federated permissions catalog.
+ When your Amazon Redshift Cluster or Amazon Redshift Serverless Namespace is registered with Amazon Redshift federated permissions, you cannot manage the data governance for IAM federated user(s) using the IAM federated group(s). This includes any previously configured granular access controls on objects through IAM federated groups.
+ When registering an existing Amazon Redshift Cluster or Amazon Redshift Serverless Namespace with an Amazon Redshift federated permissions catalog, all AWS IAM Identity Center federated users, including those who previously had access, must be explicitly granted CONNECT privileges to access the cluster or workgroup. For more information about granting CONNECT privileges, see [Connect privileges](federated-permissions-prereqs.md#federated-permissions-prereqs-connect).
+ AWS IAM federated users who connect to Amazon Redshift clusters or workgroups using principal tags and temporary IAM credentials aren't recognized as global identities and can't access Amazon Redshift federated permissions catalogs. Supported global identities include AWS IAM Identity Center federated users, AWS IAM federated users and roles, and people carried through trusted identity propagation for IAM.
+ When your Amazon Redshift cluster or Amazon Redshift Serverless namespace is registered with Amazon Redshift federated permissions, the following GRANT command limitations apply to global identities, including AWS IAM Identity Center users and roles, AWS IAM users and roles, and people carried through trusted identity propagation for IAM:
  + You cannot grant a federated role to any user or role. One exception to this rule is you can grant a Redshift database role to a IAM federated user.
  + You cannot grant any role to a federated role or user. One exception to this rule is you can grant a system-defined role to federated user or role.

**Engine Access**
+ Access from engines other than Redshift is not supported

**Alter User Set Global identity**
+ Supported only on "Select", "Delete", "Update", "Show", "Insert"
+ IAM role associated with a user by using ALTER USER SET GLOBAL IDENTITY is only used when the query is against Redshift Warehouse with Federated Permissions and only when the query targets a relation, such as SELECT, UDPATE and DELETE queries.
+ Such IAM role is also used SHOW DATABASES, SHOW SCHEMAS and SHOW TABLES queries against resources in Redshift Warehouse with Federated Permissions.
+ Such IAM role is not used on data definition queries such as CREATE, ALTER and DROP.

**Secure logging DEBUG permission**
+ The DEBUG permission can be granted only on a database in an Amazon Redshift warehouse with federated permissions, not on a local database or a database created from an AWS Lake Formation or AWS Glue Data Catalog catalog.
+ Only a superuser or the database owner can grant or revoke DEBUG.
+ DEBUG can be granted only to a global identity, an IdC group, or the administrators of a consumer account. It can't be granted to PUBLIC, to a local user, or to a local group.
+ For the ADMINS OF ACCOUNT grantee form, only the same account that owns the producer can be specified.
+ DEBUG isn't included in GRANT ALL ON DATABASE and must be granted explicitly. It can be granted on only one database per statement and can't be combined with other permissions in the same statement.
+ DEBUG is prospective only. Records generated while DEBUG was active remain visible for the lifetime of the log.
+ For a query that joins multiple databases with federated permissions, DEBUG must be granted on every database that contributes FGAC-protected data to the query. Otherwise, the records for the query remain redacted.
+ For more information, see [Usage notes for granting the DEBUG permission](r_GRANT-usage-notes.md#r_GRANT-usage-notes-debug).

**Error Message**
+ Any unsupported operations against database in Amazon Redshift Federated Permissions catalog will show following error:

  ```
  Operation is not supported through datashares
  ```