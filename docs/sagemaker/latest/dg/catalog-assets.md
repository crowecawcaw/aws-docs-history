

# Catalog your AI and data assets

Use AWS Glue Data Catalog with Amazon SageMaker AI to discover, access, and govern the AI assets that your organization builds. You can work with these AI assets alongside the data assets that your organization already manages. Cataloging is opt-in. After an administrator turns on cataloging for your AWS account, Amazon SageMaker AI automatically registers your existing and new AI assets to AWS Glue Data Catalog as you create or modify them. You can then search for a model and the data assets that trained it in one place.

AI assets and data assets share the same system of record. A *data asset* is a table that AWS Glue Data Catalog manages. An *AI asset* is a resource that you create in Amazon SageMaker AI, such as a model or a feature group. Each catalog entry holds metadata that points to the underlying resource.

An administrator turns on cataloging once for the account in the AWS Glue console, and can turn it off at any time. After that, Amazon SageMaker AI registers an asset entry with technical metadata for each new or existing resource. You don't need to register your assets in AWS Glue, and administrators don't maintain a separate inventory.

Amazon SageMaker AI also sends the lineage records (both automatic and manual) to Glue Lineage, so you can trace any model back through lineage. As your processing, training, and fine-tuning jobs run, Amazon SageMaker AI emits lineage events. AWS Glue Data Catalog combines these events with lineage across AWS resources into a graph. You view the lineage graph on the detail page of each asset.

You can add your own business context on top of the technical metadata. Administrators define metadata forms that capture fields such as business owner or risk tier. They also define a shared glossary. Both are searchable, so a user who needs an approved model for a business problem can find it using the terms that your organization already uses.

For example, consider two teams that work in the same AWS account. The fraud team trains a model on transaction tables and registers it, and the model appears in the catalog with lineage back to those tables. The payments team searches the catalog for a fraud model and reviews its metadata, lineage, and business context. The team can see which data trained the model, who owns it, and how it's classified, and then decide whether it fits their use case.

Each AWS account has a AWS Glue Data Catalog, and Amazon SageMaker AI registers AI assets in the account there. All users in the account search the same catalog and access the assets that they have permissions for. You browse and search the catalog from the **Catalogs** page in Amazon SageMaker AI Studio, so you can find assets without leaving Amazon SageMaker AI.

This page includes the following topics:
+ [Terminology and concepts](catalog-assets-terminology.md)
+ [How cataloging works](catalog-assets-how-it-works.md)
+ [Supported assets](catalog-assets-supported.md)
+ [Set up catalog](catalog-assets-set-up.md)
+ [Organize assets with business metadata](catalog-assets-business-metadata.md)
+ [User guide](catalog-assets-user-guide.md)
+ [Trace lineage from data to AI](catalog-assets-lineage.md)
+ [Lineage tracking OpenLineage facets](lineage-tracking-ol-facets.md)
+ [Use Amazon SageMaker AI system tables](catalog-assets-system-tables.md)
+ [Bring external catalogs](catalog-assets-external.md)