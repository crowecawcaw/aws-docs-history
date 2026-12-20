

# Security, privacy, and architecture in AWS Quick

AWS Quick runs on AWS, and people reach it from the web, the mobile app, the desktop application, extensions, and embedded experiences. Every client sends its requests to the same agent runtime, which processes each request against the data and applications that the user can access. The desktop application also lets the agent runtime use the user's device, such as the folders that the user grants.

Use this page to review how Quick works from end to end before you approve it for your organization. For how responsibility is split between AWS and you, see [Security in Quick](security.md).

## Architecture
<a name="quick-architecture"></a>

The following diagram shows where each component of AWS Quick runs and how the components connect. You manage the clients, administrators, and identity provider, which sit outside AWS. Quick runs in an AWS Region beside your AWS account. Clients send requests to the data plane, administrators use the control plane API, and Quick gets user identities from the identity source in your account. Through its data connections, Quick reaches third-party services on the internet, AWS data sources in your account, and your corporate network over a VPC connection.

![AWS Quick architecture. Clients, administrators, and your identity provider sit outside AWS and connect to Quick, which runs in an AWS Region beside your AWS account. Data connections reach AWS data sources in your account, and third parties and your corporate network outside AWS.](https://docs.aws.amazon.com/quick/latest/userguide/images/desktop-security-architecture-overview.png)


The diagram shows the following components:

Clients  
People use AWS Quick through the web, the mobile app, extensions in the apps they already use, the desktop application, embedded experiences, and the AWS SDK. Every client sends chat, search, and streaming requests to the Quick *data plane*. Administrators manage the account through the *control plane*, which is the administration console and the Quick API.

Identity and authorization  
Users sign in with the identity method that your account uses, such as AWS IAM Identity Center or IAM federation with your identity provider. Each request then carries the user's identity, and Quick authorizes it with the user's role, custom permissions, sharing, and the document, row, and column security that you configure.

Agent runtime  
The agent runtime is the cloud environment that processes each request. It runs on [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) in a dedicated, single-tenant environment for each user, and AgentCore isolates each session in its own microVM. For more information, see [AgentCore Runtime session isolation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html). The agent runtime calls a model hosted on [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html), applies [guardrails](managing-guardrails.md), and runs the tools that the model selects. Tools include [system tools](system-tools.md), such as web search and code execution, and the action connectors and knowledge bases that the user can access. Code execution runs in a sandbox with no network access.  
Clients don't host or run models. Quick hosts its embedding models on Amazon SageMaker AI. Inference can run in other AWS Regions in the same geography, as described in [Cross-Region inference](outbound-connections-and-data-egress.md#outbound-connections-cross-region-inference). Use of the service is subject to the [AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/).

Data stored in Quick  
Quick stores the content that agents answer from, analytics data, and each user's own data in your Quick account. For what each store holds, see [Where data is stored](#desktop-architecture-data).

Data connections  
Action connectors call applications, knowledge bases bring content in for retrieval, and data sources supply data for AWS Quick Sight. They reach third parties on the internet, AWS data sources in your AWS account, and your corporate network through a VPC connection. For how these calls travel, see [Network connections](#desktop-architecture-network).

Your AWS account  
Quick uses resources that stay in your account. They include your identity source and the IAM role that Quick uses to reach AWS data sources. They also include AWS Secrets Manager secrets for data source credentials, the destinations for your audit and chat logs, your customer managed keys, and your VPC in Amazon Virtual Private Cloud (Amazon VPC). For more information, see [Granting access to AWS resources in AWS Quick](granting-access-to-aws-resources.md) and [Using Secrets Manager secrets instead of database credentials in AWS Quick](using-secrets-manager-secrets-instead-of-database-credentials.md).

The desktop application adds *local tools* that the agent runtime can call on the device. They include access to the folders that the user grants and to the system temporary folders, browser automation, code execution, local connectors, and coding agents. Each local tool runs with the operating system permissions of the signed-in user, and code execution on the device runs in an operating system sandbox with no network access. Quick updates the sandbox libraries in the agent runtime, and the libraries on the device update with the desktop application.

## How a request flows
<a name="quick-request-flow"></a>

Every request from every client moves through AWS Quick in the following steps. The conditional steps happen only when the request needs them.

1. The client sends the user's prompt and any attachments to the data plane with the user's authentication token.

1. The data plane routes the request to the user's agent runtime, which sends the prompt to the model.

1. The model selects tools for the request. Quick checks each tool call against the administrator, connector owner, and user permissions before the call runs, as described in [Administrator, connector owner, and user controls](#desktop-admin-user-controls). Depending on the tools, the following can happen:
   + To use personal context, the agent runtime reads the user's conversations, memory, knowledge graph, or library, with credentials scoped to that user's data.
   + To use shared content, the agent runtime retrieves the [spaces](working-with-spaces.md), [knowledge bases](knowledge-base-integrations.md), and [datasets](working-with-datasets.md) that the user is authorized to access. Retrieval enforces sharing, plus document access control lists (ACLs) and row-level and column-level security where they're configured.
   + To call an action connector or a data source, the agent runtime calls the service from Quick, with the connector's credentials. The call doesn't come from the user's device.
   + To call a local tool, the agent runtime sends the call to the desktop application over the connection that the application opened. The application runs the call and returns the result on the same connection. Local tools are available only while the desktop application is connected.

1. The agent runtime saves the conversation, including the prompt, response, tool calls, and citations, in the user's conversation store, encrypted at rest.

1. The data plane returns the response to the client.

Administrative requests, such as account and permission changes, go to the control plane instead. For the risks that come with agents reading external content and taking actions, and the controls for them, see [AI and agent security in AWS Quick](ai-and-agent-security.md).

## Sign-in and credentials
<a name="desktop-security-sign-in"></a>

Users sign in to every client with the identity method of your account. For how to choose and set it up, see [Choosing an identity method in AWS Quick](choosing-an-identity-method.md). Quick doesn't send AWS credentials to clients. It keeps the tokens for action connectors in a token vault in your Quick account, and it doesn't send them to the user's device.

The desktop application uses the same sign-in method as the web, after an administrator turns on desktop access, as described in [How sign-in works](setting-up-quick-on-desktop.md#desktop-enterprise-sign-in). It doesn't store usernames or passwords. It keeps its sign-in tokens in the operating system credential vault, which is the macOS Keychain or Windows Credential Manager, and each profile keeps its own token. It renews the tokens in the background, and when a token expires or is revoked, the user signs in again.

During sign-in, the desktop application listens on `http://localhost:18080` for the identity provider's response from the browser, and it closes the port when sign-in completes. If your endpoint security software blocks local listeners, allow this port. Security scanning tools can flag this redirect URI because it uses HTTP. The traffic stays on the device. An application that intercepts the authorization code can't exchange it for tokens without the Proof Key for Code Exchange (PKCE) verifier, which only the desktop application holds.

## Where data is stored
<a name="desktop-architecture-data"></a>

Quick stores data in your Quick account, in your AWS account when you deliver logs or connect AWS data sources, and, for the desktop application, on the user's device. Quick sets how long it keeps conversations, as listed in [Usage limits](usage-limits.md), and you set retention for the logs that you deliver to your own destinations. For what happens to a user's data when you remove the user, see [Removing users and handling their data in AWS Quick](removing-users-and-handling-their-data.md).

### In your Quick account
<a name="desktop-security-data-handling"></a>

Your Quick account holds the following data:
+ AWS Quick Index, which holds the indexed content of spaces and knowledge bases.
+ Analytics data, such as datasets and the data imported into [SPICE (Super-fast, Parallel, In-memory Calculation Engine)](spice.md).
+ Each user's conversations, memory, knowledge graph, library, skills, and indexed folder content. Each user's data is separate from other users' data.

Quick encrypts this data at rest. You can use an AWS Key Management Service (AWS KMS) customer managed key for the resource types that [Managing AWS KMS keys in AWS Quick](managing-aws-kms-keys.md) lists. For encryption at rest and in transit, see [Data encryption in AWS Quick](data-encryption.md). Voice mode doesn't store audio. Quick keeps a text transcript of a voice conversation, the same as a typed chat.

### On the user's device
<a name="desktop-security-data-storage"></a>

The desktop application stores its configuration in `~/.quickwork/` on macOS or `%USERPROFILE%\.quickwork\` on Windows. This includes settings, folder permissions, local connector and coding agent configuration, and sandbox settings. The application also keeps file-sync metadata, browser session state, logs, and cached content, such as previews of opened files.

The application doesn't encrypt this directory itself, so turn on the operating system's full-disk encryption, such as FileVault on macOS or BitLocker on Windows. Any process that runs as the same operating system user can read the directory. The application stores MCP values that the user marks as secret in the operating system keychain, and it stores other values in plaintext. Signing out or uninstalling the application doesn't remove all local data.

## Network connections
<a name="desktop-architecture-network"></a>

Clients connect to Quick over HTTPS and WebSocket Secure on port 443, with TLS 1.2 or later. Calls to action connectors, knowledge base sources, and data sources start in the Quick service, not on the device. They go over the public internet or a VPC connection. For data sources in your VPC, see [Configuring VPC connections in AWS Quick](configuring-vpc-connections.md). For every path where data can leave Quick, what triggers it, and the controls for it, see [Outbound connections and data egress in AWS Quick](outbound-connections-and-data-egress.md).

The desktop application opens only outbound connections, so the device needs no inbound firewall rules, and the agent runtime sends local tool calls back over the WebSocket connection that the application opened. The application follows the operating system proxy configuration, as described in [Proxy support](configuring-managed-deployments.md#desktop-enterprise-proxy-support). For networks that inspect encrypted traffic, see [Trusting a corporate certificate authority](deploying-with-mdm.md#desktop-mdm-tls). For the domains to allowlist, see [Domains for AWS Quick on desktop](allowlisting-domains.md#desktop-network-access).

## Administrator, connector owner, and user controls
<a name="desktop-admin-user-controls"></a>

The administrator, the connector owner, and the user each set controls for a tool call. They apply in that order, and each one can narrow only what the one before it allows. If any control denies a call, the call doesn't run. The connected service then authorizes the call with the user's identity or the connector's credential. For how these controls limit what an agent can read and do, see [AI and agent security in AWS Quick](ai-and-agent-security.md).

### Administrator controls
<a name="desktop-admin-controls"></a>

Controls that you set in your Quick account apply to every client. You can do the following:
+ Allow or deny capabilities, including integrations and desktop capabilities, with [Managing custom permissions in AWS Quick](managing-custom-permissions.md), and deny new capabilities when they launch with [Restricting capability categories with Deny by Default](restricting-capability-categories-with-deny-by-default.md).
+ Cap each user's index storage and agent hours with [Managing limit profiles in AWS Quick](managing-limit-profiles.md).
+ Configure [guardrails](managing-guardrails.md), and block or warn about files based on sensitivity labels with [Managing data loss prevention in AWS Quick](managing-data-loss-prevention.md).
+ Encrypt data with customer managed keys and deliver logs, as described in [Where data is stored](#desktop-architecture-data) and [Monitoring and auditing](#desktop-monitoring).

For the desktop application, you also [turn on desktop access](setting-up-quick-on-desktop.md#desktop-enterprise-turn-on), choose the [sign-in method](configuring-dedicated-identity-provider.md), set [managed policies](configuring-managed-deployments.md#desktop-enterprise-mdm-policies), and control [application updates](configuring-managed-deployments.md#desktop-enterprise-updates). To revoke desktop access for a group or for every user, restrict the **Quick desktop** capability with custom permissions. To revoke one user's access to Quick, remove or delete the user, as described in [Removing users and handling their data in AWS Quick](removing-users-and-handling-their-data.md).

### Connector owner controls
<a name="desktop-connector-owner-controls"></a>

An integration isn't available to anyone until its owner shares it with a user or group. The owner of an action connector sets each action to **Let users choose**, **Always ask**, or **Disabled**, as described in [Managing tool permissions](integrations-connectors.md#connectors-tool-permissions). A connector uses user authentication or service-to-service authentication. With user authentication, actions run with each user's own permissions in the connected service. With service-to-service authentication, actions run with a credential that the owner sets up. For the methods that each connector supports, see [Authentication methods](quick-action-auth.md).

Each connected service has its own connection, so users can disconnect and reconnect one service without affecting the others. Quick requests only the permissions that each service needs.

### User controls
<a name="desktop-user-controls"></a>

Users set the following controls for their own work:
+ The [access level](system-tools.md#system-tools-web-permissions) for each system tool, and whether write actions need approval when the connector owner sets the action to **Let users choose**.
+ Which files to upload to spaces or attach to [chat messages](working-with-your-data.md#file-uploads).
+ Whether Quick learns from their conversations, in [privacy controls](settings.md#settings-privacy-controls). In [incognito mode](managing-your-conversations.md#incognito-mode), Quick doesn't use memory or the knowledge graph, and it doesn't keep the conversation in the user's history.
+ In the desktop application, which folders the agent can reach and whether their files are uploaded for [indexing](knowledge.md#knowledge-local-indexing). Granting a folder doesn't upload its files.
+ In the desktop application, which [MCP servers](integrations-connectors.md#connectors-mcp-servers) and [coding agents](integrations-connectors.md#connectors-coding-agents) to add, and whether browser automation uses their [existing browser](settings.md#settings-existing-browser).

Local connectors belong to the user who adds them, and only that user can use them. Administrators can allow or deny local connectors and coding agents with custom permissions, but they can't see which ones a user adds.

## Monitoring and auditing
<a name="desktop-monitoring"></a>

AWS CloudTrail records Quick API calls and selected events, and it records connector actions when you turn on data events. Vended logs deliver chat conversations, including incognito conversations, to a destination in your AWS account. For these and the other monitoring signals, see [Monitoring in AWS Quick](monitoring.md). The desktop application also sends operational telemetry to Quick, and users can export diagnostic logs from the device, as described in [Exporting diagnostics](desktop-troubleshooting.md#desktop-ts-diagnostics).