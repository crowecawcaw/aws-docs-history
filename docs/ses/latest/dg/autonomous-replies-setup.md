

# Setting up Autonomous Replies with the setup wizard

The setup wizard has five steps. It shows a traffic-flow diagram as you go, so you can see how email moves between your application, SES, and your reply engine. The wizard creates the configuration set, rule set, IAM role, and other resources your setup needs, and connects them, so you don't create each one yourself.

To open the setup wizard, complete the following steps:

1. In the Amazon SES console, choose the Region where you want to set up Autonomous Replies.

1. In the navigation pane, choose **Autonomous replies**.

1. On the overview page, choose **Get started**.

If the console shows **Subscribe to an SES pricing plan to use Autonomous replies**, choose **View pricing plans** to subscribe, then open the wizard again.

**Note**  
Before you start, read [Before you begin: prerequisites and considerations](autonomous-replies-prerequisites.md). It lists what you need in place, such as a verified identity and a deployed agent or Lambda function, and the choices that affect your setup.

## Step 1: Choose which email to answer
<a name="autonomous-replies-setup-step1"></a>

Choose which email gets an automatic reply. This choice also decides which resources the setup creates in the following steps.


| Option | Answers | Resources created | 
| --- | --- | --- | 
| Email you send | People who reply to your campaigns, newsletters, and notifications. For example, a customer replies to a sale email to ask whether a product comes in their size. | A configuration set with message threading, and a reply rule set. The setup creates no receiving address. | 
| Email you receive | New email sent to an address on your domain, such as `bookings@example.com`. For example, a patient emails a clinic to book a check-up. | A configuration set that sends the reply, and a Mail Manager ingress endpoint with its traffic policy and rule set. | 
| Email you send and receive | Both of the preceding options, in one setup. For example, a store answers replies to its order notices and questions sent to its help address with the same agent. | A configuration set with message threading, and an ingress endpoint with its traffic policy and rule set. | 

Each run of the wizard sets up one of these options. To answer another type of email later, run the setup again. Choose an option, then choose **Next**.

## Step 2: Choose who writes the replies
<a name="autonomous-replies-setup-step2"></a>

Under **Replies written by**, choose the reply engine that writes the answers. You can use one of two kinds of reply engine:
+ An agent on Amazon Bedrock AgentCore, deployed as an AgentCore harness or on AgentCore Runtime.
+ A AWS Lambda function.

Your agent reads each email, takes any actions it's built for, and replies. To use an AgentCore agent, complete the following steps:

1. For **Agent**, choose the agent that answers each email. The list shows agents you have already deployed in this account and Region, as an AgentCore harness or on AgentCore Runtime. If you just deployed one, choose the refresh button. To deploy an agent, choose **Create an agent in AgentCore**.

1. Expand **Response format instructions** and copy them. Add these instructions to your agent's system prompt and redeploy the agent. If your agent builds its response in code rather than from the model's text, make sure the code returns this format. Your agent must answer in this format, or SES rejects the reply and sends no email. For more information about the reply engine contract, see [The reply engine contract](autonomous-replies-reply-engine.md).

Your code reads each email and returns the reply. To use your own Lambda function, complete the following steps:

1. For the function, choose an existing Lambda function in this account and Region, or choose **Create new Lambda function**.

1. If you create a new function:
   + For **Lambda function name**, enter a name.
   + Review **Function code**. The setup creates the function with Python starter code that reads the incoming subject and body and returns a placeholder reply. Replace the placeholder with your own reply logic after creation, in the Lambda console.

**IAM role**

For **IAM role**, choose the role that SES assumes to invoke your reply engine and to send the reply.
+ To have the setup create a role, choose **Create new IAM role** and enter an **IAM role name**. The setup creates a role that only SES can assume, from the rule set it creates. The role can invoke only the agent runtime or function you chose, and send email.
+ To use an existing role, choose it from the list. The role must trust the SES service principal. It must allow both `bedrock-agentcore:InvokeHarness` and `bedrock-agentcore:InvokeAgentRuntime` for an AgentCore harness, `bedrock-agentcore:InvokeAgentRuntime` for an agent on AgentCore Runtime, or `lambda:InvokeFunction` for a Lambda function. It must also allow `ses:SendRawEmail` for the reply-from identity and the configuration set.

Choose **Next**.

## Step 3: Set up your email address
<a name="autonomous-replies-setup-step3"></a>

Choose the address that replies come from, and how email reaches your automatic reply. The fields on this page depend on your choice in step 1.

**Reply-from address**

Under **Reply-from address**, the **Reply address** field has two parts: a local part, such as `reply` (the default), and the verified identity that SES sends every automatic reply from. SES answers email sent to this address automatically. You can change the address later in the Mail Manager rule set that the setup creates. Use only letters, numbers, periods, underscores, plus signs, and hyphens in the local part.
+ To use an identity you already verified, choose it from the list.
+ To verify a new one, choose **Verify a domain or email address**, then enter the **Domain or email address**. The setup creates and verifies the identity. If the domain's hosted zone is in Route 53 in this account, the setup can publish the DKIM records. Otherwise, publish them yourself after setup and wait for the identity to show **Verified**.

If you answer email you receive, choose a domain identity on the domain you send from. That domain carries the MX record that points at the ingress endpoint.

Choose the configuration set that SES uses for your sends. The setup turns on message threading for it, so replies get an automatic answer. Use one of the following options:
+ To use an existing configuration set, choose it from the list. If the reply-from identity already has a default configuration set, the wizard selects it and applies message threading to it. You can choose another one or create one instead. The setup keeps the configuration set's existing open and click tracking settings.
+ To create one, choose **Create new configuration set** and enter a **Configuration set name**.
+ **Use as default configuration set**: select this to make the configuration set the identity's default. The identity then sends with this configuration set whenever a send does not name one, so SES answers replies to that email as well. Leave it cleared if other applications send from the same identity and should not be threaded. This option isn't shown when you choose to answer only the email you receive in step 1.

**Message threading**

These settings control the `Reply-To` address that SES adds to each message. The form shows an example `Reply-To` header as you type.


| Field | Description | 
| --- | --- | 
| Reply-To local part prefix (optional) | Prefixed to the thread ID in the `Reply-To` address. For example, `reply` gives `reply-<thread-id>@`. Use up to 16 letters, numbers, hyphens, or underscores, starting and ending with a letter or a number. If empty, SES uses only the thread ID as the local part. | 
| Reply-To display name (optional) | Shown by a mail client in place of the `Reply-To` address, for example `Example Store`. Use up to 64 characters, without a quotation mark, a backslash, or a line break. If empty, the mail client shows the address as the thread ID alone. | 

SES builds the `Reply-To` address on the custom MAIL FROM domain of the sending identity. Make sure the identity has a custom MAIL FROM domain with status **Success** before you send. If the identity has no custom MAIL FROM domain, or its status isn't **Success**, SES builds the `Reply-To` address on the default SES MAIL FROM domain instead, which is a domain that SES owns rather than your own domain.

When you choose to answer email you receive, or both, in step 1, configure the receiving endpoint as follows:

For **Ingress endpoint**, choose where SES receives and answers email to your address.
+ To create one, choose **Create new ingress endpoint** and enter an **Ingress endpoint name**. The setup creates a traffic policy and a rule set for the endpoint. The rule set answers the email that reaches the endpoint.
+ To use an existing ingress endpoint, choose it from the list. The setup appends one new Reply rule to the endpoint's existing rule set. The rules already on the endpoint keep running as before.

**Publish the MX record to Route 53**

*Shown when you choose to answer email you receive, or email you send and receive, in step 1, and the setup creates a new ingress endpoint.*

When **Publish the MX record to Route 53** is selected, the setup points the domain at the ingress endpoint by publishing the MX record in the Route 53 hosted zone of that domain, and every message for the domain then reaches the endpoint. The option is cleared by default, so you decide when the domain starts to receive email at the endpoint. This option is not available in these cases:
+ The domain has no Route 53 hosted zone in this account.
+ The reply-from identity is an email address rather than a domain.
+ You chose an existing ingress endpoint. That endpoint already receives email through its own routing, so the setup doesn't change the domain's MX record.

In those cases, or if you leave the option cleared, open the ingress endpoint after setup to find its A record. Then publish an MX record that points at it, on the domain where you want to receive email.

Choose **Next**.

## Step 4: Message storage and search (optional)
<a name="autonomous-replies-setup-step4"></a>

Store the email you send, the replies you receive, and the automatic replies, so you can search and export a whole conversation.

**Store the messages of every conversation** is turned on by default. When it's on, the setup adds an Archive action to the rule set, and archives what the configuration set sends.

1. For **Archive**, choose an existing Mail Manager archive, or choose **Create new archive** and enter an **Archive name**. If the account already has archives, the wizard preselects one of them, so check this field before you continue.

1. (Optional) Expand **Advanced settings** for a new archive:
   + **Retention period**: how long the archive keeps each message before deleting it. The default is 6 months.
   + **KMS key ARN** (optional): a customer managed AWS KMS key to encrypt the archived messages. If you leave it empty, Mail Manager uses an AWS owned key. To create one, choose **Create an AWS KMS key**.

To skip archiving, turn off **Store the messages of every conversation**. Choose **Next**.

## Step 5: Review and create
<a name="autonomous-replies-setup-step5"></a>

Review the traffic-flow diagram and the summary of each step. The setup marks the resources it will create with **(new)**. To change a choice, choose **Previous** until you reach its step.

Choose **Create resources**.

### Setup progress
<a name="autonomous-replies-setup-progress"></a>

The **Setting up Autonomous Replies** page reports each resource as it is created. Depending on your choices, the steps are:

1. Verifying the identity

1. Creating archive

1. Creating traffic policy and rule set

1. Creating configuration set

1. Setting the default configuration set of the identity

1. Creating Lambda function

1. Creating IAM role

1. Adding the Reply action to the rule set

1. Creating ingress endpoint

1. Publishing the MX record to Route 53

1. Setup succeeded

The page lists only the steps that your choices need. Resource creation can take a few minutes. Stay on the page until it finishes. The setup carries on if you leave, but the page no longer shows the progress or the list of created resources.

If a step fails, the page shows **Resource creation failed**. The setup keeps the resources created before the failure. Choose **Go back** to change what failed, or to select a resource the setup already created, then submit again.

When the setup succeeds, the page shows **Setup succeeded** and a **Summary** of the resources it created or used: the verified identity, the configuration set, the ingress endpoint, the rule set, the reply engine, and the IAM role and its policy.

Under **Next steps**, the page lists what is left to do:
+ **Publish the DKIM records**: shown for a new identity. Publish the DKIM records for the new identity so it can be verified.
+ **Confirm the verification email**: shown for a new email-address identity. Confirm the email that SES sent to the address.
+ **Publish the MX record**: shown when the setup did not publish it. The page gives the record type, name, and value. Choose **Download .csv record set** to save it.
+ **Test your setup**: choose **Visit dashboard** to send a test message through the new reply configuration.
+ **Response format instructions**: shown for an agent. Add them to the agent's system prompt. Choose **Open agent details** to open the agent in the Amazon Bedrock AgentCore console.
+ **Open your Lambda function**: shown for a new Lambda function. Opens the function in the Lambda console so you can replace the starter code with your own reply logic.

If you answer replies to email you send, send your email with the configuration set, or make it the identity's default configuration set, so that each message gets a threaded `Reply-To` address.

Open the dashboard to see your reply configuration.