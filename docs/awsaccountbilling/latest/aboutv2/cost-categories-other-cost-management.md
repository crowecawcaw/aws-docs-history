

# Using cost categories with other cost management and optimization services

You can use AWS Cost Categories to associate cost categories with specific resources. This allows you to use cost categories as a grouping mechanism in other cost management and optimization products. When you associate resources with a cost category, you create a bidirectional relationship. The associated resource uses the cost category as a grouping mechanism. When you update the cost category rules, the associated resources and the corresponding cost management and optimization services reflect your changes.

## Setting up resource associations
<a name="cost-categories-other-cost-management-setup"></a>

You configure resource associations in the console of the supporting cost management and optimization product. You can associate resources only if that product supports the dimensions that the cost categories rules use.

The following table shows the rules that each feature supports. If a cost category uses other rules, it doesn't appear in that feature's list of cost categories, and the console shows no error.


| Feature | Supported rules | 
| --- | --- | 
| Billing view (custom billing views). See [Creating custom billing views](https://docs.aws.amazon.com/cost-management/latest/userguide/create-custom-billing-views.html) in the AWS Cost Management User Guide. | Conditions on the Account (account ID or account name) and Tag key dimensions. You can combine conditions with And, Or, and Not.<br />Inherited value rules that use account name or a tag key. | 
| Commitment and Incentive Benefits Group Sharing (group sharing for Reserved Instances, AWS Savings Plans, and credits). See [Setting up group sharing](ri-turn-off.md#ri-select-sharing-mode), [Cost Category requirements for sharing](ri-turn-off.md#sharing-cost-category-requirements), and [Group sharing for credits](useconsolidatedbilling-credits.md#credit-group-sharing-overview). | Each rule has one Account condition with the **Is** operator that lists all of the group's accounts. Rules can't use And, Or, or Not.<br />Each account can be in only one rule. The management account can't be in any rule.<br />If you set a default value, it can't be the same as a rule value. | 
| Commitment and Incentive Benefits Level Sharing (level sharing for Reserved Instances, Savings Plans, and credits). See [Level sharing for individual Reserved Instances and Savings Plans](ri-turn-off.md#level-sharing) and [Set, edit, or remove a credit-level sharing preference](credit-level-sharing-preferences.md). | Each rule has one Account condition with the **Is** operator. Rules can't use And, Or, or Not.<br />You can use each value in only one rule.<br />If you set a default value, it can't be the same as a rule value. | 

## Managing resource associated cost categories
<a name="cost-categories-other-cost-management-manage"></a>

Managing resource-associated cost categories works similarly as managing regular cost categories. However, some functionalities can be limited due to the lack of support by the associated resources.

## Creating and editing associated cost categories
<a name="cost-categories-other-cost-management-create"></a>

Create or edit associated cost categories by creating cost category rules using supported dimensions.

## Viewing associated cost categories
<a name="cost-categories-other-cost-management-view"></a>

You can view all of the resources associated to your cost category. You have visibility into where and how cost categories are utilized as a grouping mechanism across services in the Billing and Cost Management console.

<a name="view-cost-categories-associated"></a>

**To view your cost category associated resources**

1. Sign in to the AWS Management Console and open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Cost categories**.

1. In the table, choose the **Associated features** tab.

## Deleting associated cost categories
<a name="cost-categories-other-cost-management-delete"></a>

You can't delete cost categories with associated resources directly. The association must be removed before you can delete the cost category.