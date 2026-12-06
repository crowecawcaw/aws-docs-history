

# Discovering OpenSearch resources in the AWS Glue Data Catalog

Amazon OpenSearch Service prepares metadata about your OpenSearch Serverless collections and indexes, and your OpenSearch Service domains, so that it's ready for use in the AWS Glue Data Catalog. When you enable auto-discovery in AWS Glue, this metadata becomes available as assets in the Glue Data Catalog for your AWS account and AWS Region, next to your tables and other data assets. The catalog holds metadata only. It never contains the documents stored in your indexes.

With your OpenSearch resources in the catalog, people and AI agents can find an index by what its data is about, such as `customer orders`, instead of by its exact name. The catalog also includes the collection endpoint and every field in the index with its type, so they know how to query the index. You can add business context, such as glossary terms and metadata forms, to collections, indexes, and index fields.

## Cataloged resources
<a name="gdc-whats-cataloged"></a>

The following table lists the OpenSearch resources in the catalog, along with each resource's asset type, identifier, and cataloged metadata. Use the asset identifier to look up an asset.


| Resource | Asset type | Asset identifier | Cataloged metadata | 
| --- | --- | --- | --- | 
| OpenSearch Serverless collection | amazon.opensearch::Collection | The collection Amazon Resource Name (ARN): arn:aws:aoss:{{region}}:{{account-id}}:collection/{{collection-id}} | Configuration, status, and endpoints | 
| OpenSearch Serverless index | amazon.opensearch::Index | The collection ARN followed by the index UUID: arn:aws:aoss:{{region}}:{{account-id}}:collection/{{collection-id}}/{{index-uuid}} | Index settings, and every field in the mapping | 
| OpenSearch Service domain | amazon.opensearch::Domain | The domain ARN: arn:aws:es:{{region}}:{{account-id}}:domain/{{domain-name}} | Configuration, status, and endpoints. Indexes in domains aren't cataloged. | 

The index UUID is the value of the `index.uuid` setting, which `GET /{{index-name}}` returns. The identifier doesn't contain the index name. The index name is the asset name.

Each index is linked to its collection, so you can navigate between a collection and its indexes in the catalog.

OpenSearch Service keeps the catalog in sync with your resources:
+ When you create, update, or delete a collection, an index, or a domain, OpenSearch Service adds, updates, or removes the matching asset.
+ Collections, indexes, and domains that already existed when you enabled auto-discovery are also in the catalog.
+ Resources in other accounts or Regions don't appear in your catalog.

OpenSearch Service owns these assets. You can't edit or delete them, but you can add business context to them. For more information, see [Adding business context](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context.html) in the AWS Glue User Guide.

You cannot exclude individual collections, indexes, or domains. The only setting is AWS Glue auto-discovery, which covers every resource in the account and Region.

For the full list of cataloged fields, see [Metadata reference for OpenSearch assets in the AWS Glue Data Catalog](gdc-metadata-reference.md).

## Working with OpenSearch assets in the AWS Glue Data Catalog
<a name="gdc-working-with-assets"></a>

OpenSearch assets become available in the catalog only after you enable auto-discovery in AWS Glue for your account and Region. Auto-discovery is an AWS Glue setting that applies to assets from every AWS service, not only OpenSearch. The AWS Glue User Guide covers how to work with these assets:
+ To turn auto-discovery on or off, see [Turning auto-discovery on and off](https://docs.aws.amazon.com/glue/latest/dg/catalog-auto-discovery.html) in the AWS Glue User Guide.
+ For the AWS Regions where auto-discovery is available, see [AWS Glue Data Catalog Region availability](https://docs.aws.amazon.com/glue/latest/dg/catalog-supported-regions.html) in the AWS Glue User Guide.
+ To search for assets and read their metadata, see [Semantic search for AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-semantic-search.html) in the AWS Glue User Guide.
+ For the IAM permissions to search, read, and add business context to assets, see [Business context](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context.html) in the AWS Glue User Guide.
+ To let AI agents find assets in the catalog, see [Using AI agents with the catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context-getting-started.html#business-context-getting-started-agent-toolkit) in the AWS Glue User Guide. To have an agent work with the collection or domain it finds, see [MCP Server and Agent Skills for Amazon OpenSearch Service](mcp-server-agent-skills.md).

Access to assets in the catalog is controlled by IAM permissions for AWS Glue, not by OpenSearch Serverless data access policies or fine-grained access control. Seeing an asset doesn't give access to the data in it. To query a collection or domain, a principal still needs OpenSearch Service permissions. For more information, see [Data access control for Amazon OpenSearch Serverless](serverless-data-access.md) and [Identity and Access Management in Amazon OpenSearch Service](ac.md).

## Considerations
<a name="gdc-considerations"></a>

Consider the following:
+ Before you enable auto-discovery, OpenSearch Serverless prepares metadata for collections and for indexes in collections encrypted with an AWS owned key. These appear soon after you enable auto-discovery. Indexes in a collection encrypted with a customer managed AWS KMS key are prepared only after auto-discovery is enabled, so they take longer to appear.
+ An index whose metadata is larger than the AWS Glue Data Catalog size limit isn't cataloged.
+ System indexes, whose names start with a period, such as `.opensearch_dashboards_1`, aren't cataloged.

## Supported AWS Regions
<a name="gdc-integration-regions"></a>

OpenSearch Service prepares metadata for the AWS Glue Data Catalog in the following AWS Regions:
+ US East (N. Virginia) (`us-east-1`)
+ US East (Ohio) (`us-east-2`)
+ US West (N. California) (`us-west-1`)
+ US West (Oregon) (`us-west-2`)
+ Asia Pacific (Hong Kong) (`ap-east-1`)
+ Asia Pacific (Hyderabad) (`ap-south-2`)
+ Asia Pacific (Mumbai) (`ap-south-1`)
+ Asia Pacific (Osaka) (`ap-northeast-3`)
+ Asia Pacific (Seoul) (`ap-northeast-2`)
+ Asia Pacific (Singapore) (`ap-southeast-1`)
+ Asia Pacific (Sydney) (`ap-southeast-2`)
+ Asia Pacific (Tokyo) (`ap-northeast-1`)
+ Canada (Central) (`ca-central-1`)
+ Europe (Frankfurt) (`eu-central-1`)
+ Europe (Ireland) (`eu-west-1`)
+ Europe (London) (`eu-west-2`)
+ Europe (Milan) (`eu-south-1`)
+ Europe (Paris) (`eu-west-3`)
+ Europe (Spain) (`eu-south-2`)
+ Europe (Stockholm) (`eu-north-1`)
+ Europe (Zurich) (`eu-central-2`)
+ South America (São Paulo) (`sa-east-1`)

## Related resources
<a name="gdc-related-resources"></a>
+ [Asset types in the AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/aws-service-assets.html) in the AWS Glue User Guide
+ [Adding business context](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context.html) in the AWS Glue User Guide
+ [Semantic search for AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-semantic-search.html) in the AWS Glue User Guide
+ [Business glossaries for AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-glossaries.html) in the AWS Glue User Guide
+ [Skill assets for AI agents](https://docs.aws.amazon.com/glue/latest/dg/catalog-skill-assets.html) in the AWS Glue User Guide
+ [MCP Server and Agent Skills for Amazon OpenSearch Service](mcp-server-agent-skills.md)
+ [Data access control for Amazon OpenSearch Serverless](serverless-data-access.md)
+ [Encryption in Amazon OpenSearch Serverless](serverless-encryption.md)