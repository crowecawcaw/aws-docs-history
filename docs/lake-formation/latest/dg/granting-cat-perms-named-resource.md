

# Granting data permissions using the named resource method

The named Data Catalog resource method is a way of granting permissions to AWS Glue Data Catalog objects, such as catalogs, databases, tables, columns, and views, using a centralized approach. It allows you to define resource-based policies that control access to specific resources within your data lake.

When you use the named resource method to grant permissions, you can specify the resource type and the permissions that you want to grant or revoke for that resource. You can also revoke the permission later if needed, thereby removing the permissions from the associated resources. 

You can grant permissions by using the AWS Lake Formation console, APIs, or the AWS Command Line Interface (AWS CLI).

**Note**  
You can use the named resource method to grant permissions to users and groups that are propagated through trusted identity propagation, and to agents and workloads that have an IAM [agent and workload identity](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html). Set the `DataLakePrincipalIdentifier` to `user:{{subject}}`, `group:{{name}}`, or `workload:{{subject}}`, as in the following example.  

```
aws lakeformation grant-permissions --principal DataLakePrincipalIdentifier=group:data-analysts --permissions "SELECT" --resource '{ "Table": {"DatabaseName":"retail", "Name":"inventory"}}'
```
For more information, see [Granting permissions to users and groups](identity-center-integration.md) and [Specifying principals in Lake Formation](tip-principals.md).

**Topics**
+ [Granting catalog permissions using the named resource method](granting-multi-catalog-permissions.md)
+ [Granting database permissions using the named resource method](granting-database-permissions.md)
+ [Granting table permissions using the named resource method](granting-table-permissions.md)
+ [Granting permissions on views using the named resource method](granting-view-permissions.md)