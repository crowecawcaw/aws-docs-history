

# AWS managed policy: AWSApplicationMigrationFSxProxyPolicy

This policy is attached to the AWS Transform MGN FSx proxy service role. 

This policy provides permissions to manage ONTAP file systems as part of the AWS Transform MGN file system migration process. The policy allows the service to read secrets, describe FSx file systems, storage virtual machines, volumes, and snapshots, create, update, and delete volumes, create and delete snapshots, and manage tags on FSx volumes and snapshots. Actions that create, change, or delete volumes and snapshots require the `AWSApplicationMigrationServiceManaged` tag. We do not recommend that you attach this policy to your users or roles.

 **Permissions details** 

To view the policy permission details see [AWSApplicationMigrationFSxProxyPolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSApplicationMigrationFSxProxyPolicy.html) in the AWS Managed Policy Reference Guide.