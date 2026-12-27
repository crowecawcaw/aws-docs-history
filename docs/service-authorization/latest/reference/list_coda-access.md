

# Actions, resources, and condition keys for AWS IAM CODA Access

AWS IAM CODA Access (service prefix: `coda-access`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/coda/latest/userguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/coda/latest/APIReference/Welcome.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/coda-access/coda-access.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS IAM CODA Access](#list_coda-access-operations)
+ [Actions defined by AWS IAM CODA Access](#list_coda-access-actions-as-permissions)
+ [Resource types defined by AWS IAM CODA Access](#list_coda-access-resources-for-iam-policies)
+ [Condition keys for AWS IAM CODA Access](#list_coda-access-policy-keys)

## API operations defined by AWS IAM CODA Access
<a name="list_coda-access-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_coda-access-actions-as-permissions).




- **   IssueGrantContext  **
  - **IAM action:**  [coda-access:IssueGrantContext](#list_coda-access-action-IssueGrantContext) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS IAM CODA Access
<a name="list_coda-access-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [IssueGrantContext](https://docs.aws.amazon.com/coda/latest/APIReference/API_access_IssueGrantContext.html)  **
  - **Description:** Grants permission to issue a grant context for the role of a capability grant through an access group
  - **Resource types (\*required):** [capability-grant\*](#list_coda-access-resource-capability-grant)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-access-aws_ResourceTag___TagKey_)<br />[coda:CapabilityArn](#list_coda-access-coda_CapabilityArn)<br />[coda:DelegationArn](#list_coda-access-coda_DelegationArn)<br />[coda:GrantType](#list_coda-access-coda_GrantType)<br />[coda:LinkedAccountId](#list_coda-access-coda_LinkedAccountId)
  - **Access level:** Write



## Resource types defined by AWS IAM CODA Access
<a name="list_coda-access-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [capability-grant](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | arn:${Partition}:coda::${Account}:capability-grant/${CapabilityGrantId} | [aws:ResourceTag/${TagKey}](#list_coda-access-aws_ResourceTag___TagKey_)<br />[coda:CapabilityArn](#list_coda-access-coda_CapabilityArn)<br />[coda:DelegationArn](#list_coda-access-coda_DelegationArn)<br />[coda:GrantType](#list_coda-access-coda_GrantType)<br />[coda:LinkedAccountId](#list_coda-access-coda_LinkedAccountId) | 

## Condition keys for AWS IAM CODA Access
<a name="list_coda-access-policy-keys"></a>

AWS IAM CODA Access defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [coda:CapabilityArn](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | Filters access by the ARN of the capability that the capability grant names | ARN | 
|   [coda:DelegationArn](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | Filters access by the ARN of the delegation that the capability grant belongs to | ARN | 
|   [coda:GrantType](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | Filters access by the type of the capability grant | String | 
|   [coda:LinkedAccountId](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | Filters access by the ID of the customer account that the capability grant is deployed into | String | 