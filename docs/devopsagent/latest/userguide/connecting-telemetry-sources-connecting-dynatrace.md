

# Connecting Dynatrace

## Built-in, 2-way integration
<a name="built-in-2-way-integration"></a>

Currently, AWS DevOps Agent supports Dynatrace users with a built-in, 2-way integration enabling the following:
+ **Topology resource mapping** - AWS DevOps Agent will augment your DevOps Agent Space Topology with entities and relationships available to it from your Dynatrace environment.
+ **Automated Investigation triggering** - Dynatrace Workflows can be configured to trigger incident resolution Investigations from Dynatrace Problems.
+ **Telemetry introspection** - AWS DevOps Agent can introspect Dynatrace telemetry as it investigates an issue. It uses a Dynatrace Model Context Protocol (MCP) server that AWS DevOps Agent hosts.
+ **Status updates** - AWS DevOps Agent publishes key investigation findings, root cause analyses, and generated mitigation plans to the Dynatrace user interface.

AWS DevOps Agent sends an event to Dynatrace when an investigation starts and each time its status changes, including when it completes or fails. It also sends updates as the investigation progresses. It sends these events for every investigation that Dynatrace triggers, even when an investigation ends without findings. To stop status updates, or limit them to the investigations that you choose, without removing the integration, see [Notification policies](connecting-to-ticketing-and-chat-notification-policies.md).

## Prerequisites
<a name="prerequisites"></a>

The AWS DevOps Agent integration with Dynatrace requires **Dynatrace SaaS**. The integration depends on Dynatrace platform features (Workflows, AppEngine apps including the SRE Agents app, and Open Authorization (OAuth) clients) that are only available in Dynatrace SaaS environments.

**Dynatrace Managed (on-premises) is not supported**, and Dynatrace has no plans to bring these platform features to Managed. If you are running Dynatrace Managed, you will need to upgrade to Dynatrace SaaS before connecting it to AWS DevOps Agent. See [Upgrading from Dynatrace Managed to SaaS](https://www.dynatrace.com/platform/saas-upgrade/).

To receive status updates in Dynatrace, your environment also needs the following:
+ Your OAuth client must have the `openpipeline:events:ingest` permission. The client's subject user also needs a policy that grants this permission, such as the built-in **OpenPipeline Ingest** policy. This permission lets AWS DevOps Agent send events to Dynatrace. For more information about the permissions, see [Step 1: Connect](#step-1-connect).
+ Your Dynatrace environment must use the Dynatrace Platform Subscription (DPS) licensing model. AWS DevOps Agent sends events to the Dynatrace events ingest endpoint (`/platform/ingest/v1/events`), which is available only for the DPS licensing model.

If the Dynatrace SRE Agents app shows no events for an investigation that Dynatrace triggered, configure log delivery for your Agent Space and check the vended logs for delivery failures. For more information, see [Vended Logs and Metrics](configuring-integrations-and-knowledge-vended-logs-and-metrics.md).

## Onboarding
<a name="onboarding"></a>

### Onboarding Process
<a name="onboarding-process"></a>

Onboarding your Dynatrace observability system involves three stages:

1. **Connect** - Establish connection to Dynatrace by configuring account access credentials, with all the environments you may need

1. **Enable** - Activate Dynatrace in specific Agent spaces with specific Dynatrace environments

1. **Configure your Dynatrace environment** - use the Dynatrace SRE Agents app to complete the connection in 2 clicks

### Step 1: Connect
<a name="step-1-connect"></a>

Establish connection to your Dynatrace environment

#### Configuration
<a name="configuration"></a>

1. Go to the **Capability Providers** page (accessible from the side navigation)

1. In the **Available** section, find the **Dynatrace** card and choose **Register**. To narrow the list, enter Dynatrace in **Find capability**, or choose **Telemetry** in the category filter.

1. **Create OAuth client in Dynatrace, with the detailed permissions.**

   1. See [Dynatrace documentation](https://docs.dynatrace.com/docs/manage/identity-access-management/access-tokens-and-oauth-clients/oauth-clients#create-an-oauth2-client)

   1. Select the following permissions for the client.
      + `storage:bizevents:read`
      + `storage:logs:read`
      + `storage:events:read`
      + `storage:metrics:read`
      + `storage:system:read`
      + `storage:buckets:read`
      + `storage:spans:read`
      + `storage:entities:read`
      + `storage:smartscape:read`
      + `storage:fieldsets:read`
      + `storage:user.events:read`
      + `storage:security.events:read`
      + `openpipeline:events:ingest`

   1. Bind policies that grant the same permissions to a group that contains the client's subject user. This user is typically a service user.

   1. Bind the built-in **OpenPipeline Ingest** policy to the same group. This policy grants `openpipeline:events:ingest`.

   1. Choose **Next**.

1. Enter your Dynatrace details from the OAuth client setup:
   + **Client Name**
   + **Client ID**
   + **Client Secret**
   + **Account URN**

1. Choose Next

1. Review and add

**Note**  
The permissions in step 3 are the full set that AWS DevOps Agent requests. With the `storage` permissions, AWS DevOps Agent reads your Dynatrace data. With `openpipeline:events:ingest`, it sends status updates. The permissions on the OAuth client only define what the client can request, so you must also grant them to the client's subject user through policies.

Without a policy that grants `openpipeline:events:ingest`, Dynatrace rejects each event with a 403 error. The response body looks like the following:

```
{"error":{"code":403,"message":"User is missing required permission: openpipeline:events:ingest"}}
```

For more information about these policies, see [Dynatrace default policies reference](https://docs.dynatrace.com/docs/manage/identity-access-management/use-cases/built-in-policies) on the Dynatrace website.

Each registration connects to one Dynatrace OAuth client. To connect additional Dynatrace accounts, repeat this process for each one. You can connect multiple Dynatrace environments. You can then scope each DevOps Agent Space to specific environments.

### Step 2: Enable
<a name="step-2-enable"></a>

Activate Dynatrace in a specific Agent space and configure appropriate scoping

#### Configuration
<a name="configuration"></a>

1. From the agent spaces page, select an agent space and press view details

1. Select the Capabilities tab

1. Locate the Telemetry section, Press Add

1. Dynatrace appears with a Registered status. Choose **Add** to add the registration you want to your Agent Space.

1. Dynatrace Environment ID - Provide the Dynatrace environment ID you would like to associate with this DevOps agent space.

1. Enter one or more Dynatrace Entity IDs - these help DevOps agent discover your most important resources, examples might be services or applications. **If you are unsure you can press remove.**

1. Review and press Save

1. Copy the Webhook URL and Webhook Secret. You will use these in the Dynatrace **SRE Agents** app to complete the connection. See the [Getting Started section](https://www.dynatrace.com/hub/detail/community-cloudsreagents/) for details.

**Note:** AWS DevOps Agent shows the webhook secret one time. If you lose it, rotate the webhook to generate a new secret. The webhook URL does not change. For instructions on managing webhook credentials, see [Managing webhook credentials](configuring-integrations-and-knowledge-invoking-devops-agent-through-webhook.md#managing-webhook-credentials).

A single Agent Space can use more than one Dynatrace registration, and more than one environment from each. To add another registration or environment, repeat these steps.

### Step 3: Configure your Dynatrace environment
<a name="step-3-configure-your-dynatrace-environment"></a>

To complete your Dynatrace setup, use the Dynatrace **SRE Agents** app to configure the Dynatrace side of the integration in 2 clicks — no manual workflow setup is needed. For details, see the [Getting Started section](https://www.dynatrace.com/hub/detail/community-cloudsreagents/).

#### Supported Event Schemas
<a name="supported-event-schemas"></a>

AWS DevOps Agent supports two types of events from Dynatrace using webhooks. The supported event schemas are documented below:

##### Incident Event
<a name="incident-event"></a>

Incident events are used to trigger an investigation. The event schema is:

```
{
    "event.id": string;
    "event.status": "ACTIVE" | "CLOSED";
    "event.status_transition": string;
    "event.description": string;
    "event.name": string;
    "event.category": "AVAILABILITY" | "ERROR" | "SLOWDOWN" | "RESOURCE_CONTENTION" | "CUSTOM_ALERT" | "MONITORING_UNAVAILABLE" | "INFO";
    "event.start"?: string;
    "affected_entity_ids"?: string[];
}
```

##### Mitigation Event
<a name="mitigation-event"></a>

Mitigation events are used to trigger generating a mitigation report for the investigation on next steps. The event schema is:

```
{
    "task_id": string;
    "task_version": number;
    "event.type": "mitigation_request";
}
```

## Removal
<a name="removal"></a>

The telemetry source is connected at two levels at the agent space level and at account level. To completely remove it you must first remove from all agent spaces where it is used and then it can be unregistered.

### Step 1: Remove from agent space
<a name="step-1-remove-from-agent-space"></a>

1. From the agent spaces page, select an agent space and press view details

1. Select the Capabilities tab

1. Scroll down to the Telemetry section

1. Select Dynatrace

1. Press remove

### Step 2: Deregister from account
<a name="step-2-deregister-from-account"></a>

1. In the navigation pane, choose **Capability Providers**.

1. In the **Currently registered** section, on the **Dynatrace** card, choose **View all**.

1. In **Registrations**, check the agent space count is zero (if not, repeat Step 1 in your other agent spaces).

1. Select the Dynatrace registration, then choose **Deregister** from the **Actions** menu.