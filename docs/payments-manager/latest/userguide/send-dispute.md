

# Disputing an invoice

Dispute an invoice when you think a late charge or late invoice isn't your fault, or when there's another problem with the invoice. Late charges appear in the **Late charges** group on the **Overview** tab. Past-due invoices appear under **View = Past due** on the **Invoices** tab.

You can't dispute an invoice that your enterprise resource planning (ERP) rejected or never received. To have AWS send it again, see [Requesting invoice redelivery](request-redelivery.md).

**To dispute an invoice**

1. On the **Invoices** tab, select the invoices to dispute. You can select invoices from up to 5 AWS accounts.

1. Choose **Contact Us**.

1. For **What are you contacting us about?**, choose **Dispute**.

1. Choose a **Dispute type**.

1. If you chose **Late charge or late invoice**, choose a **Reason**.

1. Complete the other fields that apply. The fields are described in the following table.

1. Choose **Submit**.

The following table describes the fields in the **Dispute** form.


| Field | Required | What to enter | 
| --- | --- | --- | 
| Dispute type | Yes | Late charge or late invoice, or Other. | 
| Reason | For Late charge or late invoice | Invoice delivered late, Invoice never arrived, Due date is wrong, or We paid on time. The form doesn't ask for a reason when the dispute type is Other. | 
| Reason in your own words | For Other | Anything AWS should know about why you dispute the invoice. Included word for word. Don't include credentials or personal data. Optional for Late charge or late invoice. | 
| Amount disputed | No | How much of the invoice you dispute, if not the whole invoice. Leave it blank to dispute the invoice in full. | 
| Payment evidence | For We paid on time | The payment details and proof of payment, so AWS can find the matching receipt. The fields are the same as in the Payment proof form (see [Sending proof of payment](send-payment-proof.md)), including an applied amount for each invoice. For other reasons, payment evidence is optional. If you start it, complete every payment field or clear them all. | 
| Note for AWS | No | Included word for word in every request that this sends. Prefilled from any comments saved on these invoices. Don't include credentials or personal data. | 

The form sends one request for each AWS account. You can't send a new request for an invoice that already has an open request. To follow it, see [Tracking your requests](tracking-requests.md).