

# Migrate from the earlier version

You migrate when you are ready. An administrator opts the IAM Identity Center instance in to simplified trusted identity propagation. Amazon EMR on EKS follows the instance's version automatically, so workloads on release 8.2 and higher begin using the simplified version. Workloads on earlier releases continue to use the earlier version, except for the AWS Lake Formation case described in the following warning. You can toggle an instance between the two versions. Switching back does not disrupt running work.

**Warning**  
Before you opt your IAM Identity Center instance in to simplified trusted identity propagation, recreate any virtual cluster workloads that use AWS Lake Formation fine-grained access control with trusted identity propagation on release 8.2 or higher, and set up the trusted session tag. Workloads on earlier releases lose access to AWS Lake Formation data as soon as the instance is opted in.

## What keeps working
<a name="emr-eks-tip-simplified-migrate-keeps-working"></a>

Existing grants to IAM Identity Center users and groups keep working. Security configurations created before launch keep working on new releases.

The IAM Identity Center application that Amazon EMR created for the earlier version can stay in place, but Amazon EMR stops using it, and the AWS Lake Formation OAuth scope is no longer used. IAM Identity Center application assignments, which assign users or groups to the Amazon EMR Identity Center application, are not used with the simplified version.

## Change fine-grained access control to a trusted session tag
<a name="emr-eks-tip-simplified-migrate-fgac"></a>

With the earlier version, Amazon EMR on EKS authorized fine-grained access control through an OAuth scope. Simplified trusted identity propagation does not use OAuth scopes, so authorization uses a trusted session tag. When you migrate, set the authorized session tag value in the AWS Lake Formation console, allow `sts:TagSession` in the system role, and add `sts:TagSession` to the trust policy of each job execution role. For instructions, see [Enable Lake Formation with Amazon EMR on EKS](security_iam_fgac-lf-enable.md).

## Set up the system role for batch jobs
<a name="emr-eks-tip-simplified-migrate-batch"></a>

With simplified trusted identity propagation, batch jobs use the same system role setup as interactive workloads, which the earlier version did not require for batch jobs. Set up the system role before you run batch jobs. For instructions, see [Set up Amazon EMR on EKS](emr-eks-tip-simplified-get-started.md#emr-eks-tip-simplified-setup).