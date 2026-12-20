

# What is AWS Payments Manager?

AWS Payments Manager is a management and governance tool for paying AWS. It helps you pay AWS efficiently, and helps you reduce manual work, which can lower the risk of late charges and account restrictions. It shows your invoices and payments to AWS next to the records that AWS keeps. You can find and resolve payment issues before an invoice ages past due. It's built for enterprise customers. These range from senior business leaders who want to reduce business risk to central finance, cloud financial operations (FinOps), procurement, and accounts payable teams.

Every payment to AWS has two records. One is in your own systems, such as your procurement portal (for example, SAP Ariba or Coupa), your accounts payable portal, or your enterprise resource planning (ERP) or financial system. It shows what you plan to pay. The other is the AWS record, which shows what payment arrived and how it was applied.

With AWS Payments Manager, you see both records in one view, with discrepancies flagged. Accounts at risk of restriction appear first, ranked by on-time payment score, so you know which account and which invoice to address first. After setup is done, your team works directly in Microsoft Teams, without needing to sign in to the AWS console each time. You can chat, share, and collaborate on payment issues with your colleagues.

To use AWS Payments Manager, an administrator first sets up the integration and installs the app. See [Getting started with AWS Payments Manager](getting-started.md).

**Topics**
+ [Features of AWS Payments Manager](#what-is-service-features)
+ [How AWS Payments Manager works](#how-service-works)
+ [Supported integrations](#supported-integrations)
+ [Use cases](#service-use-cases)
+ [Pricing](#service-pricing)
+ [Next steps](#what-is-service-next-steps)

## Features of AWS Payments Manager
<a name="what-is-service-features"></a>

AWS Payments Manager includes the following features:
+ **Automated reconciliation.** AWS Payments Manager matches each invoice's status in your procurement portal against the record of how AWS applied each payment, and flags discrepancies.
+ **Proof-of-payment requests.** You send a proof-of-payment request to AWS from the invoice it relates to. The request includes the invoices, amount, date, and bank details, so AWS typically resolves it in one to three days.
+ **On-time payment score.** Each AWS account gets an on-time payment score. AWS Payments Manager calculates it two ways: from AWS due dates and from the due dates in your procurement portal.
+ **Requests tracked in Microsoft Teams.** You send requests to AWS, such as proof of payment or a dispute, from the invoice they relate to. Each request shows its status in one list in Microsoft Teams until AWS resolves it.
+ **Accounts at risk shown first.** AWS Payments Manager shows the on-time payment score, past-due amount, and past-due invoices for each AWS account, and lists the accounts most at risk first.

## How AWS Payments Manager works
<a name="how-service-works"></a>

AWS Payments Manager runs as an app in Microsoft Teams. It combines data from three sources: AWS, the banks where AWS receives your payments, and your procurement portal. It matches them invoice by invoice and shows the result in the app. Authorized users open the app in Microsoft Teams and sign in with their company credentials.

Setting up AWS Payments Manager involves two administrators:
+ A payer administrator works in the AWS console to connect your Microsoft Teams tenant, add authorized users, and download the Teams app. For the steps, see [Enabling AWS Payments Manager for an AWS account](enable-account.md).
+ A Microsoft Teams administrator works in the Teams admin center to upload the app and make it available to those users. For the steps, see [Installing AWS Payments Manager in Microsoft Teams](install-teams-app.md).

After the app is installed, accounts payable adds the AWS Payments Manager tab to its AWS channel in Microsoft Teams, and authorized users start working with their payment information. See [Using AWS Payments Manager](using-payments-manager.md).

## Supported integrations
<a name="supported-integrations"></a>

AWS Payments Manager supports the following integrations at launch.


| Integration | Type | 
| --- | --- | 
| Microsoft Teams | Collaboration application where you use AWS Payments Manager | 
| SAP Ariba | Procurement portal | 
| Coupa | Procurement portal | 

## Use cases
<a name="service-use-cases"></a>

The following examples show common tasks that you can complete in AWS Payments Manager.

Resolve an invoice that your records show as paid but AWS shows as past due  
Your procurement portal shows an invoice as paid, but AWS shows it as past due. In AWS Payments Manager, you see both sides side by side with the mismatch flagged, and you send proof of payment from the invoice. AWS applies the payment, and the invoice moves to paid.

Redeliver an invoice that never reached your procurement portal  
An invoice failed to reach your procurement portal or was rejected. In AWS Payments Manager, you find failed and rejected invoices in one place and request redelivery with the reason. One request covers every invoice for the purchase order.

## Pricing
<a name="service-pricing"></a>

AWS Payments Manager is available at no additional charge to AWS customers.

## Next steps
<a name="what-is-service-next-steps"></a>
+ To set up the Microsoft Teams integration in the AWS console, see [Getting started with AWS Payments Manager](getting-started.md).
+ To review the AWS Identity and Access Management policies and the role that AWS Payments Manager uses, see [Setting up IAM for AWS Payments Manager](iam-setup.md).
+ To install the app in Microsoft Teams, see [Installing AWS Payments Manager in Microsoft Teams](install-teams-app.md).
+ To work with your payment information in the app, see [Using AWS Payments Manager](using-payments-manager.md).