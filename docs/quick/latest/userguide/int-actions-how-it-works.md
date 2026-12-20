

# How connectors work

Connectors in AWS Quick create secure connections between AWS Quick and external services. When you configure these integrations, you can run tools based on your authentication level and permissions.

## Core components
<a name="qbs-actions-how-it-works-qbs-actions-core-components"></a>

**Connectors**  
The foundational resources that integrate with external services. For a list of supported connectors, see [Supported integrations](supported-integrations.md). For information about setting up AWS built-in service connectors, see [Configuring access to AWS service connectors](configuring-access-to-aws-service-connectors.md).

**Authentication methods**  
Connectors support multiple authentication methods including Default OAuth app, Custom OAuth app, Service-to-Service OAuth, and API key. For detailed information about each authentication method, see [Authentication methods](quick-action-auth.md).

**Implementation types**  
+ **On-demand tools for immediate, user-triggered operations** - Real-time operations that run immediately when you trigger them. You can run tools through chat interfaces, dashboards, or Amazon Q Apps. Examples include creating tickets, sending messages, or querying data.
+ **Automated workflows for scheduled or system-triggered tasks** - System-managed operations that run based on schedules or triggers. They run in the background without user intervention. Examples include data synchronization, report generation, or system maintenance.

**Permission models**  
+ **Personal access permissions through 3LO** - You can grant specific permissions to AWS Quick through Three-Legged OAuth, maintaining control over your service access. Permissions are tied to your identity and credentials in the target service.
+ **Service-level permissions for automated workflows** - Applied to automated workflows, these permissions support system-to-system interactions without user involvement. They're configured at the service level and typically use API keys or service account credentials.
+ **Entity-level access controls** - Govern access to tools within AWS Quick, determining which users or groups can run specific tools. These controls integrate with AWS Quick's broader permission system for consistent access management across the platform.