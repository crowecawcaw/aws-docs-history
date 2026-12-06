

# Recruiting channel partners with campaigns

A campaign invites channel partners to resell your products through their own storefront. Each invited partner gets an email invitation and accepts your resale agreement. The partner then gets a storefront built from your storefront template. Accepting also creates resale authorizations. The partner uses them to create channel partner private offers (CPPOs).

Campaigns are on the **Campaigns** page in your organization's navigation. Their availability depends on your AWS Marketplace Storefront subscription.

## Before you begin
<a name="isv-campaigns-before-begin"></a>
+ Create a storefront template that your organization owns. It must include at least one active AWS Marketplace or My Listings product. For more information about templates, see [Storefront templates](storefront-templates.md).
+ (Optional) Create resale authorization templates for the products, so each partner gets an authorization with your terms. For more information about selling authorizations, see [Selling authorizations](marketplace-coselling-partners.md#resale-authorizations).
+ Prepare the resale agreement as a PDF of up to 10 MB. Don't use a password-protected PDF, because the console can't scan or send it.
+ To see order and revenue analytics for the campaign, connect a seller account. Without one, you can still create campaigns, invite partners, and track invitations.

## To create a campaign
<a name="isv-campaigns-create-campaign"></a>

1. On the **Campaigns** page, choose **Create campaign**.

1. On the **Template** step, enter a **Campaign name** (3 to 100 characters). Then choose the storefront template that partners receive. Choose **Continue**.

1. On the **Authorization** step, optionally choose an authorization template for each product. Products without one are still included. Choose **Continue**.

1. On the **Agreement** step, upload the resale agreement PDFs. You can upload one PDF for each partner and map them on the next step. Or you can upload one PDF for all partners. Choose **Continue**.

1. On the **Partners** step, select up to 10 partners. Search the partner list by name or AWS account ID. Or add a partner with their **Partner name**, **AWS account ID** (12 digits), and **Email**. If you uploaded more than one agreement, choose the agreement for each partner. Choose **Continue**.

1. On the **Schedule** step, choose the **Campaign type**:
   + **Timed**: enter a **Start date** and an **End date**. The start date can't be before today, and the end date must be after the start date.
   + **Open ended**: enter a **Start date** only.

1. Choose **Create campaign**. The message "Campaign created" confirms it.

## Campaign statuses
<a name="isv-campaigns-campaign-statuses"></a>


| Status | What it means | 
| --- | --- | 
| Draft | The campaign is saved but not yet scheduled. | 
| Scheduled | The campaign starts on its start date. | 
| Active | Invitations are live. | 
| Ended | The end date has passed. | 

The **Campaigns** page lists each campaign with its **Template**, **Timeline**, **Partners**, **Status**, and the number of partners **Deployed**. Filter the list by status.

## To track invitations
<a name="isv-campaigns-track-invitations"></a>

Choose a campaign to open it. The **Invitations** tab lists each partner with their **AWS account ID**, **Invited email**, **Status**, **Storefront URL**, and **Last activity**.


| Invitation status | What it means | 
| --- | --- | 
| Invited, Delivered | The invitation email was sent and delivered. | 
| Opened, Agreement viewed | The partner opened the invitation and viewed the agreement. | 
| Accepted, Provisioning | The partner accepted, and their storefront is being set up. | 
| Deployed | The partner's storefront is live. Its URL appears in the Storefront URL column. | 
| Rejected | The partner declined, with a reason such as Not a fit, Terms not acceptable, Timing, or Other. | 
| Revoked, Expired | You revoked the invitation, or it expired. | 

To manage an invitation, use the row's **Actions**:
+ **Resend** sends a new invitation link. The current link stops working. It's available while the invitation is still awaiting a response, or after it has expired.
+ **Revoke** stops the partner's link immediately. You can't undo it. It's available while the invitation is still awaiting a response.

## Campaign analytics and resale authorizations
<a name="isv-campaigns-campaign-analytics-resale-authorizations"></a>

The **Analytics** tab shows **Campaign orders** (CPPO transactions), **Campaign revenue**, **Acceptance rate**, and **Avg. time to deploy** (from acceptance), and a **Revenue by partner** chart. Revenue comes from your AWS Marketplace seller reports, matched to partners through the resale authorization. Analytics appear after a partner accepts and deploys. They need a connected seller account.

The **Resale authorizations** tab lists the resale authorizations that the campaign created. Each has a status of **Pending**, **Active**, **Failed**, or **Revoked**. The campaign creates an authorization when a partner accepts the campaign agreement.

## To change campaign settings
<a name="isv-campaigns-change-campaign-settings"></a>

On the **Campaign settings** tab:
+ **Storefront design**: change the storefront template that partners receive. You can change it until the first partner accepts. After that, the design is locked.
+ **Schedule**: change the end date. Until a partner accepts, you can move, add, or remove the end date. After partners accept, the end date can only move earlier. At the end date, AWS Marketplace Storefront revokes partners' resale authorizations. Offers that partners already created don't change.

## Related topics
<a name="isv-campaigns-related"></a>
+ [Storefront templates](storefront-templates.md)
+ [Selling authorizations](marketplace-coselling-partners.md#resale-authorizations)
+ [Organizations](organizations-storefront.md)