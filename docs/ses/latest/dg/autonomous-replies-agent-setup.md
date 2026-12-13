

# Setting up Autonomous Replies with a coding agent

You can use an AI coding agent, such as Kiro, Claude Code, or Codex, to create the same resources as the setup wizard with the AWS CLI or an AWS SDK. Use this path when you manage infrastructure as code, or when you want to review every resource before it's created. You can also use it when your account isn't on an SES pricing plan. The API doesn't require a pricing plan.

The agent creates resources in your AWS account with your credentials. Review each command before it runs. Run the agent with an AWS Identity and Access Management identity that has only the permissions listed in [Before you begin: prerequisites and considerations](autonomous-replies-prerequisites.md).

## Step 1: Connect your agent to AWS
<a name="autonomous-replies-agent-setup-step1"></a>

Connect the agent to the AWS MCP Server and install the AWS skills. For more information about connecting an agent and installing skills, see [Set up an AI coding agent for Amazon SES](agent-setup-guide.md). The `amazon-ses` skill covers email sending, but not Mail Manager or email receiving, so in the next step you give the agent the pages it needs.

## Step 2: Give the agent the reference pages
<a name="autonomous-replies-agent-setup-step2"></a>

Give the agent these pages, as links or as the Markdown that each page offers under **Markdown**:
+ [Resources that Autonomous Replies sets up](autonomous-replies-how-it-works.md#autonomous-replies-resources), for the resources to create and how they connect.
+ [Using message threading for automatic replies](message-threading.md), for the configuration set and the order of setup.
+ [Rule actions](eb-rules-actions.md), for the Reply action, its permissions, and the reply engine request and response.

## Step 3: Describe what you want
<a name="autonomous-replies-agent-setup-step3"></a>

Describe the outcome, the names and addresses to use, and the reply engine. Replace the example values with your own.

The following natural-language prompt asks the agent to set up Autonomous Replies for replies to the email you send. Replace the example values, such as the addresses, names, and Region, with your own:

```
Set up Amazon SES Autonomous Replies in us-east-1 for replies to the email we send
from news@example.com. Use the existing AgentCore runtime booking_agent as the reply
engine. Create a Mail Manager rule set with a Reply action that sends from
news@example.com, then a configuration set named example-com-threading with message
threading turned on that points at the rule set, uses the Reply-To prefix "reply"
and the display name "Example Store", and archives to a new Mail Manager archive.
Create an IAM role that only SES can assume from that rule set. Show me every
command and policy before you run it.
```

The following natural-language prompt asks the agent to set up Autonomous Replies for email sent to an address on your domain. Replace the example values, such as the addresses, names, and Region, with your own:

```
Set up Amazon SES Autonomous Replies in us-east-1 to answer email sent to
bookings@replies.example.com with the Lambda function BookingReplyEngine. Create a
traffic policy, a rule set with a Reply action limited to that recipient, and an
open ingress endpoint. Then give me the MX record to publish for replies.example.com.
Show me every command and policy before you run it.
```

## Step 4: Check the result
<a name="autonomous-replies-agent-setup-step4"></a>

Ask the agent to confirm the following, or check them yourself:

1. The rule set exists before the configuration set. A configuration set with message threading turned on must name an existing rule set in the same account and Region.

1. The Reply action names exactly one reply engine, a verified `FromEmailAddress`, and the threaded configuration set in `ConfigurationSetName`.

1. If the rule also archives, place the Archive action after the Reply action.

1. The IAM role trusts only the SES service principal, limited to your account and the rule set, and allows only your reply engine and sending.

Then test the setup: a test message sent with the configuration set carries a `Reply-To` address on your custom MAIL FROM domain, and replying to it returns an answer in the same thread. For more information about custom MAIL FROM domains, see [Using a custom MAIL FROM domain](mail-from.md). For more information about testing a reply configuration, see [Testing a reply configuration](autonomous-replies-dashboard.md#autonomous-replies-dashboard-testing).

The Autonomous Replies dashboard shows resources that an agent creates in the same way as resources that the wizard creates.