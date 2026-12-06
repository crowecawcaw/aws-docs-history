

# Use IAM service-linked roles for Image Builder

EC2 Image Builder uses AWS Identity and Access Management (IAM) [service-linked roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html#iam-term-service-linked-role). A service-linked role is a unique type of IAM role that is linked directly to Image Builder. Service-linked roles are predefined by Image Builder and include all of the permissions that the service requires to call other AWS services on your behalf. 

A service-linked role makes setting up Image Builder more efficient, because you don’t have to add the necessary permissions manually. Image Builder defines the permissions of its service-linked roles, and unless defined otherwise, only Image Builder can assume its roles. The defined permissions include the trust policy and the permissions policy. The permissions policy cannot be attached to any other IAM entity. 

For information about other services that support service-linked roles, see [AWS services That Work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) and look for the services that have **Yes** in the **Service-Linked Role** column. Choose a **Yes** with a link to view the service-linked role documentation for that service.

## Service-linked role permissions for Image Builder
<a name="image-builder-slr-permissions"></a>

Image Builder uses the **AWSServiceRoleForImageBuilder** service-linked role to allow EC2 Image Builder to access AWS resources on your behalf. The service-linked role trusts the *imagebuilder.amazonaws.com* service to assume the role.

For builds that don't specify an execution role, Image Builder uses this role's permissions to launch build and test instances and to create images. It doesn't use the permissions of the principal that starts the build. Policies that deny that principal access to an AMI don't apply when the role launches instances from that AMI.

Service control policies (SCPs) don't apply to the role. To control the permissions that builds use, specify an execution role. For more information, see [Your responsibility for build and test instances](data-protection.md#build-instance-trust) and [Indirect permissions with service-linked roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#create-service-linked-role-permissions-transfer) in the *IAM User Guide*.

The service-linked role includes the permissions for on-demand AMI scans. Image Builder uses the service-linked role for the scan if you don't specify an execution role for the image. For more information, see [Permissions for on-demand AMI scans](integ-inspector.md#integ-inspector-ami-scan-permissions).

You don't need to manually create this service-linked role. Image Builder creates the service-linked role for you when you create your first Image Builder image. This applies whether you use the AWS Management Console, the AWS CLI, AWS Tools for PowerShell, or the AWS API.

The following actions create a new image:
+ Run the pipeline wizard in the Image Builder console to create a custom image.
+ Use one of the following API actions, or its corresponding AWS CLI command or Tools for PowerShell cmdlet:
  + The [CreateImage](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_CreateImage.html) API action ([create-image](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/create-image.html) in the AWS CLI, [New-EC2IBImage](https://docs.aws.amazon.com/powershell/latest/reference/items/New-EC2IBImage.html) in Tools for PowerShell).
  + The [ImportVmImage](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_ImportVmImage.html) API action ([import-vm-image](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/import-vm-image.html) in the AWS CLI, [Import-EC2IBVmImage](https://docs.aws.amazon.com/powershell/latest/reference/items/Import-EC2IBVmImage.html) in Tools for PowerShell).
  + The [StartImagePipelineExecution](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_StartImagePipelineExecution.html) API action ([start-image-pipeline-execution](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/start-image-pipeline-execution.html) in the AWS CLI, [Start-EC2IBImagePipelineExecution](https://docs.aws.amazon.com/powershell/latest/reference/items/Start-EC2IBImagePipelineExecution.html) in Tools for PowerShell).

**Important**  
If the service-linked role is deleted from your account, you can use the same process to create it again. When you create your first EC2 Image Builder resource, Image Builder creates the service-linked role for you again.

To see permissions for the **AWSServiceRoleForImageBuilder**, see the [AWSServiceRoleForImageBuilder policy](security-iam-awsmanpol.md#sec-iam-manpol-AWSServiceRoleForImageBuilder) page. To learn more about configuring permissions for a service-linked role, see [Service-Linked Role Permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#service-linked-role-permissions) in the *IAM User Guide*.

## Removing an Image Builder service-linked role from your account
<a name="image-builder-slr-deleting"></a>

To remove the Image Builder service-linked role from your account, use the IAM console, the AWS CLI, AWS Tools for PowerShell, or the AWS API. However, before you do this, you must ensure that there are no Image Builder resources enabled that refer to it.

**Note**  
If the Image Builder service is using the role when you try to delete the resources, the deletion might fail. If that happens, wait for a few minutes and try the operation again.

**Clean up Image Builder resources used by the `AWSServiceRoleForImageBuilder` role**

1. Verify that no pipeline builds are running before you start.

------
#### [ AWS CLI ]

   To cancel a running build, use the [cancel-image-creation](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/imagebuilder/cancel-image-creation.html) command:

   ```
   aws imagebuilder cancel-image-creation --image-build-version-arn {{arn:aws:imagebuilder:us-east-1:123456789012:image/sample-image/1.0.0/1}}
   ```

------
#### [ PowerShell ]

   To cancel a running build, use the [Stop-EC2IBImageCreation](https://docs.aws.amazon.com/powershell/latest/reference/items/Stop-EC2IBImageCreation.html) cmdlet:

   ```ps
   Stop-EC2IBImageCreation -ImageBuildVersionArn {{arn:aws:imagebuilder:us-east-1:123456789012:image/sample-image/1.0.0/1}}
   ```

------

1. Change all pipeline schedules to use a manual build process, or delete them if you won't be using them again. For more information about deleting resources, see [Delete outdated or unused Image Builder resources](delete-resources.md).

**Delete the service-linked role using IAM**  
You can use the IAM console, the AWS CLI, AWS Tools for PowerShell, or the AWS API to delete the `AWSServiceRoleForImageBuilder` role from your account. For more information, see [Deleting a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html#id_roles_manage_delete_slr) in the *IAM User Guide*.

## Supported Regions for Image Builder service-linked roles
<a name="image-builder-slr-regions"></a>

Image Builder supports using service-linked roles in all of the AWS Regions where the service is available. For the list of supported AWS Regions, see [AWS Regions and Endpoints](what-is-image-builder.md#image-builder-regions).