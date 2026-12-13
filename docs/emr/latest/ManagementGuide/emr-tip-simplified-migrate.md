

# Migrate from the earlier version of trusted identity propagation

**Important**  
Before you opt your IAM Identity Center instance in to simplified trusted identity propagation, recreate any Amazon EMR cluster that uses AWS Lake Formation fine-grained access control with trusted identity propagation on release 8.2 or higher, and set up the trusted session tag. Workloads on earlier releases lose access to Lake Formation data as soon as the instance is opted in.

You migrate when you are ready. An administrator opts the IAM Identity Center instance in. Amazon EMR follows the instance's version automatically. Workloads on supported releases begin using the simplified version, while workloads on earlier releases continue to use the earlier version, except for Lake Formation fine-grained access control as described in the preceding warning. You can toggle an instance between the two versions. Switching back does not disrupt running work.

The following keeps working after you migrate:
+ Existing grants to Identity Center users and groups.
+ Existing Amazon Redshift grants to IAM Identity Center users and groups. When you connect with the IAM JDBC URL, Amazon Redshift connects you as the user, so your grants keep working.
+ Security configurations created before launch, on new releases, including EC2 configurations that do not enable runtime roles.

When an administrator opts the IAM Identity Center instance in, work that is already running continues as follows:
+ Steps run without interruption. A step that is running at the switch finishes with the same identity. New steps use the simplified version.
+ An Apache Livy session that you opened before the switch stays open, but it can't run new statements. New statements fail with an access denied error. To continue, start a new session.
+ Spark Connect sessions start and run on the simplified version after the switch.

The following are no longer used with the simplified version:
+ The IAM Identity Center application that Amazon EMR created for the earlier version. The application can stay in place, but Amazon EMR stops using it.
+ The Lake Formation OAuth scope.
+ IAM Identity Center application assignments, which are the user and group assignments to the Amazon EMR Identity Center application.

One setup change requires action when you use fine-grained access control with AWS Lake Formation. The earlier version authorized fine-grained access control through an OAuth scope. Simplified trusted identity propagation does not use OAuth scopes, so authorization uses a trusted session tag. To migrate, set the trusted session tag in the following places:
+ The authorized session tag value in the Lake Formation console.
+ `sts:TagSession` allowed in the cluster's instance profile role.
+ `sts:TagSession` in the trust policy of each execution role.
+ On the IAM Identity Center path, `sts:TagSession` in the trust policy of the IAM Identity Center application role. For more information, see [Create an IAM role for Identity Center](emr-idc-start.md#emr-idc-start-role).

Before you turn on the simplified experience on the IAM Identity Center instance, add `sts:TagSession` to the trust policy of the IAM Identity Center application role for clusters that run fine-grained access control jobs (release 8.2 and higher). Otherwise, after the instance switches to the simplified experience, fine-grained access control jobs fail with a Lake Formation access denied error. For the full setup, see [Enable Lake Formation with Amazon EMR](emr-lf-enable.md).