

# What is an Ops Agent Web App?

AWS Ops Agent uses a dual-console architecture that separates administrative functions from day-to-day operational activities. This design enables administrators to configure the service while operations teams focus on incident response and prevention.

## Consoles
<a name="consoles"></a>

AWS Ops Agent provides two distinct interfaces:
+ **AWS Management Console** – Administrators use the AWS Management Console to set up and manage AWS Ops Agent. In this console, you can [create Agent Spaces,](getting-started-with-aws-devops-agent-creating-an-agent-space.md) connect AWS services and third-party tools, and manage access permissions for your organization.
+ **Ops Agent web app - ** Operations teams use Ops Agent Space web apps for daily incident response activities. This standalone application provides an interface where on-call engineers can launch investigations, interact with the agent through natural language chat, view application topologies, and review incident prevention recommendations.

## Web app capabilities
<a name="web-app-capabilities"></a>

The Ops Agent web app provides the following primary capabilities:
+ **Natural language Chat interface** – Available throughout the web app, Chat is an AI-powered conversational assistant that enables you to query your infrastructure, analyze system health, and work with investigations using natural language. Chat provides context-aware responses based on the page you're viewing.
+ **Incidents** – The Incidents page is where you create and track incident investigations and generate mitigation plans to resolve incidents. After an investigation completes, you can provide accuracy feedback on the root cause analysis.
+ **Improvements** – The Improvements page provides recommendations to improve your observability posture, delivery processes, and infrastructure architecture to prevent future incidents.
+ **Topology** – Use the Topology page to explore the resources in your connected accounts and how they relate to each other. To change the level of detail, choose one of the following views from the **Show** menu. For more information about each view, see [Topology views](about-aws-devops-agent-what-is-a-devops-agent-topology.md#topology-views).
  + The learned **Topology** view, the default.
  + The raw discovery views **System**, **Container**, **Components**, and **All Resources**.
  + A **Pipeline** view, when pipeline topology has been generated for your Agent Space.
  + A **Critical Paths** view, when a code repository is connected to your Agent Space.
+ **Agents** – On the **Managed** tab, view and configure the managed agents that AWS Ops Agent provides and maintains: Learning, Grader, Chat, Incident triage, Incident RCA, Incident mitigation, Incident UI, Improvement, and Code change risk analysis. On each managed agent's **Agent definition** tab, you set the global instructions and that agent's own instructions. On the **Custom** tab, create and schedule your own agents, for example to generate weekly operations reports. For more information about managed agents and their instructions, see [Managed agents](working-with-devops-agent-managed-agents.md) and [Agent instructions](about-aws-devops-agent-agent-instructions.md).
+ **Knowledge** – On the **Skills** and **Memories** tabs, manage the knowledge that AWS Ops Agent uses during its work. Skills are modular instruction sets that extend AWS Ops Agent with specialized capabilities. A skill contains domain knowledge, investigation methodologies, and tool configurations tailored to your infrastructure. The agent loads a skill's instructions and tools only when they are relevant to the task. Memories hold facts about your Agent Space. The learning agent writes the managed memory stores as it learns from your investigations and chat sessions, and you create custom memory stores for what only your team knows. For more information about skills and memories, see [Ops Agent Skills](about-aws-devops-agent-devops-agent-skills-index.md) and [Ops Agent Memories](about-aws-devops-agent-devops-agent-memories-index.md).
+ **Settings** – General settings, including the agent space ARN, usage information, light/dark theme configuration, language selection, access tokens, and a link to the What's New documentation for recent changes.

### Changing the display language
<a name="changing-the-display-language"></a>

You can change the display language of the AWS Ops Agent web app from the Settings page. Choose your preferred language from the language selector. The web app updates immediately to display in the selected language.

This setting applies only to the web app interface. It does not affect the language that the agent uses in responses. To change the agent response language, update the Agent response language setting in the Agent Space configuration.

## Authentication
<a name="authentication"></a>

AWS Ops Agent supports flexible authentication methods to accommodate different organizational requirements:
+ **IAM Identity Center integration (User access)** – Organizations can use AWS IAM Identity Center (IAM Identity Center) to centrally manage user access to the Agent Space web app. IAM Identity Center can federate with external identity providers through standard OIDC and SAML protocols, including providers like Okta, Ping Identity, and Microsoft Entra ID. This method supports multi-factor authentication from your identity provider.
+ **External identity provider (IdP) authentication** – Organizations can connect an OIDC-compatible identity provider, such as Okta or Microsoft Entra ID, directly to the Agent Space web app without requiring IAM Identity Center. Users sign in with their corporate credentials through the IdP. For setup instructions, see [Setting Up External Identity Provider (IdP) Authentication](aws-devops-agent-security-setting-up-external-identity-provider-idp-authentication.md).
+ **IAM authentication link (Admin access)** – An alternative method provides direct access to the web app from the AWS Management Console using your existing console session. This option is useful before implementing full Identity Center integration, but sessions are limited to 8 hours.