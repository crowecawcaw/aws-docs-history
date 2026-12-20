

# Receiving e-invoices with a Custom connection

Custom is a connection type that you can choose instead of a procurement portal when you add a portal connection. A Custom connection lets you receive AWS e-invoices in your own systems without connecting AWS to a procurement portal.

A Custom connection works as follows:

1. AWS issues an e-invoice that matches the connection.

1. AWS sends an `Einvoice Issued` event to the default Amazon EventBridge event bus in your AWS account in the US East (N. Virginia) Region.

1. An EventBridge rule that you create sends the event to a target, such as an AWS Lambda function or an Amazon Simple Queue Service queue.

1. Your target calls the [`GetEinvoiceDocument`](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_invoicing_GetEinvoiceDocument.html) API to retrieve the e-invoice document.

A Custom connection supports e-invoice delivery only. It doesn't support purchase order retrieval, AWS Marketplace PunchOut, PDF attachments, or the request for payment document type. You don't need to provide a contact.

**To create a Custom connection**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Procurement portal settings** section under **Portal connections**, choose **Add connection**.

1. On the **Request activating features** page, choose only **E-invoice delivery**, and then choose **Next**. **Custom** isn't available when purchase order retrieval is turned on.

1. In the **Choose procurement portal** section, choose **Custom**.

1. For **Connection label (buyer ID)**, enter a label for the connection, without spaces. The label is for your convenience only and appears in the **Buyer ID** column of the **Portal connections** table. Choose **Next**.

1. Complete the e-invoice delivery preferences and choose **Next**.

1. Review the information and choose **Submit**.

After you create the connection, AWS sends one test event with the e-invoice ID `TEST-EINVOICE` to your default event bus. Use it to confirm that your rule and target receive events. Skip document retrieval for this ID.

**Note**  
If you don't receive the test event, check the following:  
Your rule is on the default event bus in US East (N. Virginia).
Your event pattern matches `aws.invoicing` and `Einvoice Issued` exactly.
Your target's resource policy allows EventBridge to deliver events to it.

## Einvoice Issued event reference
<a name="procurement-portal-custom-events"></a>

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

The `detail` object of each event contains the following fields:

`einvoiceId`  
The ID of the e-invoice. Pass this value as `EinvoiceId` to [`GetEinvoiceDocument`](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_invoicing_GetEinvoiceDocument.html). For the test event, the value is `TEST-EINVOICE`.

`procurementPortalPreferenceArn`  
The ARN of the Custom connection that matched the e-invoice. This is the same value as the entry in `resources`.

`schemaVersion`  
The version of the `detail` schema. The current version is `1.0`.

## Event delivery behavior
<a name="procurement-portal-custom-delivery"></a>

Keep the following delivery behavior in mind when you build your integration:
+ If an e-invoice matches more than one Custom connection, AWS sends one event for each matching connection. Each event has the same `einvoiceId` and a different `procurementPortalPreferenceArn`.
+ Because AWS delivers each event at least once, your target can receive the same event more than once. Treat the combination of `einvoiceId` and `procurementPortalPreferenceArn` as a unique key, and ignore events with a key that you already processed.
+ If a connection requires a purchase order and an e-invoice has no associated purchase order, AWS doesn't send an event for that connection and doesn't send a failure notification.
+ AWS sends events only to the default event bus in US East (N. Virginia). To process events in another Region, add a rule target that forwards events to an event bus in that Region.

## Creating a Custom connection with the API
<a name="procurement-portal-custom-api"></a>

To create a Custom connection with the [`CreateProcurementPortalPreference`](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_invoicing_CreateProcurementPortalPreference.html) API, set `ProcurementPortalName` to `CUSTOM`. Some required members describe a procurement portal connection and aren't used for `CUSTOM`. Set the required members to the values in the following table. Placeholder values are the same values that the console uses.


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