

# Deleting a backup appliance

Deleting an appliance removes it from AWS Backup. Follow the steps in order, and then clean up the resources in your environment.

## Deleting an appliance
<a name="appliance-delete-preconditions"></a>

You can't delete an appliance while a software update is in progress or while one of its nodes is being deleted.

**To delete appliances**

1. Copy the local recovery points that you want to keep to a cloud vault.

1. Delete the recovery points in the appliance's local vault. A local vault can't be deleted while it holds recovery points.

1. Delete the local vault.

1. (Optional) Migrate the resource providers that are registered to the appliance to another appliance, or unregister them. If you skip this step, after the appliance is deleted the resource providers show `SYNC_FAILED` and their resource targets show `UNAVAILABLE`. You can then migrate or delete them.

1. Delete the appliance. On the appliance details page in the AWS Backup console, choose **Delete appliance**, type **delete**, and then choose **Delete**. Or call `DeleteAppliance`.

1. Wait until the management status is `DELETED`, and then remove the VMs or instances and their disks. See [Cleaning up your environment](#appliance-delete-cleanup).

## Forcing deletion of an appliance
<a name="appliance-delete-force"></a>

If a deletion fails, the management status changes to `DELETE_FAILED`, and you can't run or change the appliance. If the appliance's nodes are running and reachable, retry the deletion.

If the appliance is `DISCONNECTED` or `DELETE_FAILED` and its nodes can't be reached, force delete it.

**Warning**  
Force delete removes the appliance from AWS Backup right away, without contacting its nodes and without checking for a local vault. It can't be undone. You lose any recovery points that exist only in the local vault. Within a few minutes, AWS Backup marks them `EXPIRED`, and you can't restore them.

**To force delete appliances (console)**

1. On the appliance details page in the AWS Backup console, choose **Delete appliance**.

1. Type **delete** to confirm.

1. Turn on **Force delete appliance**. This option applies only to appliances with a management status of Disconnected or Delete failed.

1. Select the acknowledgment that force delete deletes the appliance and its contents, and can affect related resources.

1. Choose **Delete**.

**To force delete appliances (API)**
+ With the API, call `DeleteAppliance` with `Force` set to `true`.

After a force delete, do the following:
+ Delete the expired recovery points and the local vault.
+ Migrate or delete the appliance's resource providers.
+ Remove the VMs or instances yourself. Force delete doesn't remove the software from them. See [Cleaning up your environment](#appliance-delete-cleanup).

## Cleaning up your environment
<a name="appliance-delete-cleanup"></a>

After AWS deletes the appliance, remove the underlying VMs (on-premises) or Amazon EC2 instances and their disks (in-cloud) from your environment.

**Important**  
Don't delete the VMs or terminate the Amazon EC2 instances while the appliance is being deleted. Doing so interrupts the deletion, the appliance can't finish deleting, and you continue to be charged for it. Wait until the deletion completes, then remove them.