

# How Mail Manager works

Amazon SES is a managed email service, and Mail Manager provides its managed email gateway capabilities. With Mail Manager, you can control email that enters or leaves your organization through Simple Mail Transfer Protocol (SMTP). You can use managed SMTP ingress points, traffic filtering, ordered processing rules, security integrations, delivery to existing mail systems or the internet, and searchable archiving.

Organizations often build separate gateways and integrations to filter unwanted email, route messages between systems, apply security checks, retain compliance copies, and process application email. With Mail Manager, you can combine these controls into reusable resources for separate email flows without operating the SMTP infrastructure.

To create your first email flow step by step, with the AWS CLI or the SES console, see [Getting started with receiving and routing email](getting-started-mail-manager.md).

## How email flows through Mail Manager
<a name="eb-getting-started-email-flow"></a>

An email passes through the following stages:

1. The **source** is an internet sender, application, partner, appliance, or mail server that starts an SMTP connection.

1. The **ingress point** receives the SMTP connection for the flow. Its type controls whether the sender connects without credentials, with a username and password, or with a mutual Transport Layer Security (TLS) client certificate. The ingress point can use a public endpoint or supported private Amazon VPC connectivity. For more information about ingress point types and network options, see [Ingress endpoints](eb-ingress.md).

1. The assigned **traffic policy** accepts or rejects each SMTP envelope recipient before rule-set processing. Conditions can check the recipient, sender IP address, TLS version, [Address Lists](eb-addlist.md) membership, or supported [Email Add Ons](eb-addons.md) results. The policy can also reject messages above a configured maximum size. For more information about traffic policy evaluation and configuration, see [Traffic policies and policy statements](eb-filters.md).

1. After the traffic policy accepts at least one recipient, the assigned **rule set** processes the email. Ordered rules select email or individual recipients and run actions for each selection. For more information about rule processing, see [Rule sets and rules](eb-rules.md).

1. The configured **outcomes** can scan or modify the email, keep a copy in [Email archiving](eb-archiving.md), write it to Amazon S3, invoke Lambda, stop processing, or deliver it through an [SMTP relay](eb-relay.md) or another supported destination. For more information about the complete action list, see [Rule actions](eb-rules-actions.md).

1. Use **operational data** from [Mail Manager logging](eb-logging.md) and metrics to inspect traffic policy evaluation results, rule matches, action results, and delivery outcomes.

The flow starts at the source, passes through the ingress point and traffic policy, enters the rule set, and ends in one or more configured outcomes. An ingress point always references one traffic policy and one rule set. You can reuse either resource across ingress points or create separate resources when flows need different controls.

**Note**  
Use `DENY` as the traffic policy default action, and add explicit `ALLOW` statements for the traffic that the ingress point must accept. Using `ALLOW` as the default action is not recommended because it accepts traffic that does not match a `DENY` statement, including traffic that you did not explicitly approve.

## Choosing a Mail Manager use case
<a name="eb-getting-started-use-cases"></a>

The following table maps common customer problems to Mail Manager patterns.


| Use case | Mail Manager pattern | Detailed guidance | 
| --- | --- | --- | 
| Protect and route internet email to hosted mailboxes | Receive email through an open ingress point. Allow only intended recipients, apply security and archive actions, and relay accepted email to Google Workspace, Microsoft 365, or another SMTP server. | [Receive internet email and relay it to hosted mailboxes](eb-ingress-use-cases.md#eb-ingress-use-case-inbound-gateway) | 
| Control email from applications and mail servers | Use an authenticated ingress point, restrict permitted destinations, scan and archive accepted email, and then send it to the internet or an SMTP gateway. | [Send application or mail server email through a managed SMTP pipeline](eb-ingress-use-cases.md#eb-ingress-use-case-authenticated-smtp) | 
| Inspect and isolate suspicious email | Filter sender and connection attributes in the traffic policy. Use Email Add Ons and rule actions to scan accepted email, isolate suspicious content, and stop it before delivery. | [Inspect and isolate suspicious email](eb-ingress-use-cases.md#eb-ingress-use-case-security-gateway) | 
| Retain email for compliance and investigation | Archive selected inbound or outbound email in managed, searchable storage. Search, download, or export matching messages when needed. | [Archive email in transit](eb-ingress-use-cases.md#eb-ingress-use-case-archiving) | 
| Process documents and application requests sent by email | Route dedicated recipient addresses through security checks, store or archive the message, and invoke application logic with Lambda. | [Process documents submitted by email](eb-ingress-use-cases.md#eb-ingress-use-case-document-intake) | 

For more patterns, including email-to-SMS, tenant-isolated flows, and certificate-authenticated partners, see [Ingress point use cases and recommendations](eb-ingress-use-cases.md).

## Reviewing architecture walkthroughs
<a name="eb-getting-started-walkthroughs"></a>

The following AWS Messaging Blog posts show how Mail Manager resources work together in complete inbound, outbound, security, archiving, and application-processing architectures.
+ For a broad introduction to routing and archiving, see [Mail Manager – Amazon SES introduces new email routing and archiving features](https://aws.amazon.com/blogs/messaging-and-targeting/mail-manager-amazon-ses-introduces-new-email-routing-and-archiving-features/) on the AWS Messaging Blog.
+ For inbound delivery to hosted mailboxes, see [How to use SES Mail Manager SMTP Relay action to deliver inbound email to Google Workspace and Microsoft 365](https://aws.amazon.com/blogs/messaging-and-targeting/how-to-use-ses-mail-manager-smtp-relay-action-to-deliver-inbound-email-to-google-workspace-and-microsoft-365/) on the AWS Messaging Blog.
+ For outbound filtering, security scanning, archiving, and delivery, see [Streamlining outbound emails with Amazon SES Mail Manager](https://aws.amazon.com/blogs/messaging-and-targeting/streamlining-outbound-emails-with-amazon-ses-mail-manager/) on the AWS Messaging Blog.
+ For email security patterns, see [How Amazon SES Mail Manager Elevates Email Security and Efficiency](https://aws.amazon.com/blogs/messaging-and-targeting/how-amazon-ses-mail-manager-elevates-email-security-and-efficiency/) on the AWS Messaging Blog.
+ For a multi-tenant document-intake application, see [Build an AI email pipeline with Amazon Bedrock and SES Mail Manager](https://aws.amazon.com/blogs/messaging-and-targeting/build-an-ai-email-pipeline-with-amazon-bedrock-and-ses-mail-manager/) on the AWS Messaging Blog.