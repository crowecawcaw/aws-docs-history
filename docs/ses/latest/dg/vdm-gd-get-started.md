

# Getting started with global deliverability

To start using global deliverability, you enable it from the Virtual Deliverability Manager Settings page in the Amazon SES console. After enabling, you select which of your verified sending domains to monitor.

## Enabling global deliverability using the Amazon SES console
<a name="vdm-gd-get-started-console"></a>

**To enable global deliverability using the Amazon SES console**

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the left navigation pane, choose **Settings** under **Virtual Deliverability Manager**.

1. In the **Global deliverability** panel, choose **Enable global deliverability**.

1. In the confirmation dialog, review the subscription details and choose **Enable global deliverability**.

   The subscription includes monitored domains, dedicated IP monitoring, and inbox placement tests. For pricing details, see [Amazon SES Pricing](https://aws.amazon.com/ses/pricing/).

1. After enabling, choose **Edit domains** to select which of your verified sending domains to monitor.

## Requirements and when data appears
<a name="vdm-gd-get-started-requirements"></a>

Data for your monitored domains doesn't depend on the Virtual Deliverability Manager engagement tracking or optimized shared delivery settings. Those settings are part of the Amazon SES deliverability settings and are separate from the global deliverability subscription, so your monitored domains get data with both of them turned off. For more information about these settings, see [Virtual Deliverability Manager settings](vdm-settings.md).

Data for monitored domains comes from the mailboxes of a sample of recipients at major mailbox providers, not from all of the email that you send. The amount of data for a domain depends on how many of its recipients are sample recipients. A domain can have little or no data even if it sends a large volume of email.

After you add a domain, its data can take up to 6 hours to appear. After that, a monitored domain can still show no data, or a message that the domain doesn't have enough sending volume to generate statistics, when the sample hasn't observed enough email from the domain. No data on its own doesn't indicate a problem with your sending.

To check inbox placement for your email directly, use inbox placement tests, which send your email to seed accounts and don't depend on the sample. For more information, see [Inbox placement tests](vdm-gd-inbox-placement-tests.md). For metrics from all of your Amazon SES sending, see [Virtual Deliverability Manager dashboard](vdm-dashboard.md).

## Disabling global deliverability
<a name="vdm-gd-disable"></a>

**To disable global deliverability using the Amazon SES console**

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the left navigation pane, choose **Settings** under **Virtual Deliverability Manager**.

1. In the **Global deliverability** panel, choose **Disable global deliverability**.

1. In the confirmation dialog, enter `disable` in the confirmation field, and then choose **Disable global deliverability**.

**Important**  
Disabling global deliverability removes access to campaign analytics, inbox placement testing, and reputation monitoring.