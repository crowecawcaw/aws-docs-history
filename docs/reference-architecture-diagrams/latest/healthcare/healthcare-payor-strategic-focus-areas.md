

# Payor strategic focus areas

Publication date: **May 22, 2024 ([Diagram history](diagram-history.md))**

This set of reference architectures shows how payors can use advanced analytics and structured and unstructured healthcare data to enhance customer experiences, optimize resource allocation, and make informed decisions across the healthcare continuum. The solutions also help payors modernize and standardize healthcare data, and integrate core payor systems, provider data, and healthcare content repositories.

## Modernize core payor functions diagram
<a name="payor-modernize-core-functions"></a>

 This reference architecture shows how to connect core payor systems, standardize payor and provider data, and create a ready-to-go repository of healthcare content. The solution helps healthcare companies accelerate the digitization and modernization of healthcare data and gain advanced insights into healthcare data at scale. 

![Architecture to connect core payor systems, standardize payor and provider data, and build a content repository.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/healthcare/images/1-modernize-core-functions.png)


The following steps describe the architecture:

1.  Ingest data from on-premises or cloud data sources into the AWS Cloud by using [**AWS DataSync**](https://docs.aws.amazon.com/datasync/latest/userguide/) or [**AWS Database Migration Service**](https://docs.aws.amazon.com/dms/latest/userguide/) (AWS DMS), depending on the type of source. Use **DataSync** for near real-time ingestion or **AWS DMS** for database migration. Ingestion requires secure connectivity with encryption in transit and at rest. 

1.  Move the raw data into a data hub landing zone, and store it in the source format in [**Amazon Simple Storage Service**](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3). 

1.  Use [**AWS Lambda**](https://docs.aws.amazon.com/lambda/latest/dg/) functions to run shorter processing jobs that use less memory for data curation and referential integrity. You can also use these functions to initiate [**AWS Glue**](https://docs.aws.amazon.com/glue/latest/dg/) (Spark) jobs for extract, transform, and load (ETL) processing. 

1.  Cleanse and curate data into [**Amazon Redshift**](https://docs.aws.amazon.com/redshift/latest/dg/) by using standardization and data quality rules stored in a rules engine. Rules can be common across source data elements or plan-specific for extensibility. Check the atomic layer, with all datasets, for referential integrity, and apply context where necessary. The curated and atomic levels use **Amazon Redshift** as the data store along with **Amazon S3** for document storage. 

1.  Create business terms for data elements in the system. Link technical metadata to the business terms and capture and store lineage in the data catalog. An **AWS Glue crawler** interacts with data stores to populate **AWS Glue Data Catalog**, which contains references to the data that ETL jobs in **AWS Glue** use as sources and targets. [**AWS Lake Formation**](https://docs.aws.amazon.com/lake-formation/latest/dg/) centralizes permissions management of your data and provides a single place to manage access controls and data governance across your organization. 

1.  Store data in a data warehouse for business intelligence (BI), a relational database, or a key-value store for faster access, and in a blob store for bulk data consumption. Purpose-built data stores store curated data for downstream consumption. Ingest Fast Healthcare Interoperability Resources (FHIR) format data directly into [**AWS HealthLake**](https://docs.aws.amazon.com/healthlake/latest/devguide/). For relational and transaction data, use [**Amazon Relational Database Service**](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/) (Amazon RDS). For structured and semi-structured data at large scale, use **Amazon Redshift**. For all other data types, use **Amazon S3**. 

1.  Query structured claims data and create data products that care management teams can consume to provide more efficient operational analysis and improved clinical insights. Deploy analytical models, standard reports, and dashboards to visualize and study performance. [**Amazon Athena**](https://docs.aws.amazon.com/athena/latest/ug/) helps you with direct query analysis, data preparation for machine learning, and data reconciliation. Create visualization dashboards by using [**AWS Quick Sight**](https://docs.aws.amazon.com/quicksight/latest/developerguide/welcome.html), then use [**Amazon SageMaker AI**](https://docs.aws.amazon.com/sagemaker/latest/dg/) to build, train, and deploy machine learning models on the available data and integrate them with custom applications. End users include businesses, researchers, data scientists, and technical users. 

1.  A set of purpose-built services handles data security, compliance, and governance at the solution level. [**AWS Identity and Access Management**](https://docs.aws.amazon.com/IAM/latest/UserGuide/) (IAM) provides security propagation across services, and [**AWS Key Management Service**](https://docs.aws.amazon.com/kms/latest/developerguide/) (AWS KMS) encrypts data. [**Amazon CloudWatch**](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/) helps you monitor your solution's metrics, logs, and alarms. [**AWS CloudTrail**](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/) helps you monitor access to AWS endpoints. For more security and monitoring options, see the [AWS Security Decision Guide](https://aws.amazon.com/getting-started/decision-guides/security-on-aws-how-to-choose/). 

## Advanced analytics to drive business value diagram
<a name="payor-advanced-analytics"></a>

 This reference architecture helps you deliver person-centered care, improve outcomes at a lower cost, and accelerate the digitization and use of healthcare data. The solution helps you use complex structured and unstructured data on multiple determinants of health to inform clinical and community intervention. 

![Architecture for advanced analytics on structured and unstructured healthcare data to drive person-centered care.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/healthcare/images/2-advanced-analytics.png)


The following steps describe the architecture:

1.  Ingest data from on-premises or cloud data sources into AWS. Ingested data can come from any of the following data sources: clinical, claims, provider, and electronic medical records (EMR). Specific connectors ingest different data types, such as HL7v2, FHIR, CCDA, X12, or semi-structured data. You can train clinical large language models (LLMs) to convert data into FHIR for ingestion. Data ingestion requires secure connectivity with encryption at rest and in transit. Data ingestion can be streaming, near real time, or batch. 

1.  Data enrichment pipelines transform and normalize ingested data into a common data model. You can implement syntactic parser and semantic harmonization components by using AWS services such as [**Amazon Comprehend Medical**](https://docs.aws.amazon.com/comprehend-medical/latest/dev/), [**Amazon Textract**](https://docs.aws.amazon.com/textract/latest/dg/), and **AWS Lambda**. You can use LLMs from [**Amazon Bedrock**](https://docs.aws.amazon.com/bedrock/latest/userguide/) for data enrichment. This step ensures that the data ingested into **AWS HealthLake** is in FHIR R4 format. 

    Alternatively, you can use AWS Partner solutions to implement data ingestion. For more information, see [AWS HealthLake Partners](https://aws.amazon.com/healthlake/partners/). You can bring your own identity and terminology services to assist with data harmonization (Enterprise Master Patient Index, or EMPI). 

1.  Purpose-built data stores hydrate **AWS HealthLake** using common data models. You can also store data in graph databases like [**Amazon Neptune**](https://docs.aws.amazon.com/neptune/latest/userguide/), NoSQL databases like [**Amazon DynamoDB**](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/), or data lakes like **Amazon Simple Storage Service** (Amazon S3). 

1.  Providers have access to patient population data in **AWS HealthLake** and generate business insights through **Amazon Athena** and **Amazon Redshift**. **Amazon SageMaker AI** can provide machine learning insights. **Amazon Bedrock** helps you use LLMs to translate English queries into SQL FHIR queries. You can use [**Amazon DataZone**](https://docs.aws.amazon.com/datazone/latest/userguide/) to create data products and make them available in a catalog. 

1.  Create dashboards by using **AWS Quick Sight** (with [**Amazon Q**](https://aws.amazon.com/q/) integration) and enhanced applications, such as a longitudinal patient view, through [**AWS Amplify**](https://docs.aws.amazon.com/amplify/latest/userguide/). 

## Improve the customer experience diagram
<a name="payor-improve-customer-experience"></a>

 This reference architecture supports omnichannel engagement for customers. It provides a responsive, engaging, and personalized experience by combining data from care, disease, and utilization management systems and clinician contact centers to help agents make informed customer decisions. 

![Architecture for omnichannel customer engagement combining care, disease, and utilization data for contact agents.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/healthcare/images/3-improved-customer-experience.png)


The following steps describe the architecture:

1.  Callers dial through the main line or other channels and interact with the call center application. Data ingestion requires secure connectivity with encryption at rest and in transit. Data can be streamed in near real time for calls, or processed in batches for offline communications. 

1.  [**Amazon Connect Customer**](https://docs.aws.amazon.com/connect/latest/adminguide/) routes calls and uses [**Amazon Lex**](https://docs.aws.amazon.com/lexv2/latest/dg/) for conversation and **AWS Amplify** for agent applications. [**Amazon Cognito**](https://docs.aws.amazon.com/cognito/latest/developerguide/) provides security, and [**Amazon API Gateway**](https://docs.aws.amazon.com/apigateway/latest/developerguide/) provides API-based access for call log analysis. 

1.  Call logs go to **AWS Lambda**, which uses [**Amazon Data Firehose**](https://docs.aws.amazon.com/firehose/latest/dev/) to ingest them into **Amazon Simple Storage Service** (Amazon S3). **Amazon SageMaker AI** analyzes the stored logs and determines next steps. **AWS Identity and Access Management** (IAM) provides security propagation across services, and **AWS Key Management Service** (AWS KMS) encrypts data. **Amazon CloudWatch** provides logging capabilities for data pipelines, and **AWS CloudTrail** tracks API calls. 

1.  Purpose-built AWS services connect to care management systems to get member information. Use [**AWS End User Messaging**](https://docs.aws.amazon.com/sms-voice/latest/userguide/) for SMS and voice notifications, and **Connect Customer** outbound campaigns to connect with customers through scalable, targeted, multi-channel communications. 

1.  Enrich member and provider profiles in real time with data from **AWS HealthLake** and Amazon S3 data lakes, and pass them to a care management system to decide the next best action and react to member calls. 

## Further reading
<a name="payor-further-reading"></a>

 For additional information, see the following resources: 
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 