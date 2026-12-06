

# Discovery and business context

AWS Glue Data Catalog brings metadata from AWS services into one catalog, where you can describe it in business terms and search for it by meaning. This gives your teams and AI agents the context they need to efficiently find the right data, answer questions accurately, and produce high-quality analysis.

## How it works
<a name="catalog-discovery-business-context-how-it-works"></a>

1. **Discover metadata from AWS services.** With a single click in the AWS Glue console or a single API call, the Data Catalog makes metadata from across your AWS account available as assets. This includes tabular and unstructured data in Amazon S3, operational databases, streaming data, machine learning models and feature groups, and vector indexes. For more information, see [Enabling auto-discovery in AWS Glue Data Catalog](catalog-auto-discovery.md) and [Asset types for AWS services](aws-service-assets.md).

1. **Curate business context.** After you populate the Data Catalog with your assets, you can enrich them with glossary terms, metadata forms, and reference links. For more information, see [Adding business context](catalog-business-context.md).

1. **Search by meaning.** You can search across these assets and their business context to find results ranked by meaning instead of keyword matches. For more information, see [Semantic search for AWS Glue Data Catalog](catalog-semantic-search.md).

For information about supported Regions, see [Supported AWS Regions for discovery and business context](catalog-supported-regions.md).