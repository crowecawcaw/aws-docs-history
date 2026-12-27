

# Data storage in the AWS assistant

The AWS assistant stores your questions, its responses, and additional context, such as console metadata, to generate responses to your questions and requests. For information about how data is encrypted, see [Data protection in the AWS assistant](data-protection.md). For information about how AWS may use some questions that you ask the AWS assistant and its responses to improve our services, see [Service improvement for the AWS assistant](service-improvement.md). In Limited access, the AWS assistant doesn't store your conversations on AWS servers. For more information, see [Data storage in Limited access](#data-storage-limited-access).

The AWS assistant also stores the response preferences that it remembers for you in the AWS Management Console. For information about how preferences are stored, encrypted, and retained, see [How preferences are stored](memory.md#memory-data).

## AWS Regions where content is processed and stored
<a name="aws-regions-processing-storage"></a>

If you're an AWS IAM Identity Center workforce user, at the Amazon Q Developer Pro tier, your content is stored in the AWS Region where your Amazon Q Developer profile was created only for the following features:
+ Chatting with the AWS assistant in the AWS Management Console
+ Diagnosing console errors with the AWS assistant

When you use any other feature at the Amazon Q Developer Pro tier, your content may be stored and processed in a US Region. If you are using a Q Developer profile in a non-US Region, you can create a service control policy (SCP) to block access to features that store content and perform inference in the US. For an example SCP, see [Example SCP: Deny access outside the Europe (Frankfurt) Region](security-iam-examples.md#scp-example-deny-outside-eu).

For other AWS assistant features, and when using the AWS assistant Free tier, your content is stored in a Region in the US. Data processed during diagnosing console error sessions is stored in US West (Oregon). All other data is stored in US East (N. Virginia). Note the following features that store data differently.

**Note**  
When you use visualizations, your visualizations-related content is stored in a US Region.  
When you create an investigation with Amazon CloudWatch investigations, your content may be stored and processed in other Regions. For more information, see [Security in CloudWatch investigations](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Investigations-Security.html#cross-region-inference) in the *Amazon CloudWatch User Guide*.  
When you use Ops Agent with the AWS assistant, Ops Agent keeps a copy of the chat in the Agent Space for your Ops Agent. For more information, see [What the AWS assistant sends to Ops Agent](ops-agent.md#ops-agent-data-sent).

With cross-Region inference, your requests to the AWS assistant may be processed in a different Region within the geography where your content is stored. For more information, see [Cross-Region inference](cross-region-processing.md#cross-region-inference).

## Data storage in Limited access
<a name="data-storage-limited-access"></a>

When your IAM policy doesn't include the permissions to chat with the AWS assistant, the AWS assistant runs in Limited access and you get answers from public AWS knowledge only. For the required permissions, see [Permissions reference for the AWS assistant](permissions-reference.md). In Limited access, AWS doesn't save your questions or the AWS assistant's responses to your AWS account or keep them on AWS servers, and doesn't use them to train or improve AWS AI services.

Your browser stores your conversation history in encrypted storage on the device you're using. History stays with the browser and console session you're using. It isn't synced across devices, browsers, or browser profiles. If you use multi-session sign-in, each session URL keeps its own history, and signing in with a new session URL starts with an empty one.

Your browser keeps your most recent conversations for up to 30 days and removes them after 30 days of inactivity. You can delete a conversation at any time. Signing out doesn't delete your history. Saving history requires functional cookies. If you decline functional cookies, your history is kept only until you close the browser tab.

When you send a message, the AWS assistant sends your current message and the recent messages from the same conversation to AWS to generate a response. Your conversation list and your other conversations aren't sent.