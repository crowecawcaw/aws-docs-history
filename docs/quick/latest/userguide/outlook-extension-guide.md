

# AWS Quick Microsoft Outlook extension

The AWS Quick extension for Outlook helps you stay on top of your inbox and calendar without leaving Outlook. Quick helps you focus on what matters, drafts replies grounded in your organization's knowledge, and captures the decisions and action items in your email threads.

You can search for AWS Quick in the Microsoft Outlook app store or visit the [Quick for Outlook Microsoft store page](https://marketplace.microsoft.com/en-us/product/WA200010695) to add the extension.

Key capabilities include:
+ **Prioritize and manage your inbox:** Ask Quick what needs your attention and get your unread email prioritized. Find any email or discussion using natural language search, and move, flag, and file messages with a prompt.
+ **Manage your calendar:** Find the best time to meet with coworkers and schedule meetings in plain language. See what your day looks like and what you need to prepare for.
+ **Draft replies with enterprise context:** Ask about the open email thread and draft replies grounded in your spaces, knowledge bases, connected tools, and the web.
+ **Capture decisions and action items:** Pull the decisions and action items out of email threads so that nothing slips.
+ **Connect your work across tools:** Run flows and use your [connectors](https://docs.aws.amazon.com/quicksuite/latest/userguide/action-connectors.html) to act on an email, such as creating a ticket or logging a meeting outcome in your CRM. Pick up where you left off, such as sharing results from the AWS Quick desktop application by email.
+ **Get personalized replies:** Quick learns your preferences and writing style over time. For more information, see [How memories work](knowledge-graph.md#chat-memory).

**Important**  
The AWS Quick Outlook extension uses generative AI to create and execute code within your Outlook application sandbox. AI can make mistakes and perform inaccurate actions within your Outlook mailbox. No email or content is read when the side panel is closed, and no data is sent to AWS Quick unless you explicitly send a prompt.
AWS Quick does not use your user data for service improvement or for training its underlying large language models (LLMs).

**Note**  
Some features, such as inbox prioritization, calendar management, and email organization, require Microsoft Graph API permissions that must be granted by your administrator. If you are unable to perform these tasks, contact your administrator to ensure the required Graph API permissions have been approved for your organization. For more information, see [Microsoft Outlook extension permissions](deploying-microsoft-outlook-extension.md#outlook-permissions) in the admin guide.

**Note**  
The AWS Quick Microsoft Outlook extension supports two runtimes. On Windows, it uses the Microsoft Edge WebView2 runtime. On macOS, it uses the WebKit2 runtime.  
To understand Office add-in runtimes and install Microsoft Edge WebView2, see [Understanding the Office Add-ins runtime](https://devblogs.microsoft.com/microsoft365dev/understanding-office-add-ins-runtime/) on the Microsoft Developer Blogs website.

**Note**  
When you use the extension, the time AWS Quick spends working on your requests is metered per second and counts toward agent hours. For more information, see the [AWS Quick pricing page](https://aws.amazon.com/quick/pricing/).

## AWS Quick Microsoft Outlook extension usage guidelines
<a name="outlook-usage-guidelines"></a>

As a user, you are responsible for keeping company information safe. The following guidance helps you use AWS Quick apps securely while maintaining data privacy and compliance.

### Conversation retention and accuracy
<a name="outlook-conversation-retention"></a>

AWS Quick keeps each conversation for 365 days. It keeps conversations that you pin or move to a folder for 750 days. You can review and manage your conversation history by choosing the conversation history button in the Outlook extension. For more information about retention periods, see [Usage limits](usage-limits.md).

AWS Quick uses generative AI. You should review responses for accuracy.

Usage of the AWS Quick extension for Microsoft Outlook is subject to the [AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/).

### Security considerations
<a name="outlook-security-considerations"></a>

When you use AWS Quick with email content, remember that responses reflect individual user permissions and content may include information not accessible to all email recipients. It may generate responses that contain sensitive data that can't be publicly shared.

To protect your organization's data, carefully evaluate email usage and plan deployment with data privacy in mind. AWS Quick maintains strict data privacy by not using customer data for service improvements, not using customer data to enhance language models, and not indexing Microsoft Outlook conversations into your company's AWS Quick instance.

## Sample prompts
<a name="outlook-sample-prompts"></a>

The following prompts demonstrate common ways to use Quick within Outlook. You can adapt these to your specific needs.
+ "What needs my attention today? Prioritize my unread emails."
+ "What does my day look like, and what do I need to prepare for?"
+ "Schedule a 30-minute meeting with the contacts in this email thread for next week."
+ "Pull the decisions and action items out of this thread."
+ "Using data from my Quick space, draft a status update email for the leadership team on our quarterly metrics."
+ "Create a ticket from this customer request and reply to let them know we're on it."

**Tip**  
For best results, be specific in your prompts. Include names, dates, and goals. You can also reference your Quick spaces, dashboards, and knowledge bases for personalized results.