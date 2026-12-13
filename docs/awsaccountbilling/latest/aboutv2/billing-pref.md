

# Customizing your Billing preferences

Use the **AWS Billing preferences** page to manage invoice delivery, alerts, procurement portal settings, credit sharing, Reserved Instances (RI) and Savings Plans discount sharing, and detailed billing reports (legacy). Some sections can be updated only by the payer account. If you use billing transfer, the preferences set in the bill transfer account apply to all organizations that transfer their bills to it.

You can assign user permissions to view the **Billing preferences** page. For more information, see [Using fine-grained AWS Billing actions](migrate-granularaccess-whatis.md#migrate-user-permissions).

The Billing preferences page contains the following sections.

**Contents**
+ [Invoice delivery preferences](#invoice-delivery-preferences)
  + [Additional invoice email](#additional-invoice-emails)
+ [Alert preferences](#alert-preferences)
+ [Procurement portal settings](#procurement-portal)
  + [Next steps](#procurement-portal-next)
  + [Receiving e-invoices with a Custom connection](#procurement-portal-custom)
    + [Creating a Custom connection with the API](#procurement-portal-custom-api)
+ [Credit sharing preferences](#credit-sharing-preferences)
+ [Savings Plans and Reserved Instances discount sharing preferences](#reserved-instances-savings-plans-preferences)
+ [Detailed billing reports (legacy)](#detailed-reports-legacy-preferences)

## Invoice delivery preferences
<a name="invoice-delivery-preferences"></a>

You can choose to receive a PDF copy of your monthly invoice by email. The monthly invoices are sent to the emails registered as the AWS account root user and the alternate billing contact. For information about updating these email addresses, see [Setting up your tax information](manage-account-payment.md).

**To opt in or out of receiving monthly PDF invoices by email**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Invoice delivery preferences** section, choose **Edit**.

1. Select or clear **PDF invoices delivery by email**.

1. Choose **Update**.

Depending on the purchase, AWS sends monthly or daily invoices to the following contacts: 
+ The AWS account root user
+ The billing contacts on the **Payment preferences** page
+ The alternate billing contacts on the **Account** page

### Additional invoice email
<a name="additional-invoice-emails"></a>

In addition to the PDF invoice email, AWS sends monthly or daily email with your invoice details to the [contact list](#billing-contacts-invoices) in the previous section.

**Note**  
If you specify a billing contact on the **Payment preferences** page, the root user won't receive the PDF invoice or the additional invoice by email.

## Alert preferences
<a name="alert-preferences"></a>

You can receive email alerts when your AWS service usage is approaching or has exceeded the AWS Free Tier usage limits. 

**To opt in or out of receiving AWS Free Tier usage alerts**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Alert preferences** section, choose **Edit**.

1. Select or clear **Receive AWS Free Tier usage alerts**.

1. (Optional) In the **Additional email address to receive alerts**, enter any email addresses that aren't already registered as a root user or alternate billing contact.

1. Choose **Update**.

You can also use Amazon CloudWatch billing alerts to receive email notifications when your charges reach a specified threshold.

**To receive CloudWatch billing alerts**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Alert preferences** section, choose **Edit**.

1. Select **Receive CloudWatch billing alerts**.
**Important**  
This preference can't be deactivated at a later time.

1. Choose **Update**.

To manage your CloudWatch billing alerts, see your [CloudWatch dashboard](https://console.aws.amazon.com/cloudwatch) or view your [AWS Budgets](https://console.aws.amazon.com/budgets). For more information, see the [Create a billing alarm to monitor your estimated AWS charges](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html) in the *Amazon CloudWatch User Guide*.

## Procurement portal settings
<a name="procurement-portal"></a>

Using AWS e-invoice delivery, customer using SAP Business Network and Coupa portals can automatically retrieve purchase orders (PO) from SAP Business Network and Coupa portals. This allows for accurate POs associated with delivered invoices. AWS e-invoice is an optional, opt-in billing feature that automatically sends your AWS invoices to your procurement portal on the same day it is generated. This feature integrates with SAP Business Network and Coupa procurement portals.Benefits

**Eliminates manual tasks for customers**  
You can automate receiving AWS invoices, matching them with purchase orders, and uploading them to your procurement portal. This eliminates the need for manual processing.

**Same-day invoice delivery**  
Receive AWS invoices in your procurement portal on the same day it is generated.

**Reduced processing errors**  
By automating the invoice delivery process, you can reduce errors that can occur with manual processing.

**Enhanced visibility**  
Track and monitor all invoice activities—including delivery status and approvals—directly in your procurement portal.

**PDF invoice support**  
Access both PDF invoices and electronic invoices in your procurement portal.

**Supported platforms**

The following platforms integrates with the AWS e-invoice delivery feature.
+ SAP Business Network
+ Coupa

If your procurement portal isn't listed, you can create a **Custom** connection and build your own integration. For more information about Custom connections, see [Receiving e-invoices with a Custom connection](#procurement-portal-custom).

**To receive AWS e-invoices**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Procurement portal settings** section under **Portal connections**, choose **Add connection**.

1. On the **Request activating features** page, choose **E-invoice delivery** and choose **Next**.

1. In the **Choose procurement portal** section, choose your procurement portal.

1. Enter the procurement portal connection details and choose **Next**.

1. Complete the e-invoice delivery preferences and choose **Next**.

1. Choose a testing option:
   + **Production environment**: Live invoice delivery to your procurement system. You can manually test by verifying text invoices and purchase orders in your portal or console.
   + **Testing environment**: Tests all features using a separate testing environment. This validates invoice delivery without affecting live transactions.

1. Enter your preferred contact name and email address. This information is used to set up your procurement portal and contact you during testing and support.

1. Select the checkbox to agree with AWS contacting you for setup.

1. Choose **Next**.

1. Review the information and choose **Submit**.

### Next steps
<a name="procurement-portal-next"></a>

1. AWS contacts you within 24 hours to verify your account.

1. After verification is complete, we establish the connection to your procurement portal and begin testing.

1. After testing is successful, we enable your account for AWS e-invoice delivery.

### Receiving e-invoices with a Custom connection
<a name="procurement-portal-custom"></a>

**Custom** is one of the procurement portals you can choose when you add a portal connection. A **Custom** connection lets you receive AWS e-invoices in your own systems without connecting AWS to a procurement portal. When AWS issues an e-invoice that matches the connection, AWS sends an `Einvoice Issued` event to the default Amazon EventBridge event bus in your AWS account in the US East (N. Virginia) Region. You create an EventBridge rule that sends the event to a target, such as an AWS Lambda function or an Amazon Simple Queue Service queue. Your target then calls the `GetEinvoiceDocument` API to retrieve the e-invoice document.

A **Custom** connection supports e-invoice delivery only. It doesn't support purchase order retrieval, AWS Marketplace PunchOut, PDF attachments, or the request for payment document type. You don't need to provide a contact.

**To create a Custom connection**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Procurement portal settings** section under **Portal connections**, choose **Add connection**.

1. On the **Request activating features** page, choose **E-invoice delivery** and choose **Next**. Don't choose purchase order retrieval, because **Custom** isn't available when purchase order retrieval is turned on.

1. In the **Choose procurement portal** section, choose **Custom**.

1. For **Connection label (buyer ID)**, enter a label for the connection, without spaces. The label is for your convenience only and appears in the **Buyer ID** column of the **Portal connections** table. Choose **Next**.

1. Complete the e-invoice delivery preferences and choose **Next**.

1. Review the information and choose **Submit**.

After you create the connection, AWS sends one test event with the e-invoice ID `TEST-EINVOICE` to your default event bus. Use it to confirm that your rule and target receive events. Skip document retrieval for this ID. If you don't receive the test event, check the following: your rule is on the default event bus in US East (N. Virginia), your event pattern matches `aws.invoicing` and `Einvoice Issued` exactly, and your target's resource policy allows EventBridge to deliver events to it.

To match every `Einvoice Issued` event, create a rule on the default event bus in US East (N. Virginia) with the following event pattern:

```json
{
  "source": ["aws.invoicing"],
  "detail-type": ["Einvoice Issued"]
}
```

The following JSON is an example `Einvoice Issued` event:

```json
{
  "version": "0",
  "id": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
  "detail-type": "Einvoice Issued",
  "source": "aws.invoicing",
  "account": "{{111122223333}}",
  "time": "2026-11-08T23:12:53Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:invoicing::{{111122223333}}:procurement-portal-preference/{{eb8dc98c-d827-4f77-8aef-4665a84a90bc}}"
  ],
  "detail": {
    "schemaVersion": "1.0",
    "einvoiceId": "{{1111111111}}",
    "procurementPortalPreferenceArn": "arn:aws:invoicing::{{111122223333}}:procurement-portal-preference/{{eb8dc98c-d827-4f77-8aef-4665a84a90bc}}"
  }
}
```

The `detail` object of each event contains the following fields.Event detail fields

`einvoiceId`  
The ID of the e-invoice. Pass this value as `EinvoiceId` to `GetEinvoiceDocument`. For the test event, the value is `TEST-EINVOICE`.

`procurementPortalPreferenceArn`  
The ARN of the **Custom** connection that matched the e-invoice. This is the same value as the entry in `resources`.

`schemaVersion`  
The version of the `detail` schema. The current version is `1.0`.

Keep the following delivery behavior in mind when you build your integration.

**Delivery behavior**
+ If an e-invoice matches more than one **Custom** connection, AWS sends one event for each matching connection. Each event has the same `einvoiceId` and a different `procurementPortalPreferenceArn`.
+ Because AWS delivers each event at least once, your target can receive the same event more than once. Use `einvoiceId` together with `procurementPortalPreferenceArn` to remove duplicates.
+ If a connection requires a purchase order and an e-invoice has no associated purchase order, AWS doesn't send an event for that connection and doesn't send a failure notification.
+ AWS sends events only to the default event bus in US East (N. Virginia). To process events in another Region, add a rule target that forwards events to an event bus in that Region.

#### Creating a Custom connection with the API
<a name="procurement-portal-custom-api"></a>

To create a **Custom** connection with the `CreateProcurementPortalPreference` API, set `ProcurementPortalName` to `CUSTOM`. Some required members describe a procurement portal connection and aren't used for `CUSTOM`. Set them to the following placeholder values, which are the same values that the console uses.


| Member | Value | 
| --- | --- | 
| BuyerDomain | NetworkID (placeholder) | 
| BuyerIdentifier | Your connection label, without spaces | 
| SupplierDomain | NetworkID (placeholder) | 
| SupplierIdentifier | AWS (placeholder) | 
| EinvoiceDeliveryEnabled | true | 
| PurchaseOrderRetrievalEnabled | false | 
| EinvoiceDeliveryPreference.Protocol | CXML (placeholder) | 
| EinvoiceDeliveryPreference.ConnectionTestingMethod | PROD\_ENV\_DOLLAR\_TEST (placeholder) | 

Omit `Contacts`, `ProcurementPortalSharedSecret`, `ProcurementPortalInstanceEndpoint`, and `TestEnvPreference`. Don't include `AWS_REQUEST_FOR_PAYMENT` in `EinvoiceDeliveryDocumentTypes`, and leave `EinvoiceDeliveryAttachmentTypes` empty.

Contacts are optional only for `CUSTOM`. For every other procurement portal, you must specify exactly one contact when e-invoice delivery or purchase order retrieval is turned on.

## Credit sharing preferences
<a name="credit-sharing-preferences"></a>

Use the **Credit sharing preferences** section to activate credit sharing for accounts and to choose a group sharing mode for credits. For how credit sharing works, including credit-level sharing preferences, see [Step 4: Sharing AWS credits](useconsolidatedbilling-credits.md#credit-sharing).

<a name="credit-group-sharing"></a>

**To set up group sharing for credits**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Credit sharing preferences** section, choose **Edit**.

1. Choose **Prioritized sharing group** or **Restricted sharing group**.

1. For **Cost category**, select a Cost Category with the Benefit group sharing association, or choose **Create cost category**. If you don't see a Cost Category that you just created, choose the refresh button.

1. Review the impact warning, and then save your preference.

## Savings Plans and Reserved Instances discount sharing preferences
<a name="reserved-instances-savings-plans-preferences"></a>

Use the **Reserved Instances and Savings Plans discount sharing preference** section to activate discount sharing for accounts and to choose a group sharing mode. For sharing modes, level sharing and the steps to set them up, see [Reserved Instances and Savings Plans discount sharing](ri-turn-off.md).

## Detailed billing reports (legacy)
<a name="detailed-reports-legacy-preferences"></a>

You can receive legacy billing reports that are offered outside of the AWS Cost and Usage Reports console page. However, we strongly recommend that you use AWS Cost and Usage Reports instead because it provides the most comprehensive billing information. Also, these legacy reporting methods will not be supported at a later date. 

For more information about detailed billing reports, see [Detailed Billing Reports](https://docs.aws.amazon.com/cur/latest/userguide/detailed-billing.html) in the *AWS Cost and Usage Reports User Guide*. 

For more information about transferring your reports to AWS Cost and Usage Reports, see [Migrating from Detailed Billing Reports to AWS Cost and Usage Reports](https://docs.aws.amazon.com/cur/latest/userguide/detailed-billing-migrate.html).

**Notes**  
This section is only visible if you use AWS Organizations.
To download a CSV from the **Bills** page, first activate monthly reports.
If you use billing transfer, the detailed billing report (legacy) isn't available for AWS Organizations that transfer their bills or for the bill transfer account.
If you use billing transfer, the detailed billing report (legacy) isn't available for AWS Organizations that transfer their bills or for the bill transfer account.

**To edit your detailed billing reports (legacy) settings**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Detailed billing reports (legacy)** section, choose **Edit**.

1. To set the Amazon S3 bucket for report delivery, select **Legacy report delivery to Amazon S3** and **Configure**.

1. In the **Configure Amazon S3 Bucket** section, select an existing Amazon S3 bucket to receive the AWS Cost and Usage Reports, or create a new bucket.

1. Choose **Update**.

1. To configure the granularity of the reports to show your AWS usage, select the reports to activate.

1. In the **Report activation** section, choose **Activate**.