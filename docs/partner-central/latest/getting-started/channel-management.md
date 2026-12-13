

# Channel Management

AWS Partner Central Channel Management provides AWS Solution Providers, Distributors, and Distribution Sellers (Channel Partners) with capabilities to manage their AWS accounts participating in Channel Programs. In Channel managed with Billing Transfer, channel partners resell through [AWS Billing Transfer](https://aws.amazon.com/aws-cost-management/aws-billing-transfer) to end customers while customers retain root access to their own AWS management account.

If you're a partner in the AWS Managed Services Provider Program, you can also use AWS Partner Central Channel Management to report the customers that you manage. This guide covers Channel managed with Billing Transfer and the AWS Managed Services Provider Program in the same program management account and relationship topics. In Partner Central, you work on the **Managed services relationships** page with a Managed Services Provider program management account and managed services relationships, and you use channel contracts to obtain the customer's attestation that they receive managed services from you. Managed services relationships don't use AWS Billing Transfer and don't change how customers are billed. For more information, see [Creating a Managed Services Provider program management account](creating-pma.md#creating-managed-services-provider-program-management-account) and [Creating a Managed Services Provider relationship](creating-relationship.md#creating-managed-services-provider-relationship).

To learn more about Channel Program Management, see the [Solution Provider Program User Guide](https://partnercentral.awspartner.com/partnercentral2/s/article?category=AWS_Solution_Provider_Program&article=AWS-Solution-Provider-Program-User-Guide) or the [Distribution Program User Guide](https://partnercentral.awspartner.com/partnercentral2/s/article?category=AWS_Distribution_Program&article=AWS-Distribution-Program-User-Guide). These guides provide step-by-step setup instructions covering activation, relationship reporting, and post-setup configuration.

For more information on AWS Billing Conductor pricing, see [AWS Billing Conductor Pricing](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/pricing/).

Key capabilities include:
+ Centrally manage AWS accounts used for reselling
+ Establish, track, and manage relationships with customers and distribution sellers
+ Qualify for partner program benefits and discounts
+ Monitor billing transfer relationships across multiple accounts
+ Report managed services customers and request customer attestation through channel contracts

Prerequisites:
+ Active registration in AWS Channel Programs (Solution Provider, Distribution, or Distribution Seller), or active participation in the AWS Managed Services Provider Program
+ AWS Partner Central account with linked AWS account
+ [Necessary AWS Identity and Access Management roles provisioned in the AWS accounts used in channel management](https://docs.aws.amazon.com/partner-central/latest/APIReference/channel-access-control.html)
+ [AWS Partner Central user with mapped Partner Central Channel AWS Identity and Access Management roles](https://docs.aws.amazon.com/partner-central/latest/getting-started/channel-management-user-mapping.html)
+ Active AWS management account used to receive bills and administer channel programs (Channel managed with Billing Transfer), or an active AWS account to designate as your Managed Services Provider program management account for the AWS Managed Services Provider Program

**Important**  
AWS Partner Central channel management features require AWS Identity and Access Management roles to be configured in both the Partner Central linked AWS account and your program management account. For Channel managed with Billing Transfer, your program management account is the AWS management account used to receive bills and administer your channel programs. For the Managed Services Provider Program, it is the AWS account that you designate as your Managed Services Provider program management account. Work with your AWS Partner Central cloud admin to ensure AWS Identity and Access Management permissions are configured. Work with your alliance lead or cloud admin to map AWS Identity and Access Management roles to Partner Central users. For more information about accessing channel management, see the [application programming interface reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/channel-access-control.html).

**Topics**
+ [How AWS Partner Central channel management works](#channel-management-works)
+ [Program management accounts](program-management-accounts.md)
+ [Channel relationships](channel-relationships.md)
+ [Channel contracts](channel-contracts.md)
+ [Service periods](service-periods.md)
+ [Migrating legacy channel accounts](migrating-legacy-channel-accounts.md)
+ [Mapping AWS Identity and Access Management roles to a channel management user](channel-management-user-mapping.md)

## How AWS Partner Central channel management works
<a name="channel-management-works"></a>

The workflow for Channel managed with Billing Transfer follows a structured process to set up and manage your resale business. Here's how the components work together:

1. **Create and activate program management accounts**

   Report your AWS management accounts as program management accounts to associate them with your channel program authorization. Activate your program management accounts instantly using channel handshakes to verify consent from the AWS management account.

1. **Establish relationships with customers or distribution sellers**

   Create relationships to define how you work with each customer or downstream seller AWS management account and qualify for channel program benefits. Select appropriate support models and settings for each relationship.

1. **Set up service periods to manage billing transfer offboarding (optional)**

   Add service periods to relationships to enforce minimum notice periods or fixed commitment periods on billing transfer. Partner service periods are added to govern changes to billing transfer, and must be accepted by the customer's AWS management account.

1. **Monitor billing transfer status and relationship list**

   Track the status of billing transfers across all program management accounts and relationships from a central location.

The workflow for the AWS Managed Services Provider Program uses the same steps for accounts and relationships, with a Managed Services Provider program management account and managed services relationships, and adds a channel contract. You create a Managed Services Provider program management account, add a managed services relationship for each customer that you manage, and the customer accepts a channel contract to attest that you provide managed services to them. Billing transfer and service periods don't apply to managed services relationships. For more information, see [Creating a Managed Services Provider program management account](creating-pma.md#creating-managed-services-provider-program-management-account), [Creating a Managed Services Provider relationship](creating-relationship.md#creating-managed-services-provider-relationship), and [Channel contracts](channel-contracts.md).