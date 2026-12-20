

# Troubleshooting FSx for ONTAP issues

This section covers common issues when using FSx for ONTAP as the target storage type with MGN.

**Topics**
+ [FSx for ONTAP replication errors](#fsx-storage-timeout-troubleshooting)
+ [Failed to start data transfer](#fsx-failed-to-start-data-transfer)
+ [Not converging](#fsx-not-converging)
+ [Replication server can't connect to FSx for ONTAP over iSCSI](#fsx-replication-iscsi-connect-failed)
+ [Replication interrupted during maintenance or a throughput change](#fsx-replication-interrupted-maintenance)
+ [Replication volume not deleted after Finalize cutover/Disconnect from service](#fsx-flexclone-split-blocked)
+ [Orphaned FSx for ONTAP target volumes (FlexClone) after launch cleanup](#fsx-orphaned-flexclone)
+ [Troubleshooting FSx for ONTAP launch errors](#fsx-ontap-launch-troubleshooting)
+ [Target instance iSCSI connectivity](#fsx-iscsi-troubleshooting)
+ [Launch blocked while the file system is busy](#fsx-launch-blocked-busy-file-system)
+ [Troubleshooting FSx for ONTAP terminate errors](#fsx-ontap-terminate-troubleshooting)
+ [Terminate blocked while the file system is busy](#fsx-terminate-blocked-busy-file-system)
+ [FlexClone volume or igroup not deleted after terminate](#fsx-terminate-flexclone-not-deleted)

## FSx for ONTAP replication errors
<a name="fsx-storage-timeout-troubleshooting"></a>

When MGN encounters storage issues while replicating data to FSx for ONTAP, replication stalls and an error is displayed in the MGN console. This section covers the common replication stall errors and how to resolve them.

### Failed to start data transfer
<a name="fsx-failed-to-start-data-transfer"></a>

If replication stalls with a "Failed to Start Data Transfer" error, MGN could not begin writing data to the FSx for ONTAP file system. This may be caused by a storage capacity issue.

**Possible causes and resolutions:**


| Cause | How to verify | Resolution | 
| --- | --- | --- | 
| File system is out of storage capacity | In the [FSx console](https://console.aws.amazon.com/fsx/), check the file system's Storage capacity and Used storage metrics. | Increase the file system's storage capacity. For more information, see [Managing storage capacity and provisioned IOPS](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/storage-capacity-and-IOPS.html). | 
| Replication volume is out of storage capacity | In the [FSx console](https://console.aws.amazon.com/fsx/), check for volume-level errors on the replication volume. | Increase the volume size to accommodate the replicated data. | 

After resolving the issue, replication recovers automatically. It may take up to a few hours for the stall indicator to clear in the MGN console.

### Not converging
<a name="fsx-not-converging"></a>

If replication enters a "Not Converging" state, MGN is unable to keep up with changes on the source server. The rate of incoming data exceeds the rate at which MGN can write to the FSx for ONTAP file system. In addition to the general causes listed in [Common replication errors](common-replication-errors.md), the following FSx for ONTAP-specific causes may apply:

**Possible causes and resolutions:**


| Cause | How to verify | Resolution | 
| --- | --- | --- | 
| File system is out of storage capacity | In the [FSx console](https://console.aws.amazon.com/fsx/), check the file system's Storage capacity and Used storage metrics. | Increase the file system's storage capacity. For more information, see [Managing storage capacity and provisioned IOPS](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/storage-capacity-and-IOPS.html). | 
| Throughput capacity is insufficient for the workload | In the FSx console, check the Throughput CloudWatch metrics for the file system. Look for sustained throughput near the provisioned limit. | Increase the file system's throughput capacity. You can modify throughput at any time. For more information, see [Managing throughput capacity](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/managing-throughput-capacity.html). | 

After resolving the issue, replication recovers automatically. It may take up to a few hours for the stall indicator to clear in the MGN console.

### Storage operation timed out
<a name="fsx-storage-operation-timed-out"></a>

If a migration operation fails with a storage operation timeout, this indicates that MGN could not complete a storage request to the FSx for ONTAP file system within the expected time. This can be caused by insufficient capacity or degraded performance.

**Possible causes and resolutions:**


| Cause | How to verify | Resolution | 
| --- | --- | --- | 
| File system is out of storage capacity | In the [FSx console](https://console.aws.amazon.com/fsx/), check the file system's Storage capacity and Used storage metrics. | Increase the file system's storage capacity. For more information, see [Managing storage capacity and provisioned IOPS](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/storage-capacity-and-IOPS.html). | 
| Throughput capacity is insufficient for the workload | In the FSx console, check the Throughput CloudWatch metrics for the file system. Look for sustained throughput near the provisioned limit. | Increase the file system's throughput capacity. You can modify throughput at any time. For more information, see [Managing throughput capacity](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/managing-throughput-capacity.html). | 

After resolving the issue, replication recovers automatically. It may take up to a few hours for the stall indicator to clear in the MGN console.

### Replication server can't connect to FSx for ONTAP over iSCSI
<a name="fsx-replication-iscsi-connect-failed"></a>

**Symptom:** Replication initiation fails at the **Download replication software** step with the error `Replication server failed to establish iSCSI sessions to FSx endpoint {{endpoint}}.`

**Cause:** The replication server can't reach the file system's iSCSI endpoints on TCP port 3260.

**Resolution:**

1. In `FSx-ONTAP-SG`, allow inbound TCP 3260 from the security group set in the replication template. For more information, see [1.2 FSx for ONTAP security group](fsx-ontap.md#fsx-ontap-fsx-sg) and [FSx for ONTAP security groups](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/limit-access-security-groups.html).

1. Make sure the network ACLs on the staging area subnet and the FSx for ONTAP subnets allow TCP 3260.

1. Make sure the staging area subnet has a route to both FSx for ONTAP subnets (preferred and standby).

MGN retries initiation automatically after you fix the issue.

### Replication interrupted during maintenance or a throughput change
<a name="fsx-replication-interrupted-maintenance"></a>

**Symptom:** During the weekly maintenance window or a throughput capacity change, replication lag increases. Initiation steps such as **Download replication software** and **Create staging disks** can also fail or time out.

**Cause:** FSx for ONTAP fails over between the file servers. Storage operations pause or fail for a few minutes.

**Resolution:** No action is needed. Replication recovers and catches up on its own, within 2 hours at most. If initiation fails, MGN retries 30 minutes later, and the retry usually succeeds. During data replication, a server can rarely show **Stalled** during the maintenance window. This usually clears in a few minutes and lasts up to 2 hours at most. For more information, see [Optimizing performance with FSx for ONTAP maintenance windows](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/maintenance-windows.html) and [Managing throughput capacity](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/managing-throughput-capacity.html).

## Replication volume not deleted after Finalize cutover/Disconnect from service
<a name="fsx-flexclone-split-blocked"></a>

**Symptoms:**
+ After finalize cutover, the replication volume remains in the FSx for ONTAP file system and is not cleaned up by MGN.
+ The MGN console may show the source server in "Cutover" state but the old replication volume persists.

**Cause:**

At launch, MGN creates each target volume as a FlexClone of its replication volume. After Finalize cutover, MGN splits the target volume so that it no longer depends on the replication volume, and then deletes the replication volume. The split can't finish when the target volume has any of the following:
+ A SnapMirror relationship with the target volume as its source
+ Retention-locked snapshots
+ Clones of the target volume
+ ARP snapshots

The target volume then stays dependent on the replication volume, and MGN can't delete the replication volume.

**Resolution:**

Remove the blocker. MGN then completes the split and deletes the replication volume automatically.
+ **SnapMirror** – If you created the relationship in the FSx for ONTAP console or API, with the destination in the same account and Region, choose **Delete SnapMirror relationship** in the FSx for ONTAP console, or run `aws fsx delete-snapmirror-relationship`. This does both steps. For more information, see [Deleting a SnapMirror relationship](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/creating-snapmirror-relationships.html#delete-snapmirror-relationship). Otherwise, run `snapmirror delete` on the destination cluster, and then run `snapmirror release` on the MGN target file system, which is the SnapMirror source. The `snapmirror release` command removes the common snapshot that blocks the split, so run both commands. After cleanup is complete, create the relationship again. It needs a new baseline. For more information about SnapMirror, see [SnapMirror](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/scheduled-replication.html).
+ **Retention-locked snapshots** – Clear the expiry with [UpdateSnapshot](https://docs.aws.amazon.com/fsx/latest/APIReference/API_UpdateSnapshot.html). You can't remove a SnapLock expiry, so the split waits until the snapshot expires. For more information about snapshots, see [Snapshots](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/snapshots-ontap.html).
+ **Clone of the target volume** – Delete or split that clone.
+ **ARP snapshots** – Delete them. For more information about ARP, see [Enabling Autonomous Ransomware Protection](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/enable-ARP.html).

FSx for ONTAP backups, AWS Backup, and regular snapshots don't block the split. If you stop the split, MGN restarts it, which delays cleanup. To track the progress of the split, see [Step 8: Verify cleanup after Finalize cutover](fsx-ontap.md#fsx-ontap-step8-verify-cleanup).

## Orphaned FSx for ONTAP target volumes (FlexClone) after launch cleanup
<a name="fsx-orphaned-flexclone"></a>

**Symptom:**

After a "Revert to Ready for testing", "Revert to Ready for cutover", or "Terminate launched instances" action, one or more FSx for ONTAP volumes prefixed with `atx_cleanup_required_` remain on the file system.

**Cause:**

MGN cannot delete FlexClone volumes that have active FSx for ONTAP backup relationships (SnapMirror) on them. When this occurs, MGN renames the volume with the `atx_cleanup_required_` prefix to indicate that it requires manual cleanup.

**How to confirm:**

1. Navigate to the MGN console → **Launch history**.

1. Find the job corresponding to the termination action.

1. Check the job event logs for the following message:

   `"{{N}} FSx for ONTAP volume(s) (prefixed 'atx_cleanup_required_') could not be deleted due to active backup relationships. Delete these volumes from the FSx console manually."`

**Finding volumes that require cleanup:**

1. Open the FSx for ONTAP console → **Volumes**.

1. Filter or search for volumes with names starting with `atx_cleanup_required_`.

**Resolution:**

Delete the orphaned volume manually via the FSx for ONTAP console:

1. Open the FSx for ONTAP console → **Volumes**.

1. Locate the volume matching the `atx_cleanup_required_` prefix.

1. Delete the volume.

**Verifying cleanup is complete:**

Confirm that no volumes with the `atx_cleanup_required_` prefix remain in your FSx for ONTAP file system.

## Troubleshooting FSx for ONTAP launch errors
<a name="fsx-ontap-launch-troubleshooting"></a>

Use the information in this section to troubleshoot launch errors specific to FSx for ONTAP migrations.

### Target instance iSCSI connectivity
<a name="fsx-iscsi-troubleshooting"></a>

When MGN migrates a server using FSx for ONTAP, the target instance must establish iSCSI sessions to the ONTAP SVM. A postboot script (`mgn_iscsi_postboot`) runs automatically to configure iSCSI connectivity with multipath redundancy when available. If no iSCSI sessions are established within the validation window (15 minutes for Linux, 25 minutes for Windows), the job fails.

**Postboot log location:**
+ Linux: `/var/log/mgn_iscsi_postboot.log`
+ Windows: `C:\Windows\Temp\mgn_iscsi_postboot.log`

[Connect to the target instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html) via [SSM Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) or SSH to read the log. The target instance ID is shown in the MGN console Launch status section. Look for `ERROR` or `WARNING` entries.

**Common failures:**


| Symptom | Cause | Resolution | 
| --- | --- | --- | 
| Package installation errors or No supported package manager found | Target instance cannot reach OS package repositories | Ensure outbound internet access (NAT gateway or internet gateway) for package downloads. See [Step 6](fsx-ontap.md#fsx-ontap-step6-launch-settings). | 
| Package installation fails due to missing or inaccessible repositories (SLES, RHEL, CentOS) | Instance-bound or subscription-based repository credentials are not valid on the migrated target instance | Pre-install the required iSCSI and multipath packages on the source server before migration. See the packages table in [Step 6](fsx-ontap.md#fsx-ontap-step6-launch-settings). | 
| Connection refused or timeout on port 3260 | Security groups or NACLs not configured for iSCSI traffic | Allow TCP 3260 between the target instance and FSx for ONTAP security groups. See [Step 1](fsx-ontap.md#fsx-ontap-step1-security-groups). | 
| No route to host or network unreachable | No network path between target instance and FSx for ONTAP subnets | Verify routing between the target subnet and FSx for ONTAP subnets ([VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html), VPC peering, or transit gateway). | 
| Multipath-IO could not be installed | MPIO packages unavailable or Windows Desktop SKU without the feature | The migration will succeed with single-path connectivity. For full HA redundancy, ensure the instance can install MPIO (Linux: multipath-tools or device-mapper-multipath packages; Windows: Server SKU with MultiPath-IO feature available). | 
| Phase 1 completed but Phase 2 never starts (Windows only) | Instance failed to reboot after MPIO installation or postboot service did not re-trigger | Verify the instance is running in the EC2 console. Check Windows Event Viewer for boot errors. Retry the launch. | 
| Log file does not exist | Postboot script did not run (conversion failure before postboot stage) | Check the MGN console for earlier errors in the launch status. | 

**Note**  
If the validation reports "iSCSI connectivity established with 1 of 2 expected sessions - operating without multipath", the migration succeeds but without full HA redundancy. Verify that both FSx for ONTAP subnet endpoints are routable from the target instance.

For manual iSCSI verification, see [Mounting iSCSI LUNs on FSx for ONTAP](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/mount-iscsi-luns.html).

After fixing the issue, launch a new test or cutover from the MGN console. The postboot script will run again automatically.

### Insufficient file system capacity
<a name="fsx-ontap-insufficient-capacity"></a>

Before launching a test or cutover, MGN validates that the FSx for ONTAP file system has sufficient capacity. The launch fails if predicted usage would exceed 90% of the aggregate capacity, with an error similar to:

```
Launch check failed: insufficient capacity on file system fs-0123456789abcdef0
(85% used). This job needs ~50 GB of free space. Expand storage and retry.
```

**Cause**  
The FSx for ONTAP file system does not have enough free SSD storage capacity for the FlexClone volumes of all source servers in the launch job. A FlexClone volume takes little space at launch. After finalize cutover, MGN splits it from the replication volume, and it grows to a full copy of the data.

**Resolution**  
Increase the SSD storage capacity of your FSx for ONTAP file system.

1. Open the FSx for ONTAP console at [https://console.aws.amazon.com/fsx/](https://console.aws.amazon.com/fsx/), and choose **File systems**.

1. Select the file system shown in the error message.

1. On the **Summary** panel, choose **Update** next to **SSD storage capacity**.

1. Enter the new desired capacity. The minimum increase is 10% of the current capacity or 1 TiB, whichever is greater.

1. Choose **Update**.

1. Wait for the storage update to complete, then retry the launch from the MGN console.

**Note**  
Storage capacity increases are non-disruptive. The file system remains available during the scaling operation.

**Tip**  
During migration, the file system holds both the replica volumes (used for ongoing replication) and the cloned volumes (created at launch). Both coexist until you finalize the cutover and delete the replica volumes. Plan your SSD capacity to accommodate both sets simultaneously, or reduce the number of source servers in a single launch job.

For more information, see [Managing SSD storage capacity and provisioned IOPS](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/managing-storage-capacity.html).

### Launch blocked while the file system is busy
<a name="fsx-launch-blocked-busy-file-system"></a>

**Symptom:** StartTest or StartCutover is rejected with the error `Cannot start {{test launch | cutover}} because FSx for ONTAP file system {{fs-id}} is {{state}}. …`, where {{state}} is one of: in or near its weekly maintenance window; decreasing its SSD storage capacity; changing its throughput capacity.

**Cause:** A launch during these operations can fail partway through. During the maintenance window or a throughput change, the file servers fail over. During an SSD decrease, ONTAP moves the volumes to a new storage aggregate one at a time and can't clone a volume until it is moved. MGN blocks launches from 1 hour before the maintenance window starts until 2 hours after it starts, and for the whole SSD decrease or throughput change. Only source servers on that file system are affected.

**Resolution:**
+ **Maintenance window:** Retry after the time shown in the error. To avoid this error, schedule the window outside your test and cutover times: open the file system in the [FSx console](https://console.aws.amazon.com/fsx/home#file-systems), then choose **Administration** → **Weekly maintenance window** → **Update**. For more information, see [Optimizing performance with FSx for ONTAP maintenance windows](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/maintenance-windows.html).
+ **SSD storage capacity decrease:** Wait for it to finish; it can't be cancelled. To follow it, open the **Updates** tab of the file system. Decrease capacity outside your test and cutover times. For more information, see [File system settings for MGN](fsx-ontap.md#fsx-ontap-mgn-filesystem-settings).
+ **Throughput capacity change:** Retry after it completes, which takes up to 2 hours. To follow it, open the **Updates** tab.

## Troubleshooting FSx for ONTAP terminate errors
<a name="fsx-ontap-terminate-troubleshooting"></a>

Use the information in this section to troubleshoot errors specific to FSx for ONTAP migrations when you terminate launched instances.

### Terminate blocked while the file system is busy
<a name="fsx-terminate-blocked-busy-file-system"></a>

**Symptom:** TerminateTargetInstances is rejected with the error `Cannot terminate the launched instances while FSx for ONTAP file system {{fs-id}} is {{state}}. Deleting FlexClone volumes during this time can fail. …`, where {{state}} is one of: in or near its weekly maintenance window; decreasing its SSD storage capacity; changing its throughput capacity.

**Cause:** Terminating deletes the launched instance's FlexClone volume and igroup, and those deletes can fail during these operations. MGN blocks terminations for the same periods as launches. The launched instances keep running.

**Resolution:** Retry after the time shown in the error, or after the operation completes.

### FlexClone volume or igroup not deleted after terminate
<a name="fsx-terminate-flexclone-not-deleted"></a>

**Symptom:** The terminate job completes, but its job log shows `Volume {{volume-id}}: Not deleted because FSx for ONTAP file system {{fs-id}} is …` or `Igroup {{target-s-id}}: Not deleted because …`.

**Cause:** The operation started after MGN accepted the request. MGN terminated the launched instance, but left its FlexClone volume and igroup in place.

**Resolution:** After the time shown in the message, or once the operation completes, do one of the following:
+ Relaunch a test or cutover instance for the source server. MGN deletes the orphan FlexClone volume and igroup when the launch starts.
+ Delete them manually: in the [FSx console](https://console.aws.amazon.com/fsx/home#file-systems), delete the volume whose name starts with `target_` and contains the source server ID (for example, `target_s_0123456789abcdef0_20261215_093000`). Then delete the igroup with the ONTAP CLI: `lun igroup delete -vserver {{svm-name}} -igroup target-s-0123456789abcdef0`.