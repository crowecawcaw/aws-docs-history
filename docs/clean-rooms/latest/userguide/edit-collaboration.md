

# Editing collaborations

As a collaboration creator, you can edit the different parts of a collaboration.

For information about how to edit a collaboration using the AWS SDKs, see the [AWS Clean Rooms API Reference](https://docs.aws.amazon.com/clean-rooms/latest/apireference/Welcome.html).

**Topics**
+ [Editing collaboration name and description](#edit-name-descrip)
+ [Updating collaboration analytics engine](#change-collab-analytics-engine)
+ [Turning off log storage](#turn-off-log-storage)
+ [Editing collaboration logs settings](#edit-logs-settings)
+ [Editing collaboration tags](#edit-collab-tags)
+ [Editing membership tags](#edit-membership-tags)
+ [Adding a new member](#add-new-member)
+ [Editing existing member abilities](#edit-member-abilities)
+ [Editing collaboration auto-approval settings](#edit-auto-approval)
+ [Editing associated table tags](#edit-associated-table-tags)
+ [Editing analysis template tags](#edit-analysis-template-tags)
+ [Editing differential privacy policy tags](#edit-dp-policy-tags)

## Editing collaboration name and description
<a name="edit-name-descrip"></a>

After you create the collaboration, you can only edit the collaboration name and description.

**To edit the collaboration name and description**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that you created.

1. On the collaboration detail page, choose **Actions**, and then choose **Edit collaboration**. 

1. On the **Edit collaboration** page, for **Details**, edit the **Name** and **Description** of the collaboration.

1. Choose **Save changes**.

## Updating collaboration analytics engine
<a name="change-collab-analytics-engine"></a>

After you create the collaboration, you can change the analytics engine from AWS Clean Rooms SQL to Spark.

**Note**  
Changing the analytics engine from AWS Clean Rooms SQL to Spark might break existing workflows.

**To update the collaboration analytics engine**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that you created.

1. On the collaboration detail page, choose **Actions**, and then choose **Edit collaboration**. 

1. Choose **Save changes**.

## Turning off log storage
<a name="turn-off-log-storage"></a>

If you have enabled **Analysis logging**, you can edit whether the analysis logs are stored in your Amazon CloudWatch Logs account.

**To turn off log storage**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that has analysis logging turned on.

1. On the collaboration detail page, choose **Actions**, and then choose **Turn off log storage**. 
**Note**  
A warning appears, indicating the following:  
New queries will no longer be logged to your CloudWatch Logs account.
Existing logs will be preserved according to your current retention settings.
If you reactivate logging in the future, it will only apply to queries made after reactivation.
This change affects only your logs. Other team members' logging settings remain unchanged.

1. Choose **Turn off**.

## Editing collaboration logs settings
<a name="edit-logs-settings"></a>

If you have enabled **Query logging**, you can edit whether the query logs are stored in your Amazon CloudWatch Logs account.

**To edit collaboration logs settings**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that you created.

1. On the collaboration detail page, do one of the following:
   + Choose **Actions**, and then choose **Edit logs settings**. 
   + On the **Logs** tab, choose **Edit logs settings**.

1. On the **Edit logs settings modal**, for **Log storage in Amazon CloudWatch Logs**:
   + If you don't want logs relevant to you to be stored in your Amazon CloudWatch Logs account, choose **Turn oﬀ**.
   + If you do want logs relevant to you to be stored in your Amazon CloudWatch Logs account, choose **Turn on**.

     You can only receive logs for queries that you initiated or that contain your data.

     The member who can receive results also receives logs for all queries run in a collaboration, even if their data isn't accessed in a query.

     1. Under **Supported log types**, choose from the log types the collaboration creator has chosen to support:
        + If you want to receive logs generated from SQL queries, choose the **Logs from queries** checkbox.
        + If you want to receive logs generated from jobs using PySpark, choose the **Logs from jobs** checkbox.

1. Choose **Save changes**.

**Note**  
After you turn on logging, it can take a few minutes for log storage to be set up and start receiving logs in Amazon CloudWatch Logs. During this brief period, the member who can query might run queries that don't actually send logs.

## Editing collaboration tags
<a name="edit-collab-tags"></a>

As a collaboration creator, after you have created a collaboration, you can manage the tags on the collaboration resource.

**To edit the collaboration tags**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that you created.

1. Choose one of the following:
   + If you are the collaboration creator and a member of the collaboration, choose the **Details** tab.
   + If you are the collaboration creator but not a member of the collaboration, scroll down the page to the **Tags** section.

1. For **Collaboration details**, choose **Manage tags**.

1. On the **Manage tags** page, you can do the following:
   + To remove a tag, choose **Remove**.
   + To add a tag, choose **Add new tag**.
   + To save your changes, choose **Save changes**

## Editing membership tags
<a name="edit-membership-tags"></a>

As a collaboration creator, after you have created a collaboration, you can manage the tags on the membership resource.

**To edit the membership tags**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that you created.

1. Choose the **Details** tab.

1. For **Membership details**, choose **Manage tags**.

1. On the **Manage membership tags** page, you can do the following:
   + To remove a tag, choose **Remove**.
   + To add a tag, choose **Add new tag**.
   + To save your changes, choose **Save changes**.

## Adding a new member
<a name="add-new-member"></a>

For more information, see [Adding a new member to a collaboration](change-requests.md#add-new-member-change-request).

## Editing existing member abilities
<a name="edit-member-abilities"></a>

For more information, see [Updating member abilities](change-requests.md#update-member-abilities-change-request).

## Editing collaboration auto-approval settings
<a name="edit-auto-approval"></a>

For more information, see [Editing collaboration auto-approval settings](change-requests.md#edit-auto-approval-settings).

## Editing associated table tags
<a name="edit-associated-table-tags"></a>

As a collaboration creator, after you associate tables to a collaboration, you can manage the tags on the associated table resource.

**To edit the associated table tags**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that you created.

1. Choose the **Tables** tab.

1. For **Tables associated by you**, choose a table.

1. On the configured table detail page, for **Tags**, choose **Manage tags**.

   On the **Manage tags** page, you can do the following:
   + To remove a tag, choose **Remove**.
   + To add a tag, choose **Add new tag**.
   + To save your changes, choose **Save changes**.

## Editing analysis template tags
<a name="edit-analysis-template-tags"></a>

As a collaboration creator, after you have created a collaboration, you can manage the tags on the analysis template resource.

**To edit the analysis template tags**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that you created.

1. Choose the **Templates** tab.

1. In the **Analysis templates** table, choose the analysis template.

1. On the analysis template table detail page, scroll down to the **Tags** section.

1. Choose **Manage tags**.

1. On the **Manage tags** page, you can do the following:
   + To remove a tag, choose **Remove**.
   + To add a tag, choose **Add new tag**.
   + To save your changes, choose **Save changes**.

## Editing differential privacy policy tags
<a name="edit-dp-policy-tags"></a>

As a collaboration creator, after you have created a collaboration, you can manage the tags on the analysis template resource.

**To edit the differential privacy policy tags**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that contains the differential privacy policy you want to edit.

1. Choose the **Tables** tab.

1. On the **Tables** tab, choose the **Manage tags**.

1. On the **Manage tags** page, you can do the following:
   + To remove a tag, choose **Remove**.
   + To add a tag, choose **Add new tag**.
   + To save your changes, choose **Save changes**.