

# Sending email with Amazon SES

You can set up email sending with Amazon Simple Email Service (Amazon SES) using the Amazon SES console, the Amazon SES Simple Mail Transfer Protocol (SMTP) interface, or the Amazon SES API. You typically use the console to send test emails and manage your sending activity. To send bulk emails, you use either the SMTP interface or the API. For information about Amazon SES email pricing, see [Amazon SES Pricing](https://aws.amazon.com/ses/pricing).
+ If you want to use an SMTP-enabled software package, application, or programming language to send email through Amazon SES, or integrate Amazon SES with your existing mail server, use the Amazon SES SMTP interface. For more information, see [Sending emails programmatically over SMTP](send-using-smtp-programmatically.md).
+ If you want to call Amazon SES by using raw HTTP requests, use the Amazon SES API. For more information, see [Using the Amazon SES API to send email](send-email-api.md).

**Important**  
When you send an email to multiple recipients (recipients are "To", "CC", and "BCC" addresses) and the call to Amazon SES fails, the entire email is rejected and none of the recipients will receive the intended email. Therefore, we recommend that you send an email to one recipient at a time.

Use the following topics to set up and manage email sending:
+ [Using configuration sets in Amazon SES](using-configuration-sets.md) – Apply rules to the emails you send through Amazon SES.
+ [Using SMTP to send email](send-email-smtp.md) – Send email through the Amazon SES SMTP interface from an application, a software package, or your existing mail server.
+ [Using the Amazon SES API to send email](send-email-api.md) – Send formatted or raw email by calling the Amazon SES API directly, or through an AWS SDK or the AWS CLI.
+ [Using message threading for automatic replies](message-threading.md) – Process replies to email sent through Amazon SES with a Mail Manager rule set.
+ [Using configuration overrides in Amazon SES](configuration-overrides.md) – Change selected settings, such as open and click tracking, for an individual email sending request.
+ [Using templates to send personalized email with the Amazon SES API](send-personalized-email-api.md) – Use the Amazon SES `CreateEmailTemplate`, `SendEmail`, and `SendBulkEmail` operations to send personalized messages.
+ [Email format, headers and attachments](header-fields.md) – Learn the format of email messages, the header fields that Amazon SES accepts, and how to work with attachments.
+ [Sending test emails in Amazon SES with the simulator](send-an-email-from-console.md) – Use the Amazon SES console to send a test email.
+ [Production access and sending limits](request-production-access.md) – Move your account out of the Amazon SES sandbox, and increase your sending quotas.
+ [Tenants](tenants.md) – Isolate, monitor, and manage email sending across multiple tenants.
+ [Using Global endpoints in Amazon SES](global-endpoints.md) – Distribute your outbound email across two AWS Regions, so that Amazon SES shifts traffic away from a Region that experiences an impairment.
+ [Amazon SES and security protocols](security-protocols.md) – Review the security protocols that Amazon SES supports.