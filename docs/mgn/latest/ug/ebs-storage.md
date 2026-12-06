

# Amazon EBS configuration

Amazon Elastic Block Store (Amazon EBS) is the default target storage type for AWS Transform MGN. This guide covers how to configure Amazon EBS volume types, encryption settings, and per-server disk type customization.

## Replication template settings
<a name="ebs-replication-settings"></a>

These settings are configured in the replication template and apply to all source servers by default.

### Amazon EBS volume type
<a name="ebs-volume-type"></a>

Choose the default **Amazon EBS volume type** that the replication servers use for disks larger than 500 GiB. By default, smaller disks always use Magnetic HDD volumes.

Each disk has minimum and maximum sizes and varying performance metrics and pricing. Learn more about Amazon EBS volume types in [this Amazon EBS article.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSVolumeTypes.html)

The best practice is to not change the default Amazon EBS volume type, unless there is a business need for doing so.

Throughput Optimized HDD (st1) and General Purpose SSD (gp2) volumes support disks up to 16 TiB. If a source server has a disk larger than 16 TiB, set the staging disk type of that disk to gp3 or io2, or MGN cannot create its staging disk. You can also choose the **Faster, General Purpose SSD (gp3)** option, which makes every disk of 500 GiB or more on AUTO gp3, at 3,000 IOPS and 125 MiB/s. For the size that each type supports, see [Disk size by staging disk type](#staging-disk-size).

The default **Lower cost, Throughput Optimized HDD (st1)** option uses slower, less expensive disks.

You might want to use this option if:
+ You want to keep costs low
+ Your large disks do not change frequently
+ You are not concerned with how long the initial sync process will take

The **Faster, General Purpose SSD (gp3)** option uses faster, but more expensive disks.

You might want to use this option if:
+ Your source server has disks with a high write rate or if you want faster performance in general
+ You want to speed up the initial sync process
+ You are willing to pay more for speed

You can customize the Amazon EBS volume type for each disk within each source server in that source server's settings. For instructions, see [Change staging disk type](#staging-disk).

Amazon EBS Adaptive Volumes apply only to test and cutover instances, not to staging disks. For test and cutover instances, you can choose Amazon EBS Adaptive Volumes in the [launch template](launch-template.md#default-ec2-launch-template). Amazon EBS Adaptive Volumes charge you for the storage you use, not the storage you provision, at the same price per GB-month as the corresponding volume types. You can keep the volume sizes of your source servers without paying for unused capacity. The default volume type for test and cutover instances is unchanged.

The **General Purpose SSD Adaptive (gp3a)** option is priced at the same rate per GB-month as General Purpose SSD (gp3), but you pay for the storage you use rather than the amount you provision. The less full the volume, the more you save.

You might want to use this option if:
+ You run general purpose workloads whose storage use fluctuates over time
+ You have volumes with significant free space or room for growth
+ You are migrating from on-premises thin-provisioned storage and want to keep your existing volume sizes

General Purpose SSD Adaptive (gp3a) volumes require a minimum of 1,000 IOPS. Both gp3 and gp3a volumes support up to 80,000 IOPS and 2,000 MiB/s of throughput. For volumes under 250 GiB, General Purpose SSD (gp3) is the most cost-effective choice.

The **Provisioned IOPS SSD Adaptive (io2a)** option is priced at the same rate per GB-month as Provisioned IOPS SSD (io2), but you pay for the storage you use rather than the amount you provision. io2a costs less than io2 for all volumes, with the same durability and performance.

You might want to use this option if:
+ You run I/O-intensive, mission-critical applications
+ You would otherwise use Provisioned IOPS SSD (io2) volumes
+ You want to pay only for the storage your application uses

For both volume types, you pay for IOPS and throughput based on the amount you provision. After test or cutover launches, MGN runs TRIM on Amazon EBS Adaptive Volumes so that you pay only for the storage you use. For more information, see [How does MGN use TRIM with Amazon EBS Adaptive Volumes?](Storage-Related-FAQ.md#ebs-adaptive-trim)

### Amazon EBS encryption
<a name="ebs-encryption"></a>

Choose whether to use the default or custom Amazon **EBS encryption**. This option will encrypt your replicated data at rest on the Staging Area Subnet disks and the replicated disks.
+ Default – The default Amazon EBS encryption Volume Encryption Key will be used (which can be an AWS managed key or a customer managed key).
+ Custom – Enter a customer managed key in the regular key ID format.

If you select the **Custom** option, the **EBS encryption key** box appears. Enter the ARN or key ID of a customer managed key from your account or another AWS account. Enter the encryption key (such as a cross-account KMS key) in the regular key ID format (KMS key example: 123abcd-12ab-34cd-56ef-1234567890ab).

To create a new AWS Key Management Service key, choose **Create an AWS KMS key**. You will be redirected to the Key Management Service (KMS) Console where you can create a new key to use.

Learn more about Amazon EBS Volume Encryption in [this Amazon EBS article](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSEncryption.html).

**Important**  
Reversing the encryption option after data replication has started will cause data replication to start from the beginning.

#### Using an AWS KMS customer managed key for encryption
<a name="ebs-encryption-kms"></a>

If you decide to use a customer managed key, or if your default Amazon EBS encryption key is a customer managed key, you must add permissions to the key to allow AWS Transform MGN to use it.

To modify the existing key policy using the AWS Management Console *policy view*.

1. Navigate to the AWS KMS Console and select the AWS KMS key you plan to use with AWS MGN.

1. Scroll to **Key policy** and choose **Switch to policy view**.

1. Choose **Edit** and add the following JSON statements to the **Statement** field.

   ```json
       {
         "Sid": "Allow AWS Services permission to describe a customer managed key for encryption purposes",
         "Effect": "Allow",
         "Principal": {
           "AWS": "arn:aws:iam::$ACCOUNT_ID:root"
         },
         "Action": [
           "kms:DescribeKey"
         ],
         "Resource": "*",
         "Condition": {
           "StringEquals": {
             "kms:CallerAccount": [
               "$ACCOUNT_ID"
             ]
           },
           "Bool": {
             "aws:ViaAWSService": "true"
           }
         }
       },
       {
         "Sid": "Allow AWS MGN permissions to use a customer managed key for EBS encryption",
         "Effect": "Allow",
         "Principal": {
           "AWS": "arn:aws:iam::$ACCOUNT_ID:root"
         },
         "Action": [
           "kms:CreateGrant"
         ],
         "Resource": "*",
         "Condition": {
           "StringEquals": {
             "kms:CallerAccount": [
               "$ACCOUNT_ID"
             ],
             "kms:GranteePrincipal": [
               "arn:aws:iam::$ACCOUNT_ID:role/aws-service-role/mgn.amazonaws.com/AWSServiceRoleForApplicationMigrationService"
             ]
           },
           "ForAllValues:StringEquals": {
             "kms:GrantOperations": [
               "CreateGrant",
               "DescribeKey",
               "Encrypt",
               "Decrypt",
               "GenerateDataKey",
               "GenerateDataKeyWithoutPlaintext"
             ]
           },
           "Bool": {
             "aws:ViaAWSService": "true"
           }
         }
       },
       {
         "Sid": "Allow EC2 to use this key on behalf of the current AWS Transform MGN user, during target launches",
         "Effect": "Allow",
         "Principal": {
           "AWS": [
             "arn:aws:iam::$ACCOUNT_ID:root",
             "arn:aws:iam::$ACCOUNT_ID:role/aws-service-role/mgn.amazonaws.com/AWSServiceRoleForApplicationMigrationService"
           ]
         },
         "Action": [
           "kms:ReEncrypt*",
           "kms:GenerateDataKey*"
         ],
         "Resource": "*",
         "Condition": {
           "StringEquals": {
             "kms:CallerAccount": [
               "$ACCOUNT_ID"
             ],
             "kms:ViaService": "ec2.$REGION.amazonaws.com"
           }
         }
       }
   ```

   In the statements, replace `$ACCOUNT_ID` with the AWS account ID you are migrating into, and replace `$REGION` with the AWS Region you are migrating into.

   You can make the last statement stricter by ensuring that the principal refers to the users who are going to perform [StartTest](https://docs.aws.amazon.com/mgn/latest/APIReference/API_StartTest.html) or [StartCutover](https://docs.aws.amazon.com/mgn/latest/APIReference/API_StartCutover.html) API calls.

1. Choose **Save changes**.

##### Use a customer managed key from another account
<a name="ebs-encryption-kms-cross-account"></a>

If you are using a customer managed key from another account, you need to take an additional step from within that account to allow the service to use the key.

From the account in which you want to stage MGN replication servers, create a grant that delegates the relevant permissions to the appropriate service-linked role. The Grantee Principal element of the grant is the ARN of the appropriate service-linked role. The key-id is the ARN of the key.

The following example [create-grant](https://docs.aws.amazon.com/cli/latest/reference/kms/create-grant.html) CLI command gives the service-linked role named **AWSServiceRoleForApplicationMigrationService** in account 111122223333 permission to use the customer managed key in account 444455556666. Replace the account IDs, the Region, and the key ID with your own values.

```
aws kms create-grant \
    --region us-west-2 \
    --key-id arn:aws:kms:us-west-2:444455556666:key/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111 \
    --grantee-principal arn:aws:iam::111122223333:role/aws-service-role/mgn.amazonaws.com/AWSServiceRoleForApplicationMigrationService \
    --operations "Encrypt" "Decrypt" "ReEncryptFrom" "ReEncryptTo" "GenerateDataKey" "GenerateDataKeyWithoutPlaintext" "DescribeKey" "CreateGrant"
```

To run this command, you must have permissions for the CreateGrant action.

## Server-level settings
<a name="ebs-server-settings"></a>

These settings can be customized per source server or group of source servers.

### Change staging disk type
<a name="staging-disk"></a>

You can change the Amazon EBS volume disk type for each disk or for a group of disks.

To change the Amazon EBS volume disk type, select the circle to the left of each disk name and choose **Change staging disk type**.

On the **Change staging disk type** dialog, select the type of Amazon EBS volume to use for the disk or group of disks.

Select the **AUTO** option if you want AWS Transform MGN to automatically select the most cost-effective Amazon EBS volume disk type for each disk based on the disk size and type based on the option you defined in the [**Replication settings**](#ebs-volume-type) (either the default **Lower cost, Throughput Optimized HDD (st1)** option or the **Faster, General Purpose SSD (gp3)** option). When the **AUTO** option is selected, AWS Transform MGN uses Amazon EBS magnetic volumes for disks that are under 500 GiB in size. If the staging area subnet is in a Local Zone, AWS Transform MGN uses General Purpose SSD (gp2) volumes for these disks instead.

AWS Transform MGN uses a single replication server per 15 source disks. Selecting the **AUTO** option ensures that the fewest number of replication servers are used, resulting in increased cost savings.

If you don't want AWS Transform MGN to select the disk type automatically, choose the disk type on the **EBS volume type** menu. Make sure that the Availability Zone that you replicate into supports the staging disk type that you choose.

For certain disks, you can configure the amount of IOPS to be allocated per GB of disk space under **IOPS**. You can allocate up to 50 IOPS per GB. 64,000 IOPS are available for Nitro-based instances. Other instances are guaranteed up to 32,000 IOPS. The maximum IOPS per instance is 80,000. For **General Purpose SSD (gp3)** disks, you can provision up to 500 IOPS per GiB, up to 80,000 IOPS for each disk. The baseline IOPS is 3,000.

For **General Purpose SSD (gp3)** disks, you can also set the **Throughput**. General Purpose SSD (gp3) volumes have a baseline throughput of 125 MiB/s. You can provision throughput of 0.25 MiB/s per provisioned IOPS up to a maximum of 2,000 MiB/s (at 8,000 IOPS or higher).

Choose **Change** to confirm the change.

#### Disk size by staging disk type
<a name="staging-disk-size"></a>

Each staging disk type supports disks up to a maximum size. MGN checks the size when you save the staging disk type of a disk:


| Staging disk type | Supported disk size | 
| --- | --- | 
| General Purpose SSD (gp3) and Provisioned IOPS SSD (io2) | Up to 64 TiB (65,536 GiB) | 
| General Purpose SSD (gp2), Provisioned IOPS SSD (io1), Throughput Optimized HDD (st1), and Cold HDD (sc1) | Up to 16 TiB (16,384 GiB) | 
| AUTO | Up to 64 TiB (65,536 GiB). MGN chooses the type when it creates the staging disk, so the disk is limited by that type: by default Magnetic HDD under 500 GiB, otherwise the [Amazon EBS volume type](#ebs-volume-type) of the replication settings. | 
| FSx for ONTAP | Up to 64 TiB (65,536 GiB) for each data disk, when the target storage type is FSx for ONTAP. The boot disk always stays on an Amazon EBS staging disk, AUTO by default, so the limit of its Amazon EBS type applies to it. | 

If the staging disk type does not support the size of the disk, MGN refuses the setting with a message that names the disk size and the type, for example: `The 61440 GiB disk size is not supported by the GP2 staging disk type.` Choose a type that supports the size, such as gp3.

**Note**  
When the staging area subnet is on an Outpost, every staging disk can be at most 16 TiB, regardless of its type. A gp3 staging disk on an Outpost can have at most 16,000 IOPS and 1,000 MiB/s of throughput. MGN refuses larger settings when you save them, including for a disk on AUTO. When you move the staging area subnet to an Outpost, MGN checks every disk of the source server. For more information, see [Migrating to AWS Outposts](outposts.md).

## Replicating large disks
<a name="large-disks"></a>

The initial sync of a large disk can take days, because MGN reads and writes every block of the disk, regardless of how much of the disk is in use. Free space that is zeroed compresses well on the network, but it is still read and written. Two settings decide how fast it goes, and both are yours to set:
+ **Replication server instance type** – The network and Amazon EBS bandwidth of the replication server determines how fast the copy can go. The default instance type, t3.small, is the most cost-effective choice and works well for most workloads. For large disks, choose an instance type with more bandwidth, such as c6in.xlarge or larger, in the replication template or in the replication settings of the server. For more information, see [Replication server instance type](replication-server-settings.md#instance-type).
+ **Staging disk throughput** – A disk on AUTO uses the default Amazon EBS volume type for large disks, with that type's baseline throughput; for gp3, that is 125 MiB/s, regardless of the disk size. To copy faster, set the disk to General Purpose SSD (gp3) explicitly and raise its throughput. For more information, see [Change staging disk type](#staging-disk).