

# Actions, resources, and condition keys for Amazon CloudWatch Observability Access Manager

Amazon CloudWatch Observability Access Manager (service prefix: `oam`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/OAM/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/auth-and-access-control-cw.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/oam/oam.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by Amazon CloudWatch Observability Access Manager](#list_oam-operations)
+ [Actions defined by Amazon CloudWatch Observability Access Manager](#list_oam-actions-as-permissions)
+ [Resource types defined by Amazon CloudWatch Observability Access Manager](#list_oam-resources-for-iam-policies)
+ [Condition keys for Amazon CloudWatch Observability Access Manager](#list_oam-policy-keys)

## API operations defined by Amazon CloudWatch Observability Access Manager
<a name="list_oam-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_oam-actions-as-permissions).




- **   CreateLink  **
  - **IAM action:**  [oam:CreateLink](#list_oam-action-CreateLink)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [oam:TagResource](#list_oam-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [application-signals:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [applicationinsights:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [cloudwatch:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [internetmonitor:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [logs:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [xray:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write

- **   CreateSink  **
  - **IAM action:**  [oam:CreateSink](#list_oam-action-CreateSink)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [oam:TagResource](#list_oam-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteLink  **
  - **IAM action:**  [oam:DeleteLink](#list_oam-action-DeleteLink) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteSink  **
  - **IAM action:**  [oam:DeleteSink](#list_oam-action-DeleteSink) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetLink  **
  - **IAM action:**  [oam:GetLink](#list_oam-action-GetLink) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSink  **
  - **IAM action:**  [oam:GetSink](#list_oam-action-GetSink) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSinkPolicy  **
  - **IAM action:**  [oam:GetSinkPolicy](#list_oam-action-GetSinkPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListAttachedLinks  **
  - **IAM action:**  [oam:ListAttachedLinks](#list_oam-action-ListAttachedLinks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListLinks  **
  - **IAM action:**  [oam:ListLinks](#list_oam-action-ListLinks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListSinks  **
  - **IAM action:**  [oam:ListSinks](#list_oam-action-ListSinks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTagsForResource  **
  - **IAM action:**  [oam:ListTagsForResource](#list_oam-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PutSinkPolicy  **
  - **IAM action:**  [oam:PutSinkPolicy](#list_oam-action-PutSinkPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **IAM action:**  [oam:TagResource](#list_oam-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [oam:UntagResource](#list_oam-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateLink  **
  - **IAM action:**  [oam:UpdateLink](#list_oam-action-UpdateLink)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [application-signals:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [applicationinsights:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [cloudwatch:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [internetmonitor:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [logs:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [xray:Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account-Setup.html#CloudWatch-Unified-Cross-Account-Setup-permissions)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write



## Actions defined by Amazon CloudWatch Observability Access Manager
<a name="list_oam-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [CreateLink](https://docs.aws.amazon.com/OAM/latest/APIReference/API_CreateLink.html)  **
  - **Description:** Grants permission to create a link between a monitoring account and a source account for cross-account monitoring
  - **Resource types (\*required):** [Link\*](#list_oam-resource-Link) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_oam-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_oam-aws_TagKeys)<br />[oam:ResourceTypes](#list_oam-oam_ResourceTypes)
  - **Resource types (\*required):** [Sink\*](#list_oam-resource-Sink) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_oam-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_oam-aws_TagKeys)<br />[oam:ResourceTypes](#list_oam-oam_ResourceTypes)
  - **Access level:** Write

- **   [CreateSink](https://docs.aws.amazon.com/OAM/latest/APIReference/API_CreateSink.html)  **
  - **Description:** Grants permission to create a sink in an account so that it can be used as a monitoring account for cross-account monitoring
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_oam-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_oam-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteLink](https://docs.aws.amazon.com/OAM/latest/APIReference/API_DeleteLink.html)  **
  - **Description:** Grants permission to delete a link between a monitoring account and a source account for cross-account monitoring
  - **Resource types (\*required):** [Link\*](#list_oam-resource-Link)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteSink](https://docs.aws.amazon.com/OAM/latest/APIReference/API_DeleteSink.html)  **
  - **Description:** Grants permission to delete a cross-account monitoring sink in a monitoring account
  - **Resource types (\*required):** [Sink\*](#list_oam-resource-Sink)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetLink](https://docs.aws.amazon.com/OAM/latest/APIReference/API_GetLink.html)  **
  - **Description:** Grants permission to retrieve complete information about one cross-account monitoring link
  - **Resource types (\*required):** [Link\*](#list_oam-resource-Link)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSink](https://docs.aws.amazon.com/OAM/latest/APIReference/API_GetSink.html)  **
  - **Description:** Grants permission to retrieve complete information about one cross-account monitoring sink
  - **Resource types (\*required):** [Sink\*](#list_oam-resource-Sink)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSinkPolicy](https://docs.aws.amazon.com/OAM/latest/APIReference/API_GetSinkPolicy.html)  **
  - **Description:** Grants permission to retrieve information for the IAM policy for a cross-account monitoring sink
  - **Resource types (\*required):** [Sink\*](#list_oam-resource-Sink)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListAttachedLinks](https://docs.aws.amazon.com/OAM/latest/APIReference/API_ListAttachedLinks.html)  **
  - **Description:** Grants permission to retrieve a list of links that are linked for a cross-account monitoring sink
  - **Resource types (\*required):** [Sink\*](#list_oam-resource-Sink)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListLinks](https://docs.aws.amazon.com/OAM/latest/APIReference/API_ListLinks.html)  **
  - **Description:** Grants permission to retrieve the ARNs of cross-account monitoring links in this account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListSinks](https://docs.aws.amazon.com/OAM/latest/APIReference/API_ListSinks.html)  **
  - **Description:** Grants permission to retrieve the ARNs of cross-account monitoring sinks in this account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListTagsForResource](https://docs.aws.amazon.com/OAM/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list the tags for a resource
  - **Resource types (\*required):** [Link](#list_oam-resource-Link) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [Sink](#list_oam-resource-Sink) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [PutSinkPolicy](https://docs.aws.amazon.com/OAM/latest/APIReference/API_PutSinkPolicy.html)  **
  - **Description:** Grants permission to create or update the IAM policy for a cross-account monitoring sink
  - **Resource types (\*required):** [Sink\*](#list_oam-resource-Sink)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/OAM/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to tag a resource
  - **Resource types (\*required):** [Link](#list_oam-resource-Link) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_oam-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_oam-aws_TagKeys)
  - **Resource types (\*required):** [Sink](#list_oam-resource-Sink) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_oam-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_oam-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/OAM/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to untag a resource
  - **Resource types (\*required):** [Link](#list_oam-resource-Link) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_oam-aws_TagKeys)
  - **Resource types (\*required):** [Sink](#list_oam-resource-Sink) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_oam-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateLink](https://docs.aws.amazon.com/OAM/latest/APIReference/API_UpdateLink.html)  **
  - **Description:** Grants permission to update an existing link between a monitoring account and a source account
  - **Resource types (\*required):** [Link\*](#list_oam-resource-Link) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[oam:ResourceTypes](#list_oam-oam_ResourceTypes)
  - **Resource types (\*required):** [Sink\*](#list_oam-resource-Sink) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_)<br />[oam:ResourceTypes](#list_oam-oam_ResourceTypes)
  - **Access level:** Write



## Resource types defined by Amazon CloudWatch Observability Access Manager
<a name="list_oam-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [Link](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account.html)  | arn:${Partition}:oam:${Region}:${Account}:link/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_) | 
|  [Sink](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account.html)  | arn:${Partition}:oam:${Region}:${Account}:sink/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_oam-aws_ResourceTag___TagKey_) | 

## Condition keys for Amazon CloudWatch Observability Access Manager
<a name="list_oam-policy-keys"></a>

Amazon CloudWatch Observability Access Manager defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by the presence of tag key-value pairs in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by tag key-value pairs attached to the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the presence of tag keys in the request | ArrayOfString | 
|   [oam:ResourceTypes](https://docs.aws.amazon.com/IAM/latest/UserGuide/list_amazoncloudwatchobservabilityaccessmanager.html)  | Filters access by the presence of resource types in the request | ArrayOfString | 