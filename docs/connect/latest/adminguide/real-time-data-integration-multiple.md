

# Connect more than one Salesforce org or Connect Customer instance

Each stack that the Salesforce CloudFormation template creates connects one Connect Customer instance to one Salesforce org. An org is one Salesforce environment, such as a production org or a sandbox. To connect more orgs or more instances, deploy one stack for each pair of instance and org. To use a second Region, deploy one stack for each instance in each Region.

A gateway is associated with one instance and can't be shared between instances. To connect a second org, deploy a stack for it, as the following steps describe, so that org gets its own gateway, token refresh function and integration user. Every flow and AI agent that uses a gateway can reach every org that gateway has a target for, and a stack's token refresh function serves only that stack's own org.

## Names that must be different in each stack
<a name="real-time-data-integration-multiple-names"></a>

Give each stack in an AWS account and Region its own name: it names the stack's gateway, Connect Customer integration, flows and views, and can't change later.

## Connect several orgs to one instance
<a name="real-time-data-integration-multiple-orgs"></a>

Each stack creates a guide flow that reads and writes one org. Your inbound flow decides which org a contact belongs to and starts that org's guide.

1. In each org, create an integration user and an External Client App for this integration, as described in [Step 2: Create a Salesforce integration user and External Client App](real-time-data-integration-credentials.md). Store each org's client secret in its own AWS Secrets Manager secret, in the instance's AWS account and Region.

1. Deploy the stack once for each org, into the same instance, with a different stack name and that org's `SalesforceMyDomainUrl`, `SalesforceClientId` and `SalesforceClientSecretArn`. For a sandbox org, use the sandbox's My Domain URL.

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

## Plan capacity across stacks
<a name="real-time-data-integration-multiple-capacity"></a>

Every stack connected to one org draws on that org's daily API allocation, and stacks in one AWS account and Region share the gateway's tool-call quota; every stack's guides count toward the instance's concurrent active chats. See [Plan for scale](real-time-data-integration-limits.md).

## Security for several orgs on one instance
<a name="real-time-data-integration-multiple-security"></a>
+ **Who can edit flows can reach every org.** The **Flows - Edit** warning in [Security considerations](real-time-data-integration-security.md) covers every connected org.
+ **Give each AI agent only its own org's tools.** When you add gateway tools to an AI agent, choose them from the integration for that agent's org.
+ **Keep test and production apart.** Set up test and production as separate environments; see [Test and production environments](real-time-data-integration-test.md#real-time-data-integration-environments). If a test instance connects to a production org, the users of the test instance can read and change production records through the guide.