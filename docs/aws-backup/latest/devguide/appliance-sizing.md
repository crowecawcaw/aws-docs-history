

# Sizing a backup appliance for on-premises and self-managed resources

Before you deploy an appliance, use the backup appliance sizer tool to determine the recommended cluster size and storage. The sizer tool is available in the AWS Backup console and through the `GetApplianceSizingRecommendation` API.

## Sizer inputs
<a name="appliance-sizer-inputs"></a>

You provide environment and workload details.

Environment details:
+ Environment: in-cloud or on-premises
+ Node fault tolerance (number of node failures the appliance can tolerate)
+ Projection period, 1–5 years

The sizer provides in-cloud (Amazon EC2) recommendations for SQL Server and Oracle workloads, and on-premises (VMware) recommendations for all workload types.

Then, for each workload:
+ Workload type
+ Primary resource size
+ Annual growth rate
+ Expected change rate
+ Backup frequency, completion window, and local backup retention
+ For SQL Server and Oracle: periodic full backup frequency and, for continuous backups, log backup frequency and log change rate
+ For NAS: data profile and initial file count
+ Local-only backups, or local backups plus copy to cloud

## Sizer outputs
<a name="appliance-sizer-outputs"></a>

The sizer tool returns a recommendation for the selected deployment target, for each year of the projection period:
+ Recommended number of nodes
+ Recommended data disk size for each node, in TiB
+ Recommended metadata disk size for each node, in TiB

The sizer recommends at least 4 nodes for a node fault tolerance of 1. For a node fault tolerance of 2, it recommends at least 8 nodes.

For in-cloud deployments, the sizer bases its recommendation on `m6a.4xlarge` nodes. If that instance type isn't available in your Region, see [Deploying in-cloud (Amazon EC2 AMI)](appliance-deploy.md#appliance-deploy-incloud).