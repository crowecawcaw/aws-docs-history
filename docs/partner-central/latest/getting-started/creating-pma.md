

# Creating a program management account

You create a program management account in Partner Central by entering the identifier of the AWS account that you want to use; for Channel managed with Billing Transfer, you also select the channel program. Your organization must have an active registration in the program. After you add the account, Partner Central sends a channel handshake to the account, and the account becomes active when its owner accepts; see [Activating a program management account](activating-pma.md).

Each kind of program management account is created on its own page in Partner Central and has its own account requirements:
+ For Channel managed with Billing Transfer, you add a Billing Transfer program management account in Channel Management; see [Creating a Billing Transfer program management account](#creating-billing-transfer-program-management-account).
+ For the AWS Managed Services Provider Program, you add a Managed Services Provider program management account on the **Managed services relationships** page; see [Creating a Managed Services Provider program management account](#creating-managed-services-provider-program-management-account).

You can use the same AWS account as both a Billing Transfer program management account and a Managed Services Provider program management account.

## Creating a Billing Transfer program management account
<a name="creating-billing-transfer-program-management-account"></a>

To create a program management account for Channel managed with Billing Transfer, you need an AWS management account identifier and an active registration in the AWS Solution Provider, AWS Distribution, or AWS Distribution Seller program.

You can't use member accounts or standalone accounts as Billing Transfer program management accounts. Additionally, you can't use an AWS Management Account that is already onboarded as a payer account in legacy Partner Central Channel Management. First offboard the legacy payer account. Then create a program management account with the same account identifier.

Common scenarios for creating a new program management account include:
+ Expanding into a new geographic region with different billing requirements
+ Setting up a dedicated account for a specific business division
+ Separating management of different AWS Channel Programs

To create a Billing Transfer program management account, follow these steps:

**To create a Billing Transfer program management account**

1. Navigate to Channel Management with Billing Transfer in AWS Partner Central.

1. On the **Program management accounts** tab, choose **Add account**.

1. Enter the AWS management account identifier.

1. Select Channel Program type.

1. (Optional) Add descriptive name for the program management account.

1. Submit for activation.

## Creating a Managed Services Provider program management account
<a name="creating-managed-services-provider-program-management-account"></a>

A Managed Services Provider program management account is the account that you use to report managed services relationships. To create one, your organization must be an active participant in the AWS Managed Services Provider Program. The account can be the management account of your AWS organization or a member account within it, and the requirements for Billing Transfer program management accounts don't apply to it.

To create a Managed Services Provider program management account, follow these steps:

**To create a Managed Services Provider program management account**

1. In Partner Central, open the **Managed services relationships** page.

1. On the **Program management accounts** tab, choose **Add account**.

1. For **AWS account ID** (the AWS account identifier), enter the 12-digit identifier of the AWS account that you want to use to manage your customer relationships.

1. (Optional) For **Management account name**, enter a name for the program management account. If you don't enter a name, Partner Central generates one from the last four digits of the account identifier.

1. Choose **Add account**.

The account owner receives an email inviting them to confirm the account as a program management account for the AWS Managed Services Provider Program, and the account becomes active when they accept. In the AWS Partner Central Channel application programming interface, a Managed Services Provider program management account uses the program `MANAGED_SERVICES_PROVIDER` and the type `MANAGED_SERVICES`.