

# Organization path on AMIs

With *image organization path stamping*, Amazon EC2 records the owning account's AWS Organizations organization path on the AMIs that the account creates. The organization path shows which organization and organizational unit (OU) produced an AMI. You can use it to:
+ Allow only AMIs from your organization, or from specific OUs, with Allowed AMIs. For more information, see [Allow AMIs by organization path](#ami-organization-path-allowed-amis).
+ See the organization path of an AMI, and find AMIs by organization path. For more information, see [View and filter by organization path](#ami-organization-path-view).

The organization path is in the format of the [aws:PrincipalOrgPaths](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-principalorgpaths) condition key: the organization ID, the root ID, and then the OU chain from the top, for example `o-123/r-xxx/ou-def/ou-abc/`. Each AMI has at most one organization path, the path of the owning account.

## How Amazon EC2 records the organization path
<a name="ami-organization-path-how"></a>
+ Amazon EC2 records the organization path when you create an AMI with `CreateImage`, `CopyImage`, `RegisterImage`, `ImportImage`, or `CreateRestoreImageTask`, if your organization has image organization path stamping turned on in that AWS Region.
+ Amazon EC2 sets the value at creation and never removes or backfills it. AMIs that you created before you turned on the feature, or in a Region where the feature is off, have no organization path.
+ The organization path reflects the owner of the AMI, not the lineage of the images it was built from.

## Get started
<a name="ami-organization-path-get-started"></a>

1. From your organization's management account, enable trusted access for Amazon EC2 in AWS Organizations. You do this one time for your organization.

1. In each AWS Region where your accounts create AMIs, call [EnableAwsOrganizationsManagement](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_EnableAwsOrganizationsManagement.html) with the `image-organization-path-stamping` feature. You don't need to enable the feature separately. For more information, see [Set up the Amazon EC2 integration with AWS Organizations](ec2-organizations-enable.md).

1. Create AMIs as usual. Amazon EC2 records the organization path on each new AMI.

1. In the accounts that use AMIs, configure Allowed AMIs with organization paths as image providers.

## Allow AMIs by organization path
<a name="ami-organization-path-allowed-amis"></a>

Allowed AMIs accepts organization paths as `ImageProviders` values.

The following `ImageCriteria` example allows only AMIs owned by accounts in organization `o-123`. An account that uses it can discover and launch only those AMIs. Replace `o-123` with the ID of the organization whose AMIs you want to allow.

```json
{
    "ImageCriteria": [
        {
            "ImageProviders": [
                "{{o-123}}/*"
            ]
        }
    ]
}
```

You set these criteria the same way as any other Allowed AMIs criteria, by using the Amazon EC2 console, the AWS CLI, or the Tools for PowerShell. For the parameters and procedures, see [Control the discovery and use of AMIs in Amazon EC2 with Allowed AMIs](ec2-allowed-amis.md).

**Important**  
AMIs without an organization path don't match an organization path criterion. This includes AMIs that your accounts created before you turned on image organization path stamping. To keep using those AMIs, also allow them with another criterion, such as their owner account ID. To find which AMIs would be excluded before you enforce the criteria, enable Allowed AMIs in audit mode. For more information, see [Best practices for implementing Allowed AMIs](ec2-allowed-amis.md#best-practice-for-implementing-allowed-amis).

## View and filter by organization path
<a name="ami-organization-path-view"></a>

------
#### [ Console ]

**To view the organization path of an AMI**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **AMIs**.

1. View the **Owner organization path** column. To narrow the list, filter by **Owner organization path**.

1. To see the value for a single AMI, select it and, on the **Details** tab, view **Owner organization path**.

------
#### [ AWS CLI ]

**To view the organization path**  
Use the [describe-images](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-images.html) command.

```bash
aws ec2 describe-images \
    --image-ids {{ami-0abcdef1234567890}}
```

The following is example output. The organization path is in `OwnerOrganizationPaths`.

```json
{
    "Images": [
        {
            "Architecture": "x86_64",
            "CreationDate": "2026-11-11T10:15:30.000Z",
            "ImageId": "ami-0abcdef1234567890",
            "ImageLocation": "123456789012/my-golden-ami",
            "ImageType": "machine",
            "Public": false,
            "OwnerId": "123456789012",
            "PlatformDetails": "Linux/UNIX",
            "UsageOperation": "RunInstances",
            "State": "available",
            "BlockDeviceMappings": [
                {
                    "DeviceName": "/dev/xvda",
                    "Ebs": {
                        "DeleteOnTermination": true,
                        "SnapshotId": "snap-0abcdef1234567890",
                        "VolumeSize": 8,
                        "VolumeType": "gp3",
                        "Encrypted": false
                    }
                }
            ],
            "EnaSupport": true,
            "Hypervisor": "xen",
            "Name": "my-golden-ami",
            "RootDeviceName": "/dev/xvda",
            "RootDeviceType": "ebs",
            "SriovNetSupport": "simple",
            "VirtualizationType": "hvm",
            "BootMode": "uefi-preferred",
            "OwnerOrganizationPaths": [
                {
                    "Path": "o-123/r-xxx/ou-def/ou-abc/"
                }
            ]
        }
    ]
}
```

**To filter AMIs by organization path**  
Use the `owner-organization-path` filter.

```bash
aws ec2 describe-images \
    --filters "Name=owner-organization-path,Values=o-123/r-xxx/ou-def/ou-abc/"
```

------
#### [ PowerShell ]

**To view the organization path**  
Use the [Get-EC2Image](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2Image.html) cmdlet. The `OwnerOrganizationPaths` property holds the organization path.

```powershell
(Get-EC2Image `
    -ImageId {{ami-0abcdef1234567890}}).OwnerOrganizationPaths
```

**To filter AMIs by organization path**  
Use the `owner-organization-path` filter.

```powershell
Get-EC2Image `
    -Filter @{Name="owner-organization-path"; Values="o-123/r-xxx/ou-def/ou-abc/"}
```

------

**Topics**
+ [How Amazon EC2 records the organization path](#ami-organization-path-how)
+ [Get started](#ami-organization-path-get-started)
+ [Allow AMIs by organization path](#ami-organization-path-allowed-amis)
+ [View and filter by organization path](#ami-organization-path-view)
+ [Set up the integration](ec2-organizations-enable.md)