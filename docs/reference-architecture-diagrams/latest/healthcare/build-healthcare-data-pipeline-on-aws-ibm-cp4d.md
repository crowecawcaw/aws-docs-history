

# Build a healthcare data pipeline on AWS with IBM Cloud Pak for Data

Publication date: **April 19, 2023 ([Diagram history](diagram-history.md))**

This architecture helps you build data pipelines and use machine learning (ML) models to predict patient treatment outcome, readmission rate, or disease progression. 

## Build a healthcare data pipeline on AWS with IBM Cloud Pak for Data diagram
<a name="hdp-diagram1"></a>

![Reference architecture diagram showing a data pipeline on AWS with IBM Cloud Pak for Data.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/healthcare/images/build-healthcare-data-pipeline-on-aws-ibm-cp4d.png)


The following steps describe the architecture:

1. Connected medical devices stream patient health information to [Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/). 

1. [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/) transforms the format of the streaming data. 

1. If the transformation fails, [Amazon Simple Notification Service](https://docs.aws.amazon.com/sns/latest/dg/) (Amazon SNS) receives a notification and invokes a reprocessing API to rectify the failure. 

1. After successful format transformation, **Firehose** persists data in [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3). 

1. [IBM Cloud Pak for Data](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x?topic=services-watson-studio) (CP4D) uses its connection services to access data in **Amazon S3** and on-premises. 

1. You can use [IBM Watson Knowledge Catalog](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x?topic=services-watson-knowledge-catalog) to create a data governance framework, perform data enrichment, and train ML models. You can create data protection rules for data access and mask sensitive information. 

1. With [IBM DataStage](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x?topic=services-datastage), you can create, edit, load, and run data transformation jobs to generate enriched and tailored information. 

1. Use [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio) to analyze data, and build and train ML models. 

1. Deploy trained models to [IBM Watson Machine Learning](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x?topic=services-watson-machine-learning), which exposes them as endpoints. Integrate these endpoints with a healthcare application to provide insights into patient condition. 

1. Dashboards provide information for patient treatment, outcome prediction, readmission rate, and disease progression. 

1. [IBM Security QRadar Extended Detection and Response (XDR)](https://www.ibm.com/qradar) on [Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) (Amazon EC2) collects, processes, and aggregates [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/) flow logs, [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/) logs, and IBM CP4D logs. It uses these logs to manage security and provide near real-time monitoring and threat alerts. 

## Further reading
<a name="hdp-further-reading"></a>

 For additional information, see the following resources: 
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 
+  [IBM Cloud Pak for Data](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x) 
+  [IBM Watson Knowledge Catalog](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x?topic=services-watson-knowledge-catalog) 
+  [IBM DataStage](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x?topic=services-datastage) 
+  [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio) 
+  [IBM Watson Machine Learning](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.6.x?topic=services-watson-machine-learning) 
+  [IBM Security QRadar XDR](https://www.ibm.com/qradar) 