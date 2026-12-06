

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# SHOW CATALOGS

SHOW CATALOGS lists the top-level catalogs that you can access, such as namespace catalogs and Amazon S3 Tables catalogs. It is useful when databases are not locally mounted, such as with Amazon Redshift Serverless with express configuration, where external catalogs don't appear in `pg_database`.

To list the databases inside a catalog, use SHOW DATABASES FROM CATALOG. For more information, see [SHOW DATABASES](r_SHOW_DATABASES.md).

## Syntax
<a name="r_SHOW_CATALOGS-syntax"></a>

```
SHOW CATALOGS 
[ LIKE '<pattern>' ]
[ LIMIT row_limit ]
```

## Parameters
<a name="r_SHOW_CATALOGS-parameters"></a>

LIKE '<pattern>'  
Filters the list to catalogs that match the pattern. Supports the wildcard characters % (percent) and \_ (underscore).

LIMIT *row\_limit*  
The maximum number of rows to return.

## Result columns
<a name="r_SHOW_CATALOGS-results"></a>

catalog\_name  
The name of the catalog.

catalog\_type  
The catalog type, such as `aws:redshift` or `aws:s3tables`.

catalog\_id  
The catalog identifier, for example `{{account-id}}:{{catalog-name}}`. For some Redshift Managed Storage catalogs, the identifier starts with the producer namespace ID instead of the account ID.

## Examples
<a name="r_SHOW_CATALOGS-examples"></a>

List the catalogs that you can access:

```
SHOW CATALOGS;

catalog_name       | catalog_type  | catalog_id
-------------------+---------------+-------------------------------
default-namespace  | aws:redshift  | 111122223333:default-namespace
s3tablescatalog    | aws:s3tables  | 111122223333:s3tablescatalog
sales-namespace    | aws:redshift  | 111122223333:sales-namespace
```

Limit the number of catalogs returned:

```
SHOW CATALOGS LIMIT 3;
```