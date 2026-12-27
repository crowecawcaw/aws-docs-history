

# Actions, resources, and condition keys for Amazon S3 Files Endpoint

Amazon S3 Files Endpoint (service prefix: `s3files-endpoint`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Operations_Amazon_S3_Files.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/s3files-endpoint/s3files-endpoint.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by Amazon S3 Files Endpoint](#list_s3files-endpoint-actions-as-permissions)
+ [Permission-only actions for Amazon S3 Files Endpoint](#list_s3files-endpoint-permission-only-actions)
+ [Resource types defined by Amazon S3 Files Endpoint](#list_s3files-endpoint-resources-for-iam-policies)
+ [Condition keys for Amazon S3 Files Endpoint](#list_s3files-endpoint-policy-keys)

## Actions defined by Amazon S3 Files Endpoint
<a name="list_s3files-endpoint-actions-as-permissions"></a>

Amazon S3 Files Endpoint has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for Amazon S3 Files Endpoint
<a name="list_s3files-endpoint-permission-only-actions"></a>

The following actions are defined by Amazon S3 Files Endpoint but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.




- **   [ClientMount](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-security-iam.html)  **
  - **Description:** Grants permission to allow an NFS client read-access to a file system using an endpoint
  - **Resource types (\*required):** [file-system\*](#list_s3files-endpoint-resource-file-system)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_s3files-endpoint-aws_ResourceTag___TagKey_)<br />[s3files:AccessedViaMountTarget](#list_s3files-endpoint-s3files_AccessedViaMountTarget)<br />[s3files:AccessedViaRegionalEndpoint](#list_s3files-endpoint-s3files_AccessedViaRegionalEndpoint)<br />[s3files:AccessPointArn](#list_s3files-endpoint-s3files_AccessPointArn)
  - **Access level:** Read

- **   [ClientRootAccess](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-security-iam.html)  **
  - **Description:** Grants permission to allow an NFS client root-access to a file system using an endpoint
  - **Resource types (\*required):** [file-system\*](#list_s3files-endpoint-resource-file-system)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_s3files-endpoint-aws_ResourceTag___TagKey_)<br />[s3files:AccessedViaMountTarget](#list_s3files-endpoint-s3files_AccessedViaMountTarget)<br />[s3files:AccessedViaRegionalEndpoint](#list_s3files-endpoint-s3files_AccessedViaRegionalEndpoint)<br />[s3files:AccessPointArn](#list_s3files-endpoint-s3files_AccessPointArn)
  - **Access level:** Write

- **   [ClientWrite](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-security-iam.html)  **
  - **Description:** Grants permission to allow an NFS client write-access to a file system using an endpoint
  - **Resource types (\*required):** [file-system\*](#list_s3files-endpoint-resource-file-system)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_s3files-endpoint-aws_ResourceTag___TagKey_)<br />[s3files:AccessedViaMountTarget](#list_s3files-endpoint-s3files_AccessedViaMountTarget)<br />[s3files:AccessedViaRegionalEndpoint](#list_s3files-endpoint-s3files_AccessedViaRegionalEndpoint)<br />[s3files:AccessPointArn](#list_s3files-endpoint-s3files_AccessPointArn)
  - **Access level:** Write



## Resource types defined by Amazon S3 Files Endpoint
<a name="list_s3files-endpoint-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [access-point](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-access-points-creating.html)  | arn:${Partition}:s3files:${Region}:${Account}:file-system/${FileSystemId}/access-point/${AccessPointId} | [aws:ResourceTag/${TagKey}](#list_s3files-endpoint-aws_ResourceTag___TagKey_) | 
|  [file-system](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-file-systems-creating.html)  | arn:${Partition}:s3files:${Region}:${Account}:file-system/${FileSystemId} | [aws:ResourceTag/${TagKey}](#list_s3files-endpoint-aws_ResourceTag___TagKey_) | 

## Condition keys for Amazon S3 Files Endpoint
<a name="list_s3files-endpoint-policy-keys"></a>

Amazon S3 Files Endpoint defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [s3files:AccessPointArn](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-security-iam.html#s3-files-security-iam-condition-keys)  | Filters access by the ARN of the access point used to mount the file system | ARN | 
|   [s3files:AccessedViaMountTarget](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-security-iam.html#s3-files-security-iam-condition-keys)  | Filters access by whether the file system is accessed via mount targets | Bool | 
|   [s3files:AccessedViaRegionalEndpoint](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files-security-iam.html#s3-files-security-iam-condition-keys)  | Filters access by whether the file system is accessed via an endpoint | Bool | 