

# Sending proof of payment

When your enterprise resource planning (ERP) shows an invoice as paid but AWS still shows it as open, the payment left your bank and AWS hasn't applied it to the invoice yet. Send AWS proof that you paid, and AWS traces the payment and applies it.

To find these invoices, choose **View = Status mismatch** on the **Invoices** tab. These invoices also appear under **View = Mismatches**.

**To send payment proof**

1. On the **Invoices** tab, in **Filter invoices**, choose **View = Status mismatch**.

1. Select the invoices that the payment covers. You can select invoices from up to 5 AWS accounts.

1. Choose **Contact Us**.

1. For **What are you contacting us about?**, choose **Payment proof**.

1. Complete the form. The fields are described in the following table.

1. Choose **Submit**.

The following table describes the fields in the **Payment proof** form.


| Field | Required | What to enter | 
| --- | --- | --- | 
| Payment date | Yes | The date your bank shows the payment leaving your account, as it appears on your statement. | 
| Amount | Yes | The amount of the payment, greater than zero. | 
| Currency | Yes | The 3-letter currency code, such as USD. | 
| How it was sent | Yes | Wire transfer, ACH, Check, or Other. AWS compares your answer with how the bank classified the payment. | 
| Remittance numbers | Yes | Your ERP's references, separated by commas or new lines. Up to 20. These help AWS match the payment to its remittance advice. | 
| Bank it was sent from | Yes | The bank that the payment came from. | 
| Bank it was sent to | Yes | The bank that received the payment. | 
| AWS bank account paid | Yes | The last 4 digits of the AWS bank account that the money went to. Don't enter the whole account number. | 
| Who you paid | Yes | The party that you paid. | 
| How this payment applies to each invoice | Yes | An amount greater than zero for each selected invoice, in the payment's currency. The form shows each invoice's outstanding balance and the total that you have allocated. | 
| Proof of payment | Yes | A remittance advice, bank confirmation, receipt, or statement extract: PDF, PNG, JPEG, CSV, or XLSX, up to three files of 5 MB each. You can submit after every file passes the malware check. | 
| Note for AWS | No | Included word for word in every request that this sends. Prefilled from any comments saved on these invoices. Don't include credentials or personal data. | 

The form sends one request for each AWS account. You can't send a new request for an invoice that already has an open request.

After AWS applies the payment, the invoices move to paid. AWS typically resolves a payment proof request in one to three days. To follow it, see [Tracking your requests](tracking-requests.md).