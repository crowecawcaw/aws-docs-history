

# Enable Connect Customer flow logs in an Amazon CloudWatch log group

By default when you create a new Connect Customer instance, an Amazon CloudWatch log group is created automatically to store the logs for your instance.

**Tip**  
Connect Customer delivers flow logs at least once. They might be delivered again for multiple reasons. For example, a service retry due to an unavoidable failure.

## Step 1: Enable logging for your instance
<a name="enable-contact-flow-logs"></a>

Use the following procedure to check that logging is enabled for your instance.

1. Open the Connect Customer console at [https://console.aws.amazon.com/connect/](https://console.aws.amazon.com/connect/).

1. On the instances page, choose the instance alias. The instance alias is also your **instance name**, which appears in your Connect Customer URL. The following image shows the **Connect Customer virtual contact center instances** page, with a box around the instance alias.  
![The Connect Customer virtual contact center instances page, the instance alias.](https://docs.aws.amazon.com/connect/latest/adminguide/images/instance.png)

1. In the navigation pane, choose **Flows**.

1. Select **Enable Flow logs** and choose **Save**.

## Step 2: Add the Set logging behavior block
<a name="use-set-logging-behavior-block"></a>

Logs are generated only for flows that include a [Set logging behavior](set-logging-behavior.md) block with logging set to enabled. 

You control which flows, or parts of flows, logs are generated for by including multiple **Set logging behavior** blocks and configuring them as needed.

When you use a **Set logging behavior** block to enable or disable logging for a flow, logging is also enabled or disabled for any subsequent flow that a contact is transferred to, even if the flow does not include a **Set logging behavior** block. To avoid logging that persists between flows, enable or disable a **Set logging behavior** block as needed for that specific flow.

**To enable or disable flow logs for a flow**

1. In the flow designer, add a [Set logging behavior](set-logging-behavior.md) block and connect it to another block in the flow.

1. Open the properties for the block. Choose **Enable** or **Disable**.

1. Choose **Save**.

1. If you add a **Set logging behavior** block to a flow that is already published, you must publish it again to start generating logs for it.

## Flow logs for outbound campaigns and journeys
<a name="campaign-flow-logs"></a>

You can enable flow logs for the flows that outbound campaigns and journeys run. Logging for your instance must be enabled, as described in [Step 1: Enable logging for your instance](#enable-contact-flow-logs). Connect Customer writes campaign flow logs to the same CloudWatch log group as the other flow logs for your instance.

**Note**  
Flow logs aren't currently available for event-triggered campaigns.
+ **Campaigns created with the guided campaign builder** – On the campaign setup page, in the **Flow logs** section, select **Enable flow logs**. Connect Customer adds **Set logging behavior** blocks to the flow that it generates for the campaign. Connect Customer then logs every block in that flow. You can't use this setting to enable logging for the contact flow that you choose for voice communication, for other flows in your instance, or for a flow that a recipient is transferred to. The **Flow logs** section isn't available for campaigns that you host externally. To enable or disable flow logs later, edit the campaign. The change applies to communications that Connect Customer sends after you save it.
+ **Journeys** – In the flow designer, add a [Set logging behavior](set-logging-behavior.md) block to the journey flow, set it to **Enable**, and publish the flow. Blocks that run after the **Set logging behavior** block are logged.

Because campaign flows don't run on a contact, their log entries don't include a `ContactId`. Instead, each entry includes a `CustomerProfileId` for the recipient's customer profile and a `RuntimeContext` object with the `CampaignId` and `CampaignRunId`. To trace what happened for one recipient, search the log group for the customer profile ID. Message content isn't logged. For an example entry, see [Data in flow logs stored in an Amazon CloudWatch log group](contact-flow-log-data.md).

**Important**  
A campaign writes a log entry for every block that each recipient passes through. A campaign with a large audience can produce a large number of log entries. You are charged for CloudWatch usage, as described in [Pricing for flow logging](contact-flow-logs-stored-in-cloudwatch.md#pricing-contact-flow-logs). Review your CloudWatch pricing and log retention settings before you enable flow logs for a high-volume campaign.