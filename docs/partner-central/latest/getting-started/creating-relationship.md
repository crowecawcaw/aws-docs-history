

# Creating a relationship

You create a relationship under an active program management account of the matching kind: a Billing Transfer program management account for Channel managed with Billing Transfer, or a Managed Services Provider program management account for a managed services relationship. You create each kind on the page in Partner Central where its program management accounts appear, and you provide information that depends on the kind:
+ For Channel managed with Billing Transfer, see [Creating a Billing Transfer relationship](#creating-billing-transfer-relationship).
+ For the AWS Managed Services Provider Program, see [Creating a Managed Services Provider relationship](#creating-managed-services-provider-relationship).

## Creating a Billing Transfer relationship
<a name="creating-billing-transfer-relationship"></a>

When creating a new relationship for Channel managed with Billing Transfer, you'll need to provide specific information to properly configure the connection.

Required information:
+ AWS management account identifier of customer/seller organization
+ Relationship type
+ Customer sector (Government/Commercial)
+ Account model (Solution Provider Terms Model or End Customer Account Model)
+ Support model

**Note**  
The relationship reported must match your Channel Programs agreement. You can only select relationship details that align with the account models and sectors you are authorized to resell to.

### Selecting a support model
<a name="selecting-support-model"></a>

Support relationships define how you'll provide support to your customers. You can apply unique support models to each relationship while serving customers and distribution sellers from a single program management account.

Support model options:
+ **Keep existing support model:** Maintain current support plan
+ **Resold support:** Replace the current support plan with a new plan at resold pricing
+ **Partner-Led Support:** If eligible, manage support for your customer directly

Support details:
+ **Technical Account Manager location preference:** Choose preferred region for your AWS Technical Account Manager
+ **Support coverage scope:** Define whether support applies to management account or entire organization
+ **Charge account identifier:** Specify billing account for consolidated support invoicing, if applicable
+ **Support provider:** If you are a distribution seller electing Partner-Led Support on an end customer account, designate who is providing support to the customer

## Creating a Managed Services Provider relationship
<a name="creating-managed-services-provider-relationship"></a>

As a partner in the AWS Managed Services Provider Program, you report each customer that you manage as a managed services relationship under an active Managed Services Provider program management account. The customer then accepts a channel contract, shown in the Partner Central console as **MSP Proof of Management** (a Managed Services Provider proof of management), to attest that they receive managed services from you. A managed services relationship doesn't qualify for Managed Services Provider program incentives until the customer accepts the channel contract.

Managed services relationships differ from relationships for Channel managed with Billing Transfer in the following ways:
+ They are created under a Managed Services Provider program management account, and they use the `MANAGED_SERVICES_END_CUSTOMER` relationship type
+ They don't use AWS Billing Transfer and don't change how the customer is billed
+ They don't use account models, support models, or service periods
+ The customer confirms the relationship by accepting a channel contract, instead of through a channel handshake with the customer's AWS management account; see [Channel contracts](channel-contracts.md)

**Important**  
Managed services relationships currently support only the Commercial sector (`COMMERCIAL`). Use them for commercial, non-profit, or other private-sector customers that aren't owned, funded, or controlled by any government. AWS Partner Central rejects managed services relationships and channel contracts for the Government sector.

When you submit a new managed services relationship in the Partner Central console, AWS Partner Central creates the relationship and then requests a Managed Services Attestation channel contract from the customer signatory that you name. The form therefore collects two sets of fields: the fields of the relationship, and the fields of the channel contract.

Relationship fields:
+ **Relationship name**: A unique name of up to 30 characters. This is the only relationship field that you can change after you create the relationship.
+ **Account scope**: Choose whether you manage the customer's entire AWS organization (`ENTIRE_ORGANIZATION`) or specific member accounts (`SPECIFIC_MEMBER_ACCOUNTS`). For an entire organization, enter the customer's AWS management account identifier. For specific member accounts, the member accounts that you enter are a channel contract field. You can't change the account scope after you create the relationship.
+ **Engagement start date**: The date that your managed services engagement with the customer began. The start date can't be in the future, and you can't change it after you create the relationship.
+ **Sector**: Commercial.

Channel contract fields, which the console collects when you create the relationship and sends in the Managed Services Attestation:
+ **Customer legal entity name**
+ **Customer legal address**
+ The member accounts, for a relationship that covers specific member accounts
+ **Engagement end date**
+ **Core MSP support services** (the core Managed Services Provider support services)
+ **Customer signatory**

Each channel contract field, with its meaning and constraints, is defined in [Channel contract fields](requesting-channel-contract.md#channel-contract-fields), and the fields specific to an attestation are in [Managed Services Attestation](requesting-channel-contract.md#requesting-managed-services-attestation). To change them later, see [Updating, resending, and canceling channel contracts](updating-channel-contracts.md).

To create a managed services relationship, follow these steps:

**To create a managed services relationship**

1. In Partner Central, open the **Managed services relationships** page.

1. On the **Relationships** tab, choose **Add relationship**.

1. If you have more than one active Managed Services Provider program management account, choose the program management account to manage the relationship.

1. Enter the relationship fields and the channel contract fields. The console groups the signatory, legal name, and legal address under **Customer attestation**.

1. Choose **Submit**.

In the AWS Partner Central Channel application programming interface, a managed services relationship is a [CreateRelationship](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CreateRelationship.html) request with `catalog`, `programManagementAccountIdentifier`, `associationType` set to `MANAGED_SERVICES_END_CUSTOMER`, `displayName`, `sector`, `accountScope`, `startDate`, and, for an entire organization, the customer's management account in `associatedAccountId` (the console sends it only in that case). The channel contract fields aren't part of that request; they go in the `CreateChannelContract` request for the attestation.