

# How AWS applies credits

AWS automatically applies credits to your bill to help cover costs for eligible services. You don't select which credits to apply. AWS applies credits until they are exhausted or they expire. For more information about eligible services, see [Redeem Your AWS Promotional Credit](https://aws.amazon.com/awscredits/).

For any questions about AWS credits in general or any credits that have already expired, contact Support. For more information about how to contact Support, see [Getting help with your bills and payments](billing-get-answers.md).

**Topics**
+ [Which credit AWS applies first](#selecting-credits-to-apply)
+ [Where AWS applies credits in an organization](#selecting-usage-to-apply-credits-to)
+ [When accounts join or leave an organization](#credits-for-orgs)
+ [Credit sharing](#credit-sharing)
+ [Credits and billing transfer](#credits-billing-transfer)
+ [View your credit balance and credit details](credits-view-balance.md)
+ [Turn credit sharing on or off for accounts](consolidated-billing-credit-sharing-preferences.md)
+ [Set, edit, or remove a credit-level sharing preference](credit-level-sharing-preferences.md)
+ [Credit details fields and statuses](credit-details-reference.md)
+ [Credit sharing options compared](credit-sharing-compared.md)
+ [Credit application when accounts join or leave an organization](credit-join-leave-reference.md)
+ [Splitting and transferring AWS credits](credits-split-transfer.md)

## Which credit AWS applies first
<a name="selecting-credits-to-apply"></a>

This section explains how AWS credits apply in a single or standalone AWS account. If an AWS account has more than one credit, AWS applies the available credits in the following order:

1. The credit that expires soonest

1. The credit with the fewest eligible services

1. The oldest credit

AWS applies a credit to your largest service charge first (for example, Amazon EC2 or Amazon S3). Then, the consumption continues in a descending pattern for the remainder of the service charges. If you have remaining, eligible usage after a credit is consumed, the process repeats until your credits are consumed or your usage is covered.

**Example**  
Jorge has two credits available to him:
+ Credit one is for 10 dollars. It expires first, and it can be used for either Amazon S3 or Amazon EC2.
+ Credit two is for 5 dollars. It expires later, and it can be used only for Amazon EC2.

Jorge has two AWS charges: 100 dollars for Amazon EC2 and 50 dollars for Amazon S3. AWS applies credit one first because it expires sooner than credit two. It goes to the Amazon EC2 charge, which leaves him with a 90-dollar Amazon EC2 charge and a 50-dollar Amazon S3 charge. AWS then applies credit two to the remaining 90 dollars of Amazon EC2 usage. Jorge pays 85 dollars for Amazon EC2 and 50 dollars for Amazon S3. He has now used all of his credits.

## Where AWS applies credits in an organization
<a name="selecting-usage-to-apply-credits-to"></a>

This section shows how AWS credits apply in an organization in AWS Organizations when credit sharing is turned on. AWS applies a credit in the following order:

1. To the service charges of the account that owns the credit

1. To the AWS account with the highest spend

1. Within the linked account, to the group of charges with the highest total. AWS groups the charges by specific fields.

1. Within this group, to the highest charge first

The process repeats until the credit is consumed or all customer spend is covered.

AWS applies the credit to the largest available charge across all eligible sellers of record. Because AWS tries to apply your credits before they expire, a credit that covers many services can be used on a charge for one service.

If you set group sharing or credit-level sharing preferences, this order applies only to the accounts that those preferences allow. If you transfer a credit to another account, that account owns the credit and uses it on its own usage first. For more information, see [Splitting and transferring AWS credits](credits-split-transfer.md).

## When accounts join or leave an organization
<a name="credits-for-orgs"></a>

The billing cycle begins on the first day of each month. The organization's shared credit pool consists of only credits from accounts that have been part of the organization since the first day of the month. For the rules and examples for each case, see [Credit application when accounts join or leave an organization](credit-join-leave-reference.md).

## Credit sharing
<a name="credit-sharing"></a>

You can manage credit sharing in your organization with three levels of control. For a side-by-side comparison, see [Credit sharing options compared](credit-sharing-compared.md).
+ **Credit sharing activation** — Turn credit sharing on or off for each account. Accounts must have sharing turned on to give or receive shared credits. For more information, see [Turn credit sharing on or off for accounts](consolidated-billing-credit-sharing-preferences.md).
+ **Group sharing for credits** — Use a Cost Category to define groups of accounts. Credits are shared within the owner's group first. With prioritized group sharing, credits can then be shared across the organization. With restricted group sharing, credits stay within the group.
+ **Credit-level sharing preferences** — Define which accounts can use a specific credit by using Cost Categories. For more information, see [Set, edit, or remove a credit-level sharing preference](credit-level-sharing-preferences.md).

### Group sharing for credits
<a name="credit-group-sharing-overview"></a>

Group sharing keeps credits within groups of accounts, such as business units, using the same Cost Category structure that you use for Reserved Instances and Savings Plans.

**How credits apply with group sharing**
+ The credit applies to the account that owns it.
+ Any remaining amount applies to other sharing-activated accounts in the same group, starting with the account that has the highest spend.
+ With prioritized group sharing, any remaining amount then applies to other sharing-activated accounts in the organization. With restricted group sharing, the credit isn't applied outside the group.

For the requirements, see [Credit sharing options compared](credit-sharing-compared.md). To set up group sharing for credits, see [To set up group sharing for credits](billing-pref.md#credit-group-sharing).

### When credit sharing is turned off
<a name="credit-sharing-off"></a>

You can turn off credit sharing on the **Billing preferences** page on the Billing and Cost Management console. When credit sharing is turned off for single accounts and for organizations:
+ Credits are applied to only the account that received the credits.
+ Bills are calculated using the credit sharing preference that is active on the last day of the month.
+ In an organization, only the payer account can turn credit sharing off or on. The payer account user can also select which accounts credits can be shared with.

**Note**  
When you change a sharing preference before the month closes, AWS reapplies credits for the entire month to date based on the new preference. As a result, credits can move between accounts on your estimated bill.

## Credits and billing transfer
<a name="credits-billing-transfer"></a>


| You sign in as | What you see | 
| --- | --- | 
| A bill source account | Your credits apply to the standard AWS bill sent to your bill transfer account. These credits don't appear in your pro forma billing artifacts (the **Bills** page, Cost Explorer, or AWS Cost and Usage Report) unless the bill transfer account enables credits in the pro forma domain.<br />Your **Credits** page no longer displays your credit balance. The page shows the total amount of credit redeemed as a static value until all credits are redeemed.<br />You are responsible for managing credit sharing for accounts in your AWS Organizations. The bill transfer account can't control credit sharing unless you provide it with a cross-organization role to modify these preferences. | 
| A bill transfer account | You can view credit applications for each organization that transfers bills to you. Use billing view functionality in chargeable billing views in Cost Explorer, AWS Cost and Usage Report, and the **Bills** page.<br />The **Credits** page doesn't support billing view functionality. You can only view credits redeemed in your own AWS Organizations and credits from bill source organizations when you have an IAM role in those organizations. | 