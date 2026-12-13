

# Connect your systems

Each system you connect is a *target* on the gateway, and any system with an API can be one. Choose the target type by what the system offers:
+ An OpenAPI target, for a REST API that you describe in an OpenAPI document.
+ An MCP server target, for a system that runs a Model Context Protocol (MCP) server. The server decides which tools it offers.
+ An AWS Lambda target, for an operation that needs logic of its own, such as combining two calls.
+ A built-in template from an integration provider, which comes with a fixed set of operations.

The gateway also supports Smithy model and Amazon API Gateway targets; see [Supported targets for Amazon Bedrock AgentCore gateways](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-supported-targets.html).

For each system you add, you create API credentials in the system and add them to AgentCore Identity, which holds the gateway's credential providers, as an OAuth client or an API key; the gateway attaches them to each call. An AWS Lambda target uses the gateway's IAM service role instead. The gateway presents each target's operations as tools. A guide calls a tool with the **External Tool** flow block, by a name made of the gateway ID, the target name, and the operation: `gateway_{{gateway-id}}__{{target-name}}___{{operation}}`. A flow module can make that call, as the sample guide's modules do, so that your own flows and agent assist reuse it.

The Salesforce template creates the gateway and integrates it with your instance. The gateway of the stack that the Salesforce template creates starts with one OpenAPI target, `salesforce`, for one org, which gets its token from the stack's token refresh function. Without Salesforce, create an AgentCore gateway and integrate it with your instance, as described in [Integrate an MCP server with Connect Customer](3p-apps-mcp-server.md). Then add targets to it as on these pages, and enter its gateway ID where a step names the stack's `GatewayId` output. Connect a system in one of these ways:

1. [Connect another system with an API](real-time-data-integration-rest.md), such as an order or billing system.

1. [Connect through an MCP server](real-time-data-integration-mcp.md).

1. [Connect more than one Salesforce org or Connect Customer instance](real-time-data-integration-multiple.md).

1. [Example: add your own Salesforce operations](real-time-data-integration-salesforce.md): the worked example, which adds a second target beside the stack's own, so stack updates leave it alone.