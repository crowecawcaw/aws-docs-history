

# Actions, resources, and condition keys for Amazon Elastic File System Endpoint

Amazon Elastic File System Endpoint (service prefix: `elasticfilesystem-endpoint`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/efs/latest/APIReference/Welcome.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/efs/latest/ug/security-considerations.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/elasticfilesystem-endpoint/elasticfilesystem-endpoint.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by Amazon Elastic File System Endpoint](#list_elasticfilesystem-endpoint-actions-as-permissions)
+ [Permission-only actions for Amazon Elastic File System Endpoint](#list_elasticfilesystem-endpoint-permission-only-actions)
+ [Resource types defined by Amazon Elastic File System Endpoint](#list_elasticfilesystem-endpoint-resources-for-iam-policies)
+ [Condition keys for Amazon Elastic File System Endpoint](#list_elasticfilesystem-endpoint-policy-keys)

## Actions defined by Amazon Elastic File System Endpoint
<a name="list_elasticfilesystem-endpoint-actions-as-permissions"></a>

Amazon Elastic File System Endpoint has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for Amazon Elastic File System Endpoint
<a name="list_elasticfilesystem-endpoint-permission-only-actions"></a>

The following actions are defined by Amazon Elastic File System Endpoint but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.




- **   [ClientMount](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html)  **
  - **Description:** Grants permission to allow an NFS client read-access to a file system using an endpoint
  - **Resource types (\*required):** [file-system\*](#list_elasticfilesystem-endpoint-resource-file-system)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_elasticfilesystem-endpoint-aws_ResourceTag___TagKey_)<br />[elasticfilesystem:AccessedViaMountTarget](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessedViaMountTarget)<br />[elasticfilesystem:AccessedViaRegionalEndpoint](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessedViaRegionalEndpoint)<br />[elasticfilesystem:AccessPointArn](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessPointArn)
  - **Access level:** Read

- **   [ClientRootAccess](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html)  **
  - **Description:** Grants permission to allow an NFS client root-access to a file system using an endpoint
  - **Resource types (\*required):** [file-system\*](#list_elasticfilesystem-endpoint-resource-file-system)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_elasticfilesystem-endpoint-aws_ResourceTag___TagKey_)<br />[elasticfilesystem:AccessedViaMountTarget](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessedViaMountTarget)<br />[elasticfilesystem:AccessedViaRegionalEndpoint](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessedViaRegionalEndpoint)<br />[elasticfilesystem:AccessPointArn](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessPointArn)
  - **Access level:** Write

- **   [ClientWrite](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html)  **
  - **Description:** Grants permission to allow an NFS client write-access to a file system using an endpoint
  - **Resource types (\*required):** [file-system\*](#list_elasticfilesystem-endpoint-resource-file-system)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_elasticfilesystem-endpoint-aws_ResourceTag___TagKey_)<br />[elasticfilesystem:AccessedViaMountTarget](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessedViaMountTarget)<br />[elasticfilesystem:AccessedViaRegionalEndpoint](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessedViaRegionalEndpoint)<br />[elasticfilesystem:AccessPointArn](#list_elasticfilesystem-endpoint-elasticfilesystem_AccessPointArn)
  - **Access level:** Write



## Resource types defined by Amazon Elastic File System Endpoint
<a name="list_elasticfilesystem-endpoint-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [access-point](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html)  | arn:${Partition}:elasticfilesystem:${Region}:${Account}:access-point/${AccessPointId} | [aws:ResourceTag/${TagKey}](#list_elasticfilesystem-endpoint-aws_ResourceTag___TagKey_) | 
|  [file-system](https://docs.aws.amazon.com/efs/latest/ug/creating-using-create-fs.html)  | arn:${Partition}:elasticfilesystem:${Region}:${Account}:file-system/${FileSystemId} | [aws:ResourceTag/${TagKey}](#list_elasticfilesystem-endpoint-aws_ResourceTag___TagKey_) | 

## Condition keys for Amazon Elastic File System Endpoint
<a name="list_elasticfilesystem-endpoint-policy-keys"></a>

Amazon Elastic File System Endpoint defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by a tag key and value pair of a resource | String | 
|   [elasticfilesystem:AccessPointArn](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html)  | Filters access by the ARN of the access point used to mount the file system | ARN | 
|   [elasticfilesystem:AccessedViaMountTarget](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html#efs-condition-keys-for-nfs)  | Filters access by whether the file system is accessed via mount targets | Bool | 
|   [elasticfilesystem:AccessedViaRegionalEndpoint](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html#efs-condition-keys-for-nfs)  | Filters access by whether the file system is accessed via an endpoint | Bool | 