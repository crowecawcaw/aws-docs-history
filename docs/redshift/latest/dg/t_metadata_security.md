

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Metadata security

Like Amazon Redshift’s row-level security, metadata security gives you more granular control over your metadata. If metadata security is enabled for your provisioned cluster or serverless workgroup, users can see metadata for the objects for which they have viewing access. With metadata security, you can separate visibility based on your needs. For example, you can use a single data warehouse to centralize all of your data storage. However, if you store data for multiple sectors, managing security can become troublesome. With metadata security enabled, you can configure your visibility. Users of one sector can have more visibility over their objects, while you restrict viewing access to users of another sector. Metadata security supports all object types, such as schemas, tables, views, materialized views, stored procedures, user-defined functions, and machine learning models.

Users can see metadata of objects under the following circumstances:
+ If object access is granted to the user.
+ If object access is granted to a group or a role that the user is a part of.
+ The object is public.
+ The user is the owner of the database object.

To enable metadata security, use the [ALTER SYSTEM](https://docs.aws.amazon.com/redshift/latest/dg/r_ALTER_SYSTEM.html) command. The following is the syntax of how to use the ALTER SYSTEM command with metadata security.

```
ALTER SYSTEM SET metadata_security=[true|t|on|false|f|off];
```

When you enable metadata security, all users who have the necessary permissions can see the relevant metadata of objects that they have access to. If you want only certain users to be able to see metadata security, grant the `ACCESS CATALOG` permission to a role, and then assign the role to the user. For more information about using roles to better control security, see [Role-based access control](https://docs.aws.amazon.com/redshift/latest/dg/t_Roles.html).

The following example demonstrates how to grant the `ACCESS CATALOG` permission to a role, and then assigns the role to a user. For more information about granting permissions, see the [GRANT](https://docs.aws.amazon.com/redshift/latest/dg/r_GRANT.html) command.

```
CREATE ROLE sample_metadata_viewer;

GRANT ACCESS CATALOG TO ROLE sample_metadata_viewer;

GRANT ROLE sample_metadata_viewer to salesadmin;
```

If you prefer to use already defined roles, the [system-defined roles](https://docs.aws.amazon.com/redshift/latest/dg/r_roles-default.html) `operator`, `secadmin`, `dba`, and `superuser` all have the necessary permissions to view object metadata. By default, superusers can see the complete catalog.

```
GRANT ROLE operator to sample_user;
```

If you’re using roles to control metadata security, you have access to all of the system views and functions that come with role-based access control. For example, you can query the [ SVV\_ROLES](https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_ROLES.html) view to see all roles. To see if a user is a member of a role or group, use the [USER\_IS\_MEMBER\_OF ](https://docs.aws.amazon.com/redshift/latest/dg/r_USER_IS_MEMBER_OF.html) function. For a full list of SVV views, see [ SVV metadata views](https://docs.aws.amazon.com/redshift/latest/dg/svv_views.html). For a list of system information functions, see [ System information functions](https://docs.aws.amazon.com/redshift/latest/dg/r_System_information_functions.html).

**Note**  
Metadata security controls what users see when they query metadata in Amazon Redshift. It doesn't apply to Metadata Discovery. If Metadata Discovery is turned on for your AWS account, Amazon Redshift publishes the metadata of your databases, schemas, tables, and views to the AWS Glue Data Catalog whether or not metadata security is on. The permissions that you set in AWS Glue control who can see the published metadata. For more information, see [Metadata Discovery](https://docs.aws.amazon.com/redshift/latest/mgmt/metadata-discovery.html) in the *Amazon Redshift Management Guide*.