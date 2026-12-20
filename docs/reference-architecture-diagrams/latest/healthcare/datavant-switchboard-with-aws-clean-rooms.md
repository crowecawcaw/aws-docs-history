

# Datavant Switchboard with AWS Clean Rooms

Publication date: **January 24, 2024 ([Diagram history](diagram-history.md))**

Datavant data de-identification and tokenization tools help healthcare and life sciences companies replace private patient information with an encrypted token that can't be reverse-engineered to reveal sensitive information. These companies can use AWS Clean Rooms with collaborators to securely analyze and gain new insights from their collective datasets without sharing, copying, or moving one another's underlying data outside of AWS.

## Datavant Switchboard with AWS Clean Rooms diagram
<a name="datavant-diagram1"></a>

![Architecture for de-identifying and tokenizing patient data with Datavant Switchboard and AWS Clean Rooms.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/healthcare/images/datavant-switchboard-with-aws-clean-rooms.png)


The following steps describe the architecture:

1.  De-identify and tokenize data in an [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3) bucket by using Datavant Switchboard. Deploy the container through supported methods, including [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/), [Amazon Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/latest/userguide/) (Amazon EKS), and [Amazon Elastic Container Service](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/) (Amazon ECS). 

1.  Link tokenized data with fellow collaborators through Datavant Switchboard and store the output in an **Amazon S3** bucket. 

1.  Use [AWS Glue crawler](https://docs.aws.amazon.com/glue/latest/dg/) to crawl linked, tokenized data. Prepare the data source for collaboration with **AWS Glue Data Catalog**. 

1.  The collaboration creator initiates [AWS Clean Rooms](https://docs.aws.amazon.com/clean-rooms/latest/userguide/) and invites the member to the collaboration. Members agree on and implement analysis rules. Members associate configured tables from **Data Catalog** and give the **AWS Clean Rooms** service role access to their **AWS Glue** tables. 

1.  The member who can query uses AGGREGATE and LIST functions across tables in the collaboration. This member can export results to **Amazon S3** for the member who can receive query results. 

1.  The member who can receive query results can use analytics services, including [Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/dg/), [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/), [Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/), [Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/), and more to derive insights from newly enriched datasets. 

## Further reading
<a name="datavant-further-reading"></a>

 For additional information, see the following resources: 
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 