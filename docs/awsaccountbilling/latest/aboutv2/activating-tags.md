

# Activating user-defined cost allocation tags

For tags to appear on your billing reports, you must activate them. Your user-defined cost allocation tags represent the tag key, which you activate in the Billing and Cost Management console. Once you activate or deactivate the tag key, it will affect all tag values that share the same tag key. A tag key can have multiple tag values. You can also use the `UpdateCostAllocationTagsStatus` API operation to activate your tags in bulk. For more information, see the [AWS Billing and Cost Management API Reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_UpdateCostAllocationTagsStatus.html). 

**To activate your tag keys**

1. Sign in to the AWS Management Console and open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Cost allocation tags**.

1. Select the tag keys that you want to activate.

1. Choose **Activate**.

After you create and apply user-defined tags to your resources, it can take up to 24 hours for the tag keys to appear on your cost allocation tags page for activation. After you activate a tag key, its status changes immediately. AWS Cost Explorer, Data Exports, and the AWS Cost and Usage Report show the change after their next data refresh, which can take up to 24 hours.

For an example of how tag keys appear in your billing report with cost allocation tags, see [Viewing a cost allocation report](configurecostallocreport.md#allocation-viewing).

## Activating tags with the API
<a name="activating-tags-api"></a>

You can use the `UpdateCostAllocationTagsStatus` API operation to activate or deactivate up to 20 tag keys in one request. Use each tag key exactly as the `ListCostAllocationTags` operation returns it. Tag keys are case sensitive, so `CostCenter` and `costcenter` are separate tag keys.

To use the cost allocation tag API operations, you must use the management account of an organization or a standalone account. If you call them from a member account, you get an `AccessDeniedException`.

Account tags, user attributes, and IAM principal tags have a prefix in their tag key. The console doesn't show the prefix, but the API needs it. The following table shows the tag key format for each tag type.


| Tag type | Tag key format | 
| --- | --- | 
| Resource tag | department | 
| Account tag | accountTag/department | 
| User attribute | userAttribute/department | 
| IAM principal tag | iamPrincipal/department | 

For the user attributes that you can use, see [Using user attributes for cost allocation](user-attributes-cost-allocation.md).

Tag keys of different types are separate tag keys, even when they have the same name. Activate each one separately.

## About the `awsApplication` tag
<a name="about-the-aws-application-tag"></a>

The `awsApplication` tag will be automatically added to all resources that are associated with applications that are set up in AWS Service Catalog AppRegistry. This tag is automatically activated for you as a cost allocation tag. Use this tag to analyze the costs trends for your application and its resources. 

You can deactivate the `awsApplication` tag, but this will affect the cost reporting for the application. If you deactivate the tag, it won’t be automatically activated again. To manually activate the tag, use the Billing console or the [UpdateCostAllocationTagsStatus](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_UpdateCostAllocationTagsStatus.html) API operation.

The `awsApplication` tag doesn’t count towards your cost allocation tag quota. For more information about quotas and restrictions for cost allocation tags, see [Quotas and restrictions](billing-limits.md). For more information about AppRegistry, see the [AWS Service Catalog AppRegistry Administrator Guide](https://docs.aws.amazon.com/servicecatalog/latest/arguide/overview-appreg.html#ar-user-tags).