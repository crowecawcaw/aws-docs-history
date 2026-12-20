

# Genomics data transfer, data access patterns, storage, and archival

Publication date: **December 7, 2021 ([Diagram history](diagram-history.md))**

This architecture shows how to transfer genomics data to the cloud and provide data access by using AWS services. The solution uses [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/) for raw data transfer and [AWS Transfer Family](https://docs.aws.amazon.com/transfer/latest/userguide/) for clinical and annotation data uploads. [Amazon FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/) provides high-throughput parallel file system access.

## Genomics data transfer, storage, and archival diagram
<a name="gen-diagram"></a>

![Architecture for moving genomics sequencer and clinical data to AWS for storage, archival, and high-throughput access.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/life-sciences/images/genomics-data-transfer-storage-archival.png)


The following steps describe the architecture:

1. Load a sample on the sequencer. The sequencer writes the sample to a folder on local storage on-premises. A DataSync task syncs the data from local storage to a bucket in [Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) (Amazon S3).

1. Upload annotation and clinical data files to Amazon S3 with Transfer Family by using FTP, SSH File Transfer Protocol (SFTP), or File Transfer Protocol Secure (FTPS).

1. Use existing bioinformatics tools with data in Amazon S3 through Network File System (NFS) or Server Message Block (SMB) by using [Amazon S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html).

1. Use DataSync to transfer raw genomics data from on-premises sequencers. Use Transfer Family to transfer clinical or annotation data to Amazon S3 buckets.

1. Optimize storage by writing instrument run data to an Amazon S3 bucket configured for infrequent access. Identify your Amazon S3 storage access patterns to configure your Amazon S3 bucket lifecycle policy and transfer data to the [Amazon S3 Glacier storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html).

1. Burst to the cloud from on-premises, or use data already in Amazon S3, with Amazon FSx for Lustre. This configuration gives you a high-throughput shared file system across compute clusters. The clusters can run on-premises or on [Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) instances by using [AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/).

1. Access your data in Amazon S3 from on-premises or from within your AWS account.

## Further reading
<a name="gen-further-reading"></a>

For more information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 