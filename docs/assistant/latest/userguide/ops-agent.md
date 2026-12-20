

# Chat with Ops Agent in the AWS assistant

With the AWS assistant, you can take advantage of the features and capabilities of Ops Agent in your account and get the answer in the chat. For more information about Ops Agent, see [About AWS Ops Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent.html) in the *AWS Ops Agent User Guide*.

The AWS assistant sends a question to Ops Agent when you ask it to use your Ops Agent. If you allow the AWS assistant to use your Ops Agent by default, the AWS assistant also sends investigations that need telemetry, logs, and recent changes looked at together, for example **Why do my checkout tasks keep restarting since 14:00?** The AWS assistant answers lookups and general questions itself.

Ops Agent works in an Agent Space, the Ops Agent resource that defines which AWS accounts and resources Ops Agent can access. For more information, see [Agent Spaces](https://docs.aws.amazon.com/devopsagent/latest/userguide/aws-devops-agent-security.html#agent-spaces) in the *AWS Ops Agent User Guide*.

To send a question, the AWS assistant first starts a chat in the Agent Space for your Ops Agent with the Ops Agent `aidevops:CreateChat` operation. It then sends the question with the `aidevops:SendMessage` operation. It makes these calls as you, with your AWS Identity and Access Management (IAM) permissions. To control this access, see [Example – Deny Ops Agent access](security-iam-examples.md#iam-example-deny-ops-agent).

Before it sends your first question to Ops Agent, the AWS assistant shows a disclosure and asks you to allow it. Your choice applies to future conversations. If you don't allow it, the AWS assistant answers the question itself, and it asks again only when you ask it to use your Ops Agent. To change your choice later, see [Change your default Ops Agent preferences](#ops-agent-default).

The AWS assistant labels answers that come from Ops Agent.

**Topics**
+ [Getting started with Ops Agent in the AWS assistant](#ops-agent-getting-started)
+ [What the AWS assistant sends to Ops Agent](#ops-agent-data-sent)
+ [Change your default Ops Agent preferences](#ops-agent-default)
+ [Content used for service improvement](#ops-agent-service-improvement)
+ [Viewing data from connected accounts in Ops Agent answers](#ops-agent-cross-account)
+ [Delete Ops Agent conversations and data](#ops-agent-deletion)
+ [Ops Agent pricing](#ops-agent-billing)

## Getting started with Ops Agent in the AWS assistant
<a name="ops-agent-getting-started"></a>

To get started, set up Ops Agent, add permissions, and then ask a question.

Your IAM identity needs permission to chat with the AWS assistant and to use Ops Agent. The AWS assistant needs `q:PassRequest`, plus `aidevops:ListAgentSpaces`, `aidevops:GetAgentSpace`, `aidevops:ListAssociations`, `aidevops:CreateChat`, and `aidevops:SendMessage`. For the chat permissions, see [Allow users to chat with the AWS assistant](security-iam-examples.md#iam-example-chat). For the Ops Agent permissions, see [Ops Agent IAM permissions](https://docs.aws.amazon.com/devopsagent/latest/userguide/aws-devops-agent-security-devops-agent-iam-permissions.html) in the *AWS Ops Agent User Guide*.

1. Set up Ops Agent in your account. For instructions, see [Getting started with AWS Ops Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/getting-started-with-aws-devops-agent.html) in the *AWS Ops Agent User Guide*.

1. Add the AWS assistant and Ops Agent permissions to your IAM identity.

1. In the AWS assistant, ask it to use your Ops Agent. For example, enter **Ask my Ops Agent why my checkout tasks keep restarting**.

1. When the AWS assistant asks whether to send your requests to Ops Agent, choose **Allow**.

The AWS assistant then sends your question to Ops Agent and labels the answer as coming from Ops Agent. If your IAM identity is missing a permission, the AWS assistant tells you that you don't have the permissions to use Ops Agent.

## What the AWS assistant sends to Ops Agent
<a name="ops-agent-data-sent"></a>

The AWS assistant doesn't send your questions or any part of your conversation to Ops Agent until you allow it. If you don't have Ops Agent set up, or if you don't allow it, nothing from your conversation is sent to Ops Agent. Before you allow it, the AWS assistant can look up which Ops Agent Agent Spaces you can use, so that it can offer one.

After you allow it, the AWS assistant starts a chat in the Agent Space for your Ops Agent. The chat holds each message that the AWS assistant sends for you, and the answers from Ops Agent. A message can include details from your current AWS assistant conversation, such as the AWS Region, resource names, and a time range.

Every message that the AWS assistant sends ends with the following line:

`Message sent by AWS assistant on behalf of a user from account {{account-id}}`

The {{account-id}} is the ID of the AWS account where you use the AWS assistant. The line doesn't include your user name or IAM role.

According to the *AWS Ops Agent User Guide*, chats are shared within the Agent Space and are visible to all users who have access to that Agent Space. For more information, see [Accessing Chat](https://docs.aws.amazon.com/devopsagent/latest/userguide/working-with-devops-agent-on-demand-devops-tasks.html#accessing-chat) in the *AWS Ops Agent User Guide*.

The data retention of Ops Agent applies to these chats, not the data retention of the AWS assistant. For more information, see [How AWS Ops Agent deletes your data](https://docs.aws.amazon.com/devopsagent/latest/userguide/deleting-an-agent-space.html#how-aws-ops-agent-deletes-your-data) in the *AWS Ops Agent User Guide*.

## Change your default Ops Agent preferences
<a name="ops-agent-default"></a>

The AWS assistant saves your Ops Agent preferences for your identity in the current AWS account: your IAM principal, or your IAM Identity Center user if you sign in with IAM Identity Center. Other users in the account have their own preferences, and so does your identity in other accounts. Each user allows Ops Agent once, before their first Ops Agent question.

**Tip**  
To have the AWS assistant send investigations to Ops Agent without being asked each time, ask it to use your Ops Agent by default. Without a default, it uses Ops Agent only when you ask for it.

To change a preference, ask the AWS assistant in the chat. For example:
+ To make your Ops Agent the default, ask the AWS assistant to use it by default.
+ To stop using the default, ask the AWS assistant to stop using your Ops Agent by default.
+ To withdraw your permission, ask the AWS assistant to stop using your Ops Agent. The AWS assistant shows the disclosure again the next time you ask it to use Ops Agent. Withdrawing your permission doesn't delete chats that the AWS assistant already started in the Agent Space for your Ops Agent.

## Content used for service improvement
<a name="ops-agent-service-improvement"></a>

If you use the AWS assistant at the Free tier, without an Amazon Q Developer Pro subscription, certain content might be used for service improvement, including answers that Ops Agent returns through the AWS assistant. For more information about opting out, see [Service improvement for the AWS assistant](service-improvement.md).

## Viewing data from connected accounts in Ops Agent answers
<a name="ops-agent-cross-account"></a>

Ops Agent works within an Agent Space. The Agent Space can include other AWS accounts that your administrators connected to it. For more information about connecting accounts, see [Connecting multiple AWS Accounts](https://docs.aws.amazon.com/devopsagent/latest/userguide/configuring-integrations-and-knowledge-connecting-multiple-aws-accounts.html) in the *AWS Ops Agent User Guide*.

Ops Agent can include data from any account that your administrators connected to the Agent Space in its answer. Ops Agent reads that data with its own roles. It doesn't use your IAM permissions. So you can see information about resources in an account that you can't access directly.

The AWS assistant stores the answer from Ops Agent as part of your AWS assistant conversation, in the account and Region where you use the AWS assistant. See [Data storage in the AWS assistant](data-storage.md).

If you administer an Agent Space, review which accounts you connect to it and who can use Ops Agent. To stop the AWS assistant from using Ops Agent for a user, even one who has Ops Agent permissions, see [Example – Deny Ops Agent access](security-iam-examples.md#iam-example-deny-ops-agent).

## Delete Ops Agent conversations and data
<a name="ops-agent-deletion"></a>

The AWS assistant and Ops Agent each keep their own copy of a conversation.

The following list names each deletion scenario and explains what happens to your data:

Deleting in the AWS assistant  
The AWS assistant deletes its copy of the conversation. It doesn't delete the chat that it started in the Agent Space for your Ops Agent. That chat stays in Ops Agent, and the data retention of Ops Agent applies to it. For who can see it, see [What the AWS assistant sends to Ops Agent](#ops-agent-data-sent).

Deleting in Ops Agent  
You can't delete a single chat in Ops Agent. Archiving a chat hides it from the default list but doesn't delete it, and others with access to the Agent Space can still read it. Deleting the Agent Space removes its chats. This doesn't delete your AWS assistant conversation. For instructions on deleting an Agent Space, see [Deleting an Agent space](https://docs.aws.amazon.com/devopsagent/latest/userguide/deleting-an-agent-space.html) in the *AWS Ops Agent User Guide*.

Cross-account data  
Data from other accounts in an answer is part of your AWS assistant conversation. When you delete the conversation, the AWS assistant deletes that data. The source data stays in the connected accounts.

Free tier content  
Deleting a conversation doesn't change content that was already used for service improvement. See [Service improvement for the AWS assistant](service-improvement.md).

Deleting your account  
When you delete your account, the AWS assistant data and the Ops Agent data for the account are deleted.

## Ops Agent pricing
<a name="ops-agent-billing"></a>

For information about Ops Agent charges, see [AWS Ops Agent pricing on the AWS website (aws.amazon.com)](https://aws.amazon.com/devops-agent/pricing/). The AWS assistant doesn't charge you to use your Ops Agent. Your Ops Agent might charge your AWS account for the work it does on your requests.