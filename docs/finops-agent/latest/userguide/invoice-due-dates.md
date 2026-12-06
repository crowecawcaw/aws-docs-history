

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Reviewing invoices and due dates

Ask AWS Ops Agent for FinOps to list invoices with upcoming due dates, summarize invoices issued during a period, or look up an invoice by its ID. Use the results to reconcile issued invoices against your accounts payable records.

## Before you begin
<a name="invoice-due-dates-access"></a>

The agent needs permission to read invoice summaries through the AWS Invoicing API. The account from which invoice data is accessed determines the visible scope: a management account can read invoices for its linked accounts, while a member account is limited to its own account.

Specify whether you want invoices issued during a date range, invoices for a billing period, or invoices due by a particular date. Issue dates, billing periods, and due dates describe different parts of an invoice's lifecycle.

## Ask the agent
<a name="invoice-due-dates-prompts"></a>
+ "List invoices due in the next 30 days, including invoices with earlier due dates. Show totals separately by payment currency."
+ "Summarize invoices and credit memos issued in the last 45 days. Include the issue date, due date, selling entity, and payment currency."
+ "Review invoices for the last complete billing month and identify any adjustments from other billing periods."
+ "Look up invoice {{<invoice-id>}} and show its subtotal, discounts, taxes, fees, and total."

## Review the results
<a name="invoice-due-dates-results"></a>

The summary includes invoice IDs and types, issue and due dates, billing periods, selling entities, and the amounts available for each invoice. Currency totals remain separate, and credit memos are identified as adjustments. Review the queried date range and any incomplete data coverage.

**Important**  
Invoice summaries do not expose payment status. A past due date does not establish that an invoice is unpaid. Confirm payment in the Billing and Cost Management console or your accounts payable records.

This workflow returns invoice summaries and amount breakdowns, rather than invoice line items, service-level allocations, or downloadable invoice PDFs. To retrieve invoice documents, use the invoices area of the Billing and Cost Management console.