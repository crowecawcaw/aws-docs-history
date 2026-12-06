

# Using AWS Payments Manager

With AWS Payments Manager, you can see your enterprise resource planning (ERP) system's record of each AWS invoice next to the AWS record, in Microsoft Teams. Each tab shows your payments at a different level, so you start broad and narrow down to the invoice you need to act on.

## Prerequisites
<a name="using-payments-manager-prerequisites"></a>

Before you use AWS Payments Manager, verify that the following are in place:
+ **An integration.** An administrator set up the AWS Payments Manager integration for your AWS account in the AWS console. See [Enabling AWS Payments Manager for an AWS account](enable-account.md).
+ **The installed app.** Your Microsoft Teams administrator installed AWS Payments Manager in Microsoft Teams. See [Installing AWS Payments Manager in Microsoft Teams](install-teams-app.md).
+ **Authorized user access.** You are an authorized user for the AWS account. Only authorized users see an account's payment information.
+ **A connected procurement portal.** Your account's procurement portal, such as SAP Ariba or Coupa, must be connected to AWS billing through e-invoicing. With this connection, AWS Payments Manager can compare the two sides of each invoice.

## Overview tab: all issues across your accounts
<a name="overview-tab"></a>

**Needs your attention** groups issues across all the AWS accounts you're authorized for, by what to do. Each group shows the total amount by currency. **View all** opens the tab where you fix the issue. A group that has nothing in it doesn't appear. Expand a group to see its top five items, largest amount first.


| Group | What it means | **View all** opens | What to do | 
| --- | --- | --- | --- | 
| Past due | Past due at AWS and open in your ERP (not paid, rejected, or failed). Pay these first. | [Invoices tab](#invoices-tab), ERP vs AWS, filtered to Past due | Pay the invoice through your ERP. To dispute a late charge, send a [Dispute](send-dispute.md) request. | 
| Failed delivery | Never reached your ERP. Ask AWS to send them again. | [Invoices tab](#invoices-tab), filtered to Failed delivery | Send a [Request redelivery](request-redelivery.md) request. | 
| Rejected invoices | Your ERP refused them. Ask AWS to send them again. | [Invoices tab](#invoices-tab), filtered to Rejected invoices | Send a [Request redelivery](request-redelivery.md) request. | 
| Status mismatch | Paid in your ERP more than 7 business days ago but still open at AWS. Send AWS your payment proof. | [Invoices tab](#invoices-tab), filtered to Status mismatch | Send a [Payment proof](send-payment-proof.md) request. | 
| Late charges | Charged for paying late. Dispute one if the delay was not yours. | [Invoices tab](#invoices-tab), Aging, filtered to open late charges | If the delay wasn't yours, send a [Dispute](send-dispute.md) request with Dispute type Late charge or late invoice. | 
| Low on-time score | AWS on-time score below 50. Find the invoices behind it. | [Accounts tab](#accounts-tab), filtered to an AWS on-time score below 50 | Find the invoices behind the score on the Accounts tab. | 

## Accounts tab: one row per account
<a name="accounts-tab"></a>

The tab lists accounts with the lowest on-time score first. Each row shows open invoices, open balance, past due, and AWS and ERP on-time scores. Select an account to see its totals, its on-time scores, and its open invoices.

An on-time score is the share of invoices paid on or before their due date over the last 12 months, out of 100. The AWS on-time score uses the AWS due date, and the ERP on-time score uses the due date in your ERP. An account shows **No score yet** until at least three invoices come due.

## Invoices tab: one row per invoice
<a name="invoices-tab"></a>

Each invoice shows your ERP status next to the AWS status. An invoice that is open in your ERP shows the ERP status **Pending**. An invoice that your ERP has no record of shows **No ERP record**. To compare the two, choose **ERP vs AWS**. To list open invoices by how long they're past due, choose **Aging** (0–29, 30–59, 60–89, or 90\+ days). To focus on one kind of issue, enter `view=` in the **Filter invoices** box and choose a view.

The following table describes each view and what to do.


| View | What it shows | What to do | 
| --- | --- | --- | 
| View = Needs attention | Past due, rejected or failed invoices, or invoices where your ERP and AWS disagree. | Depends on the invoice. Use the row for its issue in this table. | 
| View = Status mismatch | Invoices paid in your ERP over 7 business days ago that are still open at AWS. | Send a Payment proof request. See [Sending proof of payment](send-payment-proof.md). | 
| View = Mismatches (paid in your ERP, open at AWS) | Invoices that your ERP shows as paid but that are still open at AWS. | Send a Payment proof request. See [Sending proof of payment](send-payment-proof.md). | 
| View = Mismatches (paid at AWS, open in your ERP) | Invoices that AWS shows as paid but that your ERP still shows as open. | Update the invoice in your ERP. You don't need to send AWS a request. | 
| View = Past due | Invoices past due at AWS and not paid in your ERP. | Pay the invoice through your ERP. To dispute a late charge, send a Dispute request (Dispute type Late charge or late invoice). See [Disputing an invoice](send-dispute.md). | 
| View = Failed delivery | Invoices that failed to reach your ERP and are still open at AWS. | Send a [Request redelivery](request-redelivery.md) request. | 
| View = Rejected invoices | Invoices rejected by your ERP and still open at AWS. | Send a [Request redelivery](request-redelivery.md) request. | 

## Contacting AWS about an invoice
<a name="contacting-aws"></a>

You contact AWS about an invoice from the **Invoices** tab, with **Contact Us**. Select one or more invoices with the check boxes, then choose **Contact Us**. The button shows the number of invoices that you selected. The dialog asks **What are you contacting us about?** and offers three request types.

The following table describes the three request types.


| Request type | Use it when | 
| --- | --- | 
| [Payment proof](send-payment-proof.md) | You have evidence that a payment was made, for AWS to trace and apply. | 
| [Dispute](send-dispute.md) | You dispute a late charge or late invoice, or you want to tell AWS about another problem with an invoice. | 
| [Request redelivery](request-redelivery.md) | AWS should send an invoice to your ERP again. Request redelivery isn't available for an invoice that your ERP already received. | 

You don't need to fill in the **AWS accounts** field. AWS Payments Manager fills it in from the invoices that you select.

The dialog sends one request for each AWS account. AWS Support might email you about a request, at the email address for that AWS account. To reply, sign in to that account and open the AWS Support Center.

To follow a request after you submit it, see [Tracking your requests](tracking-requests.md).