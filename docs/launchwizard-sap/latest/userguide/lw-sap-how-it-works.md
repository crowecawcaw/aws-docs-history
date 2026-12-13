

# How Launch Wizard for SAP works

## What gets deployed
<a name="_what_gets_deployed"></a>

When you create a deployment, Launch Wizard for SAP provisions and configures the following resources using AWS CloudFormation:
+  **Amazon EC2 instances** - One or more instances based on your deployment pattern. Instance types are selected from those validated for SAP workloads on AWS.
+  **Amazon EBS volumes** - Storage for SAP HANA data, log, and shared filesystems (or SAP ASE data, log, and backup). Volume sizes and IOPS are calculated based on the instance type you select.
+  **Amazon EFS file systems** - Shared storage for `/sapmnt`, `/usr/sap/trans` (transport directory), and in HA patterns, ABAP SAP Central Services (ASCS) and Enqueue Replication Server (ERS) instance directories.
+  **Security groups** - Inbound rules for database and application communication. You can create new groups or use existing ones.
+  **Operating system configuration** - Hostname, time zone, SAP-required kernel parameters, and package installation.
+  ** AWS Systems Manager Agent** - Installed on all instances for Session Manager access and operational management.
+  ** AWS Data Provider for SAP** - Installed on all instances to provide performance data to SAP applications.

## Storage sizing
<a name="_storage_sizing"></a>

Launch Wizard for SAP calculates Amazon EBS volume sizes to meet SAP storage requirements based on the EC2 instance type you select. You choose the volume type (`gp3`, `io1`, `io2`, or `fsx` for SAP HANA) but do not specify individual volume sizes.

For SAP HANA deployments, the storage layout follows the [Storage Configuration for SAP HANA](https://docs.aws.amazon.com/sap/latest/sap-hana/hana-ops-storage-config.html) guidelines. Separate EBS volumes are created for the `/hana/data`, `/hana/log`, `/hana/shared`, and `/backup` filesystems.

### Sizing for growth
<a name="_sizing_for_growth"></a>

Because storage sizes are derived from the instance type, plan your instance selection to accommodate future data growth.

To provision storage for a larger workload than your initial needs:

1. Deploy with a larger instance type to get the larger EBS volumes.

1. After deployment completes, resize the instance to a smaller type that meets your current processing needs.

1. The EBS volumes retain the sizes from the original deployment.

This approach gives you the storage capacity for growth while paying for compute at the level your current workload requires.

After deployment, you can resize EBS volumes and change EC2 instance types using standard AWS operations independently of Launch Wizard for SAP.

## Instance selection
<a name="_instance_selection"></a>

Launch Wizard for SAP recommends EC2 instance types by evaluating your workload requirements against the list of SAP-certified instances on AWS. For production SAP HANA deployments, Launch Wizard for SAP recommends instances based on the official SAP HANA hardware directory. For the full list of supported instance types, see [SAP HANA on AWS: Supported EC2 instance types](https://docs.aws.amazon.com/sap/latest/general/sap-hana-aws-ec2.html). For non-production deployments, Launch Wizard for SAP provides recommendations that you can override.

You can change the instance type after deployment using the Amazon EC2 console or API, provided the new instance type is compatible with the SAP workload.

## Amazon EFS for high availability
<a name="_amazon_efs_for_high_availability"></a>

For SAP NetWeaver high availability patterns, Launch Wizard for SAP creates a single Amazon EFS file system with multiple mount targets to provide shared storage for the ASCS and ERS instances. The following directories are mounted from this file system:
+  `/sapmnt` - Mounted on ASCS, ERS, Primary Application Server (PAS), and Additional Application Server (AAS) instances
+  `/usr/sap/SID/ASCSXX ` - Mounted on the ASCS instance
+  `/usr/sap/SID/ERSXX ` - Mounted on the ERS instance

This shared storage ensures that the Pacemaker cluster can fail over ASCS and ERS between nodes without data loss.