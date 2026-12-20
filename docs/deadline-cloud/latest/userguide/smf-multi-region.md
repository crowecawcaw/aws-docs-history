

# Multi-Region fleets

A multi-Region fleet is a service-managed fleet that can run workers in more than one AWS Region, so your jobs can reach more Amazon EC2 capacity. The fleet's *home Region* is the Region of its farm. Each additional Region that you choose is a *satellite Region* of the fleet. When the fleet scales up, it tries the home Region first, and then the satellite Regions in the order that you set. The fleet looks for Amazon EC2 capacity in all of its Regions, so where workers start depends on the capacity available in each Region at that time.

Your farm, queues, jobs, and the Deadline Cloud monitor stay in the home Region. You submit jobs and download output the same way that you do with a single-Region fleet. Each satellite Region provides Amazon EC2 instances and a job attachments bucket for each queue.

Additional Regions are available for service-managed fleets only. Customer-managed fleets run on hosts that you manage, in the locations that you choose.

For more information about how a multi-Region fleet compares with a separate farm in each Region, see [Global rendering across AWS Regions](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/multi-region.html) in the *Deadline Cloud Developer Guide*.

## How work runs across Regions
<a name="smf-multi-region-behavior"></a>

The following diagram shows a multi-Region fleet with one satellite Region. The farm, its queues, and the queue's home Region job attachments bucket are in the home Region. The satellite Region has the fleet's workers in that Region and the queue's satellite Region bucket. Solid lines in the diagram represent data flow, and the numbered flows are the following:

1. Users submit jobs to a queue in the home Region and monitor them there.

1. Submitters upload input files to the queue's home Region bucket. Users download job output from the same bucket.

1. Deadline Cloud copies the input files that a job needs from the home Region bucket to the satellite Region bucket. It also copies task output back to the home Region bucket.

1. Workers in the satellite Region get their tasks from the queue in the home Region.

1. Workers in the satellite Region read and write job attachments in that Region's bucket. They don't transfer job data across Regions while they run a task.

Workers in the home Region get their tasks from the queue and use the home Region bucket, the same as in a single-Region fleet.

![Diagram of a multi-Region fleet across two AWS Regions, a home Region and a satellite Region. In the home Region, a farm holds queues and the fleet's home Region workers, and a job attachments bucket is next to the farm. User workstations at customer sites connect to the queues (flow 1) and to the home Region bucket (flow 2), and don't connect to the satellite Region. The home Region bucket connects to the satellite Region bucket (flow 3). In the satellite Region, fleet workers connect to the queues in the home Region (flow 4) and to the satellite Region bucket (flow 5). The home Region workers connect to the queues and to the home Region bucket.](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/images/smf-multi-region.png)


The fleet also has the following behavior across Regions:
+ Tasks aren't assigned to workers in a Region until that Region's copy of the job's input data is complete.
+ A failure in one satellite Region doesn't affect the home Region or other Regions. Tasks in an impaired Region are rescheduled to healthy Regions.
+ When the fleet scales up, it tries the home Region first, and then the satellite Regions in the order that you set.
+ The fleet's maximum worker count applies to the whole fleet across all of its Regions, not to each Region separately.
+ Workers and sessions include the Region where they ran. Use the worker dashboard or the `ListWorkers` and `ListSessions` operations to see the Region for each worker and session.

## Requirements and limitations
<a name="smf-multi-region-requirements"></a>

Before you turn on additional Regions, check the following requirements. The console checks most of them when you choose additional Regions, and shows what to change before you save the fleet.

Satellite Regions  
Each satellite Region must be a Region, other than the home Region, where Deadline Cloud is available. Your service control policies (SCPs) in AWS Organizations must also allow access to each satellite Region.

Instance types  
Workers in each Region use the fleet's instance types that are available in that Region. Every Region of the fleet, including the home Region, must offer at least one of the fleet's instance types, and each instance type that you allow must be available in at least one of the fleet's Regions. The console shows which Regions can run each instance type.

Farm AWS KMS key  
If you didn't choose a customer managed key when you created the farm, no action is needed. If the farm uses a customer managed key, the key must be a multi-Region key with an enabled replica in each satellite Region. You can't change a farm's key after you create the farm. For more information, see [Customer managed keys for multi-Region fleets](key-management.md#cmk-multi-region).

Job attachments buckets  
Each queue that you associate with the fleet needs a job attachments bucket in each satellite Region of the fleet. For more information, see [Satellite Region buckets](#smf-multi-region-buckets).

Fleet features  
A multi-Region fleet can't use VPC resource endpoints, container support, or software add-ons, such as the Docker software add-on. If the fleet uses one of these features, you can't save the fleet with additional Regions. To use one of these features, use a fleet that runs in the home Region only.

## Satellite Region buckets
<a name="smf-multi-region-buckets"></a>

A queue stores job attachments in its home Region bucket. To run on a multi-Region fleet, the queue also needs a *satellite Region bucket*, a job attachments bucket in each satellite Region of the fleet. If a queue is associated with more than one multi-Region fleet, it needs a bucket in each satellite Region of each of those fleets. You can add more Regions to a queue than a fleet uses, so one queue can serve fleets with different additional Regions.

To associate a queue with a multi-Region fleet, the queue must have a bucket in each of the fleet's additional Regions. To add a satellite Region to a fleet, each queue associated with the fleet must have a bucket in that Region.

You can create satellite Region buckets, or choose existing buckets that you own, when you create or edit a fleet, associate a queue with a fleet, create a queue, edit a queue, or manage a queue's job attachments buckets. By default, each satellite Region bucket uses the same root folder as the home Region bucket. In the console, you can add up to 10 satellite Region buckets to a queue.

Deadline Cloud doesn't delete objects from satellite Region buckets, and you're charged for the objects that they store.

### Queue service role permissions
<a name="smf-multi-region-queue-role"></a>

Deadline Cloud uses the queue service role to copy job attachments between the home Region bucket and each satellite Region bucket, and workers in each Region use the same role to read and write that Region's bucket.
+ If you choose **Create and use a new service role** when you create a queue or use the console quick start, the console creates a role with access to the home Region bucket and each satellite Region bucket.
+ When you save a change that adds or changes a job attachments bucket for a queue that has satellite Region buckets, the console creates a new queue service role with the default permissions and assigns it to the queue. Attach any policies that you added to the old role to the new role.
+ If you choose an existing role, the console uses it as it is. Choose **View policy statement** to see the statement to add to the role. For the trust policy and other permissions that the role needs, see [Understand queue role permissions](security-iam-service-roles.md#queue-role-permissions).

### To manage a queue's satellite Region buckets
<a name="smf-multi-region-buckets-manage"></a>

1. Open the [Deadline Cloud console](https://console.aws.amazon.com/deadlinecloud/home), navigate to the farm, and then choose the queue.

1. On the **Job attachments** tab, choose **Manage buckets**.

1. Under **Satellite Region buckets**, for **Add satellite Regions**, choose the Regions that the queue needs a bucket in.

1. For each Region, choose **Create new bucket** and enter a bucket name, or choose **Use existing bucket** and choose a bucket.

1. Save your changes.

To remove a Region from the queue, choose **Remove Region**. To remove a satellite Region from a queue, first remove the Region from each associated fleet that uses it, or disassociate those fleets from the queue. When you remove a Region from a queue, the bucket and its objects stay in your account, and you're charged for them until you delete them in Amazon S3.

## Turn on additional Regions
<a name="smf-multi-region-turn-on"></a>

You can turn on additional Regions when you create a service-managed fleet, when you edit an existing one, or in the console quick start under **Additional fleet settings**.

To save the fleet, you need permissions to create and update fleets and queues, create Amazon S3 buckets in each satellite Region, and create IAM roles. If the farm uses a customer managed key, you also need access to the key and its replicas. For the full list, see [Allow a user to turn on additional Regions for a fleet](security_iam_id-based-policy-examples.md#security_iam-id-based-policy-examples-multi-region).

**To turn on additional Regions for a fleet**

1. Open the [Deadline Cloud console](https://console.aws.amazon.com/deadlinecloud/home), navigate to the farm, and then create a service-managed fleet, or choose an existing fleet and choose **Edit fleet**.

1. On the **Configure worker capabilities** step, under **Regions**, turn on **Use additional Regions**.

1. For **Satellite Regions**, select one or more Regions. Drag the Regions to set their order. When the fleet scales up, it tries the home Region first, and then the satellite Regions in this order.

1. Review the instance type coverage for each Region. If a Region can't run any of the fleet's instance types, choose different instance types or remove the Region.

1. If an associated queue doesn't have a bucket in a satellite Region, the console lists the missing buckets. For each one, create a bucket or choose an existing bucket.

1. Review your settings, and then save the fleet. The console creates the buckets, updates the queues, and if needed assigns them new queue service roles before it saves the fleet. For more information, see [Queue service role permissions](#smf-multi-region-queue-role).

## Remove a satellite Region
<a name="smf-multi-region-remove"></a>

To remove a satellite Region, choose **Edit fleet** and remove the Region from **Satellite Regions**. To make the fleet run in the home Region only, turn off **Use additional Regions**.

When you remove a satellite Region or turn off additional Regions, Deadline Cloud stops assigning work to the removed Regions. Tasks that are running in those Regions are interrupted and return to the queue, so they run again from the beginning on another available worker. To avoid repeating work, remove a Region when the fleet isn't running long tasks.

Removing a Region from a fleet doesn't remove the queues' satellite Region buckets. For information about removing a bucket from a queue, see [To manage a queue's satellite Region buckets](#smf-multi-region-buckets-manage).

## When job attachments can't be copied
<a name="smf-multi-region-copy-failures"></a>

Deadline Cloud doesn't check that the queue role trusts `deadline.amazonaws.com` or can access the satellite Region buckets when you configure the queue. If the role is missing a permission, the problem shows up when a job first uses a satellite Region:
+ **Inputs can't be copied.** The step's tasks stay `READY` and don't start on workers in that Region. Workers in the home Region can still run them. Deadline Cloud keeps retrying the copy, so the tasks can run in that Region after you fix the role. It can take up to 15 minutes after the fix for the next retry.
+ **Outputs can't be copied home.** A task that finishes in a satellite Region stays `RUNNING` until its output reaches the home Region bucket, and steps that depend on it wait. If access is denied, including by the trust policy or a KMS key, or if a bucket or object doesn't exist, the task fails after about 2 minutes. For other errors, such as a Region outage, Deadline Cloud retries for up to an hour before the task fails. When the task fails, Deadline Cloud cancels the steps that depend on it.

To find the missing permission, look in AWS CloudTrail in your account:
+ In the farm's Region, look for denied `AssumeRole` calls on the queue role from `deadline.amazonaws.com`.
+ In each bucket's Region, look for denied AWS Key Management Service (AWS KMS) `Decrypt` or `GenerateDataKey` calls made with the queue role.
+ Amazon S3 object-level calls appear only if a trail logs data events for the bucket.

After you fix the role, requeue the failed tasks, then requeue the steps that were canceled. Requeued tasks run again. Deadline Cloud doesn't copy output from the earlier run.

Deadline Cloud also remembers which job attachment files it has already copied to a satellite Region's bucket, so it doesn't copy them again for later jobs. If you delete files from that bucket, or an Amazon S3 Lifecycle rule deletes them, Deadline Cloud can treat them as present for up to 3 hours and skip copying them. Tasks in that Region can then fail because input files are missing. If that happens, wait 3 hours after the files were deleted, then requeue the failed tasks.

## Costs and quotas
<a name="smf-multi-region-costs"></a>
+ Worker compute time is priced using the rates of the Region where the worker runs.
+ Data transferred between the home Region and additional Regions, including job attachment copies, is billed as cross-Region data transfer.
+ Workers in additional Regions use Amazon Elastic Block Store volumes in those Regions, which are billed at that Region's rates.
+ Compute, worker, and storage quotas are counted in the home Region. License session quotas are counted in the Region where each worker runs. For more information, see [Quotas for multi-Region fleets](deadline-cloud-quotas.md#smf-multi-region-quotas).