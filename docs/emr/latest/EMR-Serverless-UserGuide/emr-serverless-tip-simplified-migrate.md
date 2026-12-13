

# Migrate from the earlier version of trusted identity propagation

You migrate when you are ready. An administrator opts the IAM Identity Center instance in to simplified trusted identity propagation. Amazon EMR Serverless follows the instance's version automatically. Workloads on releases 7.8.0 and higher begin using the simplified version. Releases older than 7.8.0 do not support trusted identity propagation at all.

You can switch an instance back. Switching back does not disrupt running work. Credentials that Amazon EMR Serverless already issued, and users already signed in under the simplified version, continue in that mode, and earlier-version behavior applies only to new sign-in sessions. A long-running job keeps refreshing its existing identity regardless of the instance version.

## What keeps working
<a name="emr-serverless-tip-simplified-migrate-keeps-working"></a>

Existing grants to IAM Identity Center users and groups keep working. Your fine-grained access control setup carries over unchanged.

## What is no longer used
<a name="emr-serverless-tip-simplified-migrate-no-longer-used"></a>
+ The Identity Center application that Amazon EMR Serverless created for the earlier version can stay in place, but Amazon EMR Serverless no longer uses it. The AWS Lake Formation OAuth scope is no longer used.
+ The `IdentityCenterConfiguration` and `UserBackgroundSessionsEnabled` parameters on `CreateApplication` are not used with the simplified version.
+ Identity Center application assignments, meaning the assignment of users or groups to the Amazon EMR Identity Center application, are not used with the simplified version.