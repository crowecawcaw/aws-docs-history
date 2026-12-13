

# Adding storage capacity to a backup appliance

You can add storage to an appliance by adding disks to its nodes. Disk removal is not supported. To reduce capacity, remove the node that holds the disk.

## Adding a disk
<a name="appliance-storage-add-disk"></a>

Adding a disk has two parts. First, you provision the disk in your own environment, on the VM (on-premises) or on the Amazon EC2 instance (in-cloud). Then, you add that disk to the appliance through the AWS Backup console or API. An appliance has between 3 (or 6, for a node fault tolerance of 2) and 24 nodes, and you add disks at the node level. A disk is either a metadata disk or a data disk.

**To add a disk**

1. Provision the disk in your environment, on the VM or Amazon EC2 instance. Encrypt the disk, as you did for the appliance's other disks. For details, see [Protecting the appliance disks](appliance-deploy.md#appliance-deploy-protect-disks).

1. Newly provisioned disks appear as available to associate in the AWS Backup console or through `ListDisks`.

1. Select the disk, choose its type (data or metadata), and then confirm. In the API, use `AssociateDisk`.

1. After association, the disk appears under the disk type that you chose.

If you provision a disk before you make the add-disk call, it is added only after you make the call. Node status and an error message report failures, and you can retry the same workflow.

## Per-node pending limits
<a name="appliance-storage-pending-limits"></a>

Each node can have at most one pending metadata disk addition and one pending data disk addition at a time. Attempting another addition while one is pending fails. Different nodes can each have additions in progress in parallel.

## Capacity alerts
<a name="appliance-storage-alerts"></a>

AWS Backup monitors capacity at the appliance level, for both data and metadata storage. AWS alerts you when usage reaches a threshold. Notifications about newly available disks can take some time to appear. Backup jobs fail if data or metadata storage is insufficient.