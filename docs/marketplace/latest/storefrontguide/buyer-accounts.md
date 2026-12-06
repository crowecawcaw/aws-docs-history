

# Buyer accounts

A Buyer account connects an AWS account that your organization uses to buy on AWS Marketplace. In it, you review and accept the private offers that sellers send to that AWS account, and you track the agreements and renewals that result. Its left menu has **Home** and **Offers**. To connect a buyer account, see [To connect a buyer account](connecting-your-account.md#connecting-your-account-connect-buyer-account).

## The buyer account Home page
<a name="buyer-account-home"></a>

In a buyer account, **Home** summarizes the private offers sent to the account's AWS account and the agreements it has accepted. It shows the account's own data only.

### Page header
<a name="buyer-account-home-header"></a>

The page header shows the following:
+ The account name.
+ When the account's offers and agreements were last synced, or **Not synced yet**. When sync is turned on for your organization, **Sync** pulls the latest offers and agreements. The new numbers appear the next time the page loads.
+ A period list for **Accepted offers (selected period)**: year to date or the trailing 12 months. Trailing 12 months is the default. The other cards always show current values.
+ **Widgets**, which opens **Add / remove widgets**. Clear a card's check box and choose **Save** to hide it. Your choice lasts until you leave the page.

### Summary cards
<a name="buyer-account-home-cards"></a>

The following table describes the summary cards.


| Card | What it counts | 
| --- | --- | 
| Private offers available | Offers you can accept now (Available), and how many of them expire within 7 days | 
| Accepted offers (selected period) | Offers accepted in the selected period | 
| Subscriptions | Active and Expired agreements | 
| Renewals due | Active agreements that end within 30 days, and within 31 to 60 days | 
| Active vendors | The number of different vendors across your active agreements | 

Each card's **View More** opens the matching list on the **Offers** page, already filtered. For more information about the Offers page, see [The buyer Offers page](#account-types-and-navigation-buyer-offers-page).

### Agreement renewals and offers awaiting action
<a name="buyer-account-home-sections"></a>

This section shows the following:
+ **Agreement renewals** – A chart of your agreements by the time left until they end: up to 30 days, 30 to 60 days, more than 60 days, **Expired**, and **No end date**. **View subscriptions** opens the **Subscriptions** tab.
+ **Offers awaiting action** – Up to 5 available offers, the soonest to expire first, with the **Offer**, **Seller**, and **Expires** date. A colored dot shows how soon each offer expires: 3 days or less, 7 days or less, or more than 7 days. To see the time left as text, pause on the dot. Choose **Review** to open the offer's details, where you can accept it, or **View all offers** to open the **Offers** tab. For more information about accepting an offer, see [To accept a private offer](#account-types-and-navigation-accept-private-offer).

### Access to the Home page
<a name="buyer-account-home-access"></a>

If you can manage the account's offers or view its reports, you see the page. Otherwise, you see "You don't have access to this account."

## The buyer Offers page
<a name="account-types-and-navigation-buyer-offers-page"></a>

In a buyer account, choose **Offers** on the left menu. The page has 2 tabs: **Subscriptions**, your AWS Marketplace agreements, and **Offers**, the private offers sent to this account's AWS account.

The **Offers** tab has 4 sub-tabs: **All**, **Available** (offers you can accept now), **Accepted**, and **Expired**. The list has an urgency icon. Pause on it to see how long the offer has left before it expires. The list also shows **Offer Name**, **Listing Name**, **Offer ID**, **Product ID**, **Status**, **Created**, **Expires**, and **Seller**. The status is **ACTIVE**, **ACCEPTING**, **ACCEPTED**, or **EXPIRED**. Each row has an actions menu (⋮) with **Accept Offer**. The newest offers are listed first.

Toolbar: **Search offers...** filters the list, **Refresh** reloads it, and **Export** downloads it as an Excel or CSV file. When sync is turned on for your organization, **Sync** pulls the latest offers and shows "Synchronizing private offers and agreements. This process might take approximately 2 minutes."

## To accept a private offer
<a name="account-types-and-navigation-accept-private-offer"></a>

Before you start, make sure that the buyer account is connected with the CloudFormation role from account setup. The seller must send the offer to the AWS account linked to this buyer account.

1. On the **Offers** tab, choose the offer's row. The **Details** panel opens. It shows the offer's name, status, product, contract duration, dates, subscription end date, service agreement type, and seller. **View/Download PDF** opens the end user license agreement (EULA). The **Accept** button is available only while the offer's status is **ACTIVE**.

1. Choose **Accept**, or choose **Accept Offer** on the row's actions menu. The **Accept Offer** window opens. It shows an overview of the offer, the contract details, the seller's description, and the pricing and any payment schedule. Where the offer requires it, the window also has a **Configure Terms** section. A badge shows **Configuration Required** until that section is complete, then **Configured**.

1. If the offer has a **Configure Terms** section, complete it:
   + **Pricing Configuration** – Choose the contract duration, select the dimensions to buy, and enter a quantity greater than 0 where asked.
   + **Renewal Configuration** – Turn on **Enable Auto-Renewal** to renew the agreement automatically when it expires.

1. (Optional) Assign purchase order (PO) numbers to the charges so they appear on your AWS Marketplace invoices. The choices depend on the offer's charges:
   + **No purchase order** – Always offered.
   + **One PO number for all charges** – "Assign one PO number and PO line to all fixed and usage-based charges associated with this order."
   + **Separate PO numbers for fixed and usage-based charges** – Offered when the offer has both kinds of charges.
   + **Individual PO numbers for each charge** – Offered when the offer has a payment schedule. Each PO needs both a **Purchase order number** and a **Purchase order line**.

1. Review the price, duration, and EULA, then choose **Accept Offer**. The message "Offer accepted successfully\!" confirms it, the window closes, and the list refreshes. **Cancel** closes without accepting.

## After you accept an offer
<a name="account-types-and-navigation-happens-after-accept"></a>

AWS Marketplace Storefront uses the buyer account's connected role to create and accept the agreement on AWS Marketplace. The agreement includes any PO numbers that you entered. You don't sign in to the AWS console. While that runs, the offer's status shows **ACCEPTING**. When it finishes, the offer shows **ACCEPTED** and moves to the **Accepted** sub-tab. The agreement then appears on the **Subscriptions** tab. The contract starts on the acceptance date, and billing follows the offer's pricing and payment schedule. The seller sees the acceptance on their own Offers page.

## Related topics
<a name="buyer-accounts-related"></a>
+ [Setting up a storefront for your organization's buyers](getting-started-buyers.md)
+ [To connect a buyer account](connecting-your-account.md#connecting-your-account-connect-buyer-account)
+ [Account types and navigation](account-types-and-navigation.md)