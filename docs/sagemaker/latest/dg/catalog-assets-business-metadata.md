

# Organize assets with business metadata

Add business context on top of the technical metadata that AWS Glue Data Catalog stores for each asset. Business metadata comes in two forms: glossary terms, which give assets shared business meaning, and metadata forms, which add your organization's own fields. AWS Glue Data Catalog indexes both for search, so users can find assets by the vocabulary and the values that your organization already uses.

**Note**  
Amazon SageMaker AI stores glossary terms and metadata forms in AWS Glue Data Catalog. It doesn't sync this business metadata back to the underlying resource in Amazon SageMaker AI.

## Glossary terms
<a name="catalog-assets-business-metadata-glossary"></a>

Glossary terms give your AI and data assets shared business meaning. A *glossary term* is a named business definition, such as `Churn Model`, and each term belongs to a *glossary*. When you associate terms with models, feature groups, datasets, evaluators, or tables, users can find assets by the vocabulary that your organization already uses. AWS Glue Data Catalog indexes glossary terms for semantic search and stores them.

You create glossaries and terms in the AWS Glue console or in Amazon SageMaker AI Studio under **Asset Management**. You can then associate terms with assets in Amazon SageMaker AI Studio or in AWS Glue Data Catalog, and search or filter by term in Studio.

For more information, see the following topics:
+ To create glossaries and terms, and associate terms with assets and columns, see [Business glossaries](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-glossaries.html).
+ You can also search and create business glossaries for assets in Amazon SageMaker AI Studio. Choose **Catalogs**, then choose **Asset Management** to manage your glossary terms.

## Metadata forms
<a name="catalog-assets-business-metadata-forms"></a>

Metadata forms add your organization's own fields to AI and data assets, such as business owner, cost center, or risk tier. In AWS Glue Data Catalog, an administrator defines a *form type*, a reusable template that sets which fields an asset can have. Asset owners then attach a form to an asset and enter its values. AWS Glue Data Catalog indexes these fields, and stores them.

You define form types in the AWS Glue console or in Amazon SageMaker AI Studio under **Asset Management**. You can then attach forms to registered assets in Amazon SageMaker AI Studio or in AWS Glue Data Catalog. For tables and feature groups, you can also attach a form to an individual column.

For more information, see the following topics:
+ To define form types, and attach forms to assets and columns, see [Metadata forms](https://docs.aws.amazon.com/glue/latest/dg/catalog-metadata-forms.html).
+ You can also search and create custom forms for assets in Amazon SageMaker AI Studio. Choose **Catalogs**, then choose **Asset Management** to manage your metadata forms.