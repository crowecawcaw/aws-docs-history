

# Actions, resources, and condition keys for AWS Glue Data Catalog

AWS Glue Data Catalog (service prefix: `aws-catalog`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/glue/latest/dg/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/glue/latest/dg/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/aws-catalog/aws-catalog.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Glue Data Catalog](#list_aws-catalog-actions-as-permissions)
+ [Resource types defined by AWS Glue Data Catalog](#list_aws-catalog-resources-for-iam-policies)
+ [Condition keys for AWS Glue Data Catalog](#list_aws-catalog-policy-keys)

## Actions defined by AWS Glue Data Catalog
<a name="list_aws-catalog-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [GetCatalogDiscovery](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-catalog-aws-glue-api-semantics.html#aws-glue-api-catalog-aws-glue-api-semantics-GetCatalogDiscovery)  | Grants permission to retrieve the catalog discovery settings |  |   | Read | 
|   [PutCatalogDiscovery](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-catalog-aws-glue-api-semantics.html#aws-glue-api-catalog-aws-glue-api-semantics-PutCatalogDiscovery)  | Grants permission to update the catalog discovery settings |  |   | Write | 

## Resource types defined by AWS Glue Data Catalog
<a name="list_aws-catalog-resources-for-iam-policies"></a>

AWS Glue Data Catalog does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Glue Data Catalog
<a name="list_aws-catalog-policy-keys"></a>

AWS Glue Data Catalog has no service-specific condition keys that can be used in the `Condition` element of policy statements.