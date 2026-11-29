

# Connecting ServiceNow

This tutorial walks you through connecting a ServiceNow instance to AWS DevOps Agent to enable it to automatically initiate incident response investigations when a ticket is created and post its key findings into the originating ticket. It also contains examples for how to configure your ServiceNow instance to send only specific tickets to a DevOps Agent Space and how to orchestrate ticket routing across multiple DevOps Agent Spaces.

## Initial Setup
<a name="initial-setup"></a>

The first step is to create in ServiceNow an OAuth application client that AWS DevOps can use to access your ServiceNow instance.

### Create a ServiceNow OAuth application client
<a name="create-a-servicenow-oauth-application-client"></a>

1. Enable your instance’s client credential system property

   1. Search `sys_properties.list` in the filter search box and then hit enter (it will not show the option but hitting enter works)

   1. Choose New

   1. Add the name as `glide.oauth.inbound.client.credential.grant_type.enabled` and the value to true with type as true \| false

![System Property form showing OAuth inbound client credential grant type enabled.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/09ed6d5ff911.png)


1. Navigate to System OAuth > Application Registry from the filter search box

1. Choose “New” > “New Inbound Integration Experience” > “New Integration” > “OAuth - Client Credentials Grant”

1. Pick a name and set the OAuth application user to “Problem Administrator”, choose “Save“

![New record form for OAuth client credentials with fields for name, client ID, and secret.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/aeff4c127f7c.png)


### Connect your ServiceNow OAuth client to AWS DevOps Agent
<a name="connect-your-servicenow-oauth-client-to-aws-devops-agent"></a>

You can start this process from the **Capability Providers** page or from an Agent Space.

1. Open the [AWS DevOps Agent console](https://console.aws.amazon.com/aidevops/home).

1. To start from the **Capability Providers** page, choose **Capability Providers**, find the **ServiceNow** card in the **Available** section, and choose **Register**. To start from an Agent Space, choose any Agent Space that you created, and then choose **Capabilities**, **Communications**, **Add**, **ServiceNow**, **Register**.

1. Authorize DevOps Agent to access your ServiceNow instance using the OAuth application client you just created.

Each registration connects to one ServiceNow instance. To connect additional instances, repeat this process for each one.

![ServiceNow registration form with fields for Client Name, Client ID, and Instance URL.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/3db5a9aafc5f.png)

+ Follow the next steps, and save the resulting information about the webhook 

**Important**  
You will not see this information again

![Webhook Configuration panel showing connected status and webhook URL.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/80d0a319f87e.png)


**Note:** AWS DevOps Agent shows the webhook secret one time. If you lose it, rotate the webhook to generate a new secret. The webhook URL does not change. For instructions on managing webhook credentials, see [Managing webhook credentials](configuring-integrations-and-knowledge-invoking-devops-agent-through-webhook.md#managing-webhook-credentials).

### Configure your ServiceNow Business Rule
<a name="configure-your-servicenow-business-rule"></a>

Once you have established connectivity, you’ll need to configure a business rule in ServiceNow to send tickets to your DevOps Agent Space(s).

1. Navigate to Activity Subscriptions → Administration → Business Rules, and choose New.

1. Set the “Table” field to “Incident [incident]”, check the “Advanced” box, and set the rule to run after Insert, Update, and Delete.

**Important**  
If you set the rule to run on Update, the comments that AWS DevOps Agent posts can trigger it again. ServiceNow records each comment as an update by your OAuth application user. Each of those updates triggers the rule and sends the incident to AWS DevOps Agent again.

To prevent this, exclude updates by the OAuth application user. This is the user that you chose when you created the OAuth application client. Its login name is the **User ID** field on that user's record, not the display name. In the following condition, replace `<oauth-user-id>` with that login name. On the **Advanced** tab, set the **Condition** field to `gs.getUserName() != '<oauth-user-id>'`.

If you only need to send new incidents to AWS DevOps Agent, set the rule to run after Insert only instead.

![Business Rule form for CloudSmith Integration on Incident table.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/6f2a7370e2c0.png)


1. Navigate to the “Advanced” tab and add the following webhook script, inserting your webhook secret and URL where indicated, and choose Submit.

The following ServiceNow Business Rule script is a reference example. It might not work for every ServiceNow configuration or incident routing scenario. You might need to change it for your use case. For example, some Business Rule triggers and filter conditions send events that do not start an investigation. AWS DevOps Agent accepts these events and returns HTTP 200, so ServiceNow shows no error.

```
(function executeRule(current, previous /*null when async*/ ) {

    var WEBHOOK_CONFIG = {
        webhookSecret: GlideStringUtil.base64Encode('<<< INSERT WEBHOOK SECRET HERE >>>'),
        webhookUrl: '<<< INSERT WEBHOOK URL HERE >>>'
    };

    function generateHMACSignature(payloadString, secret) {
        try {
            var mac = new GlideCertificateEncryption();
            var signature = mac.generateMac(secret, "HmacSHA256", payloadString);
            return signature;
        } catch (e) {
            gs.error('HMAC generation failed: ' + e);
            return null;
        }
    }

    function callWebhook(payload, config) {
        try {
            var timestamp = new Date().toISOString();
            var payloadString = JSON.stringify(payload);
            var payloadWithTimestamp =`${timestamp}:${payloadString}`;

            var signature = generateHMACSignature(payloadWithTimestamp, config.webhookSecret);

            if (!signature) {
                gs.error('Failed to generate signature');
                return false;
            }

            gs.info('Generated signature: ' + signature);

            var request = new sn_ws.RESTMessageV2();
            request.setEndpoint(config.webhookUrl);
            request.setHttpMethod('POST');

            request.setRequestHeader('Content-Type', 'application/json');
            request.setRequestHeader('x-amzn-event-signature', signature);
            request.setRequestHeader('x-amzn-event-timestamp', timestamp);

            request.setRequestBody(payloadString);

            var response = request.execute();
            var httpStatus = response.getStatusCode();
            var responseBody = response.getBody();

            if (httpStatus >= 200 && httpStatus < 300) {
                gs.info('Webhook sent successfully. Status: ' + httpStatus);
                return true;
            } else {
                gs.error('Webhook failed. Status: ' + httpStatus + ', Response: ' + responseBody);
                return false;
            }

        } catch (ex) {
            gs.error('Error sending webhook: ' + ex.getMessage());
            return false;
        }
    }

    function createReference(field) {
        if (!field || field.nil()) {
            return null;
        }

        return {
            link: field.getLink(true),
            value: field.toString()
        };
    }

    function getStringValue(field) {
        if (!field || field.nil()) {
            return null;
        }
        return field.toString();
    }

    function getIntValue(field) {
        if (!field || field.nil()) {
            return null;
        }
        var val = parseInt(field.toString());
        return isNaN(val) ? null : val;
    }

    var eventType = (current.operation() == 'insert') ? "create" : "update";

    var incidentEvent = {
        eventType: eventType.toString(),
        sysId: current.sys_id.toString(),
        priority: getStringValue(current.priority),
        impact: getStringValue(current.impact),
        active: getStringValue(current.active),
        urgency: getStringValue(current.urgency),
        description: getStringValue(current.description),
        shortDescription: getStringValue(current.short_description),
        parent: getStringValue(current.parent),
        incidentState: getStringValue(current.incident_state),
        severity: getStringValue(current.severity),
        problem: createReference(current.problem),
        additionalContext: {}
    };

    incidentEvent.additionalContext = {
        number: current.number.toString(),
        opened_at: getStringValue(current.opened_at),
        opened_by: current.opened_by.nil() ? null : current.opened_by.getDisplayValue(),
        assigned_to: current.assigned_to.nil() ? null : current.assigned_to.getDisplayValue(),
        category: getStringValue(current.category),
        subcategory: getStringValue(current.subcategory),
        knowledge: getStringValue(current.knowledge),
        made_sla: getStringValue(current.made_sla),
        major_incident: getStringValue(current.major_incident)
    };

    for (var key in incidentEvent.additionalContext) {
        if (incidentEvent.additionalContext[key] === null) {
            delete incidentEvent.additionalContext[key];
        }
    }

    gs.info(JSON.stringify(incidentEvent, null, 2)); // Pretty print for logging only

    if (WEBHOOK_CONFIG.webhookUrl && WEBHOOK_CONFIG.webhookSecret) {
        callWebhook(incidentEvent, WEBHOOK_CONFIG);
    } else {
        gs.info('Webhook not configured.');
    }

})(current, previous);
```

If you registered your ServiceNow connection from the **Capability Providers** page, navigate to the DevOps Agent Space where you want to investigate ServiceNow incident tickets. Choose Capabilities, then Communications, and then choose the ServiceNow instance you registered on the Capability Providers page. A single DevOps Agent Space can use more than one ServiceNow registration. To add another instance, repeat this step. Now, everything should be set up, and all incidents where the caller is set to “Problem Administrator” (to mimic the permissions you gave the AWS DevOps OAuth client) will trigger a incident response investigation in the configured DevOps Agent Space. You can test this by creating a new incident in ServiceNow and setting the Caller field of the incident as “Problem Administrator.” 

![ServiceNow incident form showing number INC0010001 with Problem Administrator caller.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/4c7d24a85f88.png)


### ServiceNow ticket updates
<a name="servicenow-ticket-updates"></a>

During all triggered incident response Investigations, your DevOps Agent will provide updates of its key findings, root cause analyses, and mitigation plans into the originating ticket. The agent findings are posted to the comments of an incident, and we'll currently only post agent records of type `finding`, `cause`, `investigation_summary`, `mitigation_summary` , and investigation status updates (e.g `AWS DevOps Agent started/finished its investigation`). If notifications are off for the ServiceNow integration, or its notification policy leaves the investigation out, the agent doesn't post these updates. For more information about notification policies, see [Notification policies](connecting-to-ticketing-and-chat-notification-policies.md).

## Ticket routing and orchestration examples
<a name="ticket-routing-and-orchestration-examples"></a>

### Scenario: Filtering which incidents are sent to a DevOps Agent Space
<a name="scenario-filtering-which-incidents-are-sent-to-a-devops-agent-space"></a>

This is a simple scenario but needs some configuration in ServiceNow to create a field in ServiceNow to track incident source. For the purpose of this example, create a new Source (u\_source) field using the SNOW form builder. This will enable tracking the incident source and use it to route requests from a particular source to a DevOps Agent Space. Routing is accomplished by creating a Service Now Business Rule and in the When to run tab setting “When” triggers and “Filter Conditions.” In this example the filter conditions are set as follows: 

![When to run tab with before trigger and filter for Source contains Dynatrace.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/fac7a186beee.png)


### Scenario: Routing incidents across multiple DevOps Agent Spaces
<a name="scenario-routing-incidents-across-multiple-devops-agent-spaces"></a>

This example shows how to trigger an Investigation in DevOps Agent Space B when the urgency is `1`, category is `Software` , or Service is `AWS`, and trigger an Investigation in DevOps Agent Space A when the service is `AWS`, and source is `Dynatrace`.

This scenario can be accomplished in two ways. The webhook script itself can be updated to include this business logic. In this scenario we will show how to accomplish it with a ServiceNow Business Rule, for transparency and simplify debugging. Routing is accomplished by creating two Service Now Business Rules.
+ Create a Business Rule in ServiceNow for DevOps Agent Space A and create a condition using the condition builder to only send the events based on our specified condition.

![Business rule configuration form with filter conditions for Urgency and Category.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/bca2f3928bf0.png)

+ Next, create another Business Rule in ServiceNow for AgentSpace B for which the business rule will only trigger when Service is AWS and source is Dynatrace.

![Business rule configuration form for sending events to Agent Space B.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/bc29e4db1a76.png)


Now, when you create a new Incident that matches the condition specified, it will either trigger an investigation on DevOps Agent Space A or DevOps Agent Space B, providing you with fine grained control over incident routing.

## (Optional) Permissions for directed actions
<a name="optional-permissions-for-directed-actions"></a>

To allow approved write actions on ServiceNow (directed actions), make sure the connection has the permissions below. Directed actions must also be enabled on the agent space, and you approve each action in chat before it runs. For more information, see [Working with directed actions](working-with-devops-agent-working-with-directed-actions.md).

Assign the OAuth Application User (the user you set when you created the OAuth client) the `itil` role. Alternatively, use a custom role that grants create and write access to the Incident table and its journal fields (`comments` and `work_notes`). The write actions (create incident, update incident, and add incident note) all operate on the Incident table. If you set the Application User to Problem Administrator for incident-response setup, make sure that user also has the `itil` role.