

# Launching from a specific AMI

By default, AWS Transform MGN chooses the AMI used to launch your test and cutover instances. To launch from a specific AMI, such as a RHEL License Included AMI, set the AMI in the EC2 launch template of the server.

AWS Transform MGN uses only the billing information, architecture, and boot mode of the AMI. It replaces the volumes of the AMI with the replicated volumes of the source server, so AWS Transform MGN doesn't use the operating system version or the contents of the AMI.

This section covers the following topics:
+ [Setting the AMI](#launch-ami-set)
+ [Licensing when you set an AMI](#launch-ami-licensing)
+ [Choosing and validating the AMI](#launch-ami-choose)
+ [Launch errors](#launch-ami-errors)

## Setting the AMI
<a name="launch-ami-set"></a>

You can set the AMI in one of the following ways:
+ To set the AMI for all newly added servers, enter it in the **AMI ID** field of the default EC2 launch template. For more information, see [Default EC2 launch template settings](launch-template.md#default-ec2-launch-template).
+ To set the AMI for many servers at once, use the `mgn:launch:ami-id` column of the inventory file. For more information, see [Inventory Import parameters](import-parameters.md).
+ To set the AMI for a single server, edit the EC2 launch template for the server in the Amazon EC2 console, set the AMI, and make the new version the default version.

The console shows the AMI of each server in its EC2 launch template, alongside the instance type.

## Licensing when you set an AMI
<a name="launch-ami-licensing"></a>

When the launch template has an AMI, the billing information of the AMI (**Usage operation** and **Platform details**) determines the licensing and billing of the instance. For the billing codes and how to find them for an AMI, see [AMI billing information fields](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/billing-info-fields.html#billing-info) in the *Amazon EC2 User Guide*.

The [Operating system licensing](os-licensing.md) setting applies only when you don't set an AMI. AWS Transform MGN doesn't change the stored setting, so the setting applies again if you remove the AMI. The AWS Transform MGN API and the inventory export keep reporting the stored setting.

For Windows servers, AWS Transform MGN also activates Windows during conversion according to the licensing of the AMI. If a Windows AMI doesn't have a Windows billing code, AWS Transform MGN uses the **Operating system licensing** setting.

**Important**  
If the AMI is Windows BYOL (usage operation `RunInstances:0800`), set **Placement.tenancy** in the EC2 launch template to **Host**. Otherwise, the launch fails. This applies whatever the **Operating system licensing** setting is. For more information, see [Bring your own software licenses to Amazon EC2 Dedicated Hosts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-hosts-BYOL.html) in the *Amazon EC2 User Guide*.

## Choosing and validating the AMI
<a name="launch-ami-choose"></a>

You can specify the AMI in one of the following formats:
+ **AMI ID** – `ami-` followed by 8 or 17 hexadecimal characters.
+ **SSM parameter** – `resolve:ssm:` followed by a parameter name or ARN, with an optional `:version` or `:label`. The data type of the parameter must be `aws:ec2:image`, or the parameter must be an AWS public parameter under `/aws/service/`. For more information, see [Native parameter support for Amazon Machine Image IDs](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-ec2-aliases.html) in the *AWS Systems Manager User Guide*.

When you set the AMI, and again before each launch, AWS Transform MGN checks the following conditions:
+ The value has one of the formats above. AWS Transform MGN resolves an SSM parameter to its AMI and checks that AMI.
+ The AMI exists in the Region of the server, and the account can access it. The AMI can belong to the account, be shared with the account, or be public.
+ The AMI isn't in the `failed`, `invalid`, `error`, or `disabled` state. AWS Transform MGN accepts an AMI in the `pending` state.

**Note**  
For Windows servers, the role must allow `ec2:DescribeImages`. Otherwise, AWS Transform MGN blocks the launch, because it can't determine the licensing.

AWS Transform MGN doesn't check that the AMI matches the operating system or boot mode of the server. Choose an AMI that meets the following conditions:
+ The AMI has the billing code that you want for the instance.
+ The architecture of the AMI (x86\_64 or arm64) matches the instance type.
+ The boot mode of the AMI matches the source server. An instance that you launch from a `uefi-preferred` AMI on a legacy BIOS server starts in UEFI mode and doesn't boot.

**Note**  
To launch a RHEL server as RHEL License Included, choose a RHEL License Included AMI (usage operation `RunInstances:0010`) whose architecture and boot mode match the source server. After you launch a test instance, check that it boots and that its **Usage operation** in the instance details is `RunInstances:0010`.

**Important**  
The AMI changes billing only. If you registered the source server with Red Hat Subscription Manager, the launched instance stays registered, and both AWS and Red Hat can bill you for it.

## Launch errors
<a name="launch-ami-errors"></a>

A launch from the AMI can fail with one of the following errors:
+ **AMI not found** – The owner deregistered the AMI or stopped sharing it with the account. Update the AMI in the EC2 launch template, and then launch again.
+ **AMI not available** – The AMI isn't in the `available` state yet. Wait until the AMI is available, and then launch again.
+ **Architecture mismatch** – The AMI and the instance type have different architectures, such as arm64 and x86\_64. Choose an AMI and an instance type with the same architecture in the EC2 launch template, and then launch again.