

# Using DynamoDB with AWS Glue Data Catalog and AWS Context

AI agents give more accurate answers when they know which data exists, what it means, and how to read it. AWS Glue Data Catalog and AWS Context give agents this knowledge about your DynamoDB tables, without moving your data out of DynamoDB.
+ **AWS Glue Data Catalog** brings metadata from AWS services into one catalog, where you can describe it in business terms and search for it by meaning. When you turn on auto-discovery, your DynamoDB tables appear in the catalog automatically, with their keys, indexes, and settings.
+ **AWS Context** builds a context graph from your sources, including the Data Catalog. Agents use it through Model Context Protocol (MCP) tools and APIs to find the right table and understand it. When an answer needs item data, AWS Context queries DynamoDB directly, using the caller's permissions or a data access role that you choose.

DynamoDB builds the catalog metadata from your table configuration. It doesn't read your items to do so.

**Topics**
+ [What DynamoDB publishes to the catalog](#ddb-glue-catalog-context-publishes)
+ [Getting started](#ddb-glue-catalog-context-start)
+ [Helping agents understand your tables](#ddb-glue-catalog-context-tags)
+ [How agents read your items](#ddb-glue-catalog-context-reads)
+ [Limiting full table scans](#ddb-glue-catalog-context-scans)
+ [Related resources](#ddb-glue-catalog-context-related)

## What DynamoDB publishes to the catalog
<a name="ddb-glue-catalog-context-publishes"></a>

Table  
Billing mode, table class, encryption, deletion protection, and point-in-time recovery settings.

Table schema  
Key attributes and their data types, and the table's secondary and vector indexes. Table schema assets are in preview in selected AWS Regions.

Because DynamoDB tables don't have a fixed schema, the table schema lists only the attributes that the table and its indexes define, including attributes projected into a secondary index. Other item attributes aren't listed. Agents can still read and filter on these attributes, because they read whole items. Questions that filter on them run as a `Scan`. For field details and Regions, see [Asset types for AWS services](https://docs.aws.amazon.com/glue/latest/dg/aws-service-assets.html#aws-service-assets-dynamodb) in the *AWS Glue User Guide*.

## Getting started
<a name="ddb-glue-catalog-context-start"></a>

1. Turn on auto-discovery for your account and Region. For instructions, see [Enabling auto-discovery in AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-auto-discovery.html) in the *AWS Glue User Guide*.

1. To let agents query your tables, create an AWS Glue connection of type `DYNAMODB` and an AWS Context connection that uses it. Give the AWS Context connection an ingestion role with `glue:SendMetadata`. Without it, no metadata reaches AWS Context, and no error is reported. For instructions, see [Amazon Redshift, DynamoDB, Aurora PostgreSQL, and RDS for Oracle](https://docs.aws.amazon.com/context/latest/userguide/aurora-redshift-rds-source.html) in the *AWS Context User Guide*.

1. Create an Agent Context and add a connection mapping for the connection. AWS Context then ingests your table metadata. Agents can answer questions after ingestion finishes. For instructions, see [Create a data mapping](https://docs.aws.amazon.com/context/latest/userguide/create-a-data-mapping.html) in the *AWS Context User Guide*.

AWS Context is available in selected AWS Regions. For the current list, see [Supported Regions](https://docs.aws.amazon.com/context/latest/userguide/what-is-supported-regions.html) in the *AWS Context User Guide*. The AWS Glue connection must be in the same account and Region as the AWS Context connection.

## Helping agents understand your tables
<a name="ddb-glue-catalog-context-tags"></a>

Use the following table tags to shape what agents see in the catalog.


| Tag key | Value | Effect | 
| --- | --- | --- | 
| `Description` | Free text | The catalog uses the value as the description of the table and its table schema. Changes usually appear in the catalog within minutes. If you remove the tag, the catalog removes the description.<br />This is the main way agents learn what a table is for and what its keys mean. Describe what the table holds, what the partition key and sort key represent, and their formats. For example: *Storefront orders. One item per order. Partition key is the customer ID like CUST-1042. Sort key is the order date like 2026-12-01.*<br />A tag value can be up to 256 characters. Apostrophes, parentheses, commas, and `#` aren't allowed, so write "customer ID" rather than "customer's ID." For all tag rules, see [Adding tags and labels to resources in DynamoDB](Tagging.md). | 
| `DataModelPreviewOptOut` | `true` | The catalog still lists the table, and removes its table schema, including a schema published before you added the tag. To publish the schema again, remove the tag or change its value. Changes usually take effect within minutes. | 

**Important**  
The opt-out tag controls catalog metadata only. It doesn't stop AWS Context from reading the table's items. Without the table schema, AWS Context doesn't know the table's keys, so even a question on the partition key runs as a `Scan`. If `dynamodb:Scan` isn't allowed, AWS Context can't answer questions about the table. To control item reads, use IAM permissions as described in the next section.

For how to add tags, see [Adding tags and labels to resources in DynamoDB](Tagging.md).

## How agents read your items
<a name="ddb-glue-catalog-context-reads"></a>

AWS Context reads items with the caller's credentials or with a data access role that you choose. IAM permissions decide which tables it can read. Grant access only to the tables that agents need.

When a question filters on the partition key with an equality condition, AWS Context runs a `Query`. Any other filter reads the whole table with a `Scan`, which consumes read capacity and, for on-demand tables, incurs read request charges. Each query returns at most 50 items to the agent. The agent can request more to get the rest. The following examples use the orders table described earlier.


| Question | How it runs | Read cost | 
| --- | --- | --- | 
| Show the order that customer CUST-1042 placed on 2026-12-01. | `Query` | Reads only that customer's items. | 
| List the orders that customer CUST-1042 placed in December. | `Query` | Reads only that customer's items. | 
| Which orders shipped late last week? | `Scan` | Reads every item in the table. | 

## Limiting full table scans
<a name="ddb-glue-catalog-context-scans"></a>

Allow `dynamodb:Scan` only on the tables where a full read is acceptable, such as small reference or lookup tables. For large or high-traffic tables, leave `dynamodb:Scan` out of the permissions that AWS Context uses. Without it, AWS Context can't scan those tables, so it can't answer questions that need a `Scan`, including questions that filter on a secondary index key. Questions that filter on the table's partition key with an equality condition run as a `Query`, which needs `dynamodb:Query` and `dynamodb:DescribeTable`.

**Tip**  
Name the partition key value in your question, such as a customer ID, to get a `Query` instead of a `Scan`.

## Related resources
<a name="ddb-glue-catalog-context-related"></a>
+ [What is AWS Context](https://docs.aws.amazon.com/context/latest/userguide/what-is-service.html) in the *AWS Context User Guide*
+ [Adding business context](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context.html) in the *AWS Glue User Guide*
+ [Adding tags and labels to resources in DynamoDB](Tagging.md)