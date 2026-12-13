

# What is AWS Launch Wizard for SAP?

Launch Wizard for SAP is a console and API-based service that uses AWS CloudFormation to deploy SAP systems on AWS. You provide your SAP system requirements (database type, application, sizing, networking) and Launch Wizard for SAP provisions the infrastructure, configures the operating system, and optionally installs SAP software following SAP and AWS best practices. Deployments are repeatable and can be defined using JSON specification files for consistent environments across your landscape.

## What Launch Wizard for SAP does
<a name="lw-sap-what-it-does"></a>

Launch Wizard for SAP handles the following for each deployment:
+ Provisions Amazon Elastic Compute Cloud (Amazon EC2) instances with appropriate instance types based on your SAPS or memory requirements
+ Configures Amazon Elastic Block Store (Amazon EBS) storage to meet SAP HANA storage requirements based on the [Storage Configuration for SAP HANA](https://docs.aws.amazon.com/sap/latest/sap-hana/hana-ops-storage-config.html) guidelines
+ Sets up networking (security groups, overlay IPs for HA, Amazon Elastic File System (Amazon EFS) for shared filesystems)
+ Configures the operating system (hostname, kernel parameters, required packages)
+ Installs SAP software using the SAP Software Provisioning Manager from your Amazon Simple Storage Service (Amazon S3) bucket (SAP HANA, SAP NetWeaver)
+ Configures Pacemaker clusters to protect single points of failure, including the setup of HANA System Replication (HSR) and enqueue replication for HA patterns
+ Runs custom pre- and post-deployment scripts for additional configuration or software installation
+ Creates AWS CloudFormation stacks for all provisioned resources

## Deployment patterns
<a name="lw-sap-deployment-patterns"></a>


| Pattern | Description | 
| --- | --- | 
| SAP HANA database - Single instance | One EC2 instance running SAP HANA without HA. | 
| SAP HANA database - High availability | Two SAP HANA instances with synchronous system replication and Pacemaker failover across Availability Zones. | 
| SAP HANA database - Scale-out | Multiple SAP HANA nodes (master \+ workers) for datasets exceeding single-node memory. | 
| Application on SAP HANA - Single instance | SAP HANA \+ ASCS \+ PAS on one EC2 instance without HA. | 
| Application on SAP HANA - Distributed | Separate instances for SAP HANA, ASCS, and PAS. No HA. | 
| Application on SAP HANA - High availability | Full HA stack with clustered SAP HANA, clustered ASCS/ERS, and PAS across Availability Zones. | 
| Application on SAP ASE - Single instance | SAP ASE \+ ASCS \+ PAS on one EC2 instance. | 
| Application on SAP ASE - Distributed | Separate instances for SAP ASE, ASCS, and PAS. | 

SAP Web Dispatcher and additional application servers (AAS) can be added as optional components to distributed and HA deployment patterns.

## Integrations
<a name="lw-sap-integrations"></a>

Launch Wizard for SAP integrates with the following AWS services:
+  ** AWS Systems Manager for SAP** - Register your SAP system for SAP-aware operations, monitoring, and backup management.
+  ** AWS Systems Manager Agent** - Installed on all instances for remote management via Session Manager.
+  ** AWS Backint Agent** - Configure SAP HANA backups to Amazon S3 or AWS Backup during deployment.
+  ** AWS Service Catalog** - Create reusable products from successful deployments for consistent, governed reproductions.
+  **Amazon CloudWatch** - Monitoring agents installed on all deployed instances.
+  ** AWS CloudFormation** - All resources created as CloudFormation stacks for lifecycle management.

## Getting started
<a name="lw-sap-getting-started"></a>

1. Review the [supported versions](lw-sap-supported-versions.html) for your SAP product and operating system.

1. Complete the [prerequisites](lw-sap-prerequisites.html) (IAM roles, networking, OS images).

1. Upload your [SAP software](lw-sap-software-downloads.html) to an S3 bucket.

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and create a deployment.

For API-based deployments, see the deploy pages for your chosen pattern. Each includes a sample specification file.