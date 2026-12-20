

# Splitting and transferring AWS credits

By default, a credit applies first to the account that owns it, and any remaining amount is then shared with other accounts that have credit sharing turned on. For the full order, see [How AWS applies credits](useconsolidatedbilling-credits.md). When one large credit is meant for several teams, the account that owns it can use up the amount intended for the others.

You can split a credit into smaller credits and transfer them to other accounts in your organization. Each account that owns a credit gets first priority to use it. You aren't charged for splitting or transferring credits.

Split and transfer are separate actions. You can split a credit without transferring it, and you can transfer a credit without splitting it first.

**Topics**
+ [Key concepts](#credits-split-transfer-concepts)
+ [What a split credit inherits](#credits-split-inherits)
+ [How split and transferred credits apply](#credits-split-transfer-apply)
+ [Example](#credits-split-transfer-example)
+ [Viewing and tracking split and transferred credits](#credits-split-transfer-tracking)
+ [Related topics](#credits-split-transfer-related)
+ [Split a credit](credits-split-howto.md)
+ [Transfer a credit](credits-transfer-howto.md)
+ [Split and transfer permissions and quotas](credits-split-transfer-reference.md)

## Key concepts
<a name="credits-split-transfer-concepts"></a>

Split  
Divides a credit's remaining balance into new credits in the same account. Each new credit has its own credit ID, sharing preference, and consumption tracking. The original credit's remaining balance becomes $0, and the credit stays on the **Credits** page with the status **Expired**.

Transfer  
Moves a credit to another account in your organization. The receiving account becomes the owner of the credit.

Credit family  
The original credit and all the credits split from it, including credits split from split credits.

## What a split credit inherits
<a name="credits-split-inherits"></a>

Each new credit keeps the following from the original credit:

Expiration date  
Splitting doesn't change or extend the expiration date.

Applicable products  
For example, if the original credit applies only to Amazon Elastic Compute Cloud (Amazon EC2), the new credits also apply only to Amazon EC2.

Credit-level sharing preference  
After the split, you can change the sharing preference of each new credit separately.

## How split and transferred credits apply
<a name="credits-split-transfer-apply"></a>
+ Each split credit is applied as a separate credit. It applies first to the account that owns it, and any unused amount is shared according to the credit's sharing preferences.
+ When you transfer a credit, its credit-level sharing preference is removed, because the new owner might not be one of the accounts that the preference allowed. After the transfer, the management account can set a new sharing preference. For more information, see [Set, edit, or remove a credit-level sharing preference](credit-level-sharing-preferences.md).
+ If the receiving account has credit sharing turned off and doesn't have enough eligible usage, the unused amount expires on the credit's expiration date. To avoid this, keep credit sharing turned on for the account, or transfer the credit to an account with more usage.

## Example
<a name="credits-split-transfer-example"></a>

Your management account has a $1,000,000 credit.

1. You split it into a $600,000 credit and a $400,000 credit.

1. You transfer the $400,000 credit to the Media account.

1. The Media account uses its $400,000 credit first, and the management account keeps the $600,000 credit.

1. Any unused amount on either credit is shared according to that credit's sharing preferences.

## Viewing and tracking split and transferred credits
<a name="credits-split-transfer-tracking"></a>
+ The management account can view every credit in the organization. Member accounts can view only the credits they own, including credits transferred to them.
+ The credit details page doesn't show the credit family. To trace which credits came from which original credit, use the `parentCreditId` field in the Credits API, or the `SplitCredit` and `TransferCredit` events in AWS CloudTrail. For more information, see [Logging Billing and Cost Management API calls with AWS CloudTrail](logging-using-cloudtrail.md).
+ In the AWS Cost and Usage Report and in billing views, each split credit appears as its own line item, under its own credit ID, when it's applied to usage. Splitting and transferring don't create line items.
+ If you have automation, budgets, or alerts that refer to the original credit ID, update them to use the new credit IDs.

## Related topics
<a name="credits-split-transfer-related"></a>
+ [How AWS applies credits](useconsolidatedbilling-credits.md)
+ [View your credit balance and credit details](credits-view-balance.md)
+ [Set, edit, or remove a credit-level sharing preference](credit-level-sharing-preferences.md)
+ [Customizing your Billing preferences](billing-pref.md)
+ [Organizing costs using AWS Cost Categories](manage-cost-categories.md)