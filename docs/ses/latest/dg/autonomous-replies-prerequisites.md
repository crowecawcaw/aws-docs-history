

# Before you begin: prerequisites and considerations

Read this section before you run the setup wizard.

Some items decide which choices the wizard offers you, and a few can't be changed without running the setup again.

## Prerequisites
<a name="autonomous-replies-prerequisites-list"></a>

The following table lists what you need before you run the setup wizard.


| Prerequisite | Applies to | Details | 
| --- | --- | --- | 
| An SES pricing plan | Setup wizard and dashboard | To use the setup wizard and the dashboard, subscribe to an SES pricing plan (Essentials, Pro, or Enterprise) in the Region. On à la carte pricing, the console shows **View pricing plans** instead of the wizard. Without a pricing plan, you can still turn on message threading and add the Reply action yourself. Use the Amazon SES and Mail Manager APIs, the AWS CLI, or the AWS SDKs. | 
| A supported Region | All | Autonomous Replies is available in all AWS Regions where Amazon SES is available. However, each reply engine works only in the Regions where its service is available. To have replies written by an agent, the Amazon Bedrock AgentCore harness or AgentCore Runtime must be available in the Region. For more information about the Regions where Amazon Bedrock AgentCore is available, see [Supported AWS Regions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html) in the *Amazon Bedrock AgentCore Developer Guide*. To have replies written by a Lambda function, AWS Lambda must be available in the Region. For more information about the Regions where AWS Lambda is available, see [AWS Lambda endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/lambda-service.html) in the *Amazon Web Services General Reference*. | 
| Production access | Testing with real recipients | In the SES sandbox, you can send only to verified addresses, within the sandbox sending limits. Automatic replies are subject to the same limits. To send at production scale, request production access. For more information about requesting production access, see [Request production access (Moving out of the Amazon SES sandbox)](request-production-access.md). | 
| A verified identity | All | SES sends every automatic reply from a verified identity. The wizard can verify a new domain or email address for you, or you can choose one you already verified. To receive email at an address, the identity must be a domain you own. | 
| A custom MAIL FROM domain (recommended) | Replies to email you send | We recommend a custom MAIL FROM domain for the sending identity, but it isn't required. SES builds the `Reply-To` address of each message you send on the custom MAIL FROM domain of the sending identity. If the identity has no custom MAIL FROM domain, or its status isn't **Success**, SES builds the `Reply-To` address on the default SES MAIL FROM domain instead, which is a domain that SES owns rather than your own domain. To keep the reply address on your own domain, set up a custom MAIL FROM domain for the identity and confirm that its status is **Success** before you send. For more information about custom MAIL FROM domains, see [Using a custom MAIL FROM domain](mail-from.md). Setting up a reply address on your MAIL FROM domain doesn't change the Mail Exchange (MX) record of your main domain. | 
| A deployed agent, or a Lambda function | All | If an agent writes the replies, it must already be deployed as an Amazon Bedrock AgentCore harness or on Amazon Bedrock AgentCore Runtime. Deploy it in the same AWS account and Region as your SES resources. The Autonomous replies setup wizard does not create agents. If a Lambda function writes the replies, you can choose an existing function in the same account and Region, or let the wizard create one with starter code. | 
| A Route 53 hosted zone (optional) | Email you receive, and email you send and receive | To have the wizard publish the MX record for your receiving domain, the domain's public hosted zone must be in Amazon Route 53 in the same account. The wizard offers to publish the MX record when it creates a new ingress endpoint for a domain identity. Otherwise, you publish the MX record yourself after setup. | 
| IAM permissions | All | The user who runs the wizard needs permission to create and update several resources. These include SES identities and configuration sets, Mail Manager archives, traffic policies, rule sets, and ingress endpoints, IAM roles and policies, and, if selected, Lambda functions and Route 53 records. | 

## Considerations
<a name="autonomous-replies-considerations"></a>

Decide the following before you run the setup. Each one changes what you choose in the wizard, or how you send afterward:
+ **Use a dedicated configuration set.** Message threading applies to every message sent with the configuration set, and SES replaces the `Reply-To` header of each one with its own threaded address, including on Raw messages that already carry a `Reply-To` header. Send the email you want answered with its own configuration set. Send email that must keep your own `Reply-To` address, for example to route replies to a mailbox that a person reads, with a configuration set that doesn't have threading turned on.
+ **Decide whether to make it the default.** Choosing **Use as default configuration set** threads and answers every send from the identity that doesn't name a configuration set. Leave it cleared if other applications send from the same identity, because their email would also get a threaded `Reply-To` address that replaces any `Reply-To` they set, so replies to it would go to your reply engine.
+ **Receive on a subdomain.** To answer new email sent to an address, the domain's MX record must point at the Mail Manager ingress endpoint, which routes all mail for that domain to the endpoint. Use a dedicated subdomain, such as `replies.example.com`, so the rest of your mail keeps flowing as before. The wizard doesn't publish an MX record for an email address identity, because that would point the whole domain at the endpoint.
+ **Turn on archiving if your reply engine needs earlier answers.** Each message is a separate invocation of the agent or function. The reply engine always receives the current message, which usually quotes the earlier ones, and the context saved on earlier turns, merged with the newest value for each key winning. It receives the emails SES sent earlier in the conversation, in `previousReplies`, only when the conversation is trusted, the `Reply-To` address equals the `From` address, and the configuration set archives to an active Mail Manager archive. If your reply engine needs earlier messages, keep **Store the messages of every conversation** turned on.

## Pricing
<a name="autonomous-replies-pricing"></a>

The Autonomous Replies console experience has two parts. The setup wizard creates and connects every resource in one flow. The dashboard shows the status of your resources and your reply results in one place.

You have the console experience when your account has an SES pricing plan (Essentials, Pro, or Enterprise) in the Region.

If you move to à la carte pricing after setup, your replies keep working, because the resources stay in your account. You lose the setup wizard and the dashboard. You then manage the resources in the Amazon SES and Mail Manager consoles and APIs, and you watch the `ReplySent`, `ReplySkipped`, and `ReplyFailed` metrics in Amazon CloudWatch.

On à la carte pricing, you can still set up Autonomous Replies by creating the underlying resources yourself. These resources, a configuration set with message threading and a Mail Manager rule set with a Reply action, work on any pricing model. Use the Amazon SES and Mail Manager APIs, the AWS CLI, an AWS SDK, or a coding agent. See [Setting up Autonomous Replies with a coding agent](autonomous-replies-agent-setup.md) for steps and [Resources that Autonomous Replies sets up](autonomous-replies-how-it-works.md#autonomous-replies-resources) for what to create.

Autonomous Replies adds no separate charge. You pay standard rates for the underlying resources it uses: outbound email for your messages and the automatic replies, Mail Manager inbound processing, ingress endpoints, and, if enabled, Mail Manager Archiving. You also pay for the Amazon Bedrock AgentCore or Lambda usage of your reply engine. For more information about pricing, see [Amazon SES pricing](https://aws.amazon.com/ses/pricing/).