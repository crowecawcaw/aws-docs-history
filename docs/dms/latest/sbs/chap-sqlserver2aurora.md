

# Migrating a SQL Server Database to Amazon Aurora MySQL

Learn how to migrate a Microsoft SQL Server database to an Amazon Aurora MySQL-Compatible Edition database using DMS Schema Conversion and AWS Database Migration Service (AWS DMS). AWS DMS migrates your data from your SQL Server source into your Aurora MySQL target.

 AWS DMS doesn’t migrate your secondary indexes, sequences, default values, stored procedures, triggers, synonyms, views, and other schema objects that aren’t specifically related to data migration. To migrate these objects to your Aurora MySQL target, use DMS Schema Conversion. For a complete walkthrough of DMS Schema Conversion, see [Migrating SQL Server Databases to Amazon RDS for MySQL with DMS Schema Conversion](schema-conversion-sql-server-mysql.md).

This walkthrough uses two separate database users on the target: one for DMS Schema Conversion and one for AWS DMS. Don’t use the Amazon RDS **Master username** account or a superuser for either of them.

To estimate what it will cost to run this walkthrough on AWS, you can use the AWS Pricing Calculator. For more information, see [https://calculator.aws/](https://calculator.aws/).

To avoid additional charges, delete all resources after you complete the walkthrough.

**Topics**
+ [Prerequisites for Migrating from a SQL Server database to Amazon Aurora MySQL](chap-sqlserver2aurora.prerequisites.md)
+ [Step-by-step SQL Server database to Amazon Aurora MySQL migration walkthrough](chap-sqlserver2aurora.steps.md)
+ [SQL Server database migration to Amazon Aurora MySQL troubleshooting](chap-sqlserver2aurora.steps.troubleshooting.md)