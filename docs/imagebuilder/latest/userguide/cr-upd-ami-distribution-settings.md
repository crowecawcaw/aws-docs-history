

# Create and update AMI distribution configurations

This section covers creating and updating distribution configurations for an Image Builder AMI.

**Topics**
+ [AMI distribution prerequisites](#ami-distribution-config-prereqs)
+ [Create an AMI distribution configuration](#create-ami-distribution-config)
+ [Update an AMI distribution configuration](#update-ami-distribution-config)
+ [Example: Enable EC2 Fast Launch with a launch template for output AMIs](#create-ami-dist-win-fast-launch)
+ [Example: Create distribution settings for output VM disks](#cli-create-vm-dist-config)

## AMI distribution prerequisites
<a name="ami-distribution-config-prereqs"></a>

Some distribution settings have prerequisites, as follows:

**Topics**
+ [SSM output parameter prerequisites](#ami-distribution-prereqs-ssm-param)
+ [EC2 Fast Launch prerequisites](#ami-distribution-prereqs-fast-launch)

### Prerequisites for SSM output parameters
<a name="ami-distribution-prereqs-ssm-param"></a>

Before you create a new AMI distribution configuration that sets an AWS Systems Manager Parameter Store parameter (SSM parameter), ensure that you've met the following prerequisites.

**Execution role**  
When you create a pipeline or use the create-image command in the AWS CLI, you can only specify one Image Builder execution role. If you have defined an Image Builder workflow execution role, you would add any additional feature permissions to that role. Otherwise, you would create a new custom role that includes the required permissions.  
We recommend that you don't pass the [AWSServiceRoleForImageBuilder](security-iam-awsmanpol.md#sec-iam-manpol-AWSServiceRoleForImageBuilder) service-linked role as your execution role. Instead, create a custom IAM role and attach the [EC2ImageBuilderExecutionPolicy](security-iam-awsmanpol.md#sec-iam-manpol-EC2ImageBuilderExecutionPolicy) AWS managed policy. This policy grants the same permissions that Image Builder needs to call AWS services on your behalf. Using a custom role gives you full control over the permissions that Image Builder uses. It also keeps your service control policies (SCPs) and resource control policies (RCPs) in effect for operations that Image Builder performs on your behalf.
+ To store the output AMI ID in an SSM parameter during distribution, you must specify the `ssm:PutParameter` action in your Image Builder execution role, with the parameter listed as a resource.
+ When the parameter data type is `aws:ec2:image` (the default if you omit `dataType`), Systems Manager validates the parameter value as an AMI ID, so you must also add the `ec2:DescribeImages` action.

**Parameter constraints**  
+ To skip AMI ID validation, set the data type to `text`.
+ If the parameter already exists in your account, it must be a `String` type parameter, and its data type must match the `dataType` that you specify. Otherwise, Image Builder rejects the distribution configuration. Image Builder checks this with your credentials when you create or update the distribution configuration, so you need `ssm:GetParameter` for the parameter. Image Builder doesn't check parameters in other accounts at that time.
+ The account that the parameter belongs to (`amiAccountId`, or your own account if you omit it) must be one of the Region's target distribution accounts. Parameter names must be unique per target account in each Region.

**Opt-in Region**  
You must enable an [opt-in Region (Region that is disabled by default)](https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html?icmpid=docs_homepage_addtlrcs#optinregion) in the source account. This requirement applies when your distribution configuration targets that Region in `ssmParameterConfigurations`, whether you use the Image Builder service-linked role or a custom execution role.  
The AMI copy to an opt-in Region can succeed even when the source account hasn't enabled the Region. Only the SSM output parameter write fails.
Without this prerequisite, the build fails with an error similar to the following:  

```
In region 'af-south-1' - 'STS Client Error: The provided execution role does not exist or does not have sufficient permissions.'
```
To resolve this issue, do one of the following:  
+ Enable the opt-in Regions in the source account. For instructions on enabling a Region, see [Enable or disable AWS Regions in your account](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html) in the *AWS Account Management Reference Guide*.
+ Omit `ssmParameterConfigurations` for the opt-in Regions. Instead, use an Amazon EventBridge rule to react to the [EC2 Image Builder Image State Change](integ-eventbridge.md#eb-event-state-change) event and write the parameters yourself.

### Prerequisites for EC2 Fast Launch
<a name="ami-distribution-prereqs-fast-launch"></a>

Before you create a new distribution configuration for EC2 Fast Launch for Windows AMIs, ensure that you've met the following prerequisites.
+ If you provide a custom launch template when you configure EC2 Fast Launch, the service uses the VPC and other configuration settings that you've defined in the launch template. For more information, see [Use a launch template when you set up EC2 Fast Launch](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/win-fast-launch-configure.html#win-fast-launch-with-template).
+ If you don't use a custom launch template to configure your settings, you must attach the [EC2FastLaunchFullAccess](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-iam-awsmanpol-EC2FastLaunchFullAccess.html) policy to the IAM role that Image Builder uses to create your image. When you create a pipeline or use the create-image command in the AWS CLI, you can only specify one Image Builder execution role. If you have defined an Image Builder workflow execution role, you would add any additional feature permissions to that role. Otherwise, you would create a new custom role that includes the required permissions.

  This feature requires additional permissions beyond those in the base execution policy, so you must use a custom role. We recommend that you create a custom role with the [EC2ImageBuilderExecutionPolicy](security-iam-awsmanpol.md#sec-iam-manpol-EC2ImageBuilderExecutionPolicy) AWS managed policy attached, and then add the EC2FastLaunchFullAccess policy to that role.

  Then, when Image Builder copies your image, EC2 Fast Launch automatically creates an CloudFormation stack with the following resources in your AWS account.
  + A virtual private cloud (VPC)
  + Private subnets across multiple Availability Zones
  + A launch template configured with Instance Metadata Service Version 2 (IMDSv2)
  + A security group with no inbound or outbound rules

**Note**  
EC2 Fast Launch configurations are same-account only. You can specify at most one fast launch configuration per account in a Region. Image Builder doesn't support cross-account distribution for AMIs with EC2 Fast Launch pre-enabled. Image Builder enables fast launch only on the AMI that your account owns in the destination Region. For AMI copies that Image Builder distributes to other accounts, enable fast launch from the account that owns the copy.

## Create an AMI distribution configuration
<a name="create-ami-distribution-config"></a>

Distribution configurations include the output AMI name, specific Region settings for encryption, launch permissions, and AWS accounts, organizations, and organizational units (OUs) that can launch the output AMI, and license configurations.

A distribution configuration allows you to specify the name and description of your output AMI, authorize other AWS accounts to launch the AMI, copy the AMI to other accounts, and replicate the AMI to other AWS Regions. It also allows you to export the AMI to Amazon Simple Storage Service (Amazon S3), or configure EC2 Fast Launch for output Windows AMIs. To make an AMI public, set the launch permission authorized accounts to `all`. See the examples for making an AMI public at EC2 [ModifyImageAttribute](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifyImageAttribute.html).

------
#### [ Console ]

**Tip**  
Now you can create with AI. For more information, see [Creating and updating resources with AI](ai-assisted-resource-creation.md).

Follow these steps to create a new AMI distribution configuration in the AWS Management Console:

1. Open the EC2 Image Builder console at [https://console.aws.amazon.com/imagebuilder/](https://console.aws.amazon.com/imagebuilder/).

1. Choose **Distribution settings** from the navigation pane. This shows a list of the distribution configurations that are created under your account.

1. Choose **Create distribution settings** near the top of the **Distribution settings** panel.

1. In the **Image type** section, choose the **Amazon Machine Image (AMI)** output type.

1. In the **General** section, enter a **Name** for your distribution configuration, and optional description.

1. In the **Region settings** section, enter the following details for each Region where you are distributing your AMI:

   1. The AMI is distributed to the current Region (**Region 1**), by default. **Region 1** is the source for the distribution. Some settings for **Region 1** are not open for editing. For any Regions that you add, you can choose a Region from the **Region** dropdown list.

      The **KMS key** identifies the AWS KMS key that's used to encrypt the EBS volumes for your image in the target Region. It's important to note that this doesn't apply for the original AMI that the build creates under your account in the source Region (**Region 1**). Encryption that runs during the distribution phase of the build is only for images that are distributed to other accounts or Regions.

      To encrypt the EBS volumes for the AMI that's created in the source Region for your account, you must set the KMS key in the image recipe block device mapping (**Storage (volumes)** in the console).

      Image Builder copies the AMI to the **Target accounts** that you specify for the Region.
**Prerequisite**  
To copy an image across accounts, you must create the `EC2ImageBuilderDistributionCrossAccountRole` role in all of the distribution target accounts, and attach the [Ec2ImageBuilderCrossAccountDistributionAccess policy](security-iam-awsmanpol.md#sec-iam-manpol-Ec2ImageBuilderCrossAccountDistributionAccess) managed policy to the role.

      The **Output AMI name** is optional. If you provide a name, the final output AMI name includes an appended timestamp of when the AMI is built. If you do not specify a name, Image Builder appends the build timestamp to the recipe name. This ensures unique AMI names for each build.

      1. With AMI sharing, you can grant access for specified AWS Principals to launch instances from your AMI. If you expand the **AMI sharing** section, you can enter the following details:
         + **Launch permissions** – Select **Private** if you want to keep your AMI private, and allow access for specific AWS Principals to launch an instance from your private AMI. Select **Public** if you want to make your AMI public. Any AWS Principal can launch an instance from your public AMI.
         + **Principals** – You can grant access for the following types of AWS Principals to launch instances:
           + **AWS account** – Grant access to a specific AWS account
           + **Organizational unit (OU)** – Grant access to an OU, and all of its child entities. Child entities include OUs and AWS accounts.
           + **Organization** – Grant access to your AWS Organizations, and all of its child entities. Child entities include OUs and AWS accounts.

             First, select the Principal type. Then enter the ID for the AWS Principal to which you want to grant access in the box to the right of the drop-down list. You can enter multiple IDs of different types.

      1. You can expand the **License configuration** section to attach license configurations created with AWS License Manager to your Image Builder images. License configurations contain licensing rules based on the terms of your enterprise agreements. Image Builder automatically includes license configurations that were associated with your base AMI.

      1. You can expand the **Launch template configuration** section to specify an EC2 launch template to use for launching instances from the AMI you create.

         If you are using an EC2 launch template, you can instruct Image Builder to create a new version of your launch template that includes the latest AMI ID after the build completes. To update the launch template, configure the settings as follows:
         + **Launch template name** – Select the name of the launch template that you want Image Builder to update.
         + **Set the default version** – Select this check box to update the launch template default version to the new version.

         To add another launch template configuration, choose **Add launch template configuration**. You can have up to five launch template configurations per Region.

      1. You can expand the **SSM parameter configurations** section to configure an SSM parameter that will store the output AMI ID for the image that's distributed to the destination Region. You can optionally specify a distribution account in the Region.

         **Parameter name** – Enter the name for your parameter. For example `/output/image/param`.

         **Data type** – Keep the default value (`AWS EC2 Image`). This tells Systems Manager to validate the parameter value to ensure that it's a valid AMI ID.

   1. To add distribution settings for another Region, choose **Add Region**.

1. Choose **Create settings** when you are done.

------
#### [ AWS CLI ]

The following example shows how to use the **create-distribution-configuration** command to create a new distribution configuration for your AMI, using the AWS CLI.

1. 

**Create a CLI input JSON file**

   Use a file-editing tool to create a JSON file with keys shown in one of the following examples, and values that are valid for your environment. These examples define which AWS accounts, AWS Organizations or organizational units (OUs) have permission to launch the AMI you distribute to the specified Regions. Name the file `create-ami-distribution-configuration.json`, for use in the next step:

**Distribute to AWS accounts**  
This example distributes an AMI to two Regions, and specifies AWS accounts that have launch permissions in each Region.

   The following example JSON file defines this distribution configuration:

   ```json
   {
   	"name": "my-example-account-distribution",
   	"description": "Copies AMI to eu-west-1, and specifies accounts that can launch instances in each Region.",
   	"distributions": [
   		{
   			"region": "us-west-2",
   			"amiDistributionConfiguration": {
   				"name": "Name {{imagebuilder:buildDate}}",
   				"description": "An example image name with parameter references",
   				"amiTags": {
   					"KeyName": "Some Value"
   				},
   				"launchPermission": {
   					"userIds": [
   						"444455556666"
   					]
   				}
   			}
   		},
   		{
   			"region": "eu-west-1",
   			"amiDistributionConfiguration": {
   				"name": "My {{imagebuilder:buildVersion}} image {{imagebuilder:buildDate}}",
   				"amiTags": {
   					"KeyName": "Some value"
   				},
   				"launchPermission": {
   					"userIds": [
   						"123456789012"
   					]
   				}
   			}
   		}
   	]
   }
   ```

**Distribute to Organizations and OUs**  
This example distributes an AMI to the source Region, and specifies organization and OU launch permissions.

   The following example JSON file defines this distribution configuration:

   ```json
   {
   	"name": "my-example-aws-organization-distribution",
   	"description": "Shares AMI with the Organization and OU",
   	"distributions": [
   		{
   			"region": "us-west-2",
   			"amiDistributionConfiguration": {
   				"name": "Name {{ imagebuilder:buildDate }}",
   				"launchPermission": {
   					"organizationArns": [
   						"arn:aws:organizations::111122223333:organization/o-myorganization123"
   					],
   					"organizationalUnitArns": [
   						"arn:aws:organizations::111122223333:ou/o-123example/ou-1234-myorganizationalunit"
   					]
   				}
   			}
   		}
   	]
   }
   ```

**Store the output AMI ID in an SSM parameter**  
This example stores the output AMI ID in an AWS Systems Manager Parameter Store parameter in the distribution Region.

   The following example JSON file defines this distribution configuration:

   ```json
   {
   	"name": "{{ssm-parameter-output-ami}}",
   	"description": "{{Updates an SSM parameter with the output AMI ID for the distribution.}}",
   	"distributions": [
   		{
   			"region": "{{us-west-2}}",
   			"amiDistributionConfiguration": {
   				"name": "Name {{ imagebuilder:buildDate }}"
   			},
   			"ssmParameterConfigurations": [
   				{
   					"amiAccountId": "{{111122223333}}",
   					"parameterName": "{{/output/image/param}}",
   					"dataType": "{{aws:ec2:image}}"
   				}
   			]
   		}
   	]
   }
   ```

**Share with an OU and update a launch template**  
This example assumes that you run the build in `us-west-2`. It copies the AMI to `eu-west-1` and shares the AMI with an organizational unit in both Regions. It also creates a new version of an Amazon EC2 launch template in `us-west-2` that references the new AMI ID.

   The following example JSON file defines this distribution configuration:

   ```json
   {
   	"name": "org-share-with-launch-template",
   	"description": "Shares the AMI with an OU and updates a launch template.",
   	"distributions": [
   		{
   			"region": "us-west-2",
   			"amiDistributionConfiguration": {
   				"name": "AppImage {{ imagebuilder:buildDate }}",
   				"launchPermission": {
   					"organizationalUnitArns": [
   						"arn:aws:organizations::111122223333:ou/o-123example/ou-1234-myorganizationalunit"
   					]
   				}
   			},
   			"launchTemplateConfigurations": [
   				{
   					"launchTemplateId": "lt-0ab1234c56d789012",
   					"setDefaultVersion": true
   				}
   			]
   		},
   		{
   			"region": "eu-west-1",
   			"amiDistributionConfiguration": {
   				"name": "AppImage {{ imagebuilder:buildDate }}",
   				"launchPermission": {
   					"organizationalUnitArns": [
   						"arn:aws:organizations::111122223333:ou/o-123example/ou-1234-myorganizationalunit"
   					]
   				}
   			}
   		}
   	]
   }
   ```

1. 

**Run the following command, using the file you created as input.**

   ```
   aws imagebuilder create-distribution-configuration --cli-input-json file://{{create-ami-distribution-configuration.json}}
   ```
**Note**  
You must include the `file://` notation at the beginning of the JSON file path.
The path for the JSON file should follow the appropriate convention for the base operating system where you are running the command. For example, Windows uses the backslash (\\) to refer to the directory path, while Linux and macOS use the forward slash (/).

   For more detailed information, see [create-distribution-configuration](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/create-distribution-configuration.html) in the *AWS CLI Command Reference*.

------
#### [ PowerShell ]

The following examples show how to use the [New-EC2IBDistributionConfiguration](https://docs.aws.amazon.com/powershell/latest/reference/items/New-EC2IBDistributionConfiguration.html) cmdlet to create a new distribution configuration for your AMI. They use the same settings as the AWS CLI examples. Tools for PowerShell doesn't take a JSON input file. Instead, each top-level JSON key is a cmdlet parameter, such as `Name`, `Description`, and `Distribution`.

Each entry in `distributions` is an `Amazon.Imagebuilder.Model.Distribution` object. Nested settings, such as `amiDistributionConfiguration` and `launchPermission`, are objects of their own types, and lists are arrays. You can't cast the `amiTags` map from a hashtable, so build it as a `Dictionary[string,string]` first. These examples build each distribution in a variable, and then pass the variables to the `Distribution` parameter.

**Distribute to AWS accounts**  
This example distributes an AMI to two Regions, and specifies AWS accounts that have launch permissions in each Region.

The following example creates this distribution configuration:

```ps
Import-Module AWS.Tools.Imagebuilder
$usWest2Tags = [System.Collections.Generic.Dictionary[string,string]]::new()
$usWest2Tags["KeyName"] = "Some Value"
$usWest2 = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "us-west-2"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "Name {{imagebuilder:buildDate}}"
        Description = "An example image name with parameter references"
        AmiTags = $usWest2Tags
        LaunchPermission = [Amazon.Imagebuilder.Model.LaunchPermissionConfiguration]@{
            UserIds = @("444455556666")
        }
    }
}

$euWest1Tags = [System.Collections.Generic.Dictionary[string,string]]::new()
$euWest1Tags["KeyName"] = "Some value"
$euWest1 = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "eu-west-1"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "My {{imagebuilder:buildVersion}} image {{imagebuilder:buildDate}}"
        AmiTags = $euWest1Tags
        LaunchPermission = [Amazon.Imagebuilder.Model.LaunchPermissionConfiguration]@{
            UserIds = @("123456789012")
        }
    }
}

New-EC2IBDistributionConfiguration -Name my-example-account-distribution `
    -Description "Copies AMI to eu-west-1, and specifies accounts that can launch instances in each Region." `
    -Distribution $usWest2, $euWest1
```

**Distribute to Organizations and OUs**  
This example distributes an AMI to the source Region, and specifies organization and OU launch permissions.

The following example creates this distribution configuration:

```ps
Import-Module AWS.Tools.Imagebuilder
$distribution = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "us-west-2"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "Name {{ imagebuilder:buildDate }}"
        LaunchPermission = [Amazon.Imagebuilder.Model.LaunchPermissionConfiguration]@{
            OrganizationArns = @("arn:aws:organizations::111122223333:organization/o-myorganization123")
            OrganizationalUnitArns = @("arn:aws:organizations::111122223333:ou/o-123example/ou-1234-myorganizationalunit")
        }
    }
}

New-EC2IBDistributionConfiguration -Name my-example-aws-organization-distribution `
    -Description "Shares AMI with the Organization and OU" `
    -Distribution $distribution
```

**Store the output AMI ID in an SSM parameter**  
This example stores the output AMI ID in an AWS Systems Manager Parameter Store parameter in the distribution Region.

The following example creates this distribution configuration:

```ps
Import-Module AWS.Tools.Imagebuilder
$distribution = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "{{us-west-2}}"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "Name {{ imagebuilder:buildDate }}"
    }
    SsmParameterConfigurations = @(
        [Amazon.Imagebuilder.Model.SsmParameterConfiguration]@{
            AmiAccountId = "{{111122223333}}"
            ParameterName = "{{/output/image/param}}"
            DataType = "{{aws:ec2:image}}"
        }
    )
}

New-EC2IBDistributionConfiguration -Name {{ssm-parameter-output-ami}} `
    -Description "{{Updates an SSM parameter with the output AMI ID for the distribution.}}" `
    -Distribution $distribution
```

**Share with an OU and update a launch template**  
This example assumes that you run the build in `us-west-2`. It copies the AMI to `eu-west-1` and shares the AMI with an organizational unit in both Regions. It also creates a new version of an Amazon EC2 launch template in `us-west-2` that references the new AMI ID.

The following example creates this distribution configuration:

```ps
Import-Module AWS.Tools.Imagebuilder
$usWest2 = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "us-west-2"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "AppImage {{ imagebuilder:buildDate }}"
        LaunchPermission = [Amazon.Imagebuilder.Model.LaunchPermissionConfiguration]@{
            OrganizationalUnitArns = @("arn:aws:organizations::111122223333:ou/o-123example/ou-1234-myorganizationalunit")
        }
    }
    LaunchTemplateConfigurations = @(
        [Amazon.Imagebuilder.Model.LaunchTemplateConfiguration]@{
            LaunchTemplateId = "lt-0ab1234c56d789012"
            SetDefaultVersion = $true
        }
    )
}

$euWest1 = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "eu-west-1"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "AppImage {{ imagebuilder:buildDate }}"
        LaunchPermission = [Amazon.Imagebuilder.Model.LaunchPermissionConfiguration]@{
            OrganizationalUnitArns = @("arn:aws:organizations::111122223333:ou/o-123example/ou-1234-myorganizationalunit")
        }
    }
}

New-EC2IBDistributionConfiguration -Name org-share-with-launch-template `
    -Description "Shares the AMI with an OU and updates a launch template." `
    -Distribution $usWest2, $euWest1
```

------

## Update an AMI distribution configuration
<a name="update-ami-distribution-config"></a>

You can change your AMI distribution configuration. However, the changes you make do not apply to any resources that Image Builder has already distributed. For example, if you have distributed an AMI to a Region that you later remove from your distribution, the AMI that was already distributed remains in that Region until you remove it manually.

To update tags for your distribution configuration resource, see the [Tag resources](tag-resources.md) section.

------
#### [ Console ]

**Tip**  
Now you can create with AI. For more information, see [Creating and updating resources with AI](ai-assisted-resource-creation.md).

Follow these steps to update an AMI distribution configuration in the AWS Management Console:

1. Open the EC2 Image Builder console at [https://console.aws.amazon.com/imagebuilder/](https://console.aws.amazon.com/imagebuilder/).

1. Choose **Distribution settings** from the navigation pane. This shows a list of the distribution configurations that are created under your account.

1. To view details or update a distribution configuration, choose the **Configuration name** link. This opens the detail view for the distribution settings.
**Note**  
You can also select the check box next to the **Configuration name**, then choose **View details**.

1. To edit distribution configuration, choose **Edit** from the upper right corner of the **Distribution details** section. Some fields are locked, such as the **Name** of the distribution configuration, and the default **Region** that is displayed as **Region 1**. For more information about the distribution configuration settings, see [Create an AMI distribution configuration](#create-ami-distribution-config).

1. Choose **Save changes** when you are done.

------
#### [ AWS CLI ]

The following example shows how to use the [update-distribution-configuration](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/update-distribution-configuration.html) command to update distribution settings for your AMI, using the AWS CLI.

**Note**  
The **update-distribution-configuration** command replaces the entire distribution configuration. The `distributions` list that you provide replaces the existing distributions—include every Region that you want to keep.  
To prevent unintended removal of existing settings, use the **get-distribution-configuration** command to retrieve the current configuration. Use the output as the basis for your update request JSON file, and modify only the fields that you want to change.

1. 

**Create a CLI input JSON file**

   Use a file-editing tool to create a JSON file with the keys shown in the following example, and values that are valid for your environment. This example uses a file named `update-ami-distribution-configuration.json`:

   ```json
   {
   	"distributionConfigurationArn": "arn:aws:imagebuilder:us-west-2:111122223333:distribution-configuration/update-ami-distribution-configuration",
   	"description": "Copies AMI to eu-west-2, and specifies accounts that can launch instances in each Region.",
   	"distributions": [
   	  {
   			"region": "us-west-2",
   			"amiDistributionConfiguration": {
   				"name": "Name {{imagebuilder:buildDate}}",
   				"description": "An example image name with parameter references",
   				"launchPermission": {
   					"userIds": [
   						"444455556666"
   					]
   				}
   			}
   		},
   		{
   			"region": "eu-west-2",
   			"amiDistributionConfiguration": {
   				"name": "My {{imagebuilder:buildVersion}} image {{imagebuilder:buildDate}}",
   				"amiTags": {
   					"KeyName": "Some value"
   				},
   				"launchPermission": {
   					"userIds": [
   						"123456789012"
   					]
   				}
   			}
   		}
   	]
   }
   ```

1. 

**Run the following command, using the file you created as input.**

   ```
   aws imagebuilder update-distribution-configuration --cli-input-json file://{{update-ami-distribution-configuration.json}}
   ```
**Note**  
You must include the `file://` notation at the beginning of the JSON file path.
The path for the JSON file should follow the appropriate convention for the base operating system where you are running the command. For example, Windows uses the backslash (\\) to refer to the directory path, while Linux and macOS use the forward slash (/).

   For more detailed information, see [update-distribution-configuration](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/update-distribution-configuration.html) in the *AWS CLI Command Reference*.

------
#### [ PowerShell ]

The following example uses the same settings as the AWS CLI example. Each top-level JSON key is a cmdlet parameter, such as `DistributionConfigurationArn`, `Description`, and `Distribution`. Build each distribution as an `Amazon.Imagebuilder.Model.Distribution` object, and build the `amiTags` map as a `Dictionary[string,string]`.

**Note**  
The [Update-EC2IBDistributionConfiguration](https://docs.aws.amazon.com/powershell/latest/reference/items/Update-EC2IBDistributionConfiguration.html) cmdlet replaces the entire distribution configuration. The distributions that you provide with the `Distribution` parameter replace the existing distributions—include every Region that you want to keep.  
To prevent unintended removal of existing settings, run the [Get-EC2IBDistributionConfiguration](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2IBDistributionConfiguration.html) cmdlet to retrieve the current configuration. Use the returned values as the basis for the parameters that you pass to the `Update-EC2IBDistributionConfiguration` cmdlet.

The following example shows how to use the `Update-EC2IBDistributionConfiguration` cmdlet to update distribution settings for your AMI:

```ps
Import-Module AWS.Tools.Imagebuilder
$usWest2 = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "us-west-2"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "Name {{imagebuilder:buildDate}}"
        Description = "An example image name with parameter references"
        LaunchPermission = [Amazon.Imagebuilder.Model.LaunchPermissionConfiguration]@{
            UserIds = @("444455556666")
        }
    }
}

$euWest2Tags = [System.Collections.Generic.Dictionary[string,string]]::new()
$euWest2Tags["KeyName"] = "Some value"
$euWest2 = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "eu-west-2"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "My {{imagebuilder:buildVersion}} image {{imagebuilder:buildDate}}"
        AmiTags = $euWest2Tags
        LaunchPermission = [Amazon.Imagebuilder.Model.LaunchPermissionConfiguration]@{
            UserIds = @("123456789012")
        }
    }
}

Update-EC2IBDistributionConfiguration -DistributionConfigurationArn arn:aws:imagebuilder:us-west-2:111122223333:distribution-configuration/update-ami-distribution-configuration `
    -Description "Copies AMI to eu-west-2, and specifies accounts that can launch instances in each Region." `
    -Distribution $usWest2, $euWest2
```

------

## Example: Enable EC2 Fast Launch with a launch template for output AMIs
<a name="create-ami-dist-win-fast-launch"></a>

The following examples use a launch template to configure EC2 Fast Launch in the distribution settings for your AMI.

To configure EC2 Fast Launch settings without a launch template, ensure that you've met all of the [EC2 Fast Launch prerequisites](#ami-distribution-prereqs-fast-launch) before you create your distribution configuration.

**Note**  
In the EC2 Fast Launch launch template settings, you can specify the launch template by name instead of by ID, but you can't specify both the name and ID.

In both examples, `maxParallelLaunches` caps how many instances EC2 Fast Launch launches at the same time to build the pre-provisioned snapshots. In Tools for PowerShell, this parameter is `MaxParallelLaunches`. `targetResourceCount` (`TargetResourceCount`) is the number of snapshots to keep on hand. In these examples, `maxParallelLaunches` is greater than `targetResourceCount`, so Amazon EC2 launches instances for all of the target resources at the same time. If `targetResourceCount` is higher than `maxParallelLaunches`, Amazon EC2 first launches `maxParallelLaunches` instances, and then launches more as those instances finish. `maxParallelLaunches` must be 6 or greater.

------
#### [ AWS CLI ]

The following example shows how to use the [create-distribution-configuration](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/create-distribution-configuration.html) command to configure EC2 Fast Launch with a launch template.

1. 

**Create a CLI input JSON file**

   Use a file editing tool to create a JSON file with keys as shown in the following example, plus values that are valid for your environment.

   This file is named `ami-dist-config-win-fast-launch.json` in the command example shown in the next step.

   The following example JSON file defines these distribution settings:

   ```json
   {
   "name": "win-fast-launch-distribution",
   "description": "An example of Windows AMI EC2 Fast Launch settings in the distribution configuration.",
   "distributions": [
   	{
   		"region": "us-west-2",
   		"amiDistributionConfiguration": {
   			"name": "Name {{imagebuilder:buildDate}}",
   			"description": "Includes Windows AMI EC2 Fast Launch settings.",
   			"amiTags": {
   				"KeyName": "Some Value"
   			}
   		},
   		"fastLaunchConfigurations": [{
   			"enabled": true,
   			"snapshotConfiguration": {
   				"targetResourceCount": 5
   			},
   			"maxParallelLaunches": 6,
   			"launchTemplate": {
   				"launchTemplateId": "lt-0ab1234c56d789012",
   				"launchTemplateVersion": "1"
   			 }
   		}],
   		"launchTemplateConfigurations": [{
   				   "launchTemplateId": "lt-0ab1234c56d789012",
   				   "setDefaultVersion": true
   		  }]
   	}]
   }
   ```

1. 

**Run the following command, using the file you created as input.**

   ```
   aws imagebuilder create-distribution-configuration --cli-input-json file://{{ami-dist-config-win-fast-launch.json}}
   ```
**Note**  
You must include the `file://` notation at the beginning of the JSON file path.
The path for the JSON file should follow the appropriate convention for the base operating system where you are running the command. For example, Windows uses the backslash (\\) to refer to the directory path, while Linux and macOS use the forward slash (/).

   For more detailed information, see [create-distribution-configuration](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/create-distribution-configuration.html) in the *AWS CLI Command Reference*.

------
#### [ PowerShell ]

The following example uses the same settings as the AWS CLI example. Each top-level JSON key is a cmdlet parameter, and each nested JSON object is an object of its own type in the `Amazon.Imagebuilder.Model` namespace. Build the `amiTags` map as a `Dictionary[string,string]`.

The following example shows how to use the [New-EC2IBDistributionConfiguration](https://docs.aws.amazon.com/powershell/latest/reference/items/New-EC2IBDistributionConfiguration.html) cmdlet to create distribution settings that have EC2 Fast Launch configured with a launch template:

```ps
Import-Module AWS.Tools.Imagebuilder
$amiTags = [System.Collections.Generic.Dictionary[string,string]]::new()
$amiTags["KeyName"] = "Some Value"
$distribution = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "us-west-2"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Name = "Name {{imagebuilder:buildDate}}"
        Description = "Includes Windows AMI EC2 Fast Launch settings."
        AmiTags = $amiTags
    }
    FastLaunchConfigurations = @(
        [Amazon.Imagebuilder.Model.FastLaunchConfiguration]@{
            Enabled = $true
            SnapshotConfiguration = [Amazon.Imagebuilder.Model.FastLaunchSnapshotConfiguration]@{
                TargetResourceCount = 5
            }
            MaxParallelLaunches = 6
            LaunchTemplate = [Amazon.Imagebuilder.Model.FastLaunchLaunchTemplateSpecification]@{
                LaunchTemplateId = "lt-0ab1234c56d789012"
                LaunchTemplateVersion = "1"
            }
        }
    )
    LaunchTemplateConfigurations = @(
        [Amazon.Imagebuilder.Model.LaunchTemplateConfiguration]@{
            LaunchTemplateId = "lt-0ab1234c56d789012"
            SetDefaultVersion = $true
        }
    )
}

New-EC2IBDistributionConfiguration -Name win-fast-launch-distribution `
    -Description "An example of Windows AMI EC2 Fast Launch settings in the distribution configuration." `
    -Distribution $distribution
```

------

## Example: Create distribution settings for output VM disks
<a name="cli-create-vm-dist-config"></a>

The following examples show how to create distribution settings that export VM image disks to Amazon S3 with every image build. You can use the AWS CLI or AWS Tools for PowerShell.

------
#### [ AWS CLI ]

The following example shows how to use the **create-distribution-configuration** command to create distribution settings that will export VM image disks to Amazon S3 with every image build.

1. 

**Create a CLI input JSON file**

   You can streamline the **create-distribution-configuration** command that you use in the AWS CLI. To do this, create a JSON file that contains all of the export configuration that you want to pass into the command.
**Note**  
The naming convention for the data values in the JSON file follows the pattern that is specified for the Image Builder API operation request parameters. To review the API operation request parameters, see the [CreateDistributionConfiguration](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_CreateDistributionConfiguration.html) command in the *EC2 Image Builder API Reference*.  
To provide the data values as command line parameters, refer to the parameter names specified in the *AWS CLI Command Reference*. to the **create-distribution-configuration** command as options.

   Here is a summary of the parameters that we specify in the `s3ExportConfiguration` JSON object for this example:
   + **roleName** (string, required) – The name of the role that grants VM Import/Export permission to export images to your S3 bucket.
   + **diskImageFormat** (string, required) – Export the updated disk image to one of the following supported formats:
     + **Virtual Hard Disk (VHD)** – Compatible with Citrix Xen and Microsoft Hyper-V virtualization products.
     + **Stream-optimized ESX Virtual Machine Disk (VMDK)** – Compatible with VMware ESX and VMware vSphere versions 4, 5, and 6.
     + **Raw** – Raw format.
   + **s3Bucket** (string, required) – The S3 bucket in which to store the output disk images for your VM.

   Save the following JSON as `export-vm-disks.json`, and use the file name in the **create-distribution-configuration** command:

   ```json
   {
   	"name": "example-distribution-configuration-with-vm-export",
   	"description": "example",
   	"distributions": [
   		{
   			"region": "us-west-2",
   			"amiDistributionConfiguration": {
   				"description": "example-with-vm-export"
   
   			},
   			"s3ExportConfiguration": {
   				"roleName": "vmimport",
   				"diskImageFormat": "RAW",
   				"s3Bucket": "amzn-s3-demo-vm-bucket-export"
   			}
   		}],
   	"clientToken": "abc123def4567ab"
   }
   ```

1. 

**Run the following command, using the file you created as input.**

   ```
   aws imagebuilder create-distribution-configuration --cli-input-json file://{{export-vm-disks.json}}
   ```
**Note**  
You must include the `file://` notation at the beginning of the JSON file path.
The path for the JSON file should follow the appropriate convention for the base operating system where you are running the command. For example, Windows uses the backslash (\\) to refer to the directory path, while Linux and macOS use the forward slash (/).

   For more detailed information, see [create-distribution-configuration](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/create-distribution-configuration.html) in the *AWS CLI Command Reference*.

------
#### [ PowerShell ]

The following example uses the same settings as the AWS CLI example. Each top-level JSON key is a cmdlet parameter, such as `Name`, `Description`, `Distribution`, and `ClientToken`. The `S3ExportConfiguration` object takes the same `RoleName`, `DiskImageFormat`, and `S3Bucket` settings that the AWS CLI example describes.

The following example shows how to use the [New-EC2IBDistributionConfiguration](https://docs.aws.amazon.com/powershell/latest/reference/items/New-EC2IBDistributionConfiguration.html) cmdlet to create distribution settings that export VM image disks to Amazon S3:

```ps
Import-Module AWS.Tools.Imagebuilder
$distribution = [Amazon.Imagebuilder.Model.Distribution]@{
    Region = "us-west-2"
    AmiDistributionConfiguration = [Amazon.Imagebuilder.Model.AmiDistributionConfiguration]@{
        Description = "example-with-vm-export"
    }
    S3ExportConfiguration = [Amazon.Imagebuilder.Model.S3ExportConfiguration]@{
        RoleName = "vmimport"
        DiskImageFormat = "RAW"
        S3Bucket = "amzn-s3-demo-vm-bucket-export"
    }
}

New-EC2IBDistributionConfiguration -Name example-distribution-configuration-with-vm-export `
    -Description "example" `
    -Distribution $distribution `
    -ClientToken abc123def4567ab
```

------