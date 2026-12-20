

# Life sciences data collection, storage, and processing

Publication date: **July 20, 2022 ([Diagram history](diagram-history.md))**

This architecture shows how to transfer life sciences data files to the cloud and provide data access by using AWS services for storage, processing, and analytics.

## Life sciences data collection, storage, and processing diagram
<a name="lsdc-diagram"></a>

![Reference architecture diagram showing how to transfer life sciences data to the cloud and provide data access.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/life-sciences/images/life-sciences-data-collection-storage-processing.png)


The following steps describe the architecture:

1. A lab technician runs an experiment and writes the results to a folder on an on-premises file server. An [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/) task syncs the data from local storage to a bucket in [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3).

1. The data travels to the AWS Cloud either through the internet or through a low-latency direct connection that avoids the internet, such as [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html).

1. On-premises researchers analyze data in Amazon S3 with existing bioinformatics tools by using Network File System (NFS) or Server Message Block (SMB) through [Amazon S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html).

1. Partnering entities, such as a contract research organization (CRO), can upload study results to Amazon S3 by using [AWS Transfer Family](https://docs.aws.amazon.com/transfer/latest/userguide/) for FTP, SSH File Transfer Protocol (SFTP), or File Transfer Protocol Secure (FTPS).

1. You can optimize storage by writing instrument run data to an Amazon S3 bucket configured for infrequent access. Identify your Amazon S3 storage access patterns to configure your Amazon S3 bucket lifecycle policy and transfer data to the [Amazon S3 Glacier storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html).

1. [Amazon FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/) makes data accessible to high performance computing (HPC) in the cloud for genomics, imaging, and other intensive workloads. It provides a shared file system with low-millisecond latency.

1. [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) and [AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/) orchestrate research HPC workloads in the cloud for flexible central processing unit (CPU) and graphics processing unit (GPU) computing. The workloads run on [Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) (Amazon EC2) instances or [Amazon Elastic Container Service](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/) (Amazon ECS) containers.

1. For machine learning, a common artificial intelligence and machine learning (AI/ML) toolkit includes [Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/) for feature engineering, data labeling, model training, deployment, and ML operations. [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/) runs flexible SQL queries with existing tools.

## Further reading
<a name="lsdc-further-reading"></a>

For more information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 