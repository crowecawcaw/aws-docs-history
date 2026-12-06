

# Supported assets

When an administrator turns on cataloging, Amazon SageMaker AI registers the following AI assets to AWS Glue Data Catalog. Each asset contains metadata that Amazon SageMaker AI captures from the underlying resource. The resource itself stays where it is. The following table lists these AI assets, along with the data assets that the Data Catalog already manages.


**Assets**  

| Asset type | Source in Amazon SageMaker AI | Description | Cataloged metadata example | 
| --- | --- | --- | --- | 
| Model | [Amazon SageMaker Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html) | A group of model versions that address the same use case, known as a model group. | Name, description, owner, and the model versions in the group | 
| Model version | [Amazon SageMaker Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html) | A single iteration of a model, created from a training run or registered as a versioned entry. | Approval status, lifecycle stage, source URI, model artifacts, and inference containers | 
| Deployable model | [Model deployment](https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-deployment.html) | A model that's ready to deploy to an endpoint. | Containers, instance types, execution modes, and network isolation settings | 
| Feature group | [Amazon SageMaker Feature Store](https://docs.aws.amazon.com/sagemaker/latest/dg/feature-store.html) | A group of features, with both online and offline stores. A feature is an individual data attribute, with a name and a type, that you use as input for model training and inference. | Schema, record identifier, event time feature, and storage locations, including the AWS Glue table for the offline store | 
| Dataset | [Model customization asset](https://docs.aws.amazon.com/sagemaker/latest/dg/model-customize-open-weight-create-assets-ui.html) | A versioned metadata record of datasets and schema. | Version, status, keywords | 
| Evaluator | [Model customization asset](https://docs.aws.amazon.com/sagemaker/latest/dg/model-customize-open-weight-create-assets-ui.html) | A versioned scoring framework that assesses model performance. | Version, status, keywords | 
| Table | — | A table that the Data Catalog manages, such as an Apache Iceberg table in Amazon S3. A table can also come from a federated catalog, where its definition comes from an external source. For more information, see [Creating tables](https://docs.aws.amazon.com/glue/latest/dg/tables-described.html) and [Connect data in a federated catalog](https://docs.aws.amazon.com/lake-formation/latest/dg/federated-catalog-data-connection.html). | — | 