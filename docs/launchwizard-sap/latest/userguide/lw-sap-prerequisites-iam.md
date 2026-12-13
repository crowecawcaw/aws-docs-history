

# IAM setup for Launch Wizard for SAP

 **Topics** 
+  [Service roles](#lw-sap-prerequisites-iam-roles) 
+  [User permissions](#lw-sap-prerequisites-iam-user) 
+  [KMS key permissions](#lw-sap-prerequisites-iam-kms) 
+  [Custom scripts permissions](#lw-sap-prerequisites-iam-scripts) 
+  [Backint permissions](#lw-sap-prerequisites-iam-backint) 
+  [S3 bucket access](#lw-sap-prerequisites-iam-s3) 
+  [Capacity Reservation permissions](#lw-sap-prerequisites-iam-capacity-reservations) 

## Service roles
<a name="lw-sap-prerequisites-iam-roles"></a>

Launch Wizard for SAP uses the `AmazonEC2RoleForLaunchWizard` role for EC2 instances it deploys. This role has two managed policies attached:
+  `AmazonSSMManagedInstanceCore` - AWS Systems Manager access for deployment orchestration
+  `AmazonEC2RolePolicyForLaunchWizard` - Launch Wizard for SAP-specific permissions (S3 read, Amazon CloudWatch, Amazon EFS)

On your first deployment, Launch Wizard for SAP creates this role automatically if it does not exist. If your organization restricts automatic role creation, create it manually before deploying.

### SSM for SAP permissions
<a name="_ssm_for_sap_permissions"></a>

If you plan to register the SAP system with AWS Systems Manager for SAP during deployment, attach the `AWSSystemsManagerForSAPFullAccess` managed policy to the `AmazonEC2RoleForLaunchWizard` role. This policy is **not** included by default. Without it, SSM for SAP registration will fail.

For details, see [Setting up SSM for SAP](https://docs.aws.amazon.com/sap/latest/general/sap-management-ssm-setup.html) in the AWS SAP Guide.

Launch Wizard for SAP also uses a Lambda execution role (`AmazonLambdaRoleForLaunchWizard`) for deployment orchestration functions. This is also created automatically on first use.

## User permissions
<a name="lw-sap-prerequisites-iam-user"></a>

The user or role that creates deployments must have the `AmazonLaunchWizardFullAccessV2` managed policy attached.

To attach this policy:

1. Open the [IAM console](https://console.aws.amazon.com/iam).

1. Choose **Users** or **Roles** and select your identity.

1. Choose **Add permissions** > **Attach policies directly**.

1. Search for `AmazonLaunchWizardFullAccessV2` and select it.

1. Choose **Add permissions**.

If you use IAM Identity Center, create a permission set with this policy and assign it to your users.

## KMS key permissions
<a name="lw-sap-prerequisites-iam-kms"></a>

By default, Launch Wizard for SAP uses AWS managed encryption keys for EBS volumes. If you use customer managed KMS keys, add `AmazonEC2RoleForLaunchWizard` and your Launch Wizard for SAP user as key users:

1. Open the [KMS console](https://console.aws.amazon.com/kms).

1. Choose **Customer managed keys** and select your key.

1. Under **Key users**, choose **Add**.

1. Select `AmazonEC2RoleForLaunchWizard` and your user or role with Launch Wizard for SAP access.

1. Choose **Add**.

## Custom scripts permissions
<a name="lw-sap-prerequisites-iam-scripts"></a>

If you use pre-deployment or post-deployment scripts stored in S3, add a policy to `AmazonEC2RoleForLaunchWizard` that grants `s3:GetObject` and `s3:GetBucketLocation` on your scripts bucket and prefix.

To add this policy:

1. Open the [IAM console](https://console.aws.amazon.com/iam).

1. Choose **Roles** and find `AmazonEC2RoleForLaunchWizard`.

1. Choose **Add permissions** > **Create inline policy**.

1. Allow `s3:GetObject` and `s3:GetBucketLocation` on your scripts bucket ARN and the objects within it.

1. Save the policy.

If your scripts call additional AWS services during execution, add those permissions to `AmazonEC2RoleForLaunchWizard` as well.

## Backint permissions
<a name="lw-sap-prerequisites-iam-backint"></a>

If you plan to use AWS Backint Agent for SAP HANA backups, attach the following policies to `AmazonEC2RoleForLaunchWizard`:
+  `AWSBackupDataTransferAccess` 
+  `AWSBackupRestoreAccessForSAPHANA` 
+  `AWSBackupServiceRolePolicyForBackup` 

If you intend to assign backup plans through Launch Wizard for SAP, your account must also have the AWS Backup default service role. For more information, see [Creating the default service role](https://docs.aws.amazon.com/aws-backup/latest/devguide/iam-service-roles.html#creating-default-service-role-console) in the AWS Backup documentation.

## S3 bucket access
<a name="lw-sap-prerequisites-iam-s3"></a>

Your SAP software S3 bucket must be readable by the EC2 instance role. If you name your bucket with the prefix `launchwizard` (for example, `launchwizard-123456789012`), the default `AmazonEC2RolePolicyForLaunchWizard` grants read access automatically.

If you use a differently named bucket, add a policy to `AmazonEC2RoleForLaunchWizard` granting:
+  `s3:GetObject` on `arn:aws:s3:::<bucket-name>/*` 
+  `s3:ListBucket` on `arn:aws:s3:::<bucket-name>` 

## Capacity Reservation permissions
<a name="lw-sap-prerequisites-iam-capacity-reservations"></a>

The `AmazonLaunchWizardFullAccessV2` managed policy includes the permissions to launch SAP HANA database instances into Capacity Reservations. If a permissions boundary or a service control policy applies to your user or role, it must also allow:
+  `ec2:DescribeCapacityReservations` and `ec2:GetGroupsForCapacityReservation` 
+  `resource-groups:GetGroupConfiguration` and `resource-groups:ListGroupResources` on the Capacity Reservation group
+  `ec2:DescribeInstanceTypes`, `ec2:DescribeSubnets`, `ec2:DescribeVpcs`, and `ec2:DescribeImages` 
+  `ec2:RunInstances` on the Capacity Reservation or group, and on launch templates
+  `ec2:CreateLaunchTemplate`, `ec2:DeleteLaunchTemplate`, `ec2:CreateTags`, and `ec2:DeleteTags` on launch templates
+  `ec2:DescribeLaunchTemplates` and `ec2:DescribeLaunchTemplateVersions` 

The managed policy does not include `ec2:ModifyInstanceCapacityReservationAttributes`. You need this action to change the Capacity Reservation settings of an instance after deployment. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).