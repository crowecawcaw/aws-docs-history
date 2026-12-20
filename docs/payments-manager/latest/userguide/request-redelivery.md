

# Requesting invoice redelivery

Use **Request redelivery** to ask AWS to send an invoice or request for payment (RFP) to your enterprise resource planning (ERP) again. You use it for invoices that never reached your ERP (**Failed delivery**) or that your ERP rejected (**Rejected invoices**). You find both on the **Overview** tab, or under the views of the same names on the **Invoices** tab.

You can't request redelivery for an invoice that your ERP already received. To dispute an invoice instead, see [Disputing an invoice](send-dispute.md).

**To request invoice redelivery**

1. On the **Invoices** tab, in **Filter invoices**, choose **View = Failed delivery** or **View = Rejected invoices**.

1. Select the invoices or RFPs to send again. You can select invoices from up to 5 AWS accounts.

1. Choose **Contact Us**.

1. For **What are you contacting us about?**, choose **Request redelivery**.

1. Enter a purchase order (PO) number for each invoice.

1. If you selected a rejected invoice, choose a **Rejection reason**.

1. Choose **Submit**.

The following table describes the fields in the **Request redelivery** form.


| Field | Required | What to enter | 
| --- | --- | --- | 
| Rejection reason | For rejected invoices | Why your ERP rejected the invoices: Amount is wrong, Tax is wrong, Wrong AWS entity, Account was transferred, Duplicate invoice, or Other. The form doesn't ask for this field if all of the selected invoices failed delivery. | 
| Reason in your own words | For Other | Anything AWS should know about why your ERP rejected the invoices. Included word for word. Don't include credentials or personal data. Optional for the other reasons. Shown only for rejected invoices. | 
| PO number for each invoice | Yes | The purchase order that AWS should send each invoice against. Enter one for every invoice. | 
| Note for AWS | No | Included word for word in every request that this sends. Prefilled from any comments saved on these invoices. Don't include credentials or personal data. Shown only when no rejected invoice is selected. | 

The form sends one request for each AWS account. You can't send a new request for an invoice that already has an open request. To follow it, see [Tracking your requests](tracking-requests.md).