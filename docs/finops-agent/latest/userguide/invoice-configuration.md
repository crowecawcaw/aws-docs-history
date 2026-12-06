

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Reviewing invoice configuration and procurement connections

Use AWS Ops Agent for FinOps to review how accounts are grouped into invoice units and where invoices are received. You can also inspect procurement connections for SAP Business Network (Ariba) and Coupa, including electronic invoice delivery and purchase order retrieval settings.

## Before you begin
<a name="invoice-configuration-access"></a>

The agent needs access to invoice unit lists and details, invoice receiver profiles, and procurement portal preferences. Reviewing delivery for a particular invoice also requires access to invoice summaries. Results reflect the configuration and profiles the agent can read.

Identify an invoice unit, receiver account, account membership question, or procurement portal connection to inspect. If you provide an account involved in billing transfer, specify whether it is an invoice receiver, linked account, or external bill source.

## Ask the agent
<a name="invoice-configuration-prompts"></a>
+ "List our invoice units, their receiver accounts, linked accounts, external bill sources, and tax inheritance settings."
+ "Which invoice unit includes {{<account-id>}}, and which legal entity receives its invoice?"
+ "Review our Coupa or SAP Business Network connection. Show connection status, electronic invoice settings, and purchase order retrieval settings."
+ "Check the electronic delivery status of invoice {{<invoice-id>}} and explain which details are available."

## Review the results
<a name="invoice-configuration-results"></a>

Invoice unit results describe the receiver, account grouping, and available legal and tax profile information. An account outside a custom invoice unit falls under the payer's default invoice. Disabled tax inheritance means that the invoice unit uses its own tax settings; it does not establish that tax information is missing.

Procurement results distinguish electronic invoice delivery from purchase order retrieval. A delivery status does not expose the precise delivery time, retry history, or cause of a failure. Shared secrets and external bill source tax profiles are not available through this workflow.

The agent inspects configuration without changing it. Apply invoice unit changes in **Invoice configuration**, legal or tax profile changes in **Tax settings**, and procurement preference changes in **Billing preferences** in the Billing and Cost Management console. Invoice delivery status does not establish payment status.