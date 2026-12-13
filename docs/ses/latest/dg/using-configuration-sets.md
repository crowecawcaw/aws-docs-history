

# Using configuration sets in Amazon SES

Configuration sets are groups of rules that you can apply to your verified identities. A verified identity is a domain, subdomain, or email address you use to send email through Amazon SES. When you apply a configuration set to an email, all of the rules in that configuration set are applied to the email.

You can use configuration sets to apply the following types of rules to your email sending and can contain one, both, or neither of these types:
+ *Event destinations* – Allow you to publish email sending metrics, including the numbers of sends, deliveries, opens, clicks, bounces, and complaints to other AWS products for each email you send. For example, you can send your email metrics to an Amazon Data Firehose destination, and then analyze it using Amazon Managed Service for Apache Flink. Alternatively, you can send bounce and complaint information to Amazon SNS and receive notifications immediately when those events occur. For more information, see [Creating Amazon SES event destinations](event-destinations-manage.md).
+ *IP pool management* – If you lease dedicated IP addresses to use with Amazon SES, you can create groups of these addresses called *dedicated IP pools* to be used for sending specific types of email. For example, you can associate these dedicated IP pools with configuration sets and use one for sending marketing communications, and another for sending transactional emails. Your sender reputation for transactional emails is then isolated from that of your marketing emails. For more information, see [Assigning IP pools in Amazon SES](managing-ip-pools.md).

To associate a configuration set with a verified identity can be done in the following ways:
+ Include a reference to the configuration set in the headers of the email. For more information about specifying configuration sets in your emails, see [Specifying a configuration set when you send email](#using-configuration-sets-in-email).
+ Specify an existing configuration set to be used as the identity's *default configuration set*, either at the time of identity creation, or later while editing a verified identity. See [Understanding default configuration sets](managing-configuration-sets.md#default-config-sets).

To use your own domain for open and click tracking, see [Configuring custom domains to handle open and click tracking](configure-custom-open-click-domains.md). To export reputation metrics for a configuration set, see [Viewing and exporting reputation metrics](configuration-sets-export-metrics.md).

## Specifying a configuration set when you send email
<a name="using-configuration-sets-in-email"></a>

To use a configuration set when sending an email, you must pass the name of the configuration set in the headers of the email. All of the Amazon SES email sending methods—including the [AWS CLI](https://aws.amazon.com/cli), the [AWS SDKs](https://aws.amazon.com/tools/#sdk), and the [Amazon SES SMTP interface](send-email-smtp.md)—allow you to pass a configuration set in the headers of the email you send.

If you are using the [SMTP interface](send-email-smtp.md) or the [`SendRawEmail` API operation](/ses/latest/APIReference/API_SendRawEmail.html), you can specify a configuration set by including the following header in your email (replacing `{{ConfigSet}}` with the name of the configuration set you want to use):

```
X-SES-CONFIGURATION-SET: {{ConfigSet}}
```

This guide includes code examples for sending email using the AWS SDKs and the Amazon SES SMTP interface. Each of these examples includes a method of specifying a configuration set. To see step-by-step procedures for sending emails that include references to configuration sets, see the following: 
+ [Sending email through Amazon SES using an AWS SDK](send-an-email-using-sdk-programmatically.md)
+ [Using SMTP to send email](send-email-smtp.md)

**Topics**
+ [Specifying a configuration set when you send email](#using-configuration-sets-in-email)
+ [Creating configuration sets in SES](creating-configuration-sets.md)
+ [Managing configuration sets in Amazon SES](managing-configuration-sets.md)