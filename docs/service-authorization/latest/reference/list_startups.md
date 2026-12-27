

# Actions, resources, and condition keys for AWS Startups

AWS Startups (service prefix: `startups`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/startupadvisor/latest/userguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/startupadvisor/latest/userguide/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/startupadvisor/latest/userguide/security-iam-service-with-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/startups/startups.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Startups](#list_startups-operations)
+ [Actions defined by AWS Startups](#list_startups-actions-as-permissions)
+ [Resource types defined by AWS Startups](#list_startups-resources-for-iam-policies)
+ [Condition keys for AWS Startups](#list_startups-policy-keys)

## API operations defined by AWS Startups
<a name="list_startups-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_startups-actions-as-permissions).




- **   GetSpendSummary  **
  - **IAM action:**  [startups:GetSpendSummary](#list_startups-action-GetSpendSummary) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read



## Actions defined by AWS Startups
<a name="list_startups-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [GetBenefitRedemption](https://docs.aws.amazon.com/startupadvisor/latest/userguide/#)  **
  - **Description:** Grants permission to read a benefit redemption request
  - **Resource types (\*required):** [benefit-redemption\*](#list_startups-resource-benefit-redemption)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetSpendSummary](https://docs.aws.amazon.com/startupadvisor/latest/userguide/#)  **
  - **Description:** Grants permission to summarize billing, cost, and cost forecast information for which you have permissions
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListBenefitRedemptions](https://docs.aws.amazon.com/startupadvisor/latest/userguide/#)  **
  - **Description:** Grants permission to list benefit redemption requests
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [StartBenefitRedemption](https://docs.aws.amazon.com/startupadvisor/latest/userguide/#)  **
  - **Description:** Grants permission to request a startup-exclusive benefit
  - **Resource types (\*required):** [benefit-redemption\*](#list_startups-resource-benefit-redemption)
  - **Condition keys:**  
  - **Access level:** Write



## Resource types defined by AWS Startups
<a name="list_startups-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [benefit-redemption](https://docs.aws.amazon.com/startupadvisor/latest/userguide/getting-started.html)  | arn:${Partition}:startups:${Region}:${Account}:benefit-redemption/${BenefitRedemptionId} |   | 

## Condition keys for AWS Startups
<a name="list_startups-policy-keys"></a>

AWS Startups has no service-specific condition keys that can be used in the `Condition` element of policy statements.