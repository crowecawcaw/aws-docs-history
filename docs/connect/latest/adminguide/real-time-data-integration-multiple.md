

# Connect more than one Salesforce org or Connect Customer instance

Each stack that the Salesforce CloudFormation template creates connects one Connect Customer instance to one Salesforce org. An org is one Salesforce environment, such as a production org or a sandbox. To connect more orgs or more instances, deploy one stack for each pair of instance and org. To use a second Region, deploy one stack for each instance in each Region. You can also deploy more than one stack against the same instance and org, for example to give each department access to only its own records.

A gateway is associated with one instance and can't be shared between instances. To connect a second org, deploy a stack for it, as the following steps describe, so that org gets its own gateway, token refresh function, and integration user. Every flow and AI agent that uses a gateway can reach every org that gateway has a target for, and a stack's token refresh function serves only that stack's own org.

## Names that must be different in each stack
<a name="real-time-data-integration-multiple-names"></a>

Give each stack in an AWS account and Region its own name: it names the stack's gateway, Connect Customer integration, flows, and views, and can't change later.

## Connect several orgs to one instance
<a name="real-time-data-integration-multiple-orgs"></a>

Each stack creates a guide flow that reads and writes one org. Your inbound flow decides which org a contact belongs to and starts that org's guide.

1. In each org, create an integration user and an External Client App for this integration, as described in [Step 2: Create a Salesforce integration user and External Client App](real-time-data-integration-credentials.md). Store each org's client secret in its own AWS Secrets Manager secret, in the instance's AWS account and Region.

1. Deploy the stack once for each org, into the same instance, with a different stack name and that org's `SalesforceMyDomainUrl`, `SalesforceClientId`, and `SalesforceClientSecretArn`. For a sandbox org, use the sandbox's My Domain URL. Set **Existing Connect assistant (ARN)** (`ExistingAssistantArn`) to the instance's assistant, and leave **Knowledge base to associate (ARN)** empty unless the knowledge base isn't on the assistant yet.

1. In your inbound flow, before the contact is transferred to a queue, add a branch for each org. Base the branch on something your own systems control, such as the number the customer dialed, the chat entry point, or a step where your system verified the caller, so that the customer can't choose the org. See [Security considerations](real-time-data-integration-security.md).

1. In each branch, add a **Set contact attributes** block that sets the record ID, and a **Set event flow** block that sets **Default flow for Agent UI** to that org's guide flow. If you use the wrap-up flow, also set the disconnect event flow to a wrap-up flow.

1. Publish the flow, and test a contact for each org.

Each stack's Update case offers the case statuses of its own org.

The guide needs no per-stack permission in the agents' security profiles. For agent assist, add that stack's modules to the agents' profile, as in [Give agents agent assist in the agent workspace](real-time-data-integration-ai-assist.md).

## Connect one org to several instances
<a name="real-time-data-integration-multiple-instances"></a>

Deploy the stack once for each instance, against the same org.

1. Deploy each stack in the AWS account and Region of its instance. The stack's secret must be in the same account and Region as the stack, so copy the client secret into AWS Secrets Manager in each Region that you use. 

1. Decide whether the instances share one External Client App and integration user or use one each. A separate user per instance shows which instance made each change and can be revoked alone. With a shared app, rotating the secret means putting the new value in every stack's copy and running each stack's token refresh function, as in [Rotate the credentials](real-time-data-integration-maintain.md#real-time-data-integration-rotate).

1. In each org, run the token check in [Check that the app issues tokens as the integration user](real-time-data-integration-credentials.md#real-time-data-integration-credentials-check) for each External Client App, and check that it prints the integration user you expect.

1. Test each instance on its own. A token from one instance is accepted only by that instance's gateway.

## Keep departments' records separate in one org
<a name="real-time-data-integration-multiple-departments"></a>

To keep one department's agents from reaching another department's records in the same org, deploy one stack for each department. Give each stack its own integration user. Salesforce applies that user's record access to every call that its stack makes.

Changing the guide's views, for example by removing a search, changes what agents see. It doesn't change what the integration user can read. The flow that starts the guide decides which department's guide an agent gets, and the agent's security profiles don't. So routing is what keeps each department's guide with its agents.

Records stay separate only when the org's sharing settings keep them apart. Your Salesforce administrator decides those settings. They include the org-wide defaults, sharing rules, roles, teams, and the owners of the records that the guide creates. Changing them affects every Salesforce user in the org, not only the integration users. See [Control Who Sees What](https://help.salesforce.com/s/articleView?id=sf.security_data_access.htm&type=5) in the Salesforce Help.

**To create the departments' integration users and credentials**

1. In the setup script, set `psName` to a different name for each department. Give each External Client App its own name.

1. Create an integration user and an External Client App in the org for each department, as described in [Step 2: Create a Salesforce integration user and External Client App](real-time-data-integration-credentials.md).

1. Store each department's client secret in its own AWS Secrets Manager secret, in the instance's AWS account and Region.

**To set the integration users' record access**

1. Have your Salesforce administrator give each integration user access to only its own department's records. Include edit access to the records that its agents change.

1. Have your Salesforce administrator make sure that no integration user has the broad record permissions. These are View All Data, Modify All Data, and View All or Modify All on an object that the guide reads.

1. Have your Salesforce administrator make sure that each integration user keeps access to the cases and accounts that it creates. That includes records whose owner an assignment rule changes.

1. Have your Salesforce administrator decide whether each integration user gets Run Flows and access to Apex classes. These can let a guide read records outside the user's sharing, depending on how you build each flow and class. See [Using the with sharing, without sharing, and inherited sharing Keywords](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_keywords_sharing.htm) on the Salesforce Developers website.

**To deploy the departments' stacks**

1. Deploy the stack into the same instance for each department, with its own stack name and these parameter values:
   + `SalesforceMyDomainUrl`: the org's URL.
   + `SalesforceClientId` and `SalesforceClientSecretArn`: that department's External Client App's consumer key, and the ARN of its secret.
   + `TestQueueArn`: a queue that only that department's agents serve.
   + `SalesforceIntegrationUsername`: that department's integration user, so that the stack never calls Salesforce as another user.
   + **Existing Connect assistant (ARN)** (`ExistingAssistantArn`): the instance's assistant.
   + **Knowledge base to associate (ARN)**: empty, unless the knowledge base isn't on the assistant yet.

1. After each deploy, run the console steps script, as described in [Finish the AI setup after each create or update](real-time-data-integration-ai-console.md).

**To route each department's contacts**

1. In your inbound flow, add a branch for each department, with the blocks described in [Connect several orgs to one instance](#real-time-data-integration-multiple-orgs). Each branch sets the record ID from a source that your systems control. It also sets **Default flow for Agent UI** to that department's guide flow and transfers the contact to that department's queue.

1. Route each department's contacts only to its own agents, with its own queues and routing profiles.

1. On those queues, and on each routing profile's default outbound queue, add only quick connects to that department's queues and agents. Agents see the quick connects of the queues in their routing profile. See [quick connects](quick-connects.md).

1. If you use agent assist, add each department's `{{stack-name}}-ai-agent-assist-tools` security profile to that department's agents only, as described in [Give agents agent assist in the agent workspace](real-time-data-integration-ai-assist.md). An agent can run every module in any of their security profiles. So keep each department's modules in a security profile that only its agents have.

1. If you use agent assist, add a **Connect assistant** block to each department's branch that names the AI agent in that stack's `AgentAssistAgentName` output. Update the block after each upgrade of that stack.

**To check the separation**

1. Check that each stack's `SalesforceRunAsUsername` output names that department's integration user.

1. Check that each stack's `SalesforceRunAsBroadAccess` output is `no`. For a user that the setup script created, it can be `unknown`. In that case, confirm the user's permissions in Salesforce Setup. The output checks only View All Data and Modify All Data.

1. As an agent of one department, search for an account, a contact email, and a case number that only another department can see. Check that the guide finds none of them.

Also plan for the following:

A customer whom two departments serve  
Your Salesforce administrator decides how to share this customer's records. A department that can see a case or contact on an account can also read that account. When records are separate, an agent can create a second account for a customer whom another department already has.

Transfers  
When an agent accepts a transferred contact, the contact's guide opens again with the first department's guide and records. Keep transfers within the department.

The Connect assistant  
Every stack on an instance uses the instance's one assistant. Its **Self service** default applies to the self-service flows of every department. Make one department's account agent the default only if no other department uses AI self-service.  
Every stack's AI agents, for self-service and agent assist, search every knowledge base on the assistant. Put on it only articles that every department is allowed to see.  
The stack that associated the knowledge base and the stack whose AI agent is the **Self service** default serve every department. These can be the same stack. Remove them last, or first move the association and the default to another stack.

Other ways to start a guide  
Outbound whisper, transfer, and queue flows can set **Default flow for Agent UI**. Any flow that sets it starts that guide. In each department's flows, set only that department's guide flow. If you start a department's guide flow on a workspace page, give only that department's users access to the page. See [Use step-by-step guides](use-step-by-step-guides.md).

Administrators  
Some Connect Customer permissions let a user reach or reroute every department's records. These are the permissions to edit flows, flow modules, AI agents, security profiles, routing profiles, queues, quick connects, workspaces, users, or phone numbers.  
AWS users who can update a stack or its gateway, or read a stack's token secret, can also reach or reroute every department's records. Your Connect Customer and AWS administrators decide who has these permissions.

Connect Customer data  
Separate stacks separate only the Salesforce records that the stacks read. Connect Customer security profiles control access to Connect Customer's own contact records, recordings, and transcripts.

When you split an existing stack into departments, keep the existing stack for the first department.

**To split an existing stack into department stacks**

1. Have your Salesforce administrator narrow the existing integration user's access to the first department.

1. Have your Salesforce administrator change the owner of every account, case, and contact that this user owns and that belongs to another department. The owner of a record keeps access to it, whatever the sharing settings.

1. Update the existing stack, and set `SalesforceIntegrationUsername` to that integration user.

1. Follow the earlier procedures in this section for each new department. Create its integration user, set its record access, and deploy and check its stack.

1. Remove the existing stack's `{{stack-name}}-ai-agent-assist-tools` security profile from the new departments' agents.

## Plan capacity across stacks
<a name="real-time-data-integration-multiple-capacity"></a>

Every stack connected to one org draws on that org's daily API allocation. Stacks in one AWS account and Region share the gateway's tool-call quota. Every stack's guides count toward the instance's concurrent active chats. See [Plan for scale](real-time-data-integration-limits.md). Each stack also creates flows, flow modules, security profiles, views, a Lex bot, AI agents, and AI prompts. These count toward the instance's and the account's quotas. Flow modules usually reach their quota first. See [Connect Customer service quotas](amazon-connect-service-limits.md).

## Security for several orgs on one instance
<a name="real-time-data-integration-multiple-security"></a>

Who can edit flows can reach every org  
The **Flows - Edit** warning in [Security considerations](real-time-data-integration-security.md) covers every connected org.

Give each AI agent only its own org's tools  
When you add gateway tools to an AI agent, choose them from the integration for that agent's org.

Keep test and production apart  
Set up test and production as separate environments; see [Test and production environments](real-time-data-integration-test.md#real-time-data-integration-environments). If a test instance connects to a production org, the users of the test instance can read and change production records through the guide.