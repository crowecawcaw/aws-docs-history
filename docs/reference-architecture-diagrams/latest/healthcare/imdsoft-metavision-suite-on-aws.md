

# iMDSoft MetaVision Suite on AWS

Publication date: **November 28, 2022 ([Diagram history](diagram-history.md))**

This architecture helps you deploy MetaVision Suite on AWS. MetaVision Suite by iMDSoft is a clinical information system designed to support the delivery of care in adult, neonatal, and pediatric intensive care units (ICU) with [MetaVision ICU](https://imd-soft.com/metavision/icu/), and in anesthesia and operating rooms with [MetaVision OR](https://imd-soft.com/metavision/anesthesia/).

**Note**  
This architecture is for reference only. Your deployment architecture depends on service availability, end customer requirements, solution features, and sizing. 

## iMDSoft MetaVision Suite on AWS diagram
<a name="imdsoft-diagram1"></a>

![Reference architecture diagram showing how you can use AWS to deploy MetaVision Suite.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/healthcare/images/imdsoft-metavision-suite-on-aws.png)


The following steps describe the architecture:

1. Hospital users access MetaVision Suite by using Citrix client workstations. Bedside devices communicate through a serial server with the MetaVision Integration Engine (MVIE) instance on AWS. Emergency Data Access (EDA) workstations provide a disaster recovery capability if connectivity is lost. 

1. Hospital sites use redundant [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/) connections to access AWS. TLS encrypts data in transit. 

1. Deploy MetaVision Application Server on [Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) (Amazon EC2) instances with Citrix across multiple Availability Zones. 

1. The MVIE is a communication server responsible for connectivity to hospital devices and to other clinical and administration systems. Host the MVIE server on **Amazon EC2** **Windows Server** instances across multiple Availability Zones, and set it up as a Windows Server Failover Cluster (WSFC) for high availability. 

1. The MetaVision Database stores data from medical devices, hospital systems, and data entered by clinicians. It uses SQL Server deployed on **Amazon EC2** instances. [SQL Server Always On Failover Cluster Instances (FCIs)](https://docs.aws.amazon.com/prescriptive-guidance/latest/optimize-costs-microsoft-workloads/sql-server-hadr.html) run across Availability Zones to achieve high availability. 

1. A standalone SQL Server replica on **Amazon EC2** serves reporting requirements and synchronizes data with EDA workstations. 

1. [Amazon FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/) file shares provide shared storage for the SQL Server instances and a file-share witness for the FCIs. 

1. Use transactional replication to continuously synchronize the on-premises EDA workstations. 

## Further reading
<a name="imdsoft-further-reading"></a>

 For additional information, see the following resources: 
+ [AWS Architecture Icons](https://aws.amazon.com/architecture/icons)
+ [AWS Architecture Center](https://aws.amazon.com/architecture)
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 