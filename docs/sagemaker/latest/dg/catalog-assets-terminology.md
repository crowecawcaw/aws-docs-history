

# Terminology and concepts

The following terms and concepts are central to cataloging AI and data assets with Amazon SageMaker AI and AWS Glue Data Catalog. For more information about a term, see the linked documentation.

Asset  
A catalog entry that points to an underlying resource. The resource is either an *AI asset* that you create in Amazon SageMaker AI, such as a [model](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html), or a *data asset* that AWS Glue Data Catalog manages, such as a [table](https://docs.aws.amazon.com/glue/latest/dg/tables-described.html). An asset contains only metadata, not the resource itself. For the asset types that the catalog supports, see [Supported assets](catalog-assets-supported.md).

AWS Glue Data Catalog  
The central metadata repository in your AWS account. Each AWS account has one default Data Catalog in each AWS Region. When cataloging is on, Amazon SageMaker AI registers the AI assets that you have or create in the account to the Data Catalog. For more information, see [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html).

Federated catalog  
A catalog in the Data Catalog whose table definitions come from an external source, such as Snowflake Horizon or Databricks Unity Catalog. You don't need to migrate metadata into the Data Catalog. For more information, see [Catalog federation](https://docs.aws.amazon.com/lake-formation/latest/dg/catalog-federation.html).

Glossary term  
A named business definition that you associate with assets, such as `Churn Model`. You can associate terms with an entire asset or with individual columns. For more information, see [Business glossaries](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-glossaries.html).

Lineage  
The recorded relationships between assets and the jobs that produce or use them, from source data through data processing, training, and fine-tuning models. For information about how Amazon SageMaker AI captures lineage, see [Data lineage in AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/catalog-lineage-what-is.html).

Metadata form  
A template that adds your organization's fields to an asset, such as business owner or cost center. In the Data Catalog, the template is a *form type*, and the values that you attach to an asset are an *attachment*. For more information, see [Metadata forms](https://docs.aws.amazon.com/glue/latest/dg/catalog-metadata-forms.html).