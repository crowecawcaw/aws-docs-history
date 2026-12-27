

# Adding a custom file system to a domain

When you create a domain through custom setup, Amazon SageMaker AI adds a default Amazon Elastic File System (Amazon EFS) volume to the domain. SageMaker AI creates this volume for you. You also have the option to add a custom Amazon EFS or a custom Amazon FSx for Lustre file system that you've created. After you add it, your file system is available to users who belong to your domain. Your users can access the file system when they use Amazon SageMaker Studio. They can attach the file system to spaces that they create for the following supported applications: 
+ JupyterLab
+ Code Editor

After running a space and starting the application, your users can access any data, code, or other artifacts that your file system contains.

You can enable your users to access your file system in the following ways:
+ Through *shared spaces* – A shared space can be created by any user who belongs to your domain. Then, it can used by any user who belongs to your domain.
+ Through *private spaces* – A private space can be created by any user who belongs to your domain. Then, it can be used by only that user.
+ Exclusively as an individual user – If you don't want to enable all of your users to access the file system, you can enable only a specific user to access it. If you do that, the file system is available only in private spaces that the specific user creates.

You can add a custom file system by using the Amazon SageMaker API, the AWS SDKs, or the AWS CLI. You can't add a custom file system by using the SageMaker AI console.

## Prerequisites
<a name="domain-custom-file-system-prereqs"></a>

Before you can add a custom file system to a domain, you must meet the following requirements:
+ You have a domain in SageMaker AI. Before you can add a file system, you need the domain ID. You can look up the ID by using the SageMaker AI console. You can also run the [`list-domains`](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/list-domains.html) command with the AWS CLI.
+ You have an Amazon EFS or FSx for Lustre file system in your AWS account, or an Amazon S3 bucket that the execution role used by your Studio application can access.

------
#### [ For Amazon EFS ]
  + For the steps to create an Amazon EFS, see [Create your Amazon EFS file system](https://docs.aws.amazon.com/efs/latest/ug/gs-step-two-create-efs-resources.html) in the *Amazon Elastic File System User Guide*.
  + Before Studio can access your file system, it must have a mount target in each of the subnets that you associate with the domain. For more information about assigning mount targets to subnets, see [Creating and managing mount targets and security groups](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs.html) in the *Amazon Elastic File System User Guide*.
  + For each mount target, you must add the security group that Amazon SageMaker AI created in your AWS account when you created the domain. The security group name has the format `security-group-for-inbound-nfs-{{domain-id}}`. For instructions on how to obtain your domain ID, see [View domains](domain-view.md).
  + Your IAM permissions must allow you to use the `elasticfilesystem:DescribeMountTargets` action. For more information about this action, see [Actions, resources, and condition keys for Amazon Elastic File System](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonelasticfilesystem.html) in the *Service Authorization Reference*.

------
#### [ For FSx for Lustre ]
  + For the steps to create a FSx for Lustre file system, see [Getting started with Amazon FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/getting-started.html.html) in the *Amazon FSx for Lustre User Guide*. Ensure that the FSx for Lustre file system exists in:
    + The same Amazon VPC as your domain.
    + One of the subnets present in your domain.
  + Before Studio can access the FSx for Lustre file system, you must add your domain's security group to all of the elastic network interfaces (ENIs) in your FSx for Lustre file system. Without this step, the app creation fails with an error. Use the following instructions to add the domain security group to your FSx for Lustre file system ENIs. 

**Add your domain security group to FSx for Lustre file system ENIs (console)**

    1. Navigate to the [Amazon FSx console](https://console.aws.amazon.com/fsx).

    1. Choose **File systems**.

    1. Choose your FSx for Lustre file system by using the corresponding link under **File system ID**.

    1. If not selected already, choose the **Network & security** tab.

    1. Under **Subnet** choose **To see all the ENIs, see the Amazon EC2 console**. This will take you to the Amazon EC2 console and shows all of the ENIs linked to your FSx for Lustre file system.

    1. For each ENI:

       1. Choose the ENI by choosing the corresponding link under **Network interface ID**.

       1. Choose **Actions** at the top right of the summary page to expand a drop-down menu.

       1. In the drop-down menu, choose **Choose security group**.

       1. Search for your domain security group.

          The security group name has the format `security-group-for-inbound-nfs-{{domain-id}}`. For instructions on how to obtain your domain ID, see [View domains](domain-view.md). 

       1. Choose **Add security group**.

------
#### [ For your Amazon S3 locations ]

  Before you attach an Amazon S3 location, check the following requirements:
  + Make sure that the execution role used by your Studio application can list and read the selected bucket or prefix, and write or delete objects when required. For instructions on adding Amazon S3 permissions to an execution role, including an example policy, see [Add Additional Amazon S3 Permissions to a SageMaker AI Execution Role](sagemaker-roles.md#sagemaker-roles-get-execution-role-s3).
  + If your objects use server-side encryption with an AWS Key Management Service (AWS KMS) key, make sure that the execution role has the required key permissions. For instructions on using server-side encryption with AWS KMS keys, see [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html).
  + For `VpcOnly` domains, configure access to Amazon S3 through an appropriate VPC endpoint or NAT gateway. For more information about connecting Studio in a VPC to external resources, see [Connect Amazon SageMaker Studio in a VPC to External Resources](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-updated-and-internet-access.html).

**Amazon S3 charges**  
Amazon S3 storage, requests, and data transfer might incur charges. For pricing details, see [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/).

------

## Adding a custom file system to a domain with the AWS CLI
<a name="domain-custom-file-system-cli"></a>

To add a custom file system to a domain or user profile with the AWS CLI, you pass a `CustomFileSystemConfigs` definition when you use any of the following commands:
+ [`create-domain`](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/create-domain.html)
+ [`update-domain`](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/update-domain.html)
+ [`create-user-profile`](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/create-user-profile.html)
+ [`update-user-profile`](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/update-user-profile.html)

**Control access to Amazon S3 data**

**Note**  
You are responsible for configuring access permissions for your Amazon S3 data. Creating private spaces, separate S3 prefixes, or different `MountPath` values does not automatically provide per-user S3 data isolation.

To isolate private-space backup data, use a separate S3 prefix for each user profile. Make sure that you configure execution-role permissions and applicable S3 bucket policies so that each profile can access its own backup data without access to other profiles' backups.

For more information, see [Understanding domain space permissions and execution roles](https://docs.aws.amazon.com/sagemaker/latest/dg/execution-roles-and-spaces.html) and [Identity-based policy examples for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-policies-s3.html).

**Note**  
Overly permissive policies can allow other users to read private-space backup data.  
Shared spaces in a domain use the same shared-space execution role. If that role permits access, another shared space can access sensitive data stored for one shared space, even when the spaces use different S3 prefixes.

The following examples show how to add a file system to an existing domain or user profile.

**To add a file system that is accessible in shared spaces**
+ Update the default space settings for your domain. The following example adds the file system settings to the default space settings:

  ```bash
  aws sagemaker update-domain --domain-id {{domain-id}} \
  --default-space-settings file://file-system-settings.json
  ```

  This example passes the file system configuration as a JSON file, which is shown in a later example.

**To add a file system that is accessible in private spaces**
+ Update the default user settings for your domain. The following example adds the file system settings to the default user settings:

  ```bash
  aws sagemaker update-domain --domain-id {{domain-id}} \
  --default-user-settings file://file-system-settings.json
  ```

  This example passes the file system configuration as a JSON file, which is shown in a later example.

**To add a file system that is accessible only to an individual user**
+ Update the user profile for the user. The following example adds the file system settings to a user profile:

  ```bash
  aws sagemaker update-user-profile --domain-id {{domain-id}} \
  --user-profile-name {{user-profile-name}} \
  --user-settings file://file-system-settings.json
  ```

  This example passes the file system configuration as a JSON file, which is shown in the following example.

**Example file system settings file**  
The file in the preceding examples, `file-system-settings.json`, has the following settings:  

------
#### [ For your FSx for Lustre file systems ]

```json
{
    "CustomFileSystemConfigs":
    [
        {
            "FSxLustreFileSystemConfig":
            {
              "FileSystemId": "file-system-id",
              "FileSystemPath": "/"
            }
        }
    ]
}
```
This example configuration has the following keys:    
`CustomFileSystemConfigs`  
Settings for custom file systems (only Amazon EFS file systems are supported).  
`FSxLustreFileSystemConfig`  
Settings for custom FSx for Lustre file systems.  
`FileSystemId`  
The ID of your Amazon EFS file system.  
`FileSystemPath`  
The path to the file system directory that is accessible to the domain users in their spaces in Studio. Permitted users can access only this directory and below. The default path is the file system root: `/`.

------
#### [ For your Amazon EFS file systems ]

```json
{
    "CustomFileSystemConfigs":
    [
        {
            "EFSFileSystemConfig":
            {
                "FileSystemId": "{{file-system-id}}",
                "FileSystemPath": "{{/}}"
            }
        }
    ]
}
```
This example configuration has the following keys:    
`CustomFileSystemConfigs`  
Settings for custom file systems (only Amazon EFS file systems are supported).  
`EFSFileSystemConfig`  
Settings for custom Amazon EFS file systems.  
`FileSystemId`  
The ID of your Amazon EFS file system.  
`FileSystemPath`  
The path to the file system directory that is accessible to the domain users in their spaces in Studio. Permitted users can access only this directory and below. The default path is the file system root: `/`.

------
#### [ For your Amazon S3 locations ]
Save the following example as `file-system-settings.json`. It declares an S3 location that you can attach to a space. Replace the bucket name, S3 prefix, and local mount folder name placeholders with your own values.  

```json
{
    "CustomFileSystemConfigs": [
        {
            "S3FileSystemConfig": {
                "S3Uri": "{{s3://amzn-s3-demo-bucket/team-data/}}",
                "MountPath": "{{team-files}}"
            }
        }
    ]
}
```
The example uses the following fields:    
`CustomFileSystemConfigs`  
The storage locations that you make available for attaching to spaces.  
`S3FileSystemConfig`  
The configuration for an S3 storage location.  
`S3Uri`  
The S3 bucket and optional prefix that you make available to spaces. A space can attach this location or a child prefix within it.  
`MountPath`  
An optional local mount folder name. In this example, the name is `team-files`. This name is separate from the S3 prefix.

------
When you assign a file system to the default space settings for a domain, you must also include the execution role in the settings:  

```
{
    "ExecutionRole": "{{execution-role-arn}}"
}
```
This example configuration has the following key:    
`ExecutionRole`  
The default execution role for the users of the domain.
If you want to apply POSIX permissions for your file system, you can also pass the following settings to the `create-domain` or `create-user-profile` commands:  

```json
{
    "CustomPosixUserConfig":
    {
        "Uid": {{UID}},
        "Gid": {{GID}}
    }
}
```
This example configuration has the following keys:    
`CustomPosixUserConfig`  
The default POSIX identities that are used for file system operations. You can use these settings to apply your existing POSIX permission structure to the user profiles that access the custom file system. At a POSIX permissions level, you can control which users can access the file system and which files or data they can access.  
You can also apply `CustomPosixUserConfig` settings when you create a user profile by using the `create-user-profile` command. The settings that you apply to a user profile override those that you apply to the associated domain.  
You can apply `CustomPosixUserConfig` settings when you use the `create-domain` and `create-user-profile` commands. However, you can't apply these settings when you do the following:  
+ Use the `update-domain` command for a domain that is already associated with any user profiles. You can apply these settings only to domains that have no user profiles.
+ Use the `update-user-profile` command. To apply these settings to profile that you've already created, delete the profile, and create a new one that has the updated settings.  
`Uid`  
The POSIX user ID. The default is 200001.  
`Gid`  
The POSIX group ID. The default is 1001.

## Attaching a custom file system to a space with the AWS CLI
<a name="space-custom-efs-cli"></a>

After you add a custom file system to a domain, the domain users can attach the file system to spaces that they create. For instance, they can attach the file system when they use Studio or the [create-space](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/create-space.html) command with the AWS CLI.

**To attach a custom file system to a space**
+ Add the file system configuration to the space settings. The following example command attaches a file system to a new space.

  ```bash
  aws sagemaker create-space \
  --space-name {{space-name}} \
  --domain-id {{domain-id}} \
  --ownership-settings "OwnerUserProfileName={{user-profile-name}}" \
  --space-sharing-settings "SharingType=Private" \
  --space-settings file://space-settings.json
  ```

  The `space-settings.json` file contains the space configuration, including its custom file system references. Use `FileSystemId` for Amazon EFS or FSx for Lustre, or `S3Uri` for Amazon S3.

------
#### [ For your FSx for Lustre file systems ]

  ```json
  {
      "AppType": "JupyterLab",
      "JupyterLabAppSettings":
      {
          "DefaultResourceSpec":
          {
            "InstanceType": "instance-type"
          }
      },
      "CustomFileSystems":
      [
          {
              "FSxLustreFileSystem":
              {
                "FileSystemId": "file-system-id"
              }
          }
      ]
  }
  ```

------
#### [ For your Amazon EFS file systems ]

  ```json
  {
      "AppType": "JupyterLab",
      "JupyterLabAppSettings":
      {
          "DefaultResourceSpec":
          {
              "InstanceType": "{{instance-type}}"
          }
      },
      "CustomFileSystems":
      [
          {
              "EFSFileSystem":
              {
                  "FileSystemId": "{{file-system-id}}"
              }
          }
      ]
  }
  ```

------
#### [ For your Amazon S3 locations ]

  Save the following example as `space-settings.json`. It attaches an S3 location to a JupyterLab space. Replace the example S3 URI with the URI from your `S3FileSystemConfig` declaration or a child prefix within that location.

  ```json
  {
      "AppType": "JupyterLab",
      "CustomFileSystems": [
          {
              "S3FileSystem": {
                  "S3Uri": "{{s3://amzn-s3-demo-bucket/team-data/}}"
              }
          }
      ]
  }
  ```

  If your declaration specifies `s3://amzn-s3-demo-bucket/team-data/`, you can also attach a child prefix, such as `s3://amzn-s3-demo-bucket/team-data/project-a/`. Save the following example as `space-settings.json`, replacing the bucket name and child prefix placeholders with your own values:

  ```json
  {
      "AppType": "JupyterLab",
      "CustomFileSystems": [
          {
              "S3FileSystem": {
                  "S3Uri": "{{s3://amzn-s3-demo-bucket/team-data/project-a/}}"
              }
          }
      ]
  }
  ```

  The examples use the following fields:

`AppType`  
The application type for the space. This example uses JupyterLab.

`CustomFileSystems`  
The declared storage locations to attach to the space.

`S3FileSystem`  
A reference to a declared S3 storage location.

`S3Uri`  
The S3 bucket and optional prefix to attach. Specify a declared location or a child prefix within that location.

------

  For Amazon EFS and Amazon FSx for Lustre, SageMaker AI creates a symbolic link at `/home/sagemaker-user/custom-file-systems/{{file-system-type}}/{{file-system-id}}`. To access the custom file system, open the symbolic link from your home directory, `/home/sagemaker-user`.

  For Amazon S3, after you attach the location to a space and start JupyterLab, the location appears in the file browser as a folder with the name specified by `MountPath` in the `S3FileSystemConfig` declaration. For example, if `MountPath` is `team-files`, you see a folder named `team-files`.