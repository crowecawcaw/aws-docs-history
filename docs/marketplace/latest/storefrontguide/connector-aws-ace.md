

# AWS ACE connector

The AWS Partner Customer Engagement (ACE) connector syncs co-selling opportunities between AWS Marketplace Storefront and the co-selling program of the AWS Partner Network (APN).

## Prerequisites
<a name="aws-ace-prerequisites"></a>
+ An active AWS Partner Network (APN) membership.
+ Enrollment in the ACE program.
+ The Owner or Admin role at the organization level.

## To connect AWS ACE
<a name="aws-ace-to-connect-aws-ace"></a>

The AWS Partner Central ACE Integration wizard has 3 steps: **Connect**, **Generate keys**, and **Configure**. Each step shows a status: **Pending** (not run yet), **Successful** (it worked), or **Failed** (it didn't work).

1. In the top-right corner, choose your profile avatar, choose **Organization Settings**, then choose the **Connectors** tab.

1. Find **AWS ACE** and choose **Connect**.

1. Choose the account you want to connect.

1. Choose **Save**.

## Configuration
<a name="aws-ace-configuration"></a>

After you connect, the wizard moves to the **Generate keys** step.

### Generate keys
<a name="aws-ace-generate-keys"></a>

On the **Generate keys** step, the connector issues an API key and a universally unique identifier (UUID). The connector issues keys only once. So after you generate them, the **Generate Keys** button is unavailable.

### Configure
<a name="aws-ace-configure-step"></a>

On the **Configure** step, set the sync behavior. The following table describes the settings.


| Setting | Description | 
| --- | --- | 
| Sync Mode | Choose a Sync Mode, for example CRM Unidirectional (CRM > ACE). | 
| Unidirectional Sync | To restrict the connector to a one-way flow, select Unidirectional Sync. | 
| Sync frequency | Real-time or scheduled (hourly, daily) | 
| Opportunity stage mapping | Map your pipeline stages to ACE stages | 
| Auto-accept referrals | Automatically accept inbound opportunities from AWS | 

## What syncs
<a name="aws-ace-what-syncs"></a>


| Direction | Data | 
| --- | --- | 
| Storefront → ACE | New opportunities, stage updates, revenue changes, close dates | 
| ACE → Storefront | Inbound referrals, AWS feedback, opportunity status changes | 

## To view sync logs
<a name="aws-ace-to-view-sync-logs"></a>

1. In the ACE connector settings, choose **Logs**.

1. Review the sync history. It includes the following:
   + Timestamp
   + Direction (inbound or outbound)
   + Record count
   + Status (success or error)
   + Error details (if applicable)

## Troubleshooting
<a name="aws-ace-troubleshooting"></a>


| Issue | Resolution | 
| --- | --- | 
| Connection test fails | Verify your account is active and APN membership is current | 
| Opportunities not syncing | Check sync frequency setting and connector status | 
| Duplicate opportunities | Verify field mapping for opportunity ID matching | 

## Related topics
<a name="aws-ace-related-topics"></a>
+ [Managing co-selling opportunities](marketplace-coselling-partners.md#managing-co-selling-opportunities)
+ [Connector overview](connectors-overview.md)