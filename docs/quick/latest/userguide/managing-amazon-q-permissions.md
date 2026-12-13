

# Managing Amazon Q permissions in AWS Quick

*Amazon Q* is the earlier name for the Generative BI features in AWS Quick Sight, and the console still uses it for these settings. With Amazon Q permissions, you choose whether Generative BI personalizes responses with user metadata, indexes dashboards and visuals for search, and answers questions about dashboards through Dashboard Q&A. The **Amazon Q** tab is also available in AWS Regions that have Generative BI but not the other Quick features, such as flows.

**Important**  
You're charged when Generative BI is active in your account. Dashboard and visual indexing and Dashboard Q&A are among the capabilities that make Generative BI active. You manage both on this tab. For information about stopping these charges, see [Opting out of Generative BI](generative-bi-opt-out.md).

## Managing personalization permissions
<a name="q-manage-personalization-permissions"></a>

With personalized responses, Amazon Q reads information about each user, such as the user's role, location, and prior documents, so that it has more context when it responds. The location and job information come from your IAM Identity Center instance. The setting applies to every user in your account. You can also change it with the [UpdateQPersonalizationConfiguration](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_UpdateQPersonalizationConfiguration.html) API operation.

**To manage personalization permissions**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose the user icon at the top right, and then choose **Manage account**.

1. Under the **Account** section, choose **Amazon Q**.

1. Locate the **Manage personalization permissions** section.

1. Turn on **Personalized responses** to personalize responses, or turn it off to stop personalizing them.

## Managing dashboard and visual indexing for search
<a name="q-manage-dashboard-visual-indexing-for-search"></a>

Amazon Q can index information from dashboards so that users can search for dashboards and their contents across applications.

**To manage dashboard and visual indexing**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose the user icon at the top right, and then choose **Manage account**.

1. Under the **Account** section, choose **Amazon Q**.

1. Locate the **Manage dashboard and visual indexing for search** section.

1. Use the toggle switch next to **Dashboard & visual indexing** to turn this feature on or off.

When this feature is on, Amazon Q can read dashboard metadata and visual information such as keywords, data fields, and refresh times to quickly respond to queries.

## Managing Dashboard Q&A
<a name="q-manage-dashboard-qa"></a>

The Dashboard Q&A feature allows Amazon Q to answer questions about your data without requiring the use of Quick Topics. This provides a more flexible and intuitive way for users to interact with their dashboards.

**To manage Dashboard Q&A**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose the user icon at the top right, and then choose **Manage account**.

1. Under the **Account** section, choose **Amazon Q**.

1. Locate the **Manage Dashboard Q&A** section.

1. Turn on **Dashboard Q&A** to answer questions about dashboards, or turn it off to stop answering them.

When this feature is on, Amazon Q can read dashboard metadata and visual information such as keywords, data fields, and refresh times to quickly respond to queries. This removes the need for predefined Quick Topics.